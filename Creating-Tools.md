# Creating Tools

Tools in Newelle allow the LLM to execute functions and display custom widgets. They are the primary way to extend Newelle's capabilities beyond just text generation. The implementation is [src/tools.py](https://github.com/qwersyk/Newelle/blob/master/src/tools.py). Examples use imports relative to a user extension's `newelle` package context.

## Tool System Overview

The tools system has several key classes:

- **`Tool`** - Defines a tool that the LLM can invoke
- **`ToolResult`** - The result returned by a tool execution (includes output text, widget, and interaction handling)
- **`ToolRegistry`** - Manages all registered tools
- **`InteractionOption`** - Defines an option for tools that require user interaction
- **`Command`** - A slash command the user can execute from the chat input
- **`create_io_tool()`** - Helper to quickly create simple input→output tools

---

## ToolResult

`ToolResult` is the recommended result type for a tool function. It carries the output for the LLM and optionally a GTK widget to display.

```python
from .tools import ToolResult

class ToolResult:
    output: Any = None           # Text sent to the LLM (set None for widget-only tools)
    widget: Any = None           # Optional GTK widget shown in the chat
    is_cancelled: bool = False   # Whether execution was cancelled
    requires_interaction: bool = False  # Whether user input is needed
    interaction_options: list    # InteractionOption list for user choices
    display_text: str | None     # Text shown to the user instead of the raw output
    context_messages: list[str]  # Additional messages supplied to the model
```

### Key Methods

```python
result = ToolResult()

# Set the GTK widget to display in chat
result.set_widget(my_widget)

# Set the text output given to the LLM (call this to unblock the tool)
result.set_output("The command returned: ...")

# Set display text shown to the user (e.g., formatted code)
result.set_display_text("```bash\nls -la\n```")

# Set interaction options for tools that need user decisions
result.set_intreaction_options([
    InteractionOption("Accept", lambda: execute()),
    InteractionOption("Skip", lambda: skip())
])

# Cancel the tool execution
result.cancel()

# Block until set_output() is called, then return the output value
output = result.get_output()
```

**`get_output()`** blocks the calling thread until `set_output()` is called (or the tool is cancelled). This is useful when you need to wait for the tool result from another thread.

**Critical:** Always call `set_output()` — even with `None` — or `cancel()` to release the waiter. `ToolResult(output="ready")` sets a field but does **not** release the semaphore; call `set_output()` explicitly. For interaction, complete the result from the selected callback. Every worker success/error path must finish the result.

`set_output(None)` completes a widget-only result without textual output. `set_context_messages([text, ...])` supplies additional context even when the output is `None`; call it before `set_output()` so the waiting generation sees the context.

```python
result = ToolResult()
result.set_context_messages(["Additional context for this turn."])
result.set_output(None)
```

The main chat renderer also accepts plain results and wraps them, but returning `ToolResult` is required for widgets, display text, context, and interaction.

### InteractionOption

For tools that need user confirmation or choice:

```python
from .tools import InteractionOption

InteractionOption(
    title="Accept",       # Display name
    callback=my_callback  # Function to run when selected
)
```

Set `requires_interaction=True` and provide `InteractionOption` callbacks. Each selected callback must call `set_output()` or `cancel()`; returning from the callback alone does not complete the tool. Structured options let external interfaces present the same choice. `cancel()` marks the result cancelled and releases the waiter; it does not automatically terminate workers you started. The main chat renderer does not turn `interaction_options` into buttons automatically; provide a custom widget with its own controls for desktop chat. External chat interfaces and voice mode can present the structured options. The method name `set_intreaction_options()` is intentionally shown with the spelling used in the code.

---

## Tool

Defines a tool the LLM can call. You can either instantiate it directly or use the `create_io_tool()` helper.

```python
class Tool:
    def __init__(
        self,
        name: str,                  # Name the LLM uses to call this tool
        description: str,           # What the tool does (given to the LLM)
        func: Callable,             # Function that executes the tool
        schema: Dict = None,        # JSON schema of arguments (auto-detected if None)
        run_on_main_thread: bool = False,  # Request main-loop dispatch in controller execution
        title: str = None,          # Display name in settings
        prompt_editable: bool = True,      # Whether user can edit the tool prompt
        restore_func: Callable = None,     # Function called when restoring from history
        default_on: bool = True,           # Enabled by default
        tools_group: str = None,           # Group name for settings organization
        icon_name: str = None,             # Icon shown in settings
        default_lazy_load: bool = False,   # Don't send schema to LLM by default
    ):
        ...
```
### Schema Auto-Detection

If you don't provide a `schema`, it's auto-detected from your function's type hints:

```python
def my_tool(path: str, count: int, verbose: bool = False) -> ToolResult:
    ...

# Auto-generates:
# {
#   "type": "object",
#   "properties": {
#     "path": {"type": "string"},
#     "count": {"type": "integer"},
#     "verbose": {"type": "boolean"}
#   },
#   "required": ["path", "count"]
# }
```

