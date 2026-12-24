# Go Testing Reference

Covers Go testing best practices, patterns, and tooling as of Go 1.27.5 (December 2026).

## Table-Driven Tests

The idiomatic Go testing pattern. Use named struct slices with `t.Run()` for subtests:

```go
func TestUserValidation(t *testing.T) {
    tests := []struct {
        name    string
        user    User
        wantErr error
    }{
        {
            name:    "valid user",
            user:    User{Email: "alice@example.com", Age: 25},
            wantErr: nil,
        },
        {
            name:    "missing email",
            user:    User{Age: 25},
            wantErr: ErrInvalidEmail,
        },
        {
            name:    "negative age",
            user:    User{Email: "alice@example.com", Age: -1},
            wantErr: ErrInvalidAge,
        },
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := tt.user.Validate()
            if !errors.Is(err, tt.wantErr) {
                t.Errorf("Validate() error = %v, wantErr %v", err, tt.wantErr)
            }
        })
    }
}
```

**Note:** Since Go 1.22, the loop variable capture bug is fixed. `tt := tt` inside the loop is no longer needed, even with `t.Parallel()`.

## Parallel Tests

```go
func TestParallel(t *testing.T) {
    tests := []struct {
        name  string
        input int
        want  int
    }{
        {"double 1", 1, 2},
        {"double 5", 5, 10},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            t.Parallel() // Safe without tt := tt in Go 1.22+
            got := Double(tt.input)
            if got != tt.want {
                t.Errorf("got %d, want %d", got, tt.want)
            }
        })
    }
}
```

Default parallelism = `GOMAXPROCS`. Override with `go test -parallel N`.

## Testing Helpers (Go 1.14-1.27)

### t.Helper()

Mark functions as test helpers so failures report the caller's line:

```go
func assertNoError(t testing.TB, err error) {
    t.Helper()
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
}
```

Use `testing.TB` as the parameter type so helpers work in both tests and benchmarks.

### t.Cleanup(func()) - Go 1.14

Register cleanup that runs after the test and all subtests complete. LIFO order:

```go
func newTestDB(t *testing.T) *DB {
    t.Helper()
    db := openDB()
    t.Cleanup(func() { db.Close() })
    return db
}
```

### t.TempDir() - Go 1.15

Auto-cleaned temporary directory:

```go
func TestWriteFile(t *testing.T) {
    dir := t.TempDir() // Removed automatically after test
    path := filepath.Join(dir, "output.txt")
    err := os.WriteFile(path, []byte("hello"), 0o644)
    require.NoError(t, err)
}
```

### t.Setenv(key, value) - Go 1.17

Set env var for test duration, restored on cleanup:

```go
func TestConfig(t *testing.T) {
    t.Setenv("DATABASE_URL", "postgres://test@localhost/testdb")
    cfg := LoadConfig()
    assert.Equal(t, "postgres://test@localhost/testdb", cfg.DatabaseURL)
}
```

Cannot be used with `t.Parallel()` (panics).

### t.Chdir(dir) - Go 1.24

Change the working directory for the duration of a test, restored on cleanup:

```go
func TestLoadFromCWD(t *testing.T) {
    t.Chdir("testdata/project")
    cfg, err := LoadConfig()
    require.NoError(t, err)
}
```

Like `t.Setenv`, it cannot be combined with `t.Parallel()`.

### t.Context() - Go 1.24

Returns a context cancelled when the test finishes - "The new `T.Context` and `B.Context` methods return a context that's canceled after the test completes and before test cleanup functions run.":

```go
func TestWithContext(t *testing.T) {
    ctx := t.Context()
    result, err := service.Fetch(ctx, "key")
    require.NoError(t, err)
}
```

### t.ArtifactDir() - Go 1.26

Directory for test output files. It is **not** persisted by default: "When the `-artifacts` flag is provided to `go test`, this directory will be located under the output directory (specified with `-outputdir`, or the current directory by default). Otherwise, artifacts are stored in a temporary directory which is removed after the test completes." With `-artifacts`, the first call logs the location as `=== ARTIFACTS TestName /path/to/artifact/dir`:

```go
func TestRender(t *testing.T) {
    dir := t.ArtifactDir()
    path := filepath.Join(dir, "output.html")
    os.WriteFile(path, rendered, 0o644)
}
```

Available as `T.ArtifactDir`, `B.ArtifactDir`, and `F.ArtifactDir`.

### t.Attr(key, value) and t.Output() - Go 1.25

`t.Attr` attaches a structured key/value attribute to a test, surfaced in `go test -json` output; `t.Output` returns an `io.Writer` whose writes are interleaved into that same stream rather than captured as raw log lines. gotestsum v1.13.0 added support for consuming these attributes.

```go
func TestPipeline(t *testing.T) {
    t.Attr("dataset", "fixtures/large.json")
    fmt.Fprintln(t.Output(), "stage 1 complete")
}
```

