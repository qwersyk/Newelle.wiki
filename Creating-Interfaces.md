# Creating Interfaces

Interfaces allow third-party applications, messaging services, and custom UIs to interact with Newelle programmatically. This guide explains how to create custom interfaces. The base classes are [Interface](https://github.com/qwersyk/Newelle/blob/master/src/handlers/interfaces/interface.py) and [ChatInterface](https://github.com/qwersyk/Newelle/blob/master/src/handlers/interfaces/chat_interface.py). Examples use user-extension imports; adjust relative paths when contributing a built-in handler.

---

## Architecture Overview

Interfaces extend the `Interface` base class. There are two tiers:

1. **`Interface`** — Minimal base class with lifecycle management (start/stop, state files, cross-process detection)
2. **`ChatInterface`** — Extends `Interface` with per-user persistent chats, slash command dispatch, LLM-with-tools execution, and tool interaction tracking

Most chat-style interfaces (Telegram, web services) should extend `ChatInterface`.

```mermaid
classDiagram
    Handler <|-- Interface
    Interface <|-- ChatInterface
    ChatInterface <|-- APIInterface
    ChatInterface <|-- TelegramInterface
    Interface <|-- GUIAPIInterface

    class Interface {
        +start()
        +stop()
        +is_running()
        +is_locally_running()
        +set_controller(controller)
        +_write_state_file()
        +_clear_state_file()
        +check_external_running(key, path)
        +stop_external(key, path)
    }
    class ChatInterface {
        +get_or_create_chat(user_id)
        +process_message(user_id, text, on_chunk, on_tool_event)
        +try_handle_command(user_id, text)
        +run_command(name, user_id, args)
        +handle_tool_interaction(user_id, tool_name, result, interaction_id)
        +resolve_pending_interaction(interaction_id, option_index)
    }
```

---

## Interface Base Class

A subclass implements `start()`, `stop()`, and `_is_locally_running()`. The manager supplies `self.controller` through `set_controller()`; settings are stored under `interfaces-settings`.

This minimal lifecycle example keeps a worker alive until stopped. Replace the wait with your transport's server loop, including its shutdown mechanism:

```python
import threading
from gettext import gettext as _

from .handlers.interfaces.interface import Interface
from .handlers import ExtraSettings


class WorkerInterface(Interface):
    key = "worker-interface-example"
    name = "Worker Interface Example"

    def __init__(self, settings, path):
        super().__init__(settings, path)
        self._stop_event = threading.Event()
        self._thread = None

    def get_extra_settings(self) -> list:
        return [ExtraSettings.SpinSetting(
            "port", _("Port"), _("Port for your transport"),
            8080, 1, 65535, step=1,
        )]

    def start(self):
        if self.controller is None or self.is_running():
            return
        self._stop_event.clear()
        self._thread = threading.Thread(target=self._run, daemon=True)
        self._thread.start()
        self._write_state_file()

    def _run(self):
        self._stop_event.wait()

    def stop(self):
        self._stop_event.set()
        if self._thread is not None:
            self._thread.join(timeout=1)
        self._clear_state_file()

    def _is_locally_running(self):
        return self._thread is not None and self._thread.is_alive()
```

In a real server, write the state file after the service is ready, and clear it when the service exits or fails. Check `is_installed()` before importing optional transport dependencies.

### Interface Lifecycle

1. **`start()`** — Called by startup or interface controls. The enabled setting means auto-start with Newelle; the play/stop button controls the current run. Start your server/service here. Call `self._write_state_file()` after starting.
2. **`stop()`** — Called by stop controls or lifecycle management. Call `self._clear_state_file()` to clean up.
3. **`is_running()`** — Checks if the interface is running (locally or in another process).
4. **`is_locally_running()`** — Override `_is_locally_running()` to check the current process.

### State Files & Cross-Process Detection

Newelle uses JSON state files to track interface processes across different instances:

```python
# _write_state_file() writes to:
# {dirname(path)}/interface_states/{key}.json

# File format:
{
    "pid": 12345,
    "key": "my-interface",
    "started_at": "2024-01-01T12:00:00",
    "pid_start_time": 123456  # Linux /proc start time in clock ticks
}

# Check if running in another process:
Interface.check_external_running("my-interface", path)

# Stop an external interface:
Interface.stop_external("my-interface", path)
```

State checks compare both PID and process start time to avoid mistaking a reused PID for the original process. Invalid/stale state files are removed. `stop_external()` sends SIGTERM to the recorded **Newelle process**, not just to a service thread inside it; it can therefore stop other interfaces hosted by that process.

---

## ChatInterface — Chat-Style Interfaces

`ChatInterface` is the recommended base class for text-channel interfaces (bots, API endpoints, messaging apps). It provides:

- **Per-user persistent chats** — Each user gets a chat under a named folder in the active workspace
- **Slash command dispatch** — Built-in commands (`/new`, `/models`, `/model`, `/profile`, `/tools`, etc.)
- **LLM execution with tools** — Full agent pipeline with streaming and tool callbacks
- **Tool interaction tracking** — Pause/resume for tools that need user input

### Subclass Requirements

Customize the inherited class-level folder/chat attributes for your transport:

```python
class MyBotInterface(ChatInterface):
    key = "my-bot"
    name = "My Bot Interface"

    # ChatInterface folder/chat config
    folder_name = "My Bot Chats"   # Folder name for this interface's chats
    folder_color = "#3584e4"       # Folder color
    folder_icon = "folder-symbolic"
    chat_name_prefix = "🤖 MyBot"  # Prefix for auto-generated chat names
```

### Processing Messages

The main entry point is `process_message()`:

```python
def process_message(
    self,
    user_id,         # Identifies the per-user persistent chat
    text,            # The user's message text
    *,               # Callbacks are keyword-only
    on_chunk=None,   # Optional: called with each text delta during streaming
    on_tool_event=None,  # Optional: called when a tool result arrives
) -> str:
    """Run text through the full LLM-with-tools pipeline. BLOCKING — call from a thread."""
```

**Callbacks:**

```python
# on_chunk: receives incremental text as it's generated
def on_chunk(delta: str):
    # delta is new text since last callback
    send_to_user(delta)

# on_tool_event: receives structured events for tool results
def on_tool_event(event: dict):
    # event format depends on type:
    #   {"type": "tool_result", "tool_name": "...", "display_text": "..."}
    #   {"type": "tool_interaction", "tool_name": "...", "display_text": "...",
    #    "interaction_id": "...", "options": [{"index": 0, "title": "Accept"}, ...]}
    if event.get("type") == "tool_result":
        send_status(f"Running tool: {event['tool_name']}")
```

### Tool Interaction Handling

When a tool requires user input (`requires_interaction=True`), the LLM thread pauses. You need to:

1. **Present options** to the user (buttons, keyboard, etc.)
2. **Use `on_tool_event` or override `handle_tool_interaction()`** to deliver those options. The base hook is a no-op; a subclass can present transport-specific controls:

```python
def handle_tool_interaction(self, user_id, tool_name, result, interaction_id):
    """Called when a tool needs user input. Deliver options to the user."""
    options = self._pending_interactions.get(interaction_id, {}).get("options", [])
    # Send options to user via your interface's UI
    for i, opt in enumerate(options):
        send_button(user_id, opt.title, callback_data=f"choice_{interaction_id}_{i}")
```

3. Call `resolve_pending_interaction()` with a **zero-based** option index when the user chooses:

```python
def on_user_choice(self, interaction_id: str, option_index: int):
    success = self.resolve_pending_interaction(interaction_id, option_index)
    if success:
        # The selected callback must call result.set_output() or result.cancel()
        # to unblock the LLM thread.
        pass
```

A valid option index only dispatches the callback. The tool author must complete the result on success and failure; otherwise generation remains paused. If your transport times out or disconnects, explicitly cancel unfinished results and clear its pending interactions. Keep the transport's choice handler available while `process_message()` is waiting.

### Built-in Commands

`ChatInterface` provides these commands out of the box:

| Command | Description |
|---------|-------------|
| `/start` | Welcome message with available commands |
| `/new [name]` | Create a new persistent chat |
| `/workspaces` | List workspaces |
| `/workspace <name-or-id>` | Switch the active workspace |
| `/workspace new <name>` | Create and switch to a workspace |
| `/workspace rename`, `profile`, or `path` followed by a value | Edit the current workspace |
| `/workspace delete <name-or-id>` | Delete a workspace, moving chats/folders to Default |
| `/move_workspace <chat_id> <name-or-id>` | Move a chat to another workspace |
| `/mode [name]` | List modes or switch the active mode |
| `/models` | List available LLM providers and models |
| `/model [provider:]model` | Switch model |
| `/profile [name]` | List profiles or switch profile |
| `/prompts` | List available prompts |
| `/tools [toggle <name>]` | List/manage tools |
| `/scheduled` | View scheduled tasks |
| `/skill <name>` | Execute a skill command |
| `/cd [path]` | Change working directory |
| `/list_chats` | List all chats |
| `/peek <chat_id>` | Preview a chat |
| `/resume <chat_id>` | Switch to a different chat |
| `/autoexec` | Toggle auto command execution |
| `/option <n>` | Choose a pending interaction option |

### Per-User Chat Management

```python
# Get or create a chat for a user (auto-creates folder if needed)
chat_id = self.get_or_create_chat(user_id)

# The chat and last-chat mapping persist across restarts within this workspace
```

### Dispatching transport messages

`process_message()` runs generation; it does not dispatch slash commands by itself. A transport should check commands first, then run generation from a worker:

```python
from .handlers.interfaces.chat_interface import ChatInterface


class MyChatInterface(ChatInterface):
    key = "my-chat-interface"
    name = "My Chat Interface"
    folder_name = "My Interface Chats"
    chat_name_prefix = "My Interface"

    # Call this from your transport worker, not the GTK main loop.
    def reply(self, user_id, text, on_chunk=None, on_tool_event=None):
        command_response = self.try_handle_command(user_id, text)
        if command_response is not None:
            return command_response
        return self.process_message(
            user_id, text, on_chunk=on_chunk, on_tool_event=on_tool_event,
        )
```

Implement transport lifecycle methods as described above. `/start` lists available commands; there is no built-in `/help` command. The OpenAI API v2 interface optionally uses `!` as the command prefix through its `use_bang_for_commands` setting; generic `ChatInterface.try_handle_command()` expects `/`.

Built-in commands run before extension commands. The extension-command fallback currently invokes `Command.execute()` without forwarding parsed arguments; account for that when exposing a GUI command through a chat transport.

Chat mappings are keyed by workspace and user. Workspace selection, profile selection, and model changes affect the shared controller, rather than establishing isolated settings for each remote user. Use `controller.workspace_chats()` and `controller.workspace_folders()` when listing active-workspace data.

---

## Adding Interfaces as Extensions

Extensions can provide interface handlers:

```python
from .extensions import NewelleExtension
from .handlers import HandlerDescription

# Define MyInterfaceHandler in this extension file before registering it.
class MyCustomExtension(NewelleExtension):
    def get_interface_handlers(self) -> list[dict]:
        return [
            HandlerDescription(
                key="my-interface",
                title="My Interface",
                description="Description of my interface",
                handler_class=MyInterfaceHandler,
            )
        ]
```

Or, when contributing to Newelle directly, import and register the handler in `AVAILABLE_INTERFACES` in `src/constants.py`, and add its module to `src/meson.build`. The descriptor key must match the handler class's `key`.

---

## Built-in Interfaces Reference

### OpenAI Compatible API (`api`)

Exposes the current LLM as an OpenAI-compatible API server (FastAPI + uvicorn).

Endpoints:
- `POST /v1/chat/completions` — Standard chat completions
- `POST /v2/chat/completions` — Agent endpoint with tools and commands; the request's `user` selects a persistent chat in the active workspace
- `GET /v1/models` — List available models
- `POST /v1/audio/speech` — TTS endpoint
- `POST /v1/audio/transcriptions` — STT endpoint
- `POST /v1/embeddings` — Embedding endpoint

API v2 takes the latest user message from `messages` and uses server-side persistent history; earlier request history is not used as chat context. See `api_handler.py` for its command and interaction-resume behavior.

### Newelle GUI API (`gui-api`)

Full REST API for building alternative UIs or integrating deeply with Newelle.

Key endpoints:
- `GET/POST /api/chats` — Chat management
- `GET /api/chats/{id}/history` — Message history
- `POST /api/messages/run-llm` — Run LLM with tools
- `GET /api/prompts`, `POST /api/prompts/set-active`, `POST /api/prompts/set-custom` — Prompt management
- `GET /api/tools`, `POST /api/tools/set-enabled`, `POST /api/tools/interact` — Tool management
- `GET/POST /api/profiles` — Profile management
- `GET/PATCH /api/settings` — Settings management
- `GET/POST /api/folders` — Folder management
- `GET/POST /api/workspaces`, `POST /api/workspaces/{workspace_id}/switch` — Workspace management
- `GET/POST /api/modes`, `POST /api/modes/set-active` — Mode management
- `GET /api/llm/duplicable`, `POST /api/llm/duplicate` — Provider duplication
- `POST /api/interfaces/{interface_key}/start` — Interface control
- `GET /api/chats/{id}/stream` — SSE streaming with tool support
- `POST /api/tts/play` — TTS playback
- `POST /api/stt/recognize` — STT recognition
- `POST /v1/chat/completions` — OpenAI-compatible endpoint

These are selected routes, not a complete API schema. For request bodies, authentication, and streaming event details, consult `gui_api_handler.py`. The API is intended to expose controller behavior; transport compatibility does not make every route a standard OpenAI endpoint.

### Telegram Bot (`telegram`)

Chat with Newelle via Telegram. Supports:
- Text messaging with streaming
- Voice message transcription
- Photo/image analysis (via vision-capable LLMs)
- Inline keyboard for tool interactions
- All ChatInterface built-in commands
- Streaming via message drafts or edit-in-place mode

### MCP Server (`mcp`)

Exposes the controller's `ToolRegistry` to third-party MCP clients over streamable HTTP (`http://<host>:<port>/mcp`, default `127.0.0.1:8081`).

Key behaviors:
- `list_tools` serves the registry's own JSON schemas with no lazy loading; `call_tool` runs via `controller.execute_tool_on_main_thread()` from a worker thread
- Settings: `host`, `port`, `api_key` (Bearer header or `?api_key=` query, empty disables auth), `only_enabled_tools`, and per-tool `expose-<name>` toggles under `exposed_tools`
- Interactive `ToolResult`s are resolved via `session.elicit_form()`; widget-only/free-form tools and clients without elicitation support return errors
- CORS enabled, DNS-rebinding guard disabled, stateless HTTP with SSE streaming; runs on a `uvicorn.Server` daemon thread

See the user guide: [**MCP Server Guide**](https://github.com/qwersyk/Newelle/wiki/MCP-Server-Guide).

---

## Tips

- **Thread safety:** `process_message()` is blocking — always call it from a worker thread.
- **Controller access:** `self.controller` gives you access to LLM handlers, tools, chats, profiles, and settings.
- **Error reporting:** Set `self._error` to surface errors in the UI.
- **Dependencies:** Use `get_extra_requirements()` to declare pip packages needed by your interface.


## Agent-initiated outgoing messages

An interface can participate in the controller's `send_message` tool by overriding:

- `send_message(message, extra_options)` to deliver a message using its transport.
- `get_send_message_options_schema()` to return JSON-schema **properties** for transport-specific options, such as a destination.
- `get_send_message_required_options()` to return the names of required options.

`supports_send_message()` detects whether the concrete class overrides `send_message()`. `HandlersManager` contributes the combined tool for interfaces running **locally** in the same process. A state file for an external process does not make its interface callable from this controller.

Call `notify_send_message_availability_changed()` after starting or stopping an outgoing-capable interface so the controller can rebuild the tool schema. See `telegram_handler.py` for an implementation with destination options.


## Startup from the GUI and command line

Settings → Interfaces exposes configuration, dependency installation, play/stop controls, and an auto-start switch. For built-in interfaces, the installed launcher supports `newelle --list-interfaces` and `newelle --interface api` (or `telegram` / `gui-api`). In Flatpak, replace `newelle` with `flatpak run io.github.qwersyk.Newelle`.

The current launcher lists built-in registrations and validates the requested headless interface key **before** the controller loads user extensions. An interface supplied only by an extension is therefore available through the GUI, but not through that command-line startup path. See `src/newelle.in` and `main.run_headless()` for the dispatch order. For example: `newelle --interface mcp` starts the MCP server headless.