Auto-detection recognizes the actual built-in type objects `int`, `bool`, `float`, `list`, and `dict`; other annotations default to a string schema. It does not fully interpret `list[str]`, unions, or postponed string annotations. Supply an explicit JSON schema for arrays with item types, enums, nested objects, or complex parameters.

Parameters named `self`, `msg_uuid`, `tool_uuid`, or `chat_id` are excluded from the model-facing schema. The execution framework injects those IDs when calling or restoring a tool if the function explicitly accepts them. `msg_uuid` identifies the assistant message, `tool_uuid` identifies this call, and `chat_id` identifies the chat. Prefer these injected parameters to global/current UI IDs when a tool may run for a background chat.

### Tool Lazy Loading

When `default_lazy_load` is `True`, the tool's full schema is NOT sent in the system prompt. Instead, only the name and description are included. The LLM must call `tool_search` to retrieve the full schema before using the tool. This reduces prompt size for tools that are rarely used.

Users can also toggle lazy loading per tool in settings. Once discovered, the controller tracks a tool in `expanded_tools` and emits its full schema for later requests. `maybe_redirect_lazy_tool()` guards an undiscovered direct call with parameters: it returns the schema and asks the model to call again instead of executing guessed arguments. Parameterless tools and tools with a custom prompt are exceptions to that guard.

### Restore Functions

A `restore_func` is called when a message using this tool is loaded from chat history. It should recreate the tool's widget with the saved output:

```python
from gi.repository import Gtk
from .tools import ToolResult

def restore_my_tool(self, tool_uuid: str, path: str):
    output = self.ui_controller.get_tool_result_by_id(tool_uuid)
    widget = Gtk.Label(label=output or "", wrap=True, selectable=True)
    result = ToolResult()
    result.set_widget(widget)
    result.set_output(output)
    return result
```

`restore_func` receives the original arguments plus framework IDs it accepts. Recreate the display from saved data; do not repeat network requests or destructive actions. `UIController.get_tool_result_by_id()` searches the currently selected chat, so account for that scope when restoring other chats. If no restore function is supplied, `Tool.restore()` returns a completed empty result.

---

## create_io_tool() — Simple Tools

For simple tools that take arguments and return text (no widget needed):

```python
from .tools import create_io_tool

def read_file(self, path: str) -> str:
    try:
        with open(path, "r", encoding="utf-8") as f:
            return f.read()
    except (OSError, UnicodeError) as error:
        return f"Could not read file: {error}"

def get_tools(self) -> list:
    return [
        create_io_tool(
            name="read_file",
            description="Read a file and return its contents",
            func=self.read_file,
            title="Read File",
            default_on=True,
            tools_group="Files",
            icon_name="document-open-symbolic",
            default_lazy_load=False,
        ),
    ]
```

This wraps your function, schedules a worker start through `GLib.idle_add()`, and returns a `ToolResult` whose output is set after the worker finishes. A GLib main loop must be running. Catch errors inside your function: the current helper does not catch worker exceptions, so an uncaught exception can leave the tool waiting.

Use a `Tool` with explicitly named ID parameters when you need framework-injected context: the helper's `**kwargs` wrapper does not forward those internal IDs.

The signature also accepts `create_separate_process=False`, but that parameter currently does not change execution: the helper always uses a thread. The helper has no `schema` or `run_on_main_thread` parameter; construct `Tool` directly for those controls.

---

## ToolRegistry

`ToolRegistry` manages all tools and generates the prompt for the LLM.

```python
from .tools import ToolRegistry

registry = ToolRegistry()
registry.register_tool(my_tool)    # Add a tool; the same name replaces the previous entry
registry.remove_tool("tool_name")  # Remove a tool
tool = registry.get_tool("name")   # Get a tool by name
all_tools = registry.get_all_tools()  # List all tools
```

### Tool Prompt Generation

```python
# Generate prompt with enabled tools
prompt = registry.get_tools_prompt(enabled_tools_dict, tools_settings)
# Returns: "<tools>\n[{...tool definitions...}]\n</tools>"
```

---

## Command — Slash Commands

Commands are user-facing slash commands (like `/help`, `/new`) that can be typed in the chat input.

```python
from .tools import Command

class Command:
    def __init__(
        self,
        name: str,              # Command name (e.g., "help")
        description: str,       # What the command does
        func: Callable,         # Function to execute
        icon_name: str = None,  # Icon for the command
        schema: Dict = None,    # Argument schema (auto-detected)
        restore_func: Callable = None,  # Restore from history
    ):
        ...
```
Commands can be added by extensions via `get_commands()`:

```python
def get_commands(self) -> list[Command]:
    return [
        Command("mycommand", "Does something useful", self.do_something, icon_name="star-symbolic"),
    ]
```

---

## The `@tool` Decorator

The decorator returns a `Tool` object; it does not automatically register that object. Return it from an extension's `get_tools()` or register it explicitly:

```python
from .tools import tool, ToolResult

@tool(
    name="my_tool",
    description="Does something useful",
    title="My Tool",
    default_on=True,
    icon_name="applications-utilities-symbolic"
)
def my_tool(path: str) -> ToolResult:
    result = ToolResult()
    result.set_output(f"Processed: {path}")
    return result

# Method inside your extension class:
def get_tools(self) -> list:
    return [my_tool]
```

The decorator's current signature does not accept `schema` or `default_lazy_load`; instantiate `Tool` directly when you need those options. The example decorates a module-level function, rather than a method that expects automatic `self` binding.

---

## Tool Groups

Tools can be organized into groups for better settings UI:

```python
Tool(
    name="execute_command",
    description="Execute a bash command",
    func=self.execute_command_widget,
    tools_group="Shell",  # Groups in settings UI
)

create_io_tool(
    "text_to_speech", "...",
    self.text_to_speech,
    tools_group="Audio",
)
```

---

## Full Example: A Tool with Widget and Interaction

```python
from .tools import Tool, ToolResult, InteractionOption
from .extensions import NewelleExtension
from gi.repository import Gtk
import threading
from gettext import gettext as _

class FileOpsExtension(NewelleExtension):
    id = "fileops"
    name = "File Operations"

    def delete_file_tool(self, path: str):
        result = ToolResult(requires_interaction=True)

        # The same callbacks serve GTK buttons and external interfaces.
        options = [
            InteractionOption(_("Confirm Delete"), lambda: self._really_delete(path, result)),
            InteractionOption(_("Cancel"), lambda: result.cancel()),
        ]
        result.set_intreaction_options(options)

        box = Gtk.Box(orientation=Gtk.Orientation.VERTICAL, spacing=6)
        box.append(Gtk.Label(label=_("Delete {0}?").format(path), wrap=True))
        for option in options:
            button = Gtk.Button(label=option.title)
            button.connect("clicked", lambda button, opt=option: self._choose(box, opt))
            box.append(button)
        result.set_widget(box)

        # Set display text
        result.set_display_text(f"⚠️ Delete: `{path}`")

        # Don't call set_output yet — wait for user interaction
        return result

    def _choose(self, box, option):
        box.set_sensitive(False)
        option.callback()

    def _really_delete(self, path, result):
        # Callbacks can run on the GTK thread; do the file operation on a worker.
        def remove():
            import os
            try:
                os.remove(path)
                result.set_output(f"Deleted {path}")
            except OSError as error:
                result.set_output(f"Could not delete {path}: {error}")
        threading.Thread(target=remove, daemon=True).start()

    def get_tools(self) -> list:
        return [
            Tool(
                name="delete_file",
                description="Delete a file at the given path (asks for confirmation)",
                func=self.delete_file_tool,
                run_on_main_thread=True,
                title=_("Delete File"),
                icon_name="user-trash-symbolic",
                tools_group=_("Files"),
            ),
        ]
```

---

## Tips

- **Updating tools:** `self.ui_controller.require_tool_update()` rebuilds the controller registry from current handlers, extensions, and integrations, including additions and removals. Registry owners can also remove a specific entry using `ToolRegistry.remove_tool(name)`.
- **Getting message context:** Prefer injected `chat_id`, `msg_uuid`, and `tool_uuid` arguments. The UI facade also exposes `get_current_message_id()` and `get_current_tool_call_id()` for current-chat use.
- **TTY-like output:** For long command output, consider using `CopyBox` with `execution_request=True` (see `default_tools.py` for examples).


## Execution and threading

The dispatch path determines which thread calls `Tool.func`:

| Execution path | Where the initial function runs |
| --- | --- |
| Main GUI chat renderer (`src/ui/widgets/message.py`) | GTK main loop; `run_on_main_thread=False` does not offload it |
| `NewelleController.run_llm_with_tools()` | Calling generation worker by default; `run_on_main_thread=True` or `force_tools_on_main_thread=True` dispatches through the main loop |
| `ChatInterface.process_message()` | Uses the controller loop with `force_tools_on_main_thread=True` |
| `create_io_tool()` | Returns quickly and starts its wrapped function on a worker through the GLib main loop |
| Direct `Tool.execute()` / `ToolRegistry.execute_tool()` | Calling thread; these methods do not schedule a thread themselves |

For a tool with GTK content, set `run_on_main_thread=True`, create the result/widget promptly, and start a worker for blocking I/O. Marshal later widget changes with `GLib.idle_add()` and finish the result on every success/error path. Never wait for `get_output()` on the GTK thread.

Tools that only return text can use `create_io_tool()` with local error handling. A flag on `Tool` is not a universal guarantee that blocking work runs off the UI thread.

New tools may be returned by `NewelleExtension.get_tools()` or by the selected memory, RAG, and image-generator handlers. See [Developing extensions](Developing-extensions#adding-tools) and [Creating handlers](Creating-handlers#handler-specific-tools).
