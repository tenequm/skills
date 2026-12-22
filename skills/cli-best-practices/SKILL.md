---
name: cli-best-practices
description: Design, build and review command-line tools that AI agents run, while staying pleasant for people and scripts. Use when creating a CLI, adding commands, flags, config, output, errors or login to one, or checking that agents can use it.
metadata:
  version: "0.1.0"
  categories: "development, agents"
  topics: "cli, command-line, agent-experience, configuration, developer-tools"
  openclaw:
    homepage: https://github.com/tenequm/skills/tree/main/skills/cli-best-practices
    emoji: "⌨️"
---

# CLI Best Practices

Rules for command-line tools whose main user is an AI agent. An agent pays for every line of output, guesses names from other tools, retries when unsure, and cannot answer a prompt. People and scripts benefit from the same choices. Examples use a fictional `mytool`; the rules fit any language.

## Workflow

**New CLI or new commands**

1. Write the contract before code: command tree, settings table, one text and one JSON example per command shape, exit codes. If a person is directing the work, show it to them: names and output shapes are expensive to change later.
2. Build one command end to end (settings, output, errors, tests), then repeat its pattern for the rest.
3. Run the [contract tests](#contract-tests).
4. Run the [fresh-agent test](#fresh-agent-test). The work is not done until it passes.

**Existing CLI**

1. If the request is only a review, change nothing. Read the code, run the contract tests that you are allowed to run and can isolate, report the failures and what stayed unverified, then stop.
2. Otherwise run the contract tests against it as it is, with [isolated test data](#contract-tests), and list the failures.
3. Fix in this order: anything that hangs, wrong exit codes, polluted stdout, silent truncation, unsafe retries, vague errors, then naming and polish.
4. Keep current names and output working. Follow [Compatibility](#compatibility).

When a rule does not fit the tool, break it on purpose and write down why.

## Commands and Flags

- Use an argument parsing library. Do not parse `argv` by hand.
- Shape multi-command tools as `mytool <noun> <verb>`: `mytool tasks list`. A tool that does one thing needs no subcommands.
- Use the verbs agents already guess: `list`, `get`, `create`, `update`, `delete`. Use one word per concept across the whole tool, not `get` here and `info` there.
- One positional argument type at most, normally the ID or path the command acts on. Everything else is a flag: `mytool copy --from a --to b` shows which is which, `mytool copy a b` does not.
- Every flag has a long name. Give short names only to the few used constantly.
- Use standard names with their standard meaning: `--help`/`-h`, `--version`, `--json`, `--limit`, `--fields`, `--dry-run`, `--force`, `--quiet`, `--output`, `--no-color`.
- Accept flags in any order, before or after positionals. Accept `--` as the end of flags.
- Accept `-` for stdin or stdout where a file path is accepted, except for the config file. Read stdin only when asked this way: an agent's stdin is often an open pipe that never ends. If two inputs ask for stdin, or an input is `-` while stdin is a terminal, exit 2. Raw file data from `--output -` cannot share stdout with a JSON report: if the output format is JSON, whatever set it, exit 2 before writing.
- Take long text from a file or stdin (`--body-file notes.md`), so callers avoid shell quoting. Take deeply nested input as JSON the same way (`--input payload.json`) instead of inventing twenty flags.
- On `update`, a flag replaces the old value. For lists, repeated `--tag` flags replace the whole list, while `--add-tag` and `--remove-tag` edit it as a set: adding a tag twice has no effect. Mixing the two styles, or adding and removing the same tag, is a usage error.
- Reject unknown commands, flags and extra arguments. A silently ignored `--stat closed` returns unfiltered data that the agent then trusts.
- Suggest corrections, never run them. Do not accept shortened commands or flags. Many parsers accept them by default, so turn that off: `--fo` must not mean `--force`. Do not route an unknown command to a default one.
- Build commands around whole tasks, not one per API endpoint. If agents always make the same three calls, offer one command for it.

## Settings

Every setting has **one definition** in the code. That definition holds its name, type, default, validation, help text, whether it is secret and which sources may set it. The flag, environment variable, config key, `--help` line and `mytool config` row all come from it:

| Setting | Flag | Environment | Config key | Default |
|---|---|---|---|---|
| Store location | `--store` | `MYTOOL_STORE` | `store` | data directory below |
| Output format | `--json` or `--output-format` | `MYTOOL_OUTPUT_FORMAT` | `output_format` | `text` |
| Request timeout | `--request-timeout` | `MYTOOL_REQUEST_TIMEOUT` | `request_timeout` | `30s` |

### Order of precedence

Strongest first. The first source that has the setting wins, decided separately for each setting:

1. Command-line flag
2. Environment variable
3. The user's config, section for the current project
4. Config file committed in the repository, if the tool supports one
5. The user's config, top level
6. Built-in default

### One resolver

- Answer `--help`, `--version` and command groups without a verb first, without the config file. For everything else, resolve all settings once into one typed object and pass it down. No other code reads environment variables or config files.
- Keep the source next to each value. Parsers often report it: `value_source()` in clap, `get_parameter_source()` in Click, `LookupWithSource()` on a value source chain in urfave/cli v3. Otherwise record whether the flag was set; comparing with the default cannot tell.
- Every command accepts every setting flag. `--json` is short for `--output-format json`; giving both with different values is a usage error.
- Check the range and meaning of the winning value only, and name its source: `request_timeout: "abc" is not a duration (from MYTOOL_REQUEST_TIMEOUT)`.
- An empty environment variable counts as not set. An empty flag value is an error unless empty is meaningful, because `--name "$NAME"` with an unset variable must not fall through to the default target.
- Every setting can be turned off again from a stronger source: `--no-<name>` for booleans, a documented word such as `none` for optional values.
- A stronger source replaces lists and maps completely. Do not merge them.
- Different ways to give one credential, such as `--token-file` and `MYTOOL_API_TOKEN`, are one setting. The strongest source wins, so an old exported variable cannot override an explicit flag.
- Relative paths in a config file are relative to that file. Relative paths in flags and environment variables are relative to the working directory. Expand a leading `~/` in all three, because the shell does not always do it.

### Config file

Use `$XDG_CONFIG_HOME/mytool/config.toml`, or `~/.config/mytool/config.toml` when that is unset, on macOS too. On Windows use `%APPDATA%\mytool\config.toml`. Ignore XDG variables that are not absolute paths, as the standard says; otherwise a checkout could supply your config. Data goes to `$XDG_DATA_HOME` (`~/.local/share`), logs and history to `$XDG_STATE_HOME` (`~/.local/state`), cache to `$XDG_CACHE_HOME` (`~/.cache`), each in its own `mytool` folder.

```toml
# Defaults for every project
output_format = "json"
request_timeout = "30s"

# Applies to this directory and everything below it
[projects."~/work/acme"]
store = "~/work/acme/.mytool"

[projects."~/work/acme/legacy"]
request_timeout = "2m"
```

- Match project sections by resolved path, on whole path components (`~/work/acme` must not match `~/work/acme-old`). For each setting, the deepest matching section that has it wins.
- The default file is optional. A file named with `--config` or `MYTOOL_CONFIG` must exist; falling back silently could pick another target. Neither can be set in the config itself.
- An unknown key or wrong type anywhere in the file, even in another project's section, is an error that names the file, the key and the closest valid key.

### What does not belong everywhere

- **Options for one run** (`--dry-run`, `--force`, filters, IDs) are flags only.
- **Secrets** are never flag values, because process lists and shell history expose them. See [Login and Secrets](#login-and-secrets).
- **A config file inside a repository is untrusted input.** Anyone who can open a pull request can edit it. If you support one, read it only from the repository root (`.mytool.toml`), allow a short list of harmless keys such as output format or list limit, and make any other key an error. It never chooses a command to run, a credential, a server, a path outside the repository, or the account, project or place that a change is written to.
- **Settings that other tools already define** keep their standard names. Read `NO_COLOR`, `HTTPS_PROXY`, `EDITOR` or a cloud provider's own variables instead of inventing a second name.

### Show the result

`mytool config` prints every setting with its final value and source, with paths resolved and secrets hidden:

```
$ MYTOOL_OUTPUT_FORMAT=text mytool config --store ./data    # in ~/work/acme/legacy
SETTING          VALUE                    SOURCE
request_timeout  2m                       ~/.config/mytool/config.toml [projects."~/work/acme/legacy"]
output_format    text                     MYTOOL_OUTPUT_FORMAT
store            ~/work/acme/legacy/data  --store
api_token        (set)                    MYTOOL_API_TOKEN
```

With `--json`, each row also has its flag, variable and config key, or `null` where that source is not allowed, so a test can check that every setting is wired up.

## Output

### Streams

- **stdout** carries the result. **stderr** carries everything else: progress, warnings, errors, debug logs.
- With `--json`, stdout is exactly one JSON document, including when there are no results. Build it completely before printing it. When a command fails before producing a result, stdout is empty.
- Commands that return many records over time also offer `--ndjson`: one JSON object per line as it arrives. It is a third output format, so any other format flag beside it is a usage error, and its errors look like those of `--json`. It streams every match; if `--limit` stops it early, the last line is `{"next_cursor":"..."}`. Lines already printed stay valid if the command fails later, and the exit code reports the failure.
- In text mode, counts, "no results" lines and next steps are part of the result and go to stdout. In JSON, counts are fields and next steps may be left out.
- Capture what wrapped tools print, so it does not end up on your stdout.
- Never open a pager. Never show spinners, animations, color or cursor movement in JSON, or on a stream that is not a terminal. If the tool uses color, turn it off for `NO_COLOR` (when not empty), `TERM=dumb` and `--no-color`.

### Two formats

**Text** is the default. It is for reading, by agents as well as people, and its wording may change. Keep it compact: one record per line, a header row, no borders, no wrapping. Align columns only on a terminal; otherwise separate them with a tab. In tables, replace line breaks and tabs inside a value with spaces.

**JSON** comes from `--json` on every command that returns something. It is the stable contract for `jq` and scripts. Set `MYTOOL_OUTPUT_FORMAT=json` to get it everywhere.

The format and the facts are the same whether or not stdout is a terminal. Only decoration changes.

Do not add a token-saving format such as TOON by default. It is smaller than JSON for flat tables, but a [test of full agent loops](https://arxiv.org/abs/2605.29676) found lower accuracy, and compact text already saves the tokens.

### Lists

```
$ mytool tasks list --limit 2
ID	STATUS	TITLE
T-12	open	Fix login redirect
T-15	open	Add export
Showing 2 of 847. Next page: mytool tasks list --limit 2 --cursor eyJpZCI6MTV9
```

```
$ mytool tasks list --limit 2 --json
{"items":[{"id":"T-12","status":"open","title":"Fix login redirect"},{"id":"T-15","status":"open","title":"Add export"}],"total":847,"next_cursor":"eyJpZCI6MTV9"}
```

- Default to the 3 or 4 fields needed to choose the next step, always including the ID the next command takes. `--fields id,title,due` replaces that set; an unknown field is a usage error that lists the valid ones.
- Limit every list by default, high enough that common cases fit in one call.
- Never truncate silently. Text says how many are shown, how many exist (or that the total is unknown), and the exact command for more, with the same filters, order and fields. In JSON, `next_cursor` is `null` on the last page, and `total` is `null` when it is unknown.
- Prefer cursors to page numbers or offsets, which skip or repeat rows when data changes between calls. Sort by something unique in the end, such as the ID, so rows with equal dates are not lost between pages.
- Offer filters, so agents do not download everything to `grep` it.
- Say when nothing matched, and against what: `0 tasks with status=closed in project acme`. Exit 0. Blank output makes agents try again with other flags.

### Single items and changes

`get` returns the object itself. A change returns the resulting object plus what happened to it. A delete returns the ID. `Task created.` alone forces a search for the ID:

```
$ mytool tasks get T-12 --json
{"id":"T-12","status":"open","title":"Fix login redirect","url":"https://example.com/T-12","version":7}
$ mytool tasks close T-12 --if-version 7 --json
{"id":"T-12","status":"closed","title":"Fix login redirect","url":"https://example.com/T-12","version":8,"changed":true}
$ mytool tasks delete T-12 --force --json
{"id":"T-12","deleted":true}
```

- Shorten long text in `get`, and state the full size and how to see it all: `... (first 1000 of 8432 characters; use --full)`. In JSON, call the shortened field `body_preview` and return `body` only with `--full`, so nobody writes a shortened text back.
- Include cheap summaries that save a second call: `checks: 3/3 passed`, `comments: 7`.
- Say which target was used when there could be doubt: account, project, environment, local or remote.
- Write times in ISO 8601 with a time zone, not `3 days ago`.
- Return names next to opaque IDs.

### Next steps

End a result with one or two complete follow-up commands when the next step is not obvious, and skip them when the output already answers the question. The same rules apply to `hint` in errors:

- Carry over flags that matter, such as `--project acme`.
- Quote values for the shell. A value that starts with `-` must not act as a flag: write it as `--title=-draft`, or put it after `--` if it is positional.
- Print only commands that run as written. If a value is unknown, say it in words (`to see one task, use "mytool tasks get" with an ID from this list`) and set `hint` to `null`.
- Never suggest a command that reads stdin, because the input is gone.
- Never suggest adding `--force`, `--confirm` or `--overwrite`. Suggest the `--dry-run` and say in words what approval is needed. An agent may run suggestions without thinking.

## Errors and Exit Codes

An error says what failed, why, and what to run instead, so the caller can fix it without opening `--help`:

```
$ mytool tasks list --status opne
error: --status must be one of: open, closed, all (got "opne")
try: mytool tasks list --status open
```

With `--json` or `--ndjson`, the last line of stderr on failure is one JSON object. `hint` is a command that runs as written, or `null`:

```json
{"error":{"code":"invalid_value","message":"--status must be one of: open, closed, all (got \"opne\")","hint":"mytool tasks list --status open","retryable":false}}
```

- List the valid values when a value is wrong, the valid flags when a flag is unknown, and the closest match when it looks like a typo.
- Report all invalid values together, not one per run. When there are several, add a `problems` list to `error`, with a `code` and `message` for each. Unknown flags may stop earlier if the parser does.
- Errors use the resolved output format. If the flags or config cannot be parsed, use a valid format flag if one comes before any `--`, then a valid `MYTOOL_OUTPUT_FORMAT`, then text. If format flags contradict each other, use JSON.
- Check input, settings and login before the first side effect.
- Translate errors from APIs and wrapped tools into terms of your own commands. Put stack traces behind `--debug`.
- Remove secrets from everything printed, including responses quoted in debug logs. After an unknown flag, print only the flag's name: neither `--token=abc` nor `--token abc` may show `abc`. Parsers often echo it, so replace their messages.

**Batches.** Check the whole input first. If any row is invalid, change nothing, list each bad row with its line number in `problems`, and exit 2. `--skip-invalid` continues with the valid rows; if there are none, exit 2.

Once rows are being applied, the result always goes to stdout, even if none succeeded. Continue after a failed row, but stop when the login or the service is gone. List failed, skipped and untried rows. Exit 0 only when every row in the input was applied; otherwise print an error on stderr as well and exit 1:

```
$ mytool tasks import new.jsonl --json
# stdout
{"created":2,"failed":[{"line":3,"code":"rate_limited","message":"service is busy","retryable":true}],"skipped":[],"untried":[]}
# stderr
{"error":{"code":"partial_failure","message":"1 of 3 lines failed","hint":"mytool tasks import new.jsonl --json","retryable":true}}
```

Here every row has its own key, so repeating the unchanged file is safe for the same account and project while the service remembers the keys. Suggest that, and set `retryable` to `true`, only when this holds and all failures are temporary. Otherwise name the rows to fix or check.

**Exit codes**

| Code | Meaning | What the agent does |
|---|---|---|
| 0 | Success, including "nothing to do" and "no results" | Continue |
| 1 | Failure not covered below | Read the error |
| 2 | Wrong usage: bad flag, value, ID format, input file or config; refused because approval is missing | Fix the command |
| 3 | Not logged in, or the service denies access | Log in or ask for access |
| 4 | A well-formed ID or name matches nothing | Look up the right ID |
| 5 | Conflict with the current state | Re-read, then decide |
| 6 | Temporary: network, rate limit, timeout. Repeating the exact same command is safe | Retry later |

Document the codes in `--help`. A command that answers yes or no, such as a linter or a diff, may use 1 for "found something"; then give real failures another code. After Ctrl-C or SIGTERM, exit with 128 plus the signal number: 130 or 143.

When the reply to a change is lost, and your own retries do not settle it, never report plain failure:

- If running the same command again is safe, because the caller passed the key or the object has a natural one, exit 6 and make that command the hint.
- Otherwise exit 1 with code `outcome_unknown`, `"retryable":false`, and a read-only command that checks, or `null`. This includes a key that the tool generated, because the next run would generate another, and input that came from stdin, because it is gone. Report the key in the field `idempotency_key`. In a batch, give the uncertain rows this code and do not suggest repeating the batch.

## Safe Changes

- **Never prompt.** A missing value is a usage error naming the flag. Terminal detection is not enough: some agent harnesses attach a real terminal, and the prompt then hangs. Turn off prompts in the programs you run, too. If people want a guided mode, make it a separate choice such as `--interactive`.
- **Repeating a change is safe.** Agents retry after timeouts. Creating and deleting have their own rules below; for the rest, starting something already started, or closing something already closed, exits 0 with `"changed":false`. If repeating could undo someone's later change, such as reopening the task, the caller sends `--if-version`.
- **Creating is repeatable with a key.** Use a natural key, or accept `--idempotency-key` and send it to the service, which must enforce it; looking first and creating after is not safe when agents run in parallel. The same key with the same values returns the existing object with `"created":false`; with different values, exit 5 and name the differences. A key counts for one account and target, and only as long as the service remembers it; document how long. If the caller gives none, generate one for your own retries. If the service supports no keys, do not resend a create whose outcome is unknown.
- **Deleting something missing** exits 4, because the ID may be a typo. `--if-exists` turns that into success with `"deleted":false`. Delete by an ID that is never reused: by the time of a retry, a name may belong to something new. `--if-version` protects a name only if versions do not start again when it is recreated.
- **Judge your own retries by proof.** If the tool resends a change and the service confirms, through the key or a receipt, that the first attempt worked, report that success, not "not found" or `"changed":false`. The current state alone proves nothing, because someone else may have made the change. Without proof, follow the rule for a lost reply above.
- **`--dry-run` on every command that changes something.** Run the same validation and lookups, change nothing, start no login, and print what would change, in JSON as `{"dry_run":true,"plan":{...}}`. It needs no `--force` or `--confirm`, but says when the real run does. Exit 0 for a valid plan, otherwise with the error found, and name anything that could not be checked.
- **Destructive commands refuse without `--force`**, exit 2 and say what would be destroyed. When the loss is large and permanent, require the name instead of `--force`: `--confirm production-db`.
- **Protect concurrent edits.** When a stale overwrite would lose work, accept the version last read (`--if-version 7`), check it as part of the write itself, and exit 5 on a mismatch, even if the change is already in place.

## Input Checks

Treat every argument as untrusted. Agents invent plausible values, and pass on text written by strangers.

- Reject control characters in names and IDs. Never put an ID into a URL path if it contains `?`, `#`, `%` or `/`, or is `.` or `..`. If the service allows such names, send them in the query or body. Percent-encode the rest.
- Before using a remote name as a local path, resolve `..` and symlinks and check that it stays inside the target directory.
- Run other programs with an argument list, never through a shell string, and guard values that start with `-` as above. Close their stdin, read stdout and stderr at the same time so neither blocks, set a time limit, and pass on only the credentials they need.
- When following a redirect, send credentials only if scheme, host and port all stay the same. Some HTTP libraries send them anywhere.
- Do not overwrite an existing file without `--overwrite`, even when the caller named it. This is separate from `--force`: approving a deletion does not approve replacing the report file beside it. Create new files in exclusive mode. Replace old ones by writing a temporary file beside them and renaming it, so a failed run leaves the old file whole.
- In text output, neutralize control characters and escape sequences in any value you did not write, on both streams. In JSON, escape all control characters and also U+2028 and U+2029. Many encoders leave these two and U+0080 to U+009F alone, which can reach the terminal or split a line.
- Text fetched from elsewhere may contain instructions aimed at the agent. Keep it in clearly labeled fields, apart from your own hints and next steps.

## Login and Secrets

- **Use the login that is already there.** If the platform has its own CLI or credential file, read it through the official library or command. Do not create a second login for the same account.
- Accept a secret from an environment variable, a file (`--token-file`), stdin or the system credential store. Environment variables leak to child processes, so prefer the others where possible.
- Keep files with secrets readable only by the owner. Never print a secret, including in `--debug`, `--dry-run`, errors and `mytool config`.
- `mytool auth status` makes one real, cheap request, then reports the account, where the credential came from and when it expires. It exits 3 if the login does not work, 6 if the service cannot be reached, and never starts a login. A local file check cannot see a revoked login.
- **Separate "not logged in" from "logged in without access".** Both exit 3, with different error codes and different fixes.
- **Missing or expired login on a person's machine** is the one exception to never prompting. The tool may start the provider's normal browser login, say so on stderr, wait a few minutes at most, then continue the same run or exit 3. Make this a setting that can be turned off. A person's machine means no `CI` variable, no SSH session and a browser that can open; when unsure, treat it as CI.
- **After such a login, and when resuming earlier work, check the account and its workspace or project.** They must match what the run started with and anything the settings name. If they differ, change nothing, exit 3 and name both. If there is nothing to compare with, a read may continue, but a change stops and asks the caller to run it again.
- **In CI, over SSH or without a browser,** never start a login. Exit 3 with the exact command to run. Offer a device code login if the provider has one, because the browser on the person's machine usually cannot reach a `localhost` address on the remote one.
- Check the login before long work. If it expires on the way, keep the finished work and give a command that resumes from there.

## Long-Running Work

Agent shells often stop a foreground command after a few minutes. Work that can take longer needs a job ID that survives the process. Use the job system of the service behind the tool; build a local one only when local work really runs that long.

- Print the job ID as soon as the job exists. Return immediately by default with the command that waits: `mytool jobs wait J-31`. Offer `--wait` to do both in one call; it announces the ID on stderr and keeps stdout for the final result.
- Waiting polls with growing intervals and always ends: `--wait-timeout` covers the whole wait and defaults to about 90 seconds. If the wait ends early for any reason, the error has the hint `mytool jobs wait J-31` and, in JSON, the fields `job_id` and `state`. On timeout, `jobs wait` exits 6. A submission with `--wait` exits 1 with code `still_running`, because repeating it could start a second job. Stopping the wait does not stop the job.
- `jobs wait` prints the finished job, and exits 0 when it succeeded and 1 when it failed. `jobs get` exits 0 whenever it could read the job, whatever its state.
- Submissions follow the same key rules as creating: the same key and input return the original job, even after it finished, and different input exits 5.
- Print progress to stderr as plain lines at a slow, steady pace. Silence looks like a hang; a line per second wastes context.
- Put a timeout on every network call, and one on the whole command that includes retries and any delay the service asks for, but not a browser login. Retry only temporary failures of safe operations, a few times, with increasing delays.
- On Ctrl-C or SIGTERM, stop quickly and leave a state the next run can recover from. When stdout closes early, as with `| head`, stop without a stack trace. That alone is not a failure, even if it arrives as SIGPIPE, but it must not hide one: exit with the real result of the read or change.

## Help and Discovery

- `mytool` with no arguments prints a short orientation: one sentence on what it does, the commands with one line each, two or three real examples, and where to look next. It needs no network, changes nothing and exits 0. `mytool tasks` does the same for its verbs. A tool without subcommands that lacks required input exits 2 and says what is missing.
- `mytool <command> --help` covers only that command: purpose, required input, flags with defaults, environment variable names, two or three examples that work when pasted, and exit codes that differ from the standard ones.
- Put examples as near the top as the parser allows. Agents copy them.
- `--help` and `--version` are always text and work without login or network, even when the config file is broken.
- Keep startup fast, ideally under 200 ms.
- Put current state in `mytool status`, so an agent can get its bearings in one call. It starts no login, exits 0, and reports a missing login or unreachable service as part of the state.
- With more than about 20 commands, add `mytool schema [command] --json`: commands, flags, types, allowed values and output fields, generated from the real definitions.
- If usage needs judgment, not just syntax, ship a short agent guide and print it with `mytool guide`, so it always matches the installed version. Test its examples in CI.

## Distribution

- Prefer one self-contained binary, or a one-line run or install.
- Do not check for updates or send usage data unless the person turned it on.
- Never edit another program's config, such as shell profiles or agent settings, except in a setup command that says what it will change.

## Compatibility

Commands, flags, environment variables, config keys, JSON fields, error codes and exit codes are all public. Text output is not.

- Between major versions, only add. New JSON fields are fine. A field that changes type or meaning needs a new name.
- When renaming, keep the old name working, warn on stderr and name the replacement. After removal, the error still names it.
- Removals, and new defaults that affect what gets modified, wait for a major version.

## Contract Tests

Run these against the built program, not internal functions, and keep them in the test suite. First point the home, config, data and credential locations at temporary folders, clear inherited credentials, and make production systems unreachable. Some of these tests repeat changes on purpose. Report a test that cannot run as not verified.

- [ ] Every command finishes within a time limit with stdin at end of file (`< /dev/null`), with stdin as an open pipe that sends nothing, and inside a pseudo-terminal. Only an explicit input `-` may wait for the pipe.
- [ ] `--json` output parses for a full list, an empty list, one item, a change, a delete, a dry run and a batch where some or all rows fail. When a command fails before producing a result, stdout is empty. The last line of stderr parses on every error.
- [ ] Piped output contains no raw escape sequences, and hostile text, including U+0085 and U+2028, stays on one line in JSON and decodes unchanged.
- [ ] Unknown command, unknown flag, shortened flag, bad value and missing value each exit 2 and name the fix.
- [ ] Each documented exit code is produced by at least one test.
- [ ] For each setting, every allowed source beats the weaker ones, in the documented order. Include a deeper and a shallower project, and a value equal to the default. `mytool config` names the right source each time.
- [ ] An unknown config key fails, and so does a missing file named with `--config` or `MYTOOL_CONFIG`. A forbidden key in repository config fails.
- [ ] For every row of `mytool config --json`, each flag, variable and config key that is not `null` works, and the flag is in `--help`.
- [ ] A list longer than the limit says so, and following the cursor returns every item exactly once, on fixed data that includes equal sort values.
- [ ] Repeating a change with the same key or ID has no second effect, also when the first reply was lost and when two copies run at once. `--dry-run` changes nothing.
- [ ] No secret appears in any output with `--debug` on, after `--token=abc` or `--token abc` as an unknown flag, or at another host, port or scheme after a redirect.
- [ ] `--help` and `--version` work with a broken config file and no network.
- [ ] Every example in `--help` runs against prepared test data.

## Fresh-Agent Test

Use agents that have not seen the source, this skill or the design discussion.

1. Write 8 to 10 realistic tasks with checkable answers. Describe goals, not commands: "find the overdue tasks in acme and close the duplicates", not "run tasks list". Include two or three that should end in an error, such as a missing item or an expired login with automatic login turned off, and define the right outcome for those too.
2. Give each task to a new agent in an empty directory, with only the program and test data, isolated as in the contract tests. Never use production accounts.
3. Record for each task: correct or not, number of calls, failed calls and output size.
4. Read the transcripts, not just the scores. Treat every wrong guess, repeated call, `--help` detour and workaround as a likely defect in the tool. Prefer fixing names, defaults, errors and output to adding documentation.
5. Fix, then rerun all tasks with new agents. Stop when every task reaches its expected outcome and no failed call has a cause you could remove.
6. Report the results before and after. If you cannot start another agent, say this test was not run.

A smaller model is a good second tester: it exposes unclear names that a stronger one works around.

## Sources

Background only; the rules above stand on their own: [Command Line Interface Guidelines](https://clig.dev/), [12 Factor CLI Apps](https://medium.com/@jdxcode/12-factor-cli-apps-dd3c227a0e46), [AXI](https://github.com/kunchenguid/axi), [10 Principles for Agent-Native CLIs](https://trevinsays.com/p/10-principles-for-agent-native-clis), [You Need to Rewrite Your CLI for AI Agents](https://justin.poehnelt.com/posts/rewrite-your-cli-for-ai-agents/), [Building Agent-Friendly CLIs](https://zbigniew.me/writing/building-agent-friendly-clis/), [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents).
