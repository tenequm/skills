# Testing an MCP Server

Commands and methods that work for a server in any language. In-process tests are in `go.md`, `rust.md` and `typescript.md`; Inspector eras and the conformance suite are in `spec-2026-07-28.md`.

## Table of Contents
- [Test With Agents](#test-with-agents)
- [See What the Model Received](#see-what-the-model-received)
- [Raw HTTP](#raw-http)
- [stdio](#stdio)
- [Token Cost per Tool](#token-cost-per-tool)
- [What to Assert](#what-to-assert)

## Test With Agents

Unit tests show that a tool works. Only an agent shows whether it gets used correctly.

1. Write 5-10 real tasks whose answers you can check. Include one "list every X", one that needs two tools, and one whose answer is "it does not exist".
2. Give each task to a **fresh** agent that has only your server. No hints about tools: that is what you are testing.
3. Record whether the answer is right, and the number of calls, errors and bytes returned.
4. Read the transcripts of the bad runs. Wrong tool: fix names or `instructions`. Stopped early: fix the end of the page. Repeated error: fix its message.
5. Repeat each task a few times, because one run proves little. Keep some tasks aside, so you do not tune to the test.

Anthropic recommends the same measurements: *"the total number of tool calls, the total token consumption, and tool errors"* ([Writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)).

## See What the Model Received

Clients change results on the way: they drop a channel, cut text or write it to a file. The commands below assume a tool `docs_search` on `http://127.0.0.1:3000/mcp`.

**Claude Code** (checked on 2.1.358). `mcp.json` is `{"mcpServers":{"docs":{"type":"http","url":"http://127.0.0.1:3000/mcp"}}}`:

```bash
claude -p 'Call docs_search with query "oauth" and repeat the result verbatim.' \
  --mcp-config mcp.json --strict-mcp-config --setting-sources project \
  --tools "" --no-chrome --allowedTools mcp__docs --no-session-persistence \
  --output-format stream-json --verbose < /dev/null > run.jsonl
jq -c 'select(.type == "user") | .message.content' run.jsonl   # the exact tool_result
```

**Codex** (checked on 0.180.0). Without the approval setting the call is refused in this mode:

```bash
codex exec --json --ephemeral --skip-git-repo-check --ignore-user-config -s read-only \
  -c 'mcp_servers.docs.url="http://127.0.0.1:3000/mcp"' \
  -c 'mcp_servers.docs.default_tools_approval_mode="approve"' \
  'Call docs_search with query "oauth".' < /dev/null |
  jq -c 'select(.item.type == "mcp_tool_call") | .item'
```

This shows the result Codex received from the server. To learn what its model saw, also ask it to print every field.

A run can end with exit code `0` although your server never loaded. Look for the tool call in the log before you trust the answer.

## Raw HTTP

2025-era, on a stateless server (no `initialize` needed):

```bash
U=http://127.0.0.1:3000/mcp
curl -sS "$U" -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

2026-07-28 needs routing headers and the `_meta` envelope. Without them the answer is `400`:

```bash
curl -sS "$U" -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2026-07-28' -H 'Mcp-Method: tools/call' -H 'Mcp-Name: docs_search' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"docs_search","arguments":{"query":"oauth"},"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'
```

- The answer may be SSE: the JSON is on the `data:` line.
- A tool error and a payment challenge both arrive with HTTP `200`. Read the body, not the status.
- A server with sessions answers `400` here: send `initialize` first and repeat its `Mcp-Session-Id`.

Check the guards as well: `-H 'Origin: https://evil.example'` and `-H 'Host: evil.example'` must both give `403`, and a request without a token must give what you intend for anonymous callers.

## stdio

Keep stdin open for a moment. Several servers stop at end of input before they have answered:

```bash
INIT='{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"probe","version":"1"}}}'
READY='{"jsonrpc":"2.0","method":"notifications/initialized"}'
LIST='{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
DISCOVER='{"jsonrpc":"2.0","id":0,"method":"server/discover"}'

(printf '%s\n' "$INIT" "$READY" "$LIST"; sleep 3) | ./my-server
(printf '%s\n' "$DISCOVER" "$INIT" "$READY" "$LIST"; sleep 3) | ./my-server   # a client that probes first
```

In the second run the server must answer the incomplete `server/discover` with an error **and then still answer the other two**. Every line on stdout must be JSON; anything else is a stray log line that breaks clients.

## Token Cost per Tool

Tool definitions are paid for in every conversation. Bytes divided by four is a good estimate:

```bash
npx -y @modelcontextprotocol/inspector --cli "$U" --transport http --method tools/list |
  jq -r '.tools[] | [(tojson | length / 4 | floor), .name] | @tsv' | sort -rn
```

Start with the top of the list. Long descriptions of rarely used parameters are usually the cheapest thing to cut.

## What to Assert

Run these against the running server, once per era:

- **`tools/list`**: every tool has a `title`, a description and annotations; schemas have `additionalProperties: false`, `enum`, `minimum` and `maximum` where you expect them; no unexpected `$schema` dialect. Libraries drop these silently, so a test on source types passes while the wire is wrong.
- **`instructions`**: the routing part is in the first 512 characters.
- **Errors**: an unknown argument, a value out of range and a missing argument each return `isError: true` with a message that names the valid choice.
- **Paging**: walk one list to the end at page sizes 1, 6 and 200, and compare with the database.
- **Size**: the largest realistic answer stays under your cap, and every link in it is whole.
- **Restart**: with a client connected, restart the server and call a tool again.
