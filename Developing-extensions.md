# Developing extensions

Newelle extensions are Python files containing a subclass of `NewelleExtension`. They can:

- Add LLM, TTS, STT, embedding, memory, RAG, web-search, image-generator, and interface handlers.
- Add LLM tools and user slash commands.
- Add prompts and modify generation history.
- Contribute modes that select tools, skills, and prompts.
- Replace code blocks with GTK widgets or text for the LLM.
- Add custom tabs and mini apps.

The implementation is [src/extensions.py](https://github.com/qwersyk/Newelle/blob/master/src/extensions.py). See the [Developer guide](Developer-guide) for architecture and packaging, and [Creating handlers](Creating-handlers) for provider settings and dependencies.

## Getting started

A minimal extension is:

```python
from .extensions import NewelleExtension


class MyCustomExtension(NewelleExtension):
    name = "Custom Extension"
    id = "customextension"
```

Choose a unique, stable `id` and a display `name`; the base class recommends names and IDs shorter than 50 characters. The ID becomes the extension's settings key. Keep both the ID and filename distinct from other extensions.

The loader imports each installed `.py` file in the `newelle` package context, so imports such as `from .tools import Tool` refer to Newelle's modules. It selects the **first** `NewelleExtension` subclass found in each file. Put related handler classes in the same file and expose one extension subclass per file. Installed extensions are not recursively loaded as packages.

To get editor completion, clone Newelle and develop your extension in `src/`, where the relative imports can be resolved. Install the resulting file through Newelle's **Settings → Extensions** page. Files copied into the repository's `src/` directory are not automatically installed as user extensions.

## Initialization and useful variables

The constructor is `NewelleExtension(pip_path, extension_path, settings)`. If overriding it, call `super().__init__(pip_path, extension_path, settings)`. Keep initialization lightweight: the loader instantiates the extension before dependency installation and before it supplies handlers or the UI controller.

| Attribute | Meaning |
| --- | --- |
| `self.id`, `self.name` | Extension identifier and display name |
| `self.key` | Initialized to the extension ID |
| `self.schema_key` | `extensions-settings` |
| `self.pip_path` | Shared directory for local Python dependencies |
| `self.extension_path` | Shared extension **cache** directory, not the installed-file directory |
| `self.settings` | Application `Gio.Settings`; prefer `get_setting()` / `set_setting()` for extension values |
| `self.ui_controller` | Supplied later by `set_ui_controller()`; may be a headless facade |
| `self.llm` | Primary LLM handler |
| `self.secondary_llm` | Secondary handler; falls back to the primary handler when disabled |
| `self.stt`, `self.tts` | Speech handlers; TTS may be `None` when disabled |
| `self.embedding` | Embedding handler |
| `self.rag`, `self.memory`, `self.websearch` | RAG, memory, and search handlers; check optional capabilities before use |

There is no injected `self.image_generator` attribute in `NewelleExtension.set_handlers()`. An extension can still contribute an image-generator handler through `get_image_generator_handlers()`.

Use a subdirectory under `self.extension_path` for your own cache. Do not remove the entire shared directory on uninstall.

## Settings and dependency management

`NewelleExtension` inherits the settings and dependency APIs from `Handler`. Declare settings with `get_extra_settings()` and dependencies with the static `get_extra_requirements()`. Provider-specific values belong to the provider class, rather than to the extension that registers it.

```python
from gettext import gettext as _

from .extensions import NewelleExtension
from .handlers import ExtraSettings


class GreetingExtension(NewelleExtension):
    id = "greeting-example"
    name = "Greeting Example"

    def get_extra_settings(self) -> list:
        return [ExtraSettings.EntrySetting(
            "greeting", _("Greeting"), _("Text used by this extension"), "Hello",
        )]

    def get_greeting(self) -> str:
        return self.get_setting("greeting")
```

Inside `get_extra_settings()` and methods called by it, use `self.get_setting("key", False, fallback)` to avoid recursive default lookup. `self.settings_update()` requests rebuilding the extension's settings UI.

The GUI install flow loads the extension, then starts `install()` on a worker. It does not defer loading until installation finishes. Import optional dependencies inside the methods that use them; a top-level import of an uninstalled library can prevent the loader from finding your extension at all.

```python
from .utility.pip import find_module, install_module

# Methods inside your extension class:
@staticmethod
def get_extra_requirements() -> list:
    return ["markdownify"]


def install(self):
    if find_module("markdownify") is None:
        install_module("markdownify", self.pip_path)
```

`find_module()` takes an importable module name, not a second pip-directory argument. Installation is synchronous within `install()`; the caller manages its worker. See [dependency management](Creating-handlers#dependency-management) for packages whose distribution and module names differ.

## Adding handlers

Return a list of handler descriptors from the appropriate hook:

| Hook | Capability |
| --- | --- |
| `get_llm_handlers()` | LLM |
| `get_tts_handlers()` | Text to speech |
| `get_stt_handlers()` | Speech recognition |
| `get_embedding_handlers()` | Embedding |
| `get_memory_handlers()` | Long-term memory |
| `get_rag_handlers()` | Document retrieval |
| `get_websearch_handlers()` | Web search |
| `get_image_generator_handlers()` | Image generation |
| `get_interface_handlers()` | Servers, bots, and other interfaces |

For example, after defining `MyLLMHandler` in the same file:

```python
from .handlers import HandlerDescription

# Method inside your extension class:
def get_llm_handlers(self) -> list[dict]:
    return [HandlerDescription(
        key=MyLLMHandler.key,
        title=_("My LLM"),
        description=_("Use my custom backend"),
        handler_class=MyLLMHandler,
    )]
```

The descriptor key must match the handler class's `key`. See [Creating LLM handlers](Creating-an-LLM-Hanlder) for a complete example, [Creating handlers](Creating-handlers#capability-contracts) for other capability contracts, and [Creating Interfaces](Creating-Interfaces) for interfaces.

## Adding tools

Override `get_tools()` to return `Tool` objects. For a function that only returns text, use `create_io_tool()`:

```python
from gettext import gettext as _

from .extensions import NewelleExtension
from .tools import create_io_tool


class FileReaderExtension(NewelleExtension):
    id = "file-reader-example"
    name = "File Reader Example"

    def read_file(self, path: str) -> str:
        try:
            with open(path, "r", encoding="utf-8") as file:
                return file.read()
        except (OSError, UnicodeError) as error:
            return f"Could not read file: {error}"

    def get_tools(self) -> list:
        return [create_io_tool(
            "read_file", "Read a UTF-8 text file given its path", self.read_file,
            title=_("Read File"), tools_group=_("Files"),
        )]
```

`create_io_tool()` runs the function on a worker and completes the returned `ToolResult`. Handle errors inside the wrapped function: an uncaught worker exception can leave its result unfinished.

For custom widgets or interaction, return `ToolResult` and always finish it with `set_output()` or `cancel()`. `set_widget()` alone does not release the waiting generation. Interactive results finish after the selected callback runs.

Tools have multiple dispatch paths: the main chat renderer calls them on the GTK thread, while the controller loop can call them on a worker. Keep the initial function short, use `run_on_main_thread=True` for tools creating GTK widgets, and move blocking work to a worker. See [Creating Tools](Creating-Tools), including restoration, injected IDs, lazy loading, and additional context messages.

When your tool list changes, `self.ui_controller.require_tool_update()` rebuilds the controller registry from current contributions, including additions and removals.

## Adding custom prompts

Return `PromptDescription` dictionaries from `get_additional_prompts()`:

```python
from .handlers import PromptDescription

# Method inside your extension class:
def get_additional_prompts(self) -> list:
    return [PromptDescription(
        key="my-extension-guidance",
        title=_("My Extension Guidance"),
        description=_("Additional instructions for this extension"),
        text="Explain the steps before carrying out a task.",
        editable=True,
        default=True,
        show_in_settings=True,
    )]
```

`setting_name` defaults to `key`. `editable` controls prompt editing and `show_in_settings` controls visibility. Prompt text can use the variables and conditional syntax in [Prompt variables](Prompt-variables).

## Editing history

Override either or both hooks:

```python
# Methods inside your extension class:
def preprocess_history(self, history: list, prompts: list) -> tuple[list, list]:
    return history, prompts


def postprocess_history(self, history: list, bot_response: str) -> tuple[list, str]:
    return history, bot_response
```

`preprocess_history()` receives Newelle-format messages and system prompts before generation. `postprocess_history()` receives history and the generated response separately. Always return both values, even when unchanged, and preserve message metadata you do not edit.

Hooks run sequentially across enabled extensions, after built-in integration hooks. The normal chat generation path calls them; callers of `run_llm_with_tools()` opt in using `extension_processing=True`. Do not assume a hook is invoked by every direct call to an LLM handler.

## Adding slash commands

Commands are user actions, separate from LLM tools. Return `Command` objects from `get_commands()`:

```python
from .tools import Command

# Methods inside your extension class:
def get_commands(self) -> list:
    return [Command(
        "greet", _("Show a greeting"), self.greet,
        icon_name="star-symbolic",
    )]


def greet(self):
    return "Hello!"
```

Schemas are inferred from supported type annotations, as for tools. `Command.execute()` filters framework IDs unless the function accepts them. A custom `restore_func` should reconstruct any display without repeating the original action; the default `Command.restore()` calls the original function again.

Chat interfaces first dispatch their built-in commands. Their current extension-command fallback calls `cmd.execute()` without forwarding parsed arguments or framework IDs, so argument-bearing GUI commands are not automatically portable to every external interface.

## Contributing modes

`get_modes()` returns `{mode_name: mode_dict}`. Each resource override uses `"enable"`, `"remove"`, or `"no_change"`:

```python
# Method inside your extension class:
def get_modes(self) -> dict:
    return {
        "My Research Mode": {
            "description": "Use research tools and prompts",
            "icon": "system-search-symbolic",
            "tools": {"search": "enable"},
            "skills": {},
            "prompts": {
                "my-extension-guidance": {
                    "state": "enable",
                    "override": "Include sources with your answer.",
                },
            },
        },
    }
```

An extension mode is added only if that name does not already exist. It does not replace an existing built-in or user mode. The implementation is in `src/modes.py` and `ExtensionLoader.add_modes()`.

## Replacing codeblocks

Codeblock hooks remain available for rendering content. For new callable actions, prefer structured [tools](Creating-Tools).

To render a `note-example` block as a label:

```python
from .extensions import NewelleExtension
from gi.repository import Gtk


class NoteExtension(NewelleExtension):
    id = "note-example"
    name = "Note Example"

    def get_replace_codeblocks_langs(self) -> list:
        return ["note-example"]

    def get_gtk_widget(self, codeblock: str, lang: str, msg_uuid=None):
        return Gtk.Label(label=codeblock, wrap=True, selectable=True)
```

The hooks are:

- `get_gtk_widget(codeblock, lang, msg_uuid=None)`: create a GTK widget when rendering a block.
- `restore_gtk_widget(codeblock, lang, msg_uuid=None)`: recreate a widget from history; defaults to calling `get_gtk_widget()`, including compatibility with older two-argument overrides.
- `get_answer(codeblock, lang)`: return text for the LLM or `None`.
- `provides_both_widget_and_answer(codeblock, lang)`: return `True` when the same block supplies both a widget and an answer.

Restoration is not a new request to perform the original action. Use cached data where appropriate. `msg_uuid` identifies the message; it is not interchangeable with a structured tool's `tool_uuid`.

## Building mini apps

Mini apps are GTK widgets placed in canvas tabs. Add menu entries with `TabButtonDescription(title, icon, callback)`, whose callback accepts two positional arguments. The current menu activation code calls it with `(None, None)`; do not depend on receiving a button or menu widget. Use the UI facade to create the tab:

```python
from gettext import gettext as _
from gi.repository import Gtk, Gio

from .extensions import NewelleExtension
from .handlers import TabButtonDescription


class NotesMiniApp(NewelleExtension):
    id = "notes-mini-app-example"
    name = "Notes Mini App"

    def add_tab_menu_entries(self) -> list:
        return [TabButtonDescription(
            _("Notes"), "document-edit-symbolic",
            lambda button, menu: self.open_notes(),
        )]

    def open_notes(self):
        editor = Gtk.TextView(wrap_mode=Gtk.WrapMode.WORD_CHAR)
        scroll = Gtk.ScrolledWindow(hexpand=True, vexpand=True)
        scroll.set_child(editor)
        tab = self.ui_controller.add_tab(scroll)
        if tab is not None:
            tab.set_title(_("Notes"))
            tab.set_icon(Gio.ThemedIcon(name="document-edit-symbolic"))
```

`add_tab(child, focus=True)` returns an `Adw.TabPage` in the GUI; headless operation may return `None`. Use `GLib.idle_add()` when triggering UI operations from a worker. The UI facade also provides browser, explorer, editor, and terminal tab helpers; inspect `src/ui_controller.py` for their signatures.

`set_chat_tab(chat_tab)` is available for GUI commands that need chat context, but do not assume a chat tab is present in headless execution. For tools, prefer the injected `chat_id`, `msg_uuid`, and `tool_uuid` parameters.

## Uninstall cleanup

`on_uninstall()` runs when an extension is removed. Limit cleanup to resources your extension owns:

```python
import os
import shutil

# Method inside your extension class:
def on_uninstall(self):
    cache = os.path.join(self.extension_path, self.id)
    shutil.rmtree(cache, ignore_errors=True)
```

Stop any services you started and avoid blocking the GTK thread. The loader removes the installed Python file and extension settings entry separately.

## Maintained examples

The built-in integrations use the same base class and are useful code references:

- `src/integrations/mermaid.py`: prompts and codeblock widgets.
- `src/integrations/default_tools.py`: tools, widgets, interaction, and speech helpers.
- `src/integrations/skills.py`: skills and slash commands.
- `src/integrations/mcp.py`: dynamically contributed tools.

For image generation, implement an `ImageGeneratorHandler` instead of embedding a provider's HTTP endpoint in a codeblock-rendering tutorial. Its base supplies the standard tool, cache, and mini app; see [Creating handlers](Creating-handlers#capability-contracts).