## Testify

Latest: **v1.12.1** (August 2026). The most popular assertion library. Four packages:

There will be no v2 - "Testify is being maintained at v1, no breaking changes will be accepted in this repo."

### assert (soft assertions - test continues)

```go
import "github.com/stretchr/testify/assert"

func TestUser(t *testing.T) {
    user := GetUser("123")
    assert.Equal(t, "alice", user.Name)
    assert.NotEmpty(t, user.ID)
    assert.NoError(t, user.Validate())
    assert.Contains(t, user.Email, "@")
    assert.Len(t, user.Roles, 2)
    assert.True(t, user.Active)
    assert.WithinDuration(t, time.Now(), user.CreatedAt, time.Minute)
}
```

### require (hard assertions - test stops on failure)

```go
import "github.com/stretchr/testify/require"

func TestFetch(t *testing.T) {
    result, err := Fetch("key")
    require.NoError(t, err)    // Stops here if error
    require.NotNil(t, result)  // Only runs if no error
    assert.Equal(t, "value", result.Data)
}
```

**Rule of thumb:** Use `require` for preconditions (error checks, nil checks), `assert` for the actual assertions.

### suite (setup/teardown lifecycle)

```go
import "github.com/stretchr/testify/suite"

type UserSuite struct {
    suite.Suite
    db *sql.DB
}

func (s *UserSuite) SetupSuite()    { s.db = connectTestDB() }
func (s *UserSuite) TearDownSuite() { s.db.Close() }
func (s *UserSuite) SetupTest()     { truncateAll(s.db) }

func (s *UserSuite) TestCreate() {
    err := CreateUser(s.db, "alice")
    s.NoError(err)
}

func TestUserSuite(t *testing.T) { suite.Run(t, new(UserSuite)) }
```

### mock (expectations)

```go
import "github.com/stretchr/testify/mock"

type MockRepo struct { mock.Mock }

func (m *MockRepo) Get(id string) (*User, error) {
    args := m.Called(id)
    return args.Get(0).(*User), args.Error(1)
}

func TestService(t *testing.T) {
    repo := new(MockRepo)
    repo.On("Get", "123").Return(&User{Name: "alice"}, nil)

    svc := NewService(repo)
    user, err := svc.FindUser("123")
    require.NoError(t, err)
    assert.Equal(t, "alice", user.Name)

    repo.AssertExpectations(t)
}
```

## Mock Libraries

| Library | Approach | Best For |
|---------|----------|----------|
| **go.uber.org/mock** (v0.6.0) | Code gen via `mockgen` | Precise expectations, call ordering |
| **vektra/mockery** (v3.9.2) | Batch code gen, templates | Large codebases (5-30x faster than sequential mockgen) |
| **matryer/moq** | Function-field based mocks | Lightweight, simple mocks |
| **testify/mock** | Runtime (no codegen) | Quick mocking without generators |
| **Hand-written** | Interface implementation | Full control, no dependencies |

### gomock (go.uber.org/mock)

```bash
go install go.uber.org/mock/mockgen@v0.6.0
```

