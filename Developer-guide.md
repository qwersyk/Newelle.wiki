# Developer guide

Newelle is a Python application using GTK 4 and libadwaita through PyGObject. Its application and GSettings schema ID is `io.github.qwersyk.Newelle`.

Start with [Creating handlers](Creating-handlers) for providers, [Developing extensions](Developing-extensions) for user-installed Python extensions, [Creating Tools](Creating-Tools) for LLM tools, or [Creating Interfaces](Creating-Interfaces) for servers and bots.

## Where the code lives

| File or directory | Responsibility |
| --- | --- |
| `src/main.py` | Application lifecycle, command-line dispatch, CSS, and headless startup |
| `src/window.py` | Main window, chat tabs, model selection, and UI coordination |
| `src/controller.py` | `NewelleController`, chat persistence, settings reloads, generation, tool execution, and `HandlersManager` |
| `src/ui_controller.py` | `UIController` facade for extension UI operations; `HeadlessController` for headless operation |
| `src/handlers/` | Provider base classes, settings descriptors, and concrete implementations |
| `src/constants.py` | Built-in provider registries, integrations, prompts, and profile setting groups |
| `src/extensions.py` | `NewelleExtension` and the extension loader |
| `src/integrations/` | Built-in extensions, including MCP, skills, file editing, and agent tools |
| `src/tools.py` | `Tool`, `ToolResult`, `Command`, schema generation, and `ToolRegistry` |
| `src/skills.py`, `src/modes.py`, `src/workspaces.py` | Skill discovery, mode overrides, and workspace state |
| `src/ui/`, `src/ui/widgets/` | Settings pages, chat rendering, and reusable widgets |
| `src/utility/` | Media/history conversion, prompt formatting, downloads, and other shared helpers |

Consult the implementation when extending an API. In particular, the GUI chat renderer and `NewelleController.run_llm_with_tools()` have different tool dispatch paths; see [tool execution and threading](Creating-Tools#execution-and-threading).

## Adding built-in Python modules

`src/meson.build` explicitly lists installed Python files in groups such as `newelle_sources`, `widgets_sources`, `llm_sources`, and `integrations_sources`. **Add every new built-in Python file to the relevant source list.** Creating a file on disk alone does not install it.

For a built-in provider, also import its class and add its descriptor to the matching `AVAILABLE_*` registry in `src/constants.py`. For a built-in integration, register the extension class in `AVAILABLE_INTEGRATIONS`. User-installed extension files are loaded separately and do not belong in these installation lists.

See [Building Newelle without Flatpak](Building-Newelle-without-Flatpak) for manual packaging instructions. The Flatpak manifest is `io.github.qwersyk.Newelle.json`; `modules/requirements.txt` lists Python dependencies and some host dependencies.

## Settings and reloads

Application settings live in `data/io.github.qwersyk.Newelle.gschema.xml`. Provider settings are JSON objects inside a GSettings string, indexed by the provider's `key`; use `Handler.get_setting()` and `Handler.set_setting()` rather than editing those JSON blobs directly.

`NewelleSettings.compare_settings()` returns `ReloadType` values, which the controller and window use to reload the affected resources. Extend that mechanism when adding a setting that changes active handlers or UI state. Add new profile-managed settings to the appropriate `SETTINGS_GROUPS` entry in `src/constants.py`.

`HandlersManager` caches provider instances and supplies their dependencies. Disabled optional capabilities may be represented by `None`; extensions receive their current handlers through `set_handlers()`. Constructors must not assume a UI controller or dependent handlers have already been supplied.

## Chats and response formats

`controller.chats` is a dictionary indexed by chat ID. A chat record contains a `chat` list, whose messages use keys such as `User`, `Message`, and `UUID`:

```python
history = [
    {"User": "User", "Message": "Hello"},
    {"User": "Assistant", "Message": "Hi!"},
    {"User": "Console", "Message": "[Tool: example, ID: tool-uuid]\nResult"},
]
```

Messages can also contain attachments, native tool-call data, additional tool context, or provider response metadata. Preserve fields you do not change when copying messages. Provider history conversion helpers live in `src/utility/util.py`; media extraction and preparation live in `src/utility/media.py`.

Generation methods return a `str` or `LLMResponse`, a string subclass carrying optional per-response usage and provider state. [Creating LLM handlers](Creating-an-LLM-Hanlder) describes that contract and the streaming callbacks.

Chat persistence uses pickle files selected in `NewelleController.init_paths()`: `datachats.pkl` for Flatpak and `chats.pkl` for a native installation. Workspaces associate chats and folders with a profile and working directory; use the controller's workspace-aware helpers when implementing an interface.

## GTK and background work

Create and modify GTK widgets on the main loop. Move network requests, downloads, model generation, and other blocking work to worker threads. From a worker, schedule a UI change with `GLib.idle_add()`:

```python
from gi.repository import GLib

def show_result(label, text):
    label.set_text(text)
    return GLib.SOURCE_REMOVE

# Called from a worker after computing text:
def deliver_result(label, text):
    GLib.idle_add(show_result, label, text)
```

Use `UIController` for extension UI operations. Its methods do not automatically marshal every call to GTK's main loop. Headless operation supplies a `HeadlessController`; methods that open tabs may return `None`, so tools must also provide usable text or interaction options.

## Localization and manual verification

Wrap user-facing Python strings in gettext's `_()`, including provider titles and settings labels. For new modules, import it explicitly with `from gettext import gettext as _`. After changing translatable application strings, run `build_locale.sh` to refresh `po/POTFILES`, the POT file, and translations. Editing wiki prose alone does not require regenerating localization files.

For a source change, a syntax check can run without importing GTK:

```bash
python3 -m py_compile src/path/to/changed_file.py
```

Use the repository's `AGENTS.md` for local verification constraints. Manually check installation into a clean environment, settings reloads, history restoration, and headless behavior when relevant to your change; a syntax check alone does not exercise those paths.

Source reference: [Newelle source tree](https://github.com/qwersyk/Newelle/tree/master/src).
