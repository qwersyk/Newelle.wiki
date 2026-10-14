# MCP Server Guide

Newelle can act as an **MCP server**: it exposes every tool registered in its `ToolRegistry` to third-party MCP clients over the Model Context Protocol (streamable HTTP transport).

This is the opposite direction of the [MCP User Guide](https://github.com/qwersyk/Newelle/wiki/MCP-User-Guide), which explains how to connect Newelle *to* external MCP servers as a client. Here Newelle *is* the server — e.g. Claude Desktop, MCP Inspector, or your own agent can call Newelle tools such as file operations, terminal commands, web search, and extension tools.

Implementation: [`src/handlers/interfaces/mcp_interface.py`](https://github.com/qwersyk/Newelle/blob/master/src/handlers/interfaces/mcp_interface.py), registered as interface key `mcp` (`MCP Server`).

---

## Quick start

1. Open **Settings → Interfaces → MCP Server**.
2. Install dependencies if prompted (`mcp`, `uvicorn`).
3. Keep the defaults (`Host` `127.0.0.1`, `Port` `8081`) or adjust them.
4. Optionally set an **API Key** (recommended if you bind to anything other than localhost).
5. Press the **play** button to start the server. The switch enables auto-start with Newelle; it is separate from the current running state.
6. Point your MCP client at:

```text
http://127.0.0.1:8081/mcp
```

The endpoint path is `/mcp` (FastMCP's `streamable_http_path`). The server uses streamable HTTP with SSE streaming in stateless mode.

### Starting headless via terminal

```bash
newelle --list-interfaces
newelle --interface mcp
```

For Flatpak:

```bash
flatpak run io.github.qwersyk.Newelle --list-interfaces
flatpak run io.github.qwersyk.Newelle --interface mcp
```

Configure the interface and install its dependencies before starting it headless.

---

## What is exposed

Every tool registered in the controller's `ToolRegistry` is advertised with its **full JSON schema** — name, description, and `inputSchema`.

Differences from the internal LLM prompt:

- **No lazy loading.** The `default_lazy_load` / `tool_search` mechanism used to save prompt tokens is ignored here; remote clients always see complete schemas.
- **Full schemas.** FastMCP's signature-derived schemas are bypassed; the low-level `list_tools` handler serves the registry's own schemas, including nested types, enums, and descriptions.

This includes built-in tools (file editing, terminal, web search, agent tools, todo list, …), integration tools, and extension tools. New tools appear after a restart of the interface (stop/start) so the settings list is rebuilt.

### Restricting the exposed set

Two settings control visibility:

| Setting | Default | Effect |
|---------|---------|--------|
| `Only expose enabled tools` | off | When on, only tools currently enabled in Newelle are advertised. Disabled tools are hidden. Enablement is resolved through `controller.get_enabled_tools()`, so global tool toggles, the web-search toggle, and active Mode overrides apply exactly as for the internal LLM. |
| `Exposed tools` → `expose-<tool_name>` per-tool toggle | on | Switch a tool off to never advertise or execute it via MCP, permanently. Unknown or excluded tools return an `isError` tool result (`Tool '<name>' is not exposed by this server`). |

> The exposure toggle defaults to exposed and does not consult `unexposed-by-default`; it is the single source of truth for this interface.

---

## Authentication

Set **API Key** in the interface settings. Semantics match the OpenAI-compatible API interface:

- Send `Authorization: Bearer <key>` header **or** `?api_key=<key>` query parameter.
- When no key is configured, no auth wrapper is installed (unauthenticated local setups pay no overhead).
- Wrong/missing key → `401` with `{"error": {"message": "Invalid or missing API key", "type": "authentication_error"}}`.

Auth sits **inside** the CORS layer, so browser preflight `OPTIONS` requests (which carry no credentials) are answered by CORS before auth rejects them.

CORS mirrors the OpenAI-compatible API interface: `allow_origins=["*"]`, `allow_credentials=True`, all methods/headers allowed, `Mcp-Session-Id` exposed. Cross-origin requests are accepted; the SDK's DNS-rebinding guard is disabled (`TransportSecuritySettings(enable_dns_rebinding_protection=False`) while Content-Type validation still runs.

Leave the key empty only when bound to `127.0.0.1`. Set a key before binding to `0.0.0.0` or any LAN address.

---

## Interactive tools and elicitation

Tools that require user input in Newelle (`requires_interaction=True`, e.g. command confirmations, file-edit approvals) are forwarded to the MCP client as **elicitation forms**:

1. Newelle runs the tool on the GTK main thread (from a worker thread via `asyncio.to_thread`, so the uvicorn event loop never blocks).
2. If the result is still pending, the server sends an `elicit_form` request listing the `InteractionOption` titles as a `choice` enum (`Choose an option to continue`), with message `The tool '<name>' needs your confirmation to proceed.`
3. The client's user picks one option; the matching callback runs inside Newelle and the tool output is returned as the `TextContent` result.
4. The `requires_interaction` flag is cleared so the output phase treats the result like any completed tool.

Failure modes (returned as MCP `isError` results, and the pending result is cancelled to release its semaphore instead of deadlocking):

- **Client without elicitation support** → `Tool '<name>' requires interaction and the MCP client does not support elicitation.`
- **Free-form widget-input tools** (e.g. `ask_user`, which collects answers through GTK widgets with no mappable options) → `Tool '<name>' requires free-form input that can only be provided in the Newelle app and is not supported through MCP.`
- **Declined / dismissed / no matching choice, or lost connection** → `Interaction for tool '<name>' was declined by the user.` (or `... failed: the MCP connection was lost.` / `... no active MCP session.`).
- **Still pending after the elicitation phase was skipped** (defensive) → cancelled, `Tool '<name>' requires interaction in the Newelle app and cannot be executed through MCP.`

Use an elicitation-capable client if you expose interactive tools; otherwise disable those tools via the per-tool toggles or `Only expose enabled tools`.

Result text formatting: dict/list outputs are JSON-encoded, `display_text` is appended when it differs from the raw output, plus any `context_messages`, joined with newlines. Empty results return `Tool executed successfully.`; cancelled results return `Tool execution was cancelled.`

---

## Connecting clients

Any streamable-HTTP MCP client works. Two common examples:

### MCP Inspector (testing)

```bash
npx @modelcontextprotocol/inspector
```

- Transport: `Streamable HTTP`
- URL: `http://127.0.0.1:8081/mcp`
- If you set an API key, add header `Authorization: Bearer <key>`.
- You should see `tools/list` return Newelle's tools, then try `tools/call`.

### Claude Desktop / other file-configured clients

Add a streamable-HTTP server pointing at your Newelle host. Exact config keys vary by client; conceptually:

```json
{
  "mcpServers": {
    "newelle": {
      "url": "http://127.0.0.1:8081/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_KEY_IF_SET"
      }
    }
  }
}
```

If the client only supports stdio, bridge with `mcp-remote`/`supergateway` or equivalent (same pattern as [bridging MCP transports](https://thesof.medium.com/bridging-mcp-transports-turning-an-stdio-server-into-sse-and-the-other-way-around-da23a36e074a)).

### Python (`mcp` SDK)

```python
import asyncio
from mcp.client.session import ClientSession
from mcp.client.streamable_http import streamablehttp_client

async def main():
    async with streamablehttp_client(
        "http://127.0.0.1:8081/mcp",
        headers={"Authorization": "Bearer YOUR_KEY_IF_SET"},
    ) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()
            tools = await session.list_tools()
            print([t.name for t in tools.tools])
            result = await session.call_tool("list_files", {"path": "."})
            print(result.content)

asyncio.run(main())
```

---

## Settings reference

| Key | UI label | Default | Notes |
|-----|----------|---------|-------|
| `host` | Host | `127.0.0.1` | Bind address. Use `0.0.0.0` for LAN access (set an API key first). |
| `port` | Port | `8081` | Port to bind. Startup waits up to ~5 s for uvicorn to bind; a conflict leaves no stale "running" state. |
| `api_key` | API Key | empty | Password field. Empty disables authentication. |
| `only_enabled_tools` | Only expose enabled tools | off | Hide tools disabled in Newelle. |
| `exposed_tools` / `expose-<tool>` | Exposed tools | on per tool | Per-tool kill switch. List rebuilds from the registry; tools appear once integrations/extensions register them. |

Extra requirements: `mcp`, `uvicorn` (declared via `get_extra_requirements()`, installed from Settings → Interfaces).

---

## Lifecycle, state, and troubleshooting

- The server runs in a daemon thread (`mcp-interface`) via `uvicorn.Server`. `start()` writes the cross-process state file (`interface_states/mcp.json` with pid/start-time) only after uvicorn actually bound the port; `stop()` clears it and sets `should_exit`.
- `is_running()` covers local and external processes (PID + start-time comparison avoids mistaking a reused PID). See [Creating Interfaces](https://github.com/qwersyk/Newelle/wiki/Creating-Interfaces#state-files--cross-process-detection).
- **Port conflict:** check the terminal output (`Failed to start MCP server on host:port`) and pick another `port`.
- **No tools listed:** integrations/extensions may not have registered yet; enable tools in Newelle, restart the interface, and check the per-tool toggles.
- **401 errors:** you set an API key but the client is not sending `Authorization: Bearer …` or `?api_key=…`.
- **Interaction errors:** client lacks elicitation, or the tool needs free-form app UI — disable that tool for MCP or use a capable client.
- **Dependencies missing:** `Cannot start MCP server: dependencies not installed` — install from Settings → Interfaces first.

Related pages: [Interfaces](https://github.com/qwersyk/Newelle/wiki/Interfaces) (all built-in interfaces), [Creating Interfaces](https://github.com/qwersyk/Newelle/wiki/Creating-Interfaces) (implement your own), [MCP User Guide](https://github.com/qwersyk/Newelle/wiki/MCP-User-Guide) (consume external MCP servers), [Creating Tools](https://github.com/qwersyk/Newelle/wiki/Creating-Tools) (what gets exposed).