mockgen has two supported modes: **source mode** (`-source=repository.go`, shown below) and **package mode** (`-destination=... <import path> <interfaces>`). Package mode replaced reflect mode - "Deprecated reflect mode and replaced it with the new package mode." Do not write new `-reflect`-style invocations. Stay on the released v0.6.0: mockgen from `@main` fails package mode on Go 1.27.2+ modules with `export data version 5 is greater than maximum supported version 4` ([uber-go/mock#331](https://github.com/uber-go/mock/issues/331), fix unmerged in [#332](https://github.com/uber-go/mock/pull/332)), while v0.6.0 generates in both modes on go1.27.4.

```go
//go:generate mockgen -source=repository.go -destination=mock_repository.go -package=user

func TestWithGomock(t *testing.T) {
    ctrl := gomock.NewController(t)
    repo := NewMockRepository(ctrl)
    repo.EXPECT().Get("123").Return(&User{Name: "alice"}, nil)

    svc := NewService(repo)
    user, _ := svc.FindUser("123")
    assert.Equal(t, "alice", user.Name)
}
```

### mockery v3

Config-driven batch processing:

```yaml
# .mockery.yml (or .mockery.yaml - both are discovered)
packages:
  github.com/yourorg/myapp/internal/user:
    interfaces:
      Repository:
      Service:
```

```bash
mockery  # Generates all mocks in one pass
```

## Benchmarks

### testing.B.Loop (Go 1.24+ - preferred)

```go
func BenchmarkSort(b *testing.B) {
    data := generateData() // Setup excluded automatically
    for b.Loop() {
        sort.Ints(data)
    }
    // No b.ResetTimer() needed - setup/cleanup excluded automatically
}
```

Benefits of `b.Loop()`:
- Automatically excludes setup/cleanup from timing
- Prevents dead-code elimination
- Benchmark function called only once (faster)

Go 1.26 removed the last reason to stay on `b.N` - "The `B.Loop` method no longer prevents inlining in the loop body, which could lead to unanticipated allocation and slower benchmarks. With this fix, we expect that all benchmarks can be converted from the old `B.N` style to the new `B.Loop` style with no ill effects."

### Old pattern (still works)

```go
func BenchmarkSortOld(b *testing.B) {
    data := generateData()
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        sort.Ints(data)
    }
}
```

### Sub-benchmarks

```go
func BenchmarkCache(b *testing.B) {
    b.Run("Set", func(b *testing.B) { for b.Loop() { cache.Set("k", "v") } })
    b.Run("Get", func(b *testing.B) { for b.Loop() { cache.Get("k") } })
}
```

### Running and Comparing

```bash
go test -bench=. -benchmem ./...
go test -bench=. -benchmem -count=5 ./... > old.txt
# make changes
go test -bench=. -benchmem -count=5 ./... > new.txt
benchstat old.txt new.txt
```

Always use `-benchmem` - allocations per op often matter more than raw speed.

## Test Modes: `-short` First, Build Tags for Environments

Choose test modes with `testing.Short()`, not build tags, test-name lists or `-skip` regexes. `go test -race -short ./...` is the gate; long mode (`go test ./...`, no race) adds the statistical and real-time tests, and each of those skips itself under `-short`:

```go
func TestSlow(t *testing.T) {
    if testing.Short() {
        t.Skip("skipping in short mode")
    }
    // expensive test
}
```

Never gate a test with `if os.Getenv("X") == "" { t.Skip(...) }`: the default suite then passes while silently skipping it, and catching that takes a `jq` pass over `go test -json`. A test that needs an environment goes behind a build tag (below), so nothing in the default run can skip.

Make integration tests hermetic so they need no tag at all and run under `-race`: `testing/synctest` with an in-memory network injected through an `*http.Client` or dial option (see synctest below), and an embedded or per-test database (see the Postgres patterns below).

### Build tags for tests that need an environment

Keep a build tag for tests that need something the machine may not have - a running stack, cloud credentials, a device. Use `//go:build` (not the old `// +build`):

```go
//go:build integration

package user_test

func TestUserRepository_Integration(t *testing.T) {
    db := connectRealDB(t)
    // ...
}
```

Run: `go test -tags=integration ./...`

A smoke check against a running local stack is such a test, written in Go rather than bash with `curl` and inline Python: the JSON is typed, it imports the seed constants, and the recipe becomes one line - `go test -tags smoke -count=1 -run TestSmoke ./...` (`-count=1` because the stack is state Go cannot hash).

### Alternative: Custom Flags

```go
var integration = flag.Bool("integration", false, "run integration tests")

func TestMain(m *testing.M) {
    flag.Parse()
    os.Exit(m.Run())
}

func TestDB(t *testing.T) {
    if !*integration {
        t.Skip("pass -integration to run")
    }
}
```

Run: `go test -integration ./...`

## Coverage

```bash
go test -cover ./...                           # Summary
go test -coverprofile=coverage.out ./...        # Generate profile
go tool cover -html=coverage.out                # HTML report
go tool cover -func=coverage.out                # Function-level summary
go test -coverpkg=./... ./...                   # Cross-package coverage
```

**Coverage modes:**
- `-covermode=set` - did each statement run? (boolean)
- `-covermode=count` - how many times?
- `-covermode=atomic` - thread-safe count (use with `-race`)

**Integration test coverage** (Go 1.20+):

```bash
go build -cover -o myapp .
GOCOVERDIR=./coverage_data ./myapp
go tool covdata textfmt -i=./coverage_data -o coverage.out
```

## Race Detector

```bash
go test -race ./...
```

- Zero false positives - if it reports a race, it is real
- 2-20x slower, 5-10x more memory
- Only detects races on actually executed paths
- **Always use `-race` in CI** - the single most important testing flag - but keep wall-clock, latency and load assertions out of the race run (see Lessons from Real Suites below)
- Combine with `-count=N` for better detection: before calling a race fixed, rerun the touched test with `-race -count=30` or more. Stress also exposes races in the test itself, such as reading output before a goroutine finishes draining it - fix those by polling with a deadline, not by sleeping
- Stress a flaky concurrency test the way CI hurts it: `go test -race -count=50 -run '^TestX$' -cpu 1,2,4 ./pkg` while a second full `-race` run loads the machine. In one case the `-cpu` matrix failed on its second iteration before the fix and passed 200 times after. A timing-bound test that passes under load may only be hiding the bug, so pair this with reverting the fix (see Lessons below)
- Point the detector at your own code, not at C-translated dependencies. A pure-Go SQLite driver is millions of lines of transpiled C; `go test -race -gcflags='modernc.org/...=-race=false -d=checkptr=0' ./...` leaves every first-party package instrumented and cut one suite's CPU from 257 s to 49 s. You lose race detection inside that driver only. With that driver, also reuse prepared statements: it re-parses an unprepared query on every call (44% of one package's CPU under `-race`)
- Set `-timeout` explicitly for heavy packages under `-race` - the default is "10 minutes (10m)", and a large package on a busy CI machine can hit it and panic. The limit covers the whole test binary, not one test, and the panic names whichever test happened to be running, which is often not the slow one

### Goroutine Leak Profile (Go 1.27)

Go 1.27 made the leak profile GA: "A new profile type that reports leaked goroutines, previously available as an experiment in Go 1.26, is now generally available. The new profile type, named `goroutineleak`, is supported in the `runtime/pprof` package. It is also available as the `net/http/pprof` endpoint `/debug/pprof/goroutineleak`." A leaked goroutine is one "blocked on some concurrency primitive ... that cannot possibly become unblocked", detected via GC reachability, so leaks through globals or live locals can be missed. Drop any `GOEXPERIMENT=goroutineleakprofile` from build scripts - "The `goroutineleakprofile` `GOEXPERIMENT` setting is now deleted."

`WriteTo` runs the leak-detecting GC before writing; `Count` then reports that run's result:

```go
func TestNoLeaks(t *testing.T) {
    runWorkload()
    leaks := pprof.Lookup("goroutineleak") // runtime/pprof
    var buf bytes.Buffer
    if err := leaks.WriteTo(&buf, 1); err != nil {
        t.Fatal(err)
    }
    if n := leaks.Count(); n > 0 {
        t.Errorf("%d leaked goroutines:\n%s", n, buf.String())
    }
}
```

## Fuzz Testing

```go
func FuzzParse(f *testing.F) {
    // Seed corpus
    f.Add("valid input")
    f.Add("")
    f.Add("edge case")

    f.Fuzz(func(t *testing.T, input string) {
        result, err := Parse(input)
        if err != nil {
            return // Invalid input is fine
        }
        // Property: round-trip should preserve data
        encoded := result.String()
        result2, err := Parse(encoded)
        if err != nil {
            t.Errorf("round-trip failed: %v", err)
        }
        if !reflect.DeepEqual(result, result2) {
            t.Errorf("round-trip mismatch")
        }
    })
}
```

Run one target in one package, with a time limit: `go test -fuzz='^FuzzParse$' -fuzztime=30s ./internal/parse`. `-fuzz` rejects several packages (`cannot use -fuzz flag with multiple packages`), and without `-fuzztime` "The default is to run forever."

Seed corpus stored in `testdata/fuzz/<FuzzTestName>/` - commit to version control.

Best for: parsers, encoders/decoders, protocol implementations, user input handling.

## Golden File Testing

Compare output against a pre-approved reference file:

```go
var update = flag.Bool("update", false, "update golden files")

func TestRender(t *testing.T) {
    got := RenderTemplate(data)
    golden := filepath.Join("testdata", t.Name()+".golden")

    if *update {
        os.WriteFile(golden, []byte(got), 0o644)
        return
    }

    want, err := os.ReadFile(golden)
    require.NoError(t, err)
    if diff := cmp.Diff(string(want), got); diff != "" {
        t.Errorf("mismatch (-want +got):\n%s", diff)
    }
}
```

Update golden files: `go test -update ./...`

**Keep goldens host-independent.** A golden whose content depends on `runtime.GOARCH`, `runtime.GOOS`, path separators, or the host's locale regenerates correctly on your machine and fails on the CI runner - the classic shape is a fixture written on arm64 macOS and asserted on amd64 Linux. Pin every host-derived input explicitly in the test rather than letting it default, or split the golden per platform.

Libraries: `sebdah/goldie/v2`, `gotest.tools/v3/golden`

## testdata/ Convention

Go's toolchain ignores `testdata/` directories:

```
internal/user/
  user.go
  user_test.go
  testdata/
    valid_user.json
    invalid_user.json
    fuzz/FuzzParse/   # Fuzz corpus
```

Access fixtures with relative paths - `go test` sets CWD to the package directory:

```go
data, err := os.ReadFile("testdata/valid_user.json")
```

## Example Tests

Functions named `ExampleXxx()` serve as both tests and documentation:

```go
func ExampleReverse() {
    fmt.Println(Reverse("hello"))
    // Output: olleh
}
```

Appear in `go doc` output and run during `go test`.

## HTTP Testing

```go
func TestHandler(t *testing.T) {
    handler := NewHandler(mockService)

    // noctx rejects httptest.NewRequest; usestdlibvars wants http.MethodGet
    req := httptest.NewRequestWithContext(t.Context(), http.MethodGet, "/users/123", nil)
    w := httptest.NewRecorder()

    handler.ServeHTTP(w, req)

    assert.Equal(t, http.StatusOK, w.Code)
    assert.Contains(t, w.Body.String(), "alice")
}

func TestClient(t *testing.T) {
    srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        json.NewEncoder(w).Encode(User{Name: "alice"})
    }))
    t.Cleanup(srv.Close)

    client := NewClient(srv.URL)
    user, err := client.GetUser("123")
    require.NoError(t, err)
    assert.Equal(t, "alice", user.Name)
}
```

## testcontainers-go

Latest: **v0.45.0** (requires Go 1.26). Spin up ephemeral infrastructure for integration tests.

Use the module-specific `Run` constructor, not `GenericContainer` - "`GenericContainer` is the old way to create a container, and we recommend using `Run` instead, as it could be deprecated in the future." Note also that v0.43.0 changed `wait.ForSQL`: "Users of `wait.ForSQL` need to follow the new API contract, using Moby's `network.Port` instead of `string`".

```go
import (
    "database/sql"
    "testing"

    _ "github.com/jackc/pgx/v5/stdlib" // registers the "pgx" database/sql driver
    "github.com/stretchr/testify/require"
    "github.com/testcontainers/testcontainers-go"
    "github.com/testcontainers/testcontainers-go/modules/postgres"
)

func TestUserRepo(t *testing.T) {
    ctx := t.Context()

    container, err := postgres.Run(ctx, "postgres:17",
        postgres.WithDatabase("testdb"), // must not be "postgres": Restore drops and recreates it
        postgres.WithUsername("test"),
        postgres.WithPassword("test"),
        postgres.WithSQLDriver("pgx"), // driver Snapshot/Restore pass to sql.Open
        postgres.BasicWaitStrategies(),
    )
    testcontainers.CleanupContainer(t, container)
    require.NoError(t, err)

    connStr, err := container.ConnectionString(ctx, "sslmode=disable")
    require.NoError(t, err)
    require.NoError(t, runMigrations(connStr)) // e.g. golang-migrate, see go-migrate-reference.md
    require.NoError(t, container.Snapshot(ctx))

    t.Run("create", func(t *testing.T) {
        require.NoError(t, container.Restore(t.Context()))
        db, err := sql.Open("pgx", connStr) // open after Restore: it force-drops the database
        require.NoError(t, err)
        t.Cleanup(func() { db.Close() })
        // Test against a freshly migrated database
    })
}
```

Why each piece:

- **`postgres.BasicWaitStrategies()`**, not a hand-rolled log wait. Upstream: it waits for "`database system is ready to accept connections` twice, because it will restart itself after the first startup", then for the port. A single-log or port-only wait races that restart and fails with `57P03 the database system is starting up`.
- **`testcontainers.CleanupContainer(t, container)`** right after `Run`, before the error check - "This should be the first call after [GenericContainer](...) or a module's Run(...) in a test before any error check. If container is nil, it's a no-op." Do not write `t.Cleanup(func() { container.Terminate(ctx) })` with `ctx := t.Context()`: that context "is canceled just before Cleanup-registered functions are called", so `Terminate` gets a dead context. `CleanupContainer` terminates with `context.Background()`.
- **Migrate once, `Snapshot`, then `Restore` per test** instead of re-running migrations for every test, which can dominate suite time. `Snapshot(ctx, ...SnapshotOption)` copies the database into a template (default name `migrated_template`, override with `postgres.WithSnapshotName`); `Restore(ctx, ...SnapshotOption)` drops and recreates the database from it. Restore mutates the shared database, so tests using it cannot run in parallel. Both connect through `database/sql` with the driver name from `postgres.WithSQLDriver` (default `"postgres"`, i.e. `lib/pq`); if that driver is not registered they log and fall back to `docker exec psql`.
- **The same trick works without a container for SQLite and other file-backed databases.** Run golang-migrate once per test binary (`sync.Once`, or `TestMain`) into a template file under `os.MkdirTemp`, then copy that file into each test's `t.TempDir()`. Copying a file is far cheaper than replaying every migration, which can otherwise be most of the suite's wall time. Keep the migration tests themselves on a fresh, unmigrated database, and expect an import cycle if a package's own in-package tests import the shared helper - give them a local copy.
- **Ephemeral CI runners:** set `TESTCONTAINERS_RYUK_DISABLED=true`. Ryuk's reaper has nothing to collect on a runner that is thrown away, and many packages starting containers in parallel can time out waiting for it. Keep Ryuk on everywhere else: a harness that starts one shared container per package and never stops it relies on the reaper, and an interrupted `go test` left 19 Postgres containers behind. Clean leftovers with `docker rm -f $(docker ps -aq --filter label=org.testcontainers=true)`.

### Postgres without a container per package

`Snapshot`/`Restore` is serial, and a container per test package multiplies startup and migrations by the package count. Two patterns stay fast under `t.Parallel()` and need no setup outside `go test`:

- **One server, one database per test, cloned from a migrated template.** Migrate a template database once, then give every test its own `CREATE DATABASE ... TEMPLATE` copy - tens of milliseconds each, dropped in cleanup, no truncate or DELETE helpers. [pgtestdb](https://github.com/peterldowns/pgtestdb) packages this, keyed on a hash of the migrations. One repo's warm CI went from about 11 minutes to 2m41s.
- **An embedded Postgres started by the test helper** ([embedded-postgres](https://github.com/fergusstrange/embedded-postgres)) when no server is available. In CI, cache its downloaded binaries under a fixed key, not one hashed from `go.mod`: otherwise every `go.mod` change sends every package's test process to download Postgres at once. When the helper still times out, fix the helper, not CI keys or Justfile environment: start its deadline after the server is up, and serialise the binary download and unpack behind a file lock so parallel packages do not race on it.

Never start the database from a shell script or a CI step before the tests - the suite then fails for anyone who runs `go test` directly.

## synctest (Go 1.25+)

Deterministic testing of concurrent code. The stable API in Go 1.25+ is `synctest.Test(t, fn)`; the experimental `synctest.Run(fn)` from Go 1.24 (under `GOEXPERIMENT=synctest`) was renamed and now takes a `*testing.T`:

```go
import "testing/synctest"

func TestConcurrent(t *testing.T) {
    synctest.Test(t, func(t *testing.T) {
        ch := make(chan int)
        go func() { ch <- 42 }()

        synctest.Wait() // Waits for all goroutines to block
        val := <-ch
        assert.Equal(t, 42, val)
    })
}
```

Go 1.27 adds two conveniences: `synctest.Sleep`, which "combines `time.Sleep` and `synctest.Wait`", and `httptest.NewTestServer`, which "creates a `Server` configured to use an in-memory fake network suitable for use with the `testing/synctest` package" - the missing piece for testing HTTP clients under a fake clock.

The bubble's rules decide whether a test finishes in a millisecond or hangs. `go doc testing/synctest`:

- **Real I/O freezes the clock.** "Time in a bubble only advances when every goroutine in the bubble is durably blocked", and network I/O and "locking a sync.Mutex or sync.RWMutex" are explicitly *not* durably blocking - "Avoid using the network. Use a fake network implementation as needed." A test that dials a loopback TCP listener inside the bubble never advances fake time and times out. Use `httptest.NewTestServer`, or an in-memory listener built on `net.Pipe`, and inject it through a `Dial`/`Transport` option on the code under test rather than swapping `http.DefaultClient`'s transport (a process-wide swap also forces dropping `t.Parallel()`).
- **"T.Run, T.Parallel, and T.Deadline must not be called"** on the `*testing.T` passed to `f`. Put subtests outside the bubble, one `synctest.Test` per subtest.
- **Start external processes and do real setup before `synctest.Test`.** A retry loop that performs real I/O and then sleeps fake time pushes the bubble clock past the test's window in ways that only show up as a rare flake.

The payoff is large when the rules are kept: integration tests that slept through real timeouts dropped from ~24s to ~1s once their clock moved into a bubble.

## Lessons from Real Suites

Patterns that recurred across real Go suites, usually after a flake or a slow CI run forced the issue.

**Prove each test is load-bearing.** After writing a regression test, revert the fix (or inject a small mutation), watch the test fail, then restore it. Tests that "pass on broken code" are common: an assertion on a channel nothing writes to, a check window that closes on a timer before the bug can show, a time limit loose enough to miss every injected regression. One mutation per new test is cheap insurance.

**Every package is its own test process, and they run in parallel.** `go test ./...` builds one binary per package and runs up to `-p` (default `GOMAXPROCS`) of them at once. Consequences:

- A `TestMain` or `sync.Once` setup runs once *per package*, not once per suite - 22 packages that each start a database container start 22 containers and run the migrations 22 times. Share by building fixtures before `go test` (a Justfile dependency), or by a cross-process lock.
- Shared on-disk artefacts race across processes. Two packages that both build the same helper binary into one path can execute it mid-write (`text file busy`). Build it once before `go test`, or write to a temp name and `os.Rename` it into place under a file lock.
- Heavy per-package fixtures (embedded databases, browsers) can exhaust host resources such as shared memory under the default `-p`. Lower `-p` for those suites rather than retrying.
- Tests inside one package run one after another unless they call `t.Parallel()`, so one slow package sets the wall time. Fix it with `t.Parallel()` inside the package, not by sharding it into disjoint `-run` patterns in concurrent processes: each shard process sizes itself to `GOMAXPROCS`, so 13 race shards on 10 cores overloaded the machine while one `go test -race ./...` stays bounded by the core count. Split by `-run` across separate CI jobs only when one package's serial tests cannot fit the budget alone - and then pass the same build tags to `go test -list` and the shards, or tagged tests silently drop out.

**Making a package parallel.** Put `t.Parallel()` first in each top-level test, except where the test - or any helper it calls - touches process-wide state or asserts on load:

- Process-wide state: `slog.SetDefault`, `t.Setenv`/`os.Setenv`, `t.Chdir`, package-level variables and hooks, `http.DefaultClient`/`DefaultTransport`/`DefaultServeMux`, the default Prometheus registry, `os.Args`, flags, signal handlers, fixed ports or paths.
- Load assertions: wall-clock bounds, and goroutine, heap or file-descriptor counts.

Those stay serial; Go runs a package's serial tests before releasing the parallel ones. To free one, turn the package-level knob into a struct field with a const default and inject the `*http.Client`. Verify one package at a time with `go test -race -shuffle=on -count=3 ./pkg` (`-shuffle` randomises test order, so hidden order dependence fails now rather than later). Tests that each start a real server against one test database can exhaust its connections - one suite peaked at 96 Postgres connections, 63 with a cap of five concurrent servers - so bound that fan-out with a semaphore in the helper.

**Keep timing assertions out of `-race`.** The race detector multiplies CPU and memory (one 3s loop took 24-37s and memory went from about 500 MB to 7 GB), so absolute wall-clock limits that hold in a normal run fail under race. Gate timing and load tests with a `//go:build !race` file pair (or a `raceEnabled` const set in `race`/`!race` files), compare a long case against a short case in the same process (work, allocations, elapsed time) instead of asserting absolute durations, and keep only a loose absolute backstop. A common split is two modes: `-race -short` with smaller workloads as the gate, and full-size runs without race on a schedule.

**Start the clock after the expensive setup.** A `context.WithTimeout(t.Context(), 30*time.Second)` created before a cold database start spends most of its budget on the start. Do shared setup in `TestMain` or before the deadline is created.

**Goroutine-count tests cannot run in parallel.** A `runtime.NumGoroutine()` delta is skewed by every neighbouring `t.Parallel()` test. Keep such tests serial, or prefer the Go 1.27 `goroutineleak` profile above, which asks about leaked goroutines rather than counting all of them.

**Rerun the whole failed package before calling a failure a flake.** A rerun of just the failed test names (`-run '^TestX$'`) passes falsely when a panic aborted the package binary (its other tests never ran), when subtests were skipped, or when tests depend on each other. A package-level failure - a panic outside a test, `TestMain`, a build error - carries no test name in `go test -json`, so decide pass or fail from the exit code, not from per-test events. gotestsum's own `--rerun-fails` already refuses: "rerun aborted because previous run had a suspected panic and some test may not have run".

**A `-run` that matches nothing passes.** `go test -run TestTypo ./...` reports `ok` with zero tests run, and an untagged `go test ./...` reports `ok` for packages whose tests sit behind `//go:build integration`. Validate a filter with `go test -list`, and diff the test inventory (`go test -list '.*' -tags=integration ./...`) before and after a refactor that moves tests or tags.

**Unix socket paths have a length cap.** macOS allows 104 bytes for the whole path (`RawSockaddrUnix.Path [104]int8`), and `t.TempDir()` under macOS's long `$TMPDIR` plus the test name can exceed it, so `Listen("unix", ...)` fails with `invalid argument`. Create socket directories with `dir, err := os.MkdirTemp("/tmp", "sock") //nolint:usetesting // socket path length`, then `t.Cleanup(func() { os.RemoveAll(dir) })`: the template's usetesting flags `os.MkdirTemp` in tests by default.

**Pass the listener, not the port.** "Pick a free port, close it, hand the number to the server" races: another process can take the port in between (one suite lost it 18 times in 100 runs). Create the `net.Listener` in the test and pass it to the server's `Serve`.

**Make tests hermetic beyond git.** Tests inherit the developer's environment: `HOME`, `XDG_CONFIG_HOME`, `XDG_STATE_HOME`, `XDG_CACHE_HOME`, database variables such as `PGPASSWORD`, and the app's own config variables. A test that reads the real config fails "environmentally", and one that writes to the real cache pollutes the machine. Point them at `t.TempDir()` with `t.Setenv` (which rules out `t.Parallel()` for that test).

**Use cheap settings for expensive primitives.** Production-strength password hashing (Argon2id, bcrypt at a high cost) under `-race` made one package take 175s. Expose the cost parameters and set minimal values in tests, keeping one test at production settings.

**Size the test to the layer of the bug.** An argument-parsing bug gets one more case in the existing parse table, which runs in milliseconds - not a shell-entrypoint patch plus a CI step that starts a second container and polls for 90 s. Fix the bug where it lives, and test it there.

**Do not test what a linter or schema already enforces.** A `depguard` or `forbidigo` rule (see the [golangci-lint Reference](golangci-lint-reference.md)) is cheaper and harder to bypass than a test that greps imports. When no stock linter can express a repo convention - "a generated sqlc field whose column ends in `_id` must be `int64`" - write it as a Go test that parses the source with `go/parser`, in an `internal/architecture` package; a custom analyzer would be the same code plus plugin setup, and golangci-lint skips generated files by default.

**Test what `main` actually wires.** Tests that cover only helpers miss the production dispatch. Extract `main`'s body into `run(ctx, args, env, stdout) error` and test that, so flag parsing, config loading and command selection are exercised too.

**Separate compile time from run time before optimising.** `go test` prints results in package order, so its log cannot tell slow compiles from slow tests. Time a cold `go test -race -run '^$' ./...` (compiles everything, runs nothing), then `go clean -testcache` and time the run alone. Large generated dependencies - a pure-Go SQLite driver brings millions of generated lines - often dominate the cold build.

## Quick Reference: Test Flags

```bash
go test ./...                          # Run all tests
go test -v ./...                       # Verbose
go test -race ./...                    # Race detection
go test -race -short ./...             # The gate: race on, long tests skip themselves
go test -shuffle=on ./...              # Randomise test order (prints the seed)
go test -race -count=50 -cpu 1,2,4 -run '^TestX$' ./pkg  # Stress one flaky test
go test -run TestFoo ./...             # Run matching tests
go test -run TestFoo/subcase ./...     # Run specific subtest
go test -count=1 ./...                 # Disable test cache
go test -tags=integration ./...        # Build tag
go test -parallel 4 ./...              # Max parallel tests
go test -timeout 10m ./...             # Test timeout
go test -bench=. -benchmem ./...       # Benchmarks
go test -fuzz='^FuzzParse$' -fuzztime=30s ./internal/parse  # Fuzzing: one package only
go test -coverprofile=c.out ./...      # Coverage
go test -covermode=atomic ./...        # Atomic coverage
go test -coverpkg=./... ./...          # Cross-package coverage
go test -artifacts ./...               # Keep t.ArtifactDir() output (Go 1.26+)
go test -artifacts -outputdir=./out ./...  # Keep it under ./out instead of CWD
```

**Go 1.27 annotates the JSON stream.** `go test -json` "now annotates `"Action":"output"` lines with an optional new field `"OutputType"`", distinguishing framework output from a test's own writes. Anything parsing `go test -json` - gotestsum, CI report generators, custom tooling - sees this field appear after a toolchain bump; consumers that validate the schema strictly may need updating.

**Keep the test cache on, and know when it lies.** `go test` replays results for packages a change cannot affect, which is exactly the "run only what changed" behaviour a gate wants - so the default `test`, `check` and CI recipes in this skill leave it on, and CI restores `GOCACHE` so untouched packages print `(cached)`. A cached green run did not execute those tests, though. When a result matters - before a release, when confirming a fix, for tests that read state Go cannot hash (network, the clock, binaries fetched at test time) - pass `-count=1` to force real execution. Results cache only when every flag is in "a restricted set of 'cacheable' test flags, defined as -benchtime, -coverprofile, -cpu, -failfast, -fullpath, -list, -outputdir, -parallel, -run, -short, -skip, -timeout and -v" (`go help test`), so `-shuffle`, `-count`, `-benchmem` or a custom test flag in a gate recipe silently disables caching; `-race` and `-tags` are build flags and only change the key.

**Files outside the module are never rechecked.** `cmd/go/internal/test/test.go`: "Do not recheck files outside the module, GOPATH, or GOROOT root." In a `go.work` repo, a test that reads a sibling module's source or `testdata/` keeps replaying a cached pass after those files change. Run such packages with `-count=1`, from a list kept in the Justfile.

The cache key for files a test opens is their metadata, not their content: "Tests that open files within the package's module or that consult environment variables only match future runs in which the files and environment variables are unchanged", and "unchanged" is checked with `fmt.Fprintf(h, "stat %d %x %v %v\n", info.Size(), uint64(info.Mode()), info.ModTime(), info.IsDir())` (`cmd/go/internal/test/test.go`). The hashed name is absolute, so the same checkout in another directory misses too, `-trimpath` or not, and a file modified less than two seconds before the run makes the result uncacheable (`const modTimeCutoff = 2 * time.Second`). Keying on mtime instead of content is [golang/go#58571](https://github.com/golang/go/issues/58571), open. A fresh CI checkout gives every file a new mtime, so packages whose tests read `testdata/` never hit the cache even with a restored `GOCACHE`. `GODEBUG=gocachetest=1` "causes the go command to print details of its decisions about whether to reuse a cached test result". To get hits in CI anyway, set each tracked file's mtime from its last commit time (or its content hash mapped to a fixed time) right after checkout.
