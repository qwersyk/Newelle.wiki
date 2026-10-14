Handlers are the classes that handle some of Newelle's features so that the user can use the best one that suits their needs.
Extensions can also add handlers to Newelle.

Supported handlers:
- `LLMHandler`: handle the chatbot responses
- `TTSHandler`: handle the Text to Speech
- `STTHandler`: handle the Speech Recognition
- `WebSearchHandler`: handle Web Searches
- `RAGHandler`: handle document reading
- `MemoryHandler`: handle long term memory
- `EmbeddingHandler`: handle text embedding (making sentences into vectors for RAG)
- `ImageGeneratorHandler`: generate images and provide the image-generation tool and mini app
- `Interface`: handle external interfaces (API servers, bots, etc.)


## Base classes and registration

The base implementation is [src/handlers/handler.py](https://github.com/qwersyk/Newelle/blob/master/src/handlers/handler.py). Each provider inherits the appropriate capability base, defines a unique `key`, and implements its required methods. Imports in this page use the relative paths of a **user extension**; inside `src/handlers/<category>/`, adjust the imports for that package.

```mermaid
classDiagram
    Handler <|-- LLMHandler
    Handler <|-- TTSHandler
    Handler <|-- STTHandler
    Handler <|-- NewelleExtension
    Handler <|-- WebSearchHandler
    Handler <|-- RAGHandler
    Handler <|-- MemoryHandler
    Handler <|-- EmbeddingHandler
    Handler <|-- ImageGeneratorHandler
    Handler <|-- Interface
    Interface <|-- ChatInterface
    RAGHandler --> RAGIndex : builds and queries
```

| Capability | Base module under `src/handlers/` | Built-in registry in `src/constants.py` | GSettings JSON key |
| --- | --- | --- | --- |
| LLM | `llm/llm.py` | `AVAILABLE_LLMS` | `llm-settings` / `llm-secondary-settings` |
| TTS | `tts/tts.py` | `AVAILABLE_TTS` | `tts-voice` |
| STT | `stt/stt.py` | `AVAILABLE_STT` | `stt-settings` / `stt-secondary-settings` |
| Embedding | `embeddings/embedding.py` | `AVAILABLE_EMBEDDINGS` | `embedding-settings` |
| Memory | `memory/memory_handler.py` | `AVAILABLE_MEMORIES` | `memory-settings` |
| RAG | `rag/rag_handler.py` | `AVAILABLE_RAGS` | `rag-settings` |
| Web search | `websearch/websearch.py` | `AVAILABLE_WEBSEARCH` | `websearch-settings` |
| Image generation | `image_generator/image_generator.py` | `AVAILABLE_IMAGE_GENERATORS` | `image-generator-settings` |
| Interface | `interfaces/interface.py` | `AVAILABLE_INTERFACES` | `interfaces-settings` |
| Extension | `../extensions.py` | Loaded by `ExtensionLoader` | `extensions-settings` |

Each JSON object stores values as `{handler_key: {setting_key: value}}`. Inherit `schema_key` from the capability base; LLM and STT handlers switch their primary/secondary keys with `set_secondary_settings()`. The generic `Handler.set_secondary()` is not the LLM/STT settings API.

For built-in providers, register the class in the matching dictionary and add any new Python files to `src/meson.build`. For extensions, return descriptors from the matching `get_*_handlers()` hook; see [Developing extensions](Developing-extensions#adding-handlers).

### Dependency management
If you need extra pip libraries for the handler, override the static method `get_extra_requirements()`. The dependencies will be installed in a local pip path.
For example:
```python
@staticmethod
def get_extra_requirements() -> list:
    return ["requests"]
```
The default implementations of install() and is_installed() will install/check the dependencies specified there.
**The default `is_installed()` looks up each requirement as an importable module name.** Override it for distribution names that differ from imports (for example, `google-genai` imports as `google.genai`), version constraints, or additional model files.
Override `install()` as well when you need extra assets, such as a speech model:
```python
from .utility.pip import find_module, install_module

# Methods inside your handler class:
def is_installed(self) -> bool:
    return find_module("whisper") is not None

def install(self):
    install_module("openai-whisper", self.pip_path)
    self._is_installed_cache = None
    import whisper
    whisper.load_model("tiny")
```

`install()` is synchronous and must finish installation before returning. The settings UI runs it in a worker through `install_with_progress()`, which tracks the operation, clears the installed cache, verifies `is_installed()`, and calls `on_installed()`. Use `install_in_background()` from a GTK button callback instead of calling a blocking `install()` directly. Import optional libraries inside the methods that use them so the provider can load before dependencies are installed.

![image](https://github.com/user-attachments/assets/56bcc6bb-7966-4ff9-a939-43ca0a949c06)

If `is_installed` returns true, the button disappears and the handler can be selected.

## Settings Management
Every handler can have its own set of settings, dynamically built.
You can list the settings overriding the `get_extra_settings()` method.
For the available settings formats, you have to import the [.handlers.ExtraSettings](https://github.com/qwersyk/Newelle/blob/master/src/handlers/extra_settings.py) class
```python
from .handlers import ExtraSettings
...

def get_extra_settings(self) -> list:
    return [
        ExtraSettings.EntrySetting("key","Title","Subtitle","default")
    ]
```
Most setting factories accept the following common options. `InfoSetting(key, title, description)` only accepts those three arguments:
*   **`key` (str):** The unique identifier for the setting, used for retrieval.
*   **`title` (str):** The title displayed to the user for this setting.
*   **`description` (str):** A detailed explanation of what the setting does, shown to the user.
*   **`folder` (str | None):** If provided, a button will appear near the setting to open the specified folder.
*   **`website` (str | None):** If provided, a button will appear near the setting to open the specified website.
*   **`update_settings` (bool):** If `True`, the settings will automatically update when this setting's value changes.
*   **`refresh` (Callable | None):** If provided, a button will appear near the setting to execute the specified function when clicked.
*   **`refresh_icon` (str | None):** The icon to be displayed on the refresh button.

Read values using `self.get_setting(key, search_default=True, return_value=None)`:
```python
self.get_setting("key")             # Stored value, otherwise the declared default
self.get_setting("key", False)      # Stored value, otherwise None
self.get_setting("key", False, 10)  # Stored value, otherwise 10
```
**Important**: To avoid recursion, always use `get_setting("key", False,..)` in `get_extra_settings` or methods that are called in it.

You can set a setting with `set_setting("key", value)` even if the key is not listed in the `get_extra_settings` method.

**Note**: the `get_extra_settings` method is dynamic, you can decide to hide/show some settings. You can call `self.settings_update()` in any moment to update the settings UI.

#### InfoSetting

`ExtraSettings.InfoSetting(key, title, description)` creates a read-only information row. It has no editable value and does not accept the common optional button/refresh arguments.

#### EntrySetting
![image](https://github.com/user-attachments/assets/2c684f7a-7fdc-4475-b3cd-d08784329f20)
```python
ExtraSettings.EntrySetting("apikey", "API Key", "The API key to use", "", password=True),
ExtraSettings.EntrySetting("clear", "Clear property", "You can read the content in this", "default value"),
```

EntrySetting can display an entry where it is possible to enter a line of text.
It supports the `password` property, which sets the field as password and allows it to be removed from exports without password.

#### MultilineEntrySetting
![image](https://github.com/user-attachments/assets/b70ef37d-fef0-4abb-8e1d-f8936b67a781)
```python
ExtraSettings.MultilineEntrySetting("user_summary", "User Summary", "Current summary of the interactions with the assistant", ""),
```
MultilineEntrySetting is like an EntrySetting but multiline. It is ideal for long texts. It does not support the password property.
#### ScaleSetting
![image](https://github.com/user-attachments/assets/55a5c589-99ce-4180-be03-69eea8203981)
```python
ExtraSettings.ScaleSetting("amount", "Amount", "How much", 10, 0, 100, 0),
```
ScaleSetting adds a slider where the user can pick a number in an interval.
**Important**: The value is always given as a float.
The full signature of the method is:
```python
def ScaleSetting(key: str, title: str, description: str, default: float, min: float, max: float, round: int,
                     folder: str|None = None, website: str|None = None, update_settings: bool = False, refresh: Callable|None = None, refresh_icon: str|None = None) -> dict:
                         ...
```
Where:
- `min`: the minimum value of the setting
- `max`: the maximum value of the setting
- `round`: the number of digits to round to

#### SpinSetting
![image](https://github.com/user-attachments/assets/55a5c589-99ce-4180-be03-69eea8203981)
```python
ExtraSettings.SpinSetting("port", "Port", "Port to bind to", 8080, 1, 65535, step=1, page=10, round=0),
```
SpinSetting displays a spin button (numeric entry with up/down arrows) for precise numeric input. The settings builder stores an `int` when `round=0` and otherwise stores a float.
The full signature of the method is:
```python
def SpinSetting(key: str, title: str, description: str, default: float, min: float, max: float, step: float = 1.0, page: float = 10.0, round: int = 0,
                     folder: str|None = None, website: str|None = None, update_settings: bool = False, refresh: Callable|None = None, refresh_icon: str|None = None) -> dict:
                         ...
```
Where:
- `min`: the minimum value of the setting
- `max`: the maximum value of the setting
- `step`: the step increment when clicking up/down arrows
- `page`: the page increment for larger jumps
- `round`: the number of digits to round to (0 for integers)

#### ComboSetting
![image](https://github.com/user-attachments/assets/edb060b7-c9da-453c-970f-69704a1d2cbb)
```python
ExtraSettings.ComboSetting("model", "Model", "The model to use", (("Model 1", "model1"), ("Model 2", "model2")), "model2", refresh= lambda x : self.get_models()),
```
ComboSetting adds a dropdown menu where you can select one of some entries.
Use a tuple of `(display_name, stored_value)` pairs. `ComboSetting` also accepts a list of strings (each is both label and value), a display-name-to-value dictionary, or a list of two-element lists restored from JSON.

The setting will be set to the value of the item.

For example, if "Model 2" is selected, `self.get_setting("model")` will return "model2"

#### ToggleSetting

![image](https://github.com/user-attachments/assets/6efa7774-c5b3-4a02-b3be-b2834778c783)
```python
ExtraSettings.ToggleSetting("custom_model", "Custom Model", "Use a custom model", False),
```
ToggleSetting displays a simple switch. The value returned is a bool.

#### ButtonSetting
![image](https://github.com/user-attachments/assets/a628671f-af7a-453f-92f2-7873dff73a5b)
```python
ExtraSettings.ButtonSetting("update", "Update", "Update", lambda button: self.install_in_background(), "Update"),
```
ButtonSetting displays a simple button that does some action when clicked. The value of the setting is not touched by the program.
This is the signature of the method:
```python
    def ButtonSetting(key:str, title: str, description: str, callback: Callable, label: str|None = None, icon: str|None = None,
                      folder: str|None = None, website: str|None = None, update_settings: bool = False, refresh: Callable|None = None, refresh_icon: str|None = None) -> dict:
                          ...
```
Where:
- `callback`: the function that will be executed when the button is clicked, **takes the button as argument and runs in the UI thread**
- `label`: if not None, the label of the button
- `icon`: if not None, the icon of the button, icon and label can't be set at the same time

#### DownloadSetting
![image](https://github.com/user-attachments/assets/06a93ffe-158b-41d2-9a7d-b81ee3e045f3)

The signature of the method is:

```python
    def DownloadSetting(key:str, title: str, description: str, is_installed: bool, callback: Callable, download_percentage: Callable, download_icon: str|None = None,
                        folder: str|None = None, website: str|None = None, update_settings: bool = False, refresh: Callable|None = None, refresh_icon: str|None = None) -> dict:
                            ...
```
Where:
- `is_installed`: if True, the delete button will be shown
- `callback`: receives the setting key. Downloads run synchronously on a worker managed by the settings UI; do not start another download thread and return early. Delete callbacks run on the GTK thread, so keep deletion quick or explicitly offload it.
- `download_percentage`: the function that will be periodically executed to get the download percentage (float between 0.0 and 1.0)
- `download_icon`: if not None, the icon of the download button

DownloadSetting is used to allow the users to download elements (for example models) and keep track of the progress.

**Important**: call `self.settings_update()` after deleting a model.

You can find an example of DownloadSetting in the [whispercpp handler](https://github.com/qwersyk/Newelle/blob/master/src/handlers/stt/whispercpp_handler.py)

#### NestedSetting
![image](https://github.com/user-attachments/assets/29fb8895-49c5-4e00-97cb-47e99612dac2)

```python
            ExtraSettings.NestedSetting("nested", "Nested", "Nested", [
                ExtraSettings.EntrySetting("apikey", "API Key", "The API key to use", "", password=True)
            ])
```

NestedSetting is a setting that contains other settings in an expander. It can be used to group some settings.
The value of the NestedSetting itself is not set by the user. Base default lookup handles top-level rows and one nested level; deeper nesting needs a custom default lookup if its children rely on declared defaults.

## Add the handler to the settings
If you are building an **extension**, you can override the `get_llm_handlers`, `get_tts_handlers`,..., or the `get_stt_handlers` methods.

After defining `MyLLMHandler` in the same extension file:

```python
from gettext import gettext as _
from .extensions import NewelleExtension
from .handlers import HandlerDescription

class MyCustomExtension(NewelleExtension):
    id = "my-handler-extension"
    name = "My Handler Extension"

    def get_llm_handlers(self) -> list[dict]:
        return [HandlerDescription(
            key=MyLLMHandler.key,
            title=_("My LLM"),
            description=_("Use my custom backend"),
            handler_class=MyLLMHandler,
        )]
```

If you are **contributing to Newelle**, then you can specify the handlers in `constants.py` in the same way.

## Sandbox Escape

Some handlers might need the permission to run commands on the user PC, escaping the flatpak sandbox. In order to display a warning if the user does not have the necessary permissions, you can override the `requires_sandbox_escape` function:
```python
    @staticmethod
    def requires_sandbox_escape() -> bool:
        """If the handler requires to run commands on the user host system"""
        return True
```

## Error Handling
Handlers report errors through the callback supplied by `set_error_func()`. The GUI maps severity to its toast/dialog UI; headless consumers can handle it differently.
```python
from .handlers import ErrorSeverity

# Show a small toast at the bottom of the window
self.throw("Error text", ErrorSeverity.WARNING)
# Show an error dialog with confirmation
self.throw("Error text", ErrorSeverity.ERROR)
```

`ErrorSeverity` is an enum with three levels:
- `ErrorSeverity.NONE` — No error
- `ErrorSeverity.WARNING` — Shows a toast notification at the bottom of the window
- `ErrorSeverity.ERROR` — Shows an error dialog with confirmation

## Handler Description Helper

When adding handlers to an extension or to `constants.py`, use the `HandlerDescription` helper:

```python
from .handlers.descriptors import HandlerDescription

HandlerDescription(
    key="myhandler",          # Unique key
    title="My Handler",       # Display name
    description="Description",# Short description
    handler_class=MyHandler,  # Handler class
    website="https://...",    # Optional website URL
    primary=True,             # Show as primary (STT only)
    secondary=True,           # Available as secondary (LLM and STT)
    wakeword=False,           # Available for wakeword detection (STT only)
)
```

## Handler-Specific Tools

The selected `RAGHandler`, `MemoryHandler`, and `ImageGeneratorHandler` can provide tools via `get_tools()`. `HandlersManager.add_tools()` registers them:

```python
from .handlers.memory import MemoryHandler
from .tools import create_io_tool

class MyMemoryHandler(MemoryHandler):
    def get_tools(self) -> list:
        return [
            create_io_tool("remember", "Store a memory", self.store_memory),
        ]
```

The tools returned by handlers are automatically registered and available to the LLM.

## Interface Handlers

Extensions can add custom interfaces (API servers, bots, etc.) using `get_interface_handlers()`:

```python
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

See [**Creating Interfaces**](https://github.com/qwersyk/Newelle/wiki/Creating-Interfaces) for a complete guide.

## Capability contracts

- **LLM:** Implement `generate_text()` and, when enabled, `generate_text_stream()`. The `send_message()` wrappers receive message/history/system prompts, without a window argument. See [Creating LLM handlers](Creating-an-LLM-Hanlder) for cumulative streaming callbacks and `LLMResponse` metadata.
- **TTS:** Implement `save_audio(message, file)` and expose voices/settings as needed. Optional streaming uses `streaming_enabled()`, `get_audio_stream(message)`, and `get_stream_format_args()`. The base class handles playback and start/stop listeners.
- **STT:** Implement `recognize_file(path)`, returning recognized text or `None`.
- **Embedding:** Implement `get_embedding(text: list[str], purpose=None)` returning a NumPy array with one row per input. `purpose` is `"query"`, `"document"`, or `None`; `_prepare_embedding_texts()` applies configured prefixes. `get_embedding_size()` infers the second array dimension.
- **Memory:** Implement `get_context(prompt, history)` and `register_response(bot_response, history)`. `set_handlers(llm, embedding, rag=None)` supplies dependencies. There is no base `reset_memory()` method. Optional mini-app hooks are `get_mini_app()`, `get_mini_app_title()`, and `get_mini_app_icon()`.
- **RAG:** Implement the document/context and indexing methods in `rag/rag_handler.py`. `build_index(documents, chunk_size=None)` returns a `RAGIndex`. Record-based indexing uses `RAGRecord`, `RAGResult`, `build_record_index()`, and `load_record_index()`; the base includes a fallback for text-only indexes. Index persistence uses `persist(path)` and `load_from_disk(path)`.
- **Web search:** `query(keywords, max_results=None)` and `query_streaming(keywords, add_website, max_results=None)` return `(context_text, source_urls)`. The streaming callback receives `(title, link, favicon_path)`; marshal GTK changes to the main loop. `format_source()` keeps passage text next to its title and URL.
- **Image generation:** Implement `generate_image(prompt, msg_uuid, output_file=None)` returning a URL or local image path. `generate_and_display()` supplies worker execution, caching, and main-loop widget updates. The base contributes the `generate_image` tool and an image mini app.
- **Interfaces:** Implement `start()`, `stop()`, and `_is_locally_running()`; the manager calls `set_controller()`. See [Creating Interfaces](Creating-Interfaces) for lifecycle, chat channels, and outgoing messages.

Keep constructors lightweight. Dependent handlers and UI controllers are supplied later. GTK mutations belong on the main loop, and blocking I/O belongs on workers; see the [Developer guide](Developer-guide#gtk-and-background-work).
