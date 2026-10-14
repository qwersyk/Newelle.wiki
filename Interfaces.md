Interfaces are services that allow third party applications to interact with Newelle.
Interfaces can be added by Newelle Extensions and can be used to connect external services (like messaging apps), provide alternative UIs, use Newelle remotely or integrate it somewhere else.

If you want to create a custom interface, read [**Creating Interfaces**](https://github.com/qwersyk/Newelle/wiki/Creating-Interfaces).

## Available Interfaces

By default, Newelle provides these interfaces:

### OpenAI Compatible API (`api`)

Exposes the current LLM as an OpenAI-compatible API server. Supports LLM chat completions, TTS, STT, and embeddings.

**Endpoints:**
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/chat/completions` | Standard OpenAI-compatible chat completions |
| `POST` | `/v2/chat/completions` | Agent endpoint with tools, commands, and per-user persistent chat |
| `GET` | `/v1/models` | List available models |
| `POST` | `/v1/audio/speech` | Text-to-Speech (streaming supported if TTS handler supports it) |
| `POST` | `/v1/audio/transcriptions` | Speech-to-Text transcription |
| `POST` | `/v1/embeddings` | Text embeddings |

**v2 differences:** The `/v2/chat/completions` endpoint runs the full Newelle agent with tools, commands, and per-user persistent chat (the request's `user` value selects a chat in the active workspace; only the latest user message is taken from the request, while history is maintained by Newelle).

**Authentication:** Set an API key in settings; requests need `Authorization: Bearer <key>` header or `?api_key=<key>` query parameter.

### Newelle GUI API (`gui-api`)

Full REST API for building alternative UIs or integrating deeply with Newelle. Allows programmatic control over chats, messages, profiles, tools, prompts, folders, interfaces, LLM settings, TTS/STT, and more.

Key features:
- CRUD operations on chats, messages, folders, profiles
- LLM execution with tool support
- SSE streaming for real-time chat generation with tool interaction
- Tool management (enable/disable, MCP tools)
- Prompt management
- TTS/STT endpoints
- OpenAI-compatible `/v1/chat/completions` and `/v1/models` endpoints
- Interface lifecycle control (start/stop)
- Settings import/export

### Telegram Bot (`telegram`)

Chat with Newelle via Telegram. Features:
- Text messaging with streaming responses (via message drafts or edit-in-place)
- Voice message transcription via STT
- Photo/image analysis via vision-capable LLMs
- Inline keyboard buttons for tool interactions
- Full set of built-in slash commands

**Built-in Telegram commands:**

| Command | Description |
|---------|-------------|
| `/start` | Welcome message with available commands |
| `/new [name]` | Create a new chat for this user |
| `/workspaces` | List workspaces |
| `/workspace <name-or-id>` | Switch workspace |
| `/workspace new <name>` | Create and switch to a workspace |
| `/workspace rename`, `profile`, or `path` followed by a value | Edit the current workspace |
| `/workspace delete <name-or-id>` | Delete a workspace, moving its chats/folders to Default |
| `/move_workspace <chat_id> <name-or-id>` | Move a chat to a workspace |
| `/mode [name]` | List modes or switch mode |
| `/models` | List available LLM providers and models |
| `/model [provider:]model` | Switch the current model |
| `/profile <name>` | Switch to a different profile |
| `/prompts` | View available prompts and their status |
| `/tools [toggle <name>]` | List or toggle tools |
| `/scheduled` | View scheduled tasks |
| `/skill <name>` | Execute a skill command |
| `/cd [path]` | Change working directory |
| `/list_chats` | List all chats |
| `/peek <chat_id>` | Preview messages from a chat |
| `/resume <chat_id>` | Switch to a different chat |
| `/autoexec` | Toggle auto command execution |
| `/option <n>` | Choose a pending tool interaction option |

Workspace selection is shared by clients using the same Newelle controller. API v2 can optionally use `!` instead of `/` for commands; see the interface's settings.

### MCP Server (`mcp`)

Expose Newelle tools to third-party MCP clients over streamable HTTP (`http://<host>:<port>/mcp`, default `http://127.0.0.1:8081/mcp`).

Features:
- Advertises every registered tool with its full JSON schema (tool lazy loading is ignored)
- Per-tool `expose-<tool>` toggles plus an `Only expose enabled tools` option that respects tool settings, web-search toggle, and Mode overrides
- Interactive tools (confirmations, approvals) forwarded as elicitation forms; clients without elicitation support get an error
- Optional API-key auth (`Authorization: Bearer <key>` header or `?api_key=<key>` query), CORS enabled

See the full guide: [**MCP Server Guide**](https://github.com/qwersyk/Newelle/wiki/MCP-Server-Guide).

## Starting an interface

Interfaces can be started from the GUI or terminal.

### Starting an interface via GUI

Open **Settings → Interfaces**. Expand an interface row to configure it, install its dependencies if prompted, then use the play/stop button to control it. The switch enables automatic startup with Newelle; it is separate from the current running state.

### Starting an interface via terminal

For a native installation, list the built-in interface keys:

```bash
newelle --list-interfaces
```

Start one without the GUI, for example Telegram:

```bash
newelle --interface telegram
```

For Flatpak, use:

```bash
flatpak run io.github.qwersyk.Newelle --list-interfaces
flatpak run io.github.qwersyk.Newelle --interface telegram
```

Configure the interface and install its dependencies before starting it. The current launcher lists built-in registrations and validates the selected key before loading user extensions. Custom interfaces supplied only by extensions can be started from the GUI, but are not currently selectable through this headless CLI path.
