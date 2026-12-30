# TypeScript: Zod Schemas and Structured Output

How Zod schemas become published JSON Schema on both SDK lines, what breaks silently, and how to return structured output. The language-neutral rules are in `tool-design.md`; server setup is in `typescript.md`.

## Table of Contents
- [Zod Schema Conversion](#zod-schema-conversion)
- [What Works](#what-works)
- [What Breaks](#what-breaks)
- [Structured Output](#structured-output)

## Zod Schema Conversion

### v1 Path (legacy line)

The SDK's `normalizeObjectSchema()` gates Zod schemas through `toJsonSchemaCompat()`. Only `z.object()` shapes pass through correctly.

**Flow**: `z.object({...})` -> `zodToJsonSchema()` -> JSON Schema object with `type: "object"` and `properties`.

Key constraint: The MCP protocol requires `Tool.inputSchema` to have `type: "object"` at the top level. Any Zod type that doesn't produce this is silently dropped or produces an empty schema.

### v2 Path (current)

v2 uses Standard Schema interfaces (`StandardSchemaWithJSON`). The conversion delegates to the schema library's native `toJSONSchema()`. Zod v4's native `z.toJSONSchema()` produces correct JSON Schema 2020-12 output.

The `type: "object"` top-level requirement still applies, but v2's converter handles the union case rather than silently emptying it: Zod's discriminated unions "emit `{oneOf: [...]}` without a top-level `type`, so for `io: 'input'` this function defaults `type` to `\"object\"` when absent and throws on an explicit non-object `type`". A `z.string()` at the top level is a hard error, not a silent empty schema - but it surfaces late: registration succeeds and the **whole `tools/list`** then fails with `-32603`. A raw shape (`{ query: z.string() }`) still works through a deprecated overload that wraps it; write `z.object()`.

**Zod version guardrails in v2** - schemas convert lazily since 2.3.0, so with a whole schema both surface at the first `tools/list`, not at registration (a raw shape with Zod 3 fields still throws in `registerTool`). Call `tools/list` in a test:

- A Zod 3 schema is a hard error: *"Schema appears to be from zod 3, which the SDK cannot convert to JSON Schema. Upgrade to zod >=4.2.0, or wrap your JSON Schema with fromJsonSchema()."*
- Below zod 4.2.0 you get a warning and a slower path: *"[mcp-sdk] Your zod version does not implement `~standard.jsonSchema` (added in zod 4.2.0). Falling back to z.toJSONSchema()."*

**Raw JSON Schema in v2**: use the exported `fromJsonSchema()` wrapper - `fromJsonSchema<T>(schema, validator?): StandardSchemaWithJSON<T, T>`. This is v2's answer to the v1 registration throw (#1596), and it is how you use TypeBox or a hand-written schema.

Since 2.0.0 the default validator also honors **declared draft-07 and 2019-09 dialects**, so `zod-to-json-schema` output (stamped draft-07 by default) validates instead of being rejected. Schemas with no `$schema` are still treated as 2020-12. Since 2.4.0 a `$id` or `$ref` that reads as an invalid URI scheme (`my_tool:output`) no longer compiles; `my_tool_output` is fine.

## What Works

### Primitives and Simple Types

```typescript
z.string()                          // { "type": "string" }
z.number()                          // { "type": "number" }
z.boolean()                         // { "type": "boolean" }
z.literal("active")                 // { "const": "active" }
z.enum(["asc", "desc"])             // { "enum": ["asc", "desc"] }
z.string().optional()               // adds to JSON Schema without "required"
z.string().default("hello")         // { "type": "string", "default": "hello" }
z.string().describe("Search query") // { "type": "string", "description": "Search query" }
```

### Objects and Arrays

```typescript
// Top-level object - the only safe top-level type
z.object({
  query: z.string().describe("Search query"),
  limit: z.number().int().min(1).max(100).default(20).describe("Max results"),
})

// Nested objects
z.object({
  user: z.object({
    name: z.string(),
    age: z.number(),
  }),
})

// Arrays
z.object({
  ids: z.array(z.string()).describe("List of IDs"),
})

// Enum discriminator (safe alternative to discriminatedUnion)
z.object({
  type: z.enum(["user", "org"]).describe("Entity type"),
  name: z.string().describe("Entity name"),
})
```

### Descriptions (.describe())

**Always use `.describe()` on every field.** This is the primary mechanism LLMs use for argument generation. The SDK converts `.describe()` to JSON Schema `description` fields.

```typescript
// DO: Every field described
z.object({
  query: z.string().describe("Search query - supports boolean operators (AND, OR, NOT)"),
  since: z.string().optional().describe("ISO date string, e.g. 2026-01-01"),
  max_results: z.number().int().min(1).max(100).default(20).describe("Max results"),
})

// DON'T: Missing descriptions
z.object({
  query: z.string(),
  since: z.string().optional(),
  max_results: z.number().optional(),
})
```

### No-Parameter Tools

Publish an explicit closed schema (the spec's recommendation), so clients know extra arguments are wrong:

```typescript
server.registerTool("list_models", {
  description: "List available models",
  inputSchema: z.object({}).strict(),   // { type: "object", properties: {}, additionalProperties: false }
}, handler);
```

Do not write that as raw JSON Schema: `registerTool` throws, and v1's `server.tool()` silently takes the object for *annotations* and publishes an open schema. On v2, `fromJsonSchema({ type: "object", additionalProperties: false })` also works.

## What Breaks

### Top-Level z.union() and z.discriminatedUnion() - Silently Dropped on v1 ([#1643](https://github.com/modelcontextprotocol/typescript-sdk/issues/1643))

**Severity**: High. The schema silently becomes `{ type: "object", properties: {} }` - agents see a tool without arguments. A union *inside* a field converts correctly on both lines.

**Fix status**: Resolved in the v2 line ([PR #1796](https://github.com/modelcontextprotocol/typescript-sdk/pull/1796), merged 2026-03-30). The v1.x backport ([PR #2017](https://github.com/modelcontextprotocol/typescript-sdk/pull/2017)) was closed unmerged on 2026-11-23, so the bug is present on every released v1, 1.32.3 included. The flat-object workaround below remains required on v1; migrating to v2 is the real fix. Even there a flat object is the most portable shape, because clients may flatten a root union themselves.

```typescript
// BROKEN: Produces empty schema in v1
z.discriminatedUnion("type", [
  z.object({ type: z.literal("search"), query: z.string() }),
  z.object({ type: z.literal("fetch"), id: z.string() }),
])

// FIX: Flatten to single object with enum discriminator
z.object({
  type: z.enum(["search", "fetch"]).describe("Operation type"),
  query: z.string().optional().describe("Required for type=search"),
  id: z.string().optional().describe("Required for type=fetch"),
})
```

### z.transform() - Not Visible in the Schema ([#702](https://github.com/modelcontextprotocol/typescript-sdk/issues/702))

JSON Schema cannot represent a runtime transformation, so clients see only the *input* side. Inside a field that is harmless: the published schema is the pre-transform type and the handler receives the transformed value (verified on 1.32.3 and 2.6.0). A **top-level** `.transform()` publishes an empty schema on v1 ([#2145](https://github.com/modelcontextprotocol/typescript-sdk/issues/2145)), so keep it inside a field:

```typescript
// Published as anyOf [string[], string]; the handler always gets string[]
z.object({
  ids: z.union([z.array(z.string()), z.string()]).transform((v) => (Array.isArray(v) ? v : [v])),
})
```

### Plain JSON Schema Objects - Silent Drop Before v1.28 ([#1596](https://github.com/modelcontextprotocol/typescript-sdk/issues/1596))

Before v1.28.0, passing a raw JSON Schema object (not a Zod schema) was silently accepted but produced `{ type: "object", properties: {} }`. Fixed in v1.28 - now throws at registration time.

```typescript
// BROKEN in v1.27 (silently empty), ERROR in v1.28+ (throws)
server.tool("my-tool", "desc", {
  type: "object",
  properties: { query: { type: "string" } },
}, handler);

// FIX (v1): Use Zod
server.tool("my-tool", "desc", {
  query: z.string().describe("Search query"),
}, handler);
```

**On v2**, raw JSON Schema is supported again via the `fromJsonSchema()` wrapper - see "v2 Path" above.

A related v1 trap that does *not* throw: passing raw JSON Schema `properties` to `McpServer.tool()` on an older v1 makes **every argument arrive as `undefined`** at the handler rather than erroring - the SDK tries to validate incoming args against the raw JSON objects, fails, and hands you nothing. For pass-through proxies that must forward schemas verbatim, use the lower-level `Server` class with raw request handlers instead of `McpServer`.

### `.shape` Loses refine/superRefine ([#2705](https://github.com/modelcontextprotocol/typescript-sdk/issues/2705))

Object-level rules live on the `z.object()`, not in its shape. Pass the whole schema and they are enforced before your handler runs, on v1 and v2; pass `schema.shape` (or spread it into a raw shape) and they are gone, which fails **open**:

```typescript
const range = z.object({ start: z.string(), end: z.string() })
  .refine((d) => d.start < d.end, "start must precede end");

server.registerTool("report", { inputSchema: range }, handler);        // enforced: isError result
server.registerTool("report", { inputSchema: range.shape }, handler);  // RISKY: the rule never runs
```

The published JSON Schema cannot express the rule either way, so state it in a description.

### zod 3 -> 4 Silently Drops `additionalProperties: false` ([#2636](https://github.com/modelcontextprotocol/typescript-sdk/issues/2636))

Upgrading Zod under an unchanged SDK changes what your server publishes:

> We upgraded zod from v3 to v4. After the upgrade, all input schemas are missing `additionalProperties: false` in the `tools/list` response.

Nothing errors; your strict input schemas quietly become open ones, and the LLM can start passing unmodeled arguments. **Assert on the published `tools/list` JSON, not on the Zod source** - a Zod-level test cannot see this. Still open; on 1.32.3 and 2.6.0 a plain `z.object()` input publishes no `additionalProperties`. `z.object({...}).strict()` publishes `false` and also rejects extra keys.

### Unknown Arguments: Plain `z.object()` Drops Them Silently

An agent that sends `max: 5` to a tool whose argument is `limit` gets a normal result with the default limit, and believes its value was used (tested on 2.6.0 and 1.32.3). `.passthrough()` hands the extra field to a handler that ignores it, with the same effect. Only a strict schema rejects it, and its default message names the bad key but not the valid ones:

```typescript
const fields = {
  query: z.string().describe("Words to look for"),
  limit: z.number().int().min(1).max(50).default(10).describe("Maximum results"),
};
const input = z.strictObject(fields, {
  error: (issue) => issue.code === "unrecognized_keys"
    ? `Unknown argument: ${issue.keys.join(", ")}. Valid arguments: ${Object.keys(fields).join(", ")}`
    : undefined, // keep the default message
});
```

**Accept a common alias without publishing it** by renaming before validation. The published schema stays that of `input` on v2 (tested on 2.6.0):

```typescript
const ALIASES: Record<string, string> = { q: "query", max_results: "limit" };

const inputSchema = z.preprocess((raw) => {
  if (typeof raw !== "object" || raw === null) return raw;
  const args: Record<string, unknown> = { ...raw };
  for (const [alias, name] of Object.entries(ALIASES)) {
    if (alias in args && !(name in args)) {
      args[name] = args[alias];
      delete args[alias];
    }
  }
  return args;
}, input);
```

### Zod v4 Compatibility ([#925](https://github.com/modelcontextprotocol/typescript-sdk/issues/925) - resolved)

Earlier v1 releases (≤ v1.22.x) required Zod v3 internally and broke with Zod v4 (`w._parse is not a function`). Backwards-compatible Zod v4 support shipped in **v1.23.0-beta.0** and is now in stable v1; issue #925 closed 2025-11-21.

**Rule today**: SDK v1.23+ accepts Zod v3 or v4. SDK v2.0.0 requires a [Standard Schema](https://standardschema.dev) library (Zod >=4.2.0 recommended, Valibot, ArkType) and ships the `fromJsonSchema` adapter for raw JSON Schema (e.g. TypeBox). Zod 3 is a hard error on v2.

### Duplicate SDK Installs from a Zod Peer Split

A zod v3/v4 split across sibling packages installs **two copies of the SDK**, producing two structurally identical but nominally incompatible `Client`/`Server` types:

> `@modelcontextprotocol/sdk` gets installed twice because [one dep] peers on zod@3 while [another] peers on zod@4. Two copies of `Client` with identical structure but different private field types.

The symptom is a type error that reads like nonsense ("`Client` is not assignable to `Client`"). Check for duplicate resolutions (`npm ls @modelcontextprotocol/sdk`) **before** debugging the types. v2 mitigates the related runtime hazard - SDK error classes now brand-match across separately bundled copies via `Symbol.hasInstance`, with static `X.isInstance(value)` guards - but duplicate *type* identities are still a resolution problem you fix in the lockfile.

## Structured Output

### outputSchema and structuredContent

```typescript
server.registerTool("get_weather", {
  title: "Weather",
  description: "Get current weather for a city",
  inputSchema: z.object({
    city: z.string().describe("City name"),
  }),
  outputSchema: z.object({
    temperature: z.number().describe("Temperature in Celsius"),
    conditions: z.string().describe("Weather description"),
    humidity: z.number().describe("Humidity percentage"),
  }),
}, async ({ city }) => {
  const weather = await fetchWeather(city);
  return {
    // Carry identical data in both: Claude Code and Codex CLI forward only structuredContent,
    // Goose and Gemini CLI only content. On server >= 2.5.0 you may omit `content` and the SDK
    // writes this block for you; `content: []` opts out and leaves content-only clients with nothing.
    structuredContent: weather,
    content: [{ type: "text", text: JSON.stringify(weather) }],
  };
});
```

**Compile-time check** (server >= 2.5.0): type the handler as `ToolCallback<typeof inputSchema, typeof outputSchema>` and TypeScript requires matching `structuredContent` in every successful result.

### AJV Strict-Mode Rejects Unstripped Extras (high-impact gotcha)

**Symptom**: Tool returns `structuredContent` built from upstream API data; the server logs nothing wrong; the SDK client throws "data must NOT have additional properties" or "has an output schema but did not return structured content."

**Root cause**: Zod v4 `z.object()` produces JSON Schema with `additionalProperties: false`. The SDK's client (and some inspector tools) validate `structuredContent` against `outputSchema` using AJV in strict mode and reject any extra fields. Server-side, calling `outputSchema.parse(data)` strips extras silently and returns a clean object - but if you assign the original raw upstream data to `structuredContent` without parsing it through the schema, the server happily sends the unstripped object across the wire and the client rejects it.

```typescript
// BROKEN: server.parse() result is computed but discarded
const outputSchema = z.object({ id: z.string(), name: z.string() });
const upstream = await fetchUser();  // returns { id, name, email, role, createdAt }
outputSchema.parse(upstream);         // strips extras, but result is thrown away
return {
  structuredContent: upstream,        // contains email/role/createdAt - client AJV rejects
  content: [{ type: "text", text: JSON.stringify(upstream) }],
};

// FIX 1: Use the parsed value
const cleaned = outputSchema.parse(upstream);
return {
  structuredContent: cleaned,
  content: [{ type: "text", text: JSON.stringify(cleaned) }],
};

// FIX 2: Mark the schema as passthrough if extras are intentional
const outputSchema = z.object({ id: z.string(), name: z.string() }).passthrough();
```

**Client-side typing note**: `CallToolResult` carries an open `[x: string]: unknown` index signature, which defeats normal narrowing on `result.content` - e.g. `result.content.find(c => c.type === "text")` types the element as `unknown`. Consumers iterating tool results need an explicit cast or type guard rather than relying on inference.

**Default rule for upstream pass-through**: When an `outputSchema` (or a nested response object) forwards data straight from an upstream API, default it to `.passthrough()`. Upstream payloads routinely carry fields you didn't model, and a strict outer schema turns every one into a client-side AJV rejection. Reserve the `.parse()`-strip path (FIX 1) for response schemas where you deliberately want to drop upstream fields before they reach the client. `inputSchema` is the opposite - keep it strict so the LLM can't pass unmodeled arguments.

### Middleware Must Spread the Whole Result

Any wrapper around a tool handler (auth gates, payment wrappers, logging, telemetry) must return `{...result}`, never a reconstructed object:

```typescript
// BROKEN: silently drops structuredContent and any future result field
return { content: result.content, isError: result.isError, _meta: result._meta };

// CORRECT: preserve everything, override only what you mean to
return { ...result, _meta: { ...result._meta, "my/annotation": value } };
```

This exact bug shipped in a published payment-wrapper package. Reconstruction is a silent data-loss bug that only shows up for tools using the fields you forgot - and it breaks again every time the spec adds a result field.
