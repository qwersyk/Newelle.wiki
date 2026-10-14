Newelle extensions are simple python files that can extend Newelle capabilities in these ways:
- Adding new handlers (for LLM, TTS, STT, Web Search, Embedding, RAG (Document Readers), Memory, Image Generation, and Interfaces)
- Adding LLM tools and slash commands
- Adding modes
- Adding new prompts
- Replacing codeblocks with custom GTK widgets or text to be sent to the LLM (for example, mathematical results)
- Editing history or prompts
- Add mini apps/display new tabs

If you want to develop an extension, read [Developing an Extension](https://github.com/qwersyk/Newelle/wiki/Developing-extensions/).

## Finding extensions
You can find developed extensions in [this repository](https://github.com/topics/newelle-extension).

> [!WARNING]
> We have no control on the extensions published. Extensions can run arbitrary code on your machine/flatpak envirnoment, so only install extensions you can trust

## Installing Extensions
Extensions are simple python files.
1. Download the file from GitHub. You can do that by going into the repository (for this example we will use [Graph Extension](https://github.com/qwersyk/Mathematical-graph) )
![immagine](https://github.com/user-attachments/assets/0a7b1bc6-294a-40ac-99b3-cf0e8f803e1b)

Click on the python file you want to download. Then click on "Download Raw File"
![immagine](https://github.com/user-attachments/assets/948df23d-ae82-42c4-8317-47f23637d37d)
2. Import the extension in Newelle: Open **Settings → Extensions**, use the import button to select the downloaded `.py` file, or drop it onto the Extensions page. The Marketplace tab also lets you browse extension repositories and choose files to install.
![immagine](https://github.com/user-attachments/assets/181b033c-e730-43de-901f-d3015367adf2)

> [!IMPORTANT]
> Always read the README.md file in the github repository since the extension might have some warning, suggestions or required extra dependencies you might have to install on your own.

## Suggested Extensions
Here is a list of suggested extensions:
- [LaTeX support](https://github.com/FrancescoCaracciolo/NewelleExtensions?tab=readme-ov-file#latex) adds the ability to display mathematical formula in LaTeX
- [Graphs](https://github.com/qwersyk/Mathematical-graph/tree/main) displays mathematical plots in Newelle
- [Pollinations Image Generator](https://github.com/FrancescoCaracciolo/NewelleExtensions?tab=readme-ov-file#pollinations-image-generator) adds the ability to generate images using Pollinations AI

## Additional Information
### Where can I find installed extensions files?
Installed extensions files can be found in `$HOME/.var/app/io.github.qwersyk.Newelle/config/extensions`
### Where are extensions cache files located?
Extensions cache files can be found in `$HOME/.var/app/io.github.qwersyk.Newelle/cache/extensions_cache`

For a native installation, the default paths are `$HOME/.config/Newelle/extensions` for installed files and `$HOME/.cache/Newelle/extensions_cache` for caches. These follow your XDG configuration/cache paths when customized.

### What if an extension broke my Newelle installation?
Close Newelle and move the affected extension's `.py` file out of the extensions directory, or rename it so it no longer ends in `.py`. The loader only imports `.py` files. Then reopen Newelle.

If you cannot identify the extension, move the extensions directory aside to disable all user extensions temporarily. Keep your chat data and settings; deleting the entire Flatpak application directory also deletes saved chats and other application data. Shared pip dependencies and extension caches are separate from the installed extension files.
