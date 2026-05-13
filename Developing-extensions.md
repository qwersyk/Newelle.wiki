Newelle extensions are simple python files that can extend Newelle capabilities in these ways:
- Editing history
- Adding new handlers (for LLM, TTS, STT, Embedding, Long Term Memory, RAG, Web Search, and Interfaces)
- Adding new prompts
- Adding new tools
- Adding slash commands
- Replacing codeblocks with custom GTK widgets or text to be sent to the LLM (Note: these are "old" tools)
- Showing custom tabs / mini applications

Developing an extension **does not require deep knowledge of the project codebase or the GTK framework**.
Generally speaking, **every extension is a python file that contains a class that extends** `NewelleExtension`. This class is located in the same path as the project files, meaning that **you can use any other function and class**.
# Getting Started
Every Newelle extension must have:
- A name, that is the name displayed in the settings
- An ID, a string that uniquely identifies the extension. Please check that it is not already taken form [here](https://github.com/topics/newelle-extension)

You can set ID and name as attributes of your Newelle extension class.

For example, this is a valid extension (that does nothing):
```python
from .extensions import NewelleExtension

class MyCustomExtension(NewelleExtension):
    name = "Custom Extension"
    id = "customextension"
```
## Useful variables
In every Newelle extension, you can use these variables:
```python
self.pip_path  # Path to the pip directory, useful if you want to install new python packages
self.extension_path  # Path for cache, where you can put temporary files (shared with other extensions)
self.settings  # GIO settings of the application, this is generally not intended to be used
# For estensions settings use self.set_setting() and self.get_setting() like in handlers
self.ui_controller # UI Controller instance, explained better later
# Handlers
self.llm # LLM Handler
self.secondary_llm # Secondary LLM handler (can be none)
self.tts # TTS Handler
self.stt # STT Handler
self.rag # RAG Handler
self.memory # Memory Hanlder
self.websearch # Websearch Handler
```

## Settings and Dependency management
Since `NewelleExtension` is a subclass of the `Handler` class, you can manage Extension settings and dependencies like you would do with normal handlers.

**Very important**: The settings about added LLM/TTS/STT... must not be set as extensions settings. Set them as settings in their handlers! 

**Note**: The install method for extensions is always called when the extension is installed!

Example of extension using extra settings: [Perchance Image Generator](https://github.com/FrancescoCaracciolo/NewelleExtensions/blob/main/extensions/perchance.py)

## Adding handlers
Extensions can add custom handlers using the methods
- `get_llm_handlers`
- `get_tts_handlers`
- `get_stt_handlers`
- `get_rag_handlers`
- `get_memory_handlers`
- `get_embedding_handlers`
- `get_websearch_handlers`

For example, you can create an handler like this (assuming HyperbolicHanlder is an handler in the same file):
```python
class MyCustomExtension(NewelleExtension):
...
    def get_llm_handlers(self) -> list[dict]:
        """
        Returns the list of LLM handlers

        Returns: 
            list: list of LLM handlers in this format
            {
                "key": "key of the handler",
                "title": "title of the handler",
                "description": "description of the handler",
                "class": LLMHanlder - The class of the handler,
            } 
        """
        return [{
        "key": "hyperbolic",
        "title": _("Hyperbolic API"),
        "description": _("Hyperbolic API"),
        "class": HyperbolicHandler,
    }]
```
The handler will appear in settings. The procedure is analog for TTS and STT handlers
## Adding tools
Tools in Newelle can not only give answers to LLM query, but also display custom widgets to the user.
You can add tools by overriding the `get_tools` function in your extension.

For a comprehensive guide on all tool features (lazy loading, InteractionOption, ToolRegistry, create_io_tool, tool groups, etc.), see [**Creating Tools**](https://github.com/qwersyk/Newelle/wiki/Creating-Tools).

### Simple Tools
If you want to create an easy tool that just takes some arguments and returns some text, you can do that pretty easily using the `create_io_tool` method:
```python
from .extensions import NewelleExtension
from .tools import create_io_tool

class FileReaderExtension(NewelleExtension):
    id = "file-reader"
    name = "File Reader"

    def read_file(self, path: str):
        with open(path, "r") as f:
            return f.read()

    def get_tools(self) -> list:
        return [
            create_io_tool("read-file", "Read a file given its path", self.read_file),
        ]
```
Basically, you can turn any python function in a simple tool. 
### Tools that also display widgets
In case you want to create a more advanced tool, that also displays the widget, you have to use the `Tool` and `ToolResult` classes.

- `Tool` is a class to define a tool that runs a python function
- `ToolResult` is the class of the object you have to return in your function

Here is the specification of `Tool`
```python
class Tool:
    def __init__(self, name: str, description: str, func: Callable, schema: Dict[str, Any] = None, run_on_main_thread: bool = False, title: str = None, prompt_editable: bool = True, restore_func: Callable = None, default_on: bool = True, tools_group: str = None, icon_name: str = None, default_lazy_load: bool = False):
```
- `name`: is the name of the tool, used when the LLM calls it
- `description`: tells the LLM what the tool does
- `func`: the function that is run when the tool is used by the LLM, must return a `ToolResult`. **NOTE:** func is run on the main thread
- `schema`: arguments of the function, you can leave it to None as it will automatically detect them
- `title`: display name of the tool in the settings
- `restore_func`: the function that is called when the call is displayed in the chat history. Also takes the msgid to identify the message. By default does nothing.
- `default_on`: if the tool is on by default
- `tools_group`: name of the tool group it belongs to
- `icon_name`: name of the icon to show near the tool in the settings
- `default_lazy_load`: if True, the tool's full schema is not sent in the system prompt. Only name+description is sent, and the LLM must call `tool_search` to get the full schema. Useful for rarely-used tools.

`ToolResult` instead is a simple class, you must use it this way:
- `result.set_widget(widget)` to set the widget to return, in case you don't want to return any widget just put None
- `result.set_output(out)` to set the text output given to the LLM, **set it to None** if you want to only display the widget
- `result.set_display_text(text)` to set text shown to the user instead of the raw output
- `result.set_intreaction_options(options)` to set `InteractionOption` choices for user decisions
- `result.cancel()` to cancel the tool execution

**Important Note**: You have to return the value in a small amount of time since the function is run on the main thread. If getting the output takes time, run it on another thread.
**Always**:
- Execute `set_output` or the tool will stall
- If getting the value to put in set_output takes time, run it on another thread, the program will wait for you to run set_output
- Remember that you can get the current message id inside a tool call using "self.ui_controller.get_current_message_id()"

#### InteractionOption
For tools that require user interaction, use `InteractionOption`:
```python
from .tools import InteractionOption

result.set_intreaction_options([
    InteractionOption("Accept", lambda: self.do_accept()),
    InteractionOption("Skip", lambda: result.cancel()),
])
result.requires_interaction = True
```
##### Example
```python
from .tools import ToolResult, Tool
from .extensions import NewelleExtension
from gi.repository import Gtk, WebKit
import threading 
import requests
class DivergenceExtension(NewelleExtension):
    name = "Divergence Meter"
    id="divergence"

    def get_widget(self):
        webview = WebKit.WebView()
        webview.set_size_request(400, 150)
        webview.load_uri("https://divergence.nyarchlinux.moe/lite.html")
        webview.set_sensitive(False)
        return webview

    def get_divergence(self):
        # Initialize the result
        result = ToolResult()
        # Get the widget
        widget = self.get_widget()
        result.set_widget(widget)
        # Create the function to run on another thread 
        # that gives the output to give to the LLM
        def get_divergence_request():
            content = requests.get("https://divergence.nyarchlinux.moe/api/divergence")
            j = content.json()
            r = j["divergence"]
            result.set_output(str(r))
        # Start the function on another thread
        th = threading.Thread(target=get_divergence_request)
        th.start()
        self.ui_controller.require_tool_update()
        # Return the result
        return result

    def restore_divergence(self, msg_id):
        # Restore function, run when the history is loaded
        # it should take the old result of the function and show it
        result = ToolResult()
        result.set_output(None)
        return result

    def get_tools(self) -> list:
        # Add the tool to the list of tools
        return [Tool("divergence", "Get the current worldline divergence number", self.get_divergence)]
```
#### Other tricks
- The tools are loaded once with your extension, if your extension provides new tools, you can update them using `self.ui_controller.require_tool_update()`

## Replacing codeblocks
**Note**: This was the old way to create tools, if you want to create a tools, use the [Tools](#adding-tools).
If the llm generates a codeblock, for example
```markdown
```mmd
x -> y
y -> x
\```
```
You can replace it with a custom GTK widget or with some text that will be sent to the LLM
Let's say you want to replace every mmd codeblock. You can add mmd in the return of `get_replace_codeblocks_langs`
```python
class MyCustomExtension(NewelleExtension):
    def get_replace_codeblocks_langs(self) -> list:
        return ["mmd"]
```
## Replace codeblock with widget
Now if we want to replace that codeblock with a custom widget, we can override the `get_gtk_widget` method:
```python
from gi.repository import Gtk, GdkPixbuf

   def get_gtk_widget(self, codeblock: str, lang: str) -> Gtk.Widget | None: 
        """
        Returns the GTK widget to be shown in the chat, optional
        NOTE: it is run every time the message is loaded in chat
        Args:
            codeblock: str: text in the codeblock generated by the llm
            lang: str: language of the codeblock

        Returns:
            Gtk.Widget: widget to be shown in the chat or None if not provided 
        """
        // Do what you need
        return Gtk.Image(...)
```
## Replace codeblock with an Answer
You can also replace the codeblock with a result of an operation to send to the llm by overriding `get_answer`
```python
   def get_answer(self, codeblock: str, lang: str) -> str | None:
        """
        Returns the answer to the codeblock

        Args:
            codeblock: str: text in the codeblock generated by the llm 
            lang: str: language of the codeblock 

        Returns:
            str: answer to the codeblock (will be given to the llm) or None if not provided
        """
        if lang == "calc"
            return "The result is: " + eval(codeblock)
        return None
```
## Adding custom prompts
Extensions can add custom prompts in order to make the llm use their capabilities. To add a custom prompt you can override the `get_additional_prompts` method.

```python

    def get_additional_prompts(self) -> list:
        """
        Returns the list of additional prompts

        Returns:
            list: list of additional prompts in this format
            {
                "key": "key of the prompt",
                "setting_name": "name of the settings that gets toggled",
                "title": "Title of the prompt to be shown in settings",
                "description": "Description of the prompt to be shown in settings",
                "editable": bool, If the user can edit the prompt
                "show_in_settings": bool If the prompt should be shown in the settings,
                "default": bool, default value of the setting
                "text": "Default Text of the prompt"
            }            
        """
        return [
           {
                "key": "mermaid",
                "setting_name": "mermaid",
                "title": "Show mermaid graphs",
                "description": "Allow the llm to show mermaid graphs",
                "editable": True,
                "show_in_settings": True,
                "default": True,
                "text": "You can use ```mmd\ngraph\n```\n to show a Mermaid graph"
            }
        ]
```

You can also use the `PromptDescription` helper:
```python
from .handlers.descriptors import PromptDescription

PromptDescription(
    key="my_prompt",
    title="My Prompt",
    description="What this prompt does",
    text="The actual prompt text",
    setting_name="my_prompt",  # Optional, defaults to key
    editable=True,
    default=True,
    show_in_settings=True,
)
```
## Editing history
Extensions can edit the current chat history. 
You can do it by implementing the methods:
- `preprocess_history(self, history: list, prompts : list) -> tuple[list, list]:`
- `postprocess_history(self, history: list, bot_response: str) -> tuple[list, str]:`

**preprocess_history** is called before the LLM, the whole chat history (in Newelle format) is given with the list of prompts. The function must return the edited history and prompts.

**postprocess_history** is called after the LLM response and before the message is rendered, the whole chat history (excluding the bot response, in Newelle format) and the bot response is given as a string. You must return the updated history and the updated bot response.

**Note**: If you add or delete a message, the whole chat history will be reloaded. If you edit a message, only that message will be updated. **Console messages and prompts get only updated in history but they don't have changes on the UI**. 

## Adding Slash Commands

Extensions can add slash commands that users can type in the chat input by overriding `get_commands()`:

```python
from .tools import Command

class MyExtension(NewelleExtension):
    def get_commands(self) -> list[Command]:
        return [
            Command(
                name="mycommand",
                description="Does something useful",
                func=self.do_something,
                icon_name="star-symbolic",
            ),
        ]
    
    def do_something(self):
        # Your command logic here
        return "Command executed!"
```

Commands auto-detect their argument schema from function type hints (same as Tools).

## Adding Interface Handlers

Extensions can provide custom interfaces (API servers, bots, etc.) using `get_interface_handlers()`:

```python
class MyExtension(NewelleExtension):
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

## Advanced Codeblock Features

### Provides Both Widget and Answer

If your extension provides both a visual widget AND text for the LLM from a single codeblock, override `provides_both_widget_and_answer()`:

```python
def provides_both_widget_and_answer(self, codeblock: str, lang: str) -> bool:
    return True  # Both get_gtk_widget() and get_answer() will be called
```

### Restoring Widgets from History

When a chat is loaded from history, by default `get_gtk_widget()` is called again. If you need different behavior during restore (e.g., using saved data), override `restore_gtk_widget()`:

```python
def restore_gtk_widget(self, codeblock: str, lang: str, msg_uuid=None) -> Gtk.Widget | None:
    # msg_uuid can be used to retrieve saved tool results
    output = self.ui_controller.get_tool_result_by_id(msg_uuid)
    # ... build widget using saved output
```

### Uninstall Cleanup

Override `on_uninstall()` to clean up resources when your extension is removed:

```python
def on_uninstall(self):
    """Hook called when the extension is being uninstalled."""
    # Clean up files, stop services, etc.
    import shutil
    shutil.rmtree(self.extension_path, ignore_errors=True)
```

### Chat Tab Access

If your extension needs access to the current chat tab (e.g., for commands that interact with the chat UI):

```python
def set_chat_tab(self, chat_tab):
    """Set the current chat tab for commands to access."""
    self.chat_tab = chat_tab
``` 

## Building Mini Apps
Mini apps are extensions that create tabs the user can interact with. 
This requires GTK programming, but you can also show Web Interfaces using the `BrowserWidget` widget. 
Good examples of extensions that make use of this functionality are [Newelle Calendar](https://github.com/FrancescoCaracciolo/Newelle-Calendar) and [AI Webnavigator](https://github.com/FrancescoCaracciolo/AI-WebNavigator).
### Adding the mini app to the available tabs
In case you want your mini-app to be launched (also) manually via the new tab menu, you can add it as an entry overriding the `add_tab_menu_entries`.
For example:
```python
from .handlers import TabButtonDescription
...
    def add_tab_menu_entries(self) -> list:
        return [
            TabButtonDescription("Calendar tab", "month-symbolic", lambda x, y: self.open_calendar(x))
        ]
```
`TabButtonDescription` is defined as follows:
```python
def TabButtonDescription(title: str, icon: GdkPixbuf.Pixbuf | str | Gtk.IconPaintable, callback):
    """Generate a "new tab button"

    Args:
        title: Title of the button
        icon: Icon of the button
        callback: Callback of the button
    """
    return title, icon, callback
```
### Creating a custom tab
You can add a tab at any point of the code using this method:
 
```python
tab = self.ui_controller.add_tab(widget)
```
Where widget is a GTK Widget.
That returns an [Adw.TabPage](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.4/class.TabPage.html).

# Tips and Tricks
## LSP Autocomplete while coding and extension
To get LSP working correctly while coding, you have to:
1. Clone Newelle repo: 
```bash
git clone https://github.com/qwersyk/Newelle
```
2. Create your extension file in `src/`
3. Write your extension there, the LSP should be able to recognize the right imports
## Managing python dependencies
### Checking if a module is installed
```python
from .utility.pip import find_module

if find_module("numpy") is None:
    print("Module not found")
else:
    print("Module found")
```
### Installing a module
```python
from .utility.pip import find_module

class MyExtension(NewelleExtension):
   ...
   def install(self):
       install_module("numpy", self.pip_path)
```
# Examples
The full code for these examples are in [this repository](https://github.com/FrancescoCaracciolo/NewelleExtensions).
## DuckDuckGO extension - Adding an Handler
First of all, we create the base class and add the required metadata:
```python
from .extensions import NewelleExtension

class DDGExtension(NewelleExtension):
    name = "DuckDuckGo"
    id = "ddg"
```
After that, we just need to override the `get_llm_handlers` method.
DDGHandler was already programmed [here](https://github.com/qwersyk/Newelle/wiki/Creating-an-LLM-Hanlder#duckduckgo). The code for the LLMHandler must be in the same file.
```python
    def get_llm_handlers(self) -> list[dict]:
        return [
            {
                "key": "ddg",
                "title": "DuckDuckGo",
                "description": "DuckDuckGo AI chat, private and fast",
                "class": DDGHandler
            }
        ]
```
## Pollinations Image Generation - Replacing codeblocks
We will now build an Extension that will replace any `generate-image` codeblock with a generated image by [pollinations.ai](https://pollinations.ai/).
1. We create the base extension class
```python
from .extensions import NewelleExtension


class PollinationsExtension(NewelleExtension):
    name = "Pollinations Image Generator"
    id = "pollinationsimg"
```
2. We override `get_replace_codeblocks_langs` in order to be able to replace `generate-image` codeblocks
```python
def get_replace_codeblocks_langs(self) -> list:
    return ["generate-image"]
```
3. We override `get_additional_prompts` in order to add a prompt that tells the AI that it can generate images using those codeblocks
```python
    def get_additional_prompts(self) -> list:
        return [
            {
                "key": "generate-image",
                "setting_name": "generate-image",
                "title": "Generate Image",
                "description": "Generate images using Pollinations AI",
                "editable": True,
                "show_in_settings": True,
                "default": True,
                "text": "You can generate images using: \n```generate-image\nprompt\n```\nUse detailed prompts, with words separated by commas",
            }
        ]
``` 
This will make possible for the user to view and edit the prompt

![image](https://github.com/user-attachments/assets/8f276d98-5b34-4a53-89c3-ae4acd7818b9)

4. Override the method `get_gtk_widget` to return the widget you want to replace the codeblock with.
```python
   def get_gtk_widget(self, codeblock: str, lang: str) -> Gtk.Widget | None:
        from threading import Thread
        # Create the box that will be returned
        box = Gtk.Box()
        # Create a spinner while loading the image 
        spinner = Gtk.Spinner(spinning=True)
        # Add the spinner to the box
        box.append(spinner)
        # Create the image widget that will replace the spinner 
        image = Gtk.Image()
        image.set_size_request(400, 400)
        # Add the image to the box
        box.append(image)

        # Create the thread that will load the image in background
        thread = Thread(target=self.generate_image, args=(codeblock, image, spinner, box))
        # Start the thread
        thread.start()
        # Return the box
        return box
```
Then we add the necessary methods for image generation:
```python
    def generate_image(self, codeblock, image: Gtk.Image, spinner: Gtk.Spinner, box: Gtk.Box):
        import urllib.request
        import urllib.parse
        # Create a pixbuf loader that will load the image
        pixbuf_loader = GdkPixbuf.PixbufLoader()
        pixbuf_loader.connect("area-prepared", self.on_area_prepared, spinner, image, box)
        # Generate the image and write it to the pixbuf loader
        try:
            url = "https://image.pollinations.ai/prompt/" + urllib.parse.quote(codeblock)
            with urllib.request.urlopen(url) as response:
                data = response.read()
                pixbuf_loader.write(data)
                pixbuf_loader.close()
        except Exception as e:
            print("Exception generating the image: " + str(e))

    def on_area_prepared(self, loader: GdkPixbuf.PixbufLoader, spinner: Gtk.Spinner, image: Gtk.Image, box: Gtk.Box):
        # Function runs when the image loaded. Remove the spinner and open the image
        image.set_from_pixbuf(loader.get_pixbuf())
        box.remove(spinner)
        box.append(image)
```
And this is the result:

![image](https://github.com/user-attachments/assets/ccde111b-385c-4b09-8fb8-6eba66c2de18)
## ArchWiki - Replacing codeblocks with information for the LLM
Now we will create an extension that will allow the LLM to get information about Arch Linux wiki pages.
We want that if the LLM wants to get information from the Arch wiki, it uses an `arch-wiki` codeblock with the search query.
1. We create the base class and add the required metadata:
```python
class ArchWikiExtension(NewelleExtension):
    id = "archwiki"
    name = "Arch Wiki integration"
```
2. We override `get_replace_codeblocks_langs` to be able to replace arch-wiki codeblocks
```python
    def get_replace_codeblocks_langs(self) -> list:
        return ["arch-wiki"]
```
3. We override `get_additional_prompts` and add a prompt to inform the LLM that he can do queries to the Arch Wiki
```python
    def get_additional_prompts(self) -> list:
        return [
            {
                "key": "archwiki",
                "setting_name": "archwiki",
                "title": "Arch Wiki",
                "description": "Enable Arch Wiki integration",
                "editable": True,
                "show_in_settings": True,
                "default": False,
                "text": "Use \n```arch-wiki\nterm\n```\nto search on Arch Wiki\nThen do not provide any other information. The user will give you the content of the page"
            }
        ]
```
4. We override the method `get_answer` in order to replace the codeblock with the content of the arch wiki page
```python
   def get_answer(self, codeblock: str, lang: str) -> str | None:
        import requests
        import markdownify
        # Search for pages similar to that query in the wiki
        r = requests.get("https://wiki.archlinux.org/api.php", params={"search": codeblock, "limit": 1, "format": "json", "action": "opensearch"})
        if r.status_code != 200:
            return "Error contacting Arch API"
        # Pick the page
        page = r.json()[1][0]
        # Pick the page name in order to get its content
        name = page.split("/")[-1]
        r = requests.get("https://wiki.archlinux.org/api.php", params={"action": "parse", "page": name, "format": "json"})
        if r.status_code != 200:
            return "Error contacting Arch API"
        # Convert the HTML in Markdown in order to make it more readable for the LLM
        html = r.json()["parse"]["text"]["*"]
        return markdownify.markdownify(html)
```
5. As you may have noticed, we used a library that is not shipped with Newelle by default. So we override the `install` method to install it with pip when the extension is installed.
```python
from .utility.pip import install_module, find_module
from .extensions import NewelleExtension

class ArchWikiExtension(NewelleExtension):
    id = "archwiki"
    name = "Arch Wiki integration"

    def install(self):
        if find_module("markdownify", self.pip_path) is None:
            install_module("markdownify", self.pip_path)
```

![image](https://github.com/user-attachments/assets/cc4981a2-9d9d-40eb-abfc-15df6554e8d8)

## TTS Speaker - Example of Mini App
We will now build a simple mini app that makes use of Newelle's TTS in order to speak text written by the user.
1. As always, first of all we define the base skeleton of the extension:
```python
from .extensions import NewelleExtension

class TTSSpeaker(NewelleExtension):
    id = "tts_speaker"
    name="TTS Speaker"
``` 

2. We now add a menu entry to the add tab menu, in order to allow the user to open the mini app. Note that this is **not required** for all mini apps, as you can open them at any trigger (for example a codeblock or a user message).
The title of the entry will be "TTS Speaker", the icon will be "audio-volume-high-symbolic", and when it's clicked, the function `self.open_tts_tab` (that we define next) will be called.
```python
from .handlers import TabButtonDescription

    def add_tab_menu_entries(self) -> list:
        return [
            TabButtonDescription("TTS Speaker", "audio-volume-high-symbolic", lambda x,y : self.open_tts_tab(x))
        ]
...

3. Now we have to create the actual mini app and add it to the tab. 
We want to create a simple `MultilineEntry` on top of a button to trigger the speech.
We create the previously used method:

```python
from .ui.widgets import MultilineEntry
from gi.repository import Gtk, Gio
...
    def open_tts_tab(self, button):
        # Base content of the mini-app
        box = Gtk.Box(hexpand=True, vexpand=True, orientation=Gtk.Orientation.VERTICAL, halign=Gtk.Align.FILL, valign=Gtk.Align.CENTER)
        # Create a MultilineEntry to input text
        entry = MultilineEntry()
        entry.set_margin_end(10)
        entry.set_margin_start(10)
        entry.set_margin_top(10)
        entry.set_margin_bottom(10)
        entry.set_hexpand(True)
        # Add the entry to the box 
        box.append(entry)

        # Add the button to trigger the TTS
        button = Gtk.Button(css_classes=["suggested-action"], label="Speak")
        button.set_margin_end(10)
        button.set_margin_start(10)
        button.set_margin_top(10)
        button.set_margin_bottom(10)
        button.connect("clicked", self.speak, entry)
        box.append(button)
        
        # Key section of the code
        # Create a new tab with the content     
        tab = self.ui_controller.add_tab(box)
        # Set title and icon to the tab 
        tab.set_title("TTS Speaker")
        tab.set_icon(Gio.ThemedIcon(name="audio-volume-high-symbolic"))
```

4. We define the `self.speak` method in order to trigger the speech synthesis.

```python
from .handlers import TabButtonDescription, ErrorSeverity
from threading import Thread 

    def speak(self, button, entry: MultilineEntry):
        text = entry.get_text()
        if self.tts is not None:
            # Start on another thread to not hang the UI
            Thread(target=self.tts.play_audio, args=(text,)).start()
        else:
            self.throw("TTS is not enabled", ErrorSeverity.ERROR)
```
This method:
- Gets the text from the MultilineEntry
- Checks that the tts handler is set
    - If it's not set, shows a dialog explaining the error
    - It it's set, runs play audio on another thread. Remember to always run blocking operations on another thread in order to no freeze the UI. 

Also, remember to run UI operations always on the main thread, otherwise crashes may occour.
In case you have to edit some things on the UI from another thread, run the changes like this:

```python
def ui_change():
    Gtk..

GLib.idle_add(ui_change)
```

And here is your stunning mini app:
![image](https://github.com/user-attachments/assets/4b8c8d85-5b32-4385-867f-140e2f7ce500)

