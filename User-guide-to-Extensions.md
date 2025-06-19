Newelle extensions are simple python files that can extend Newelle capabilities in these ways:
- Adding new handlers (for LLM, TTS, STT, Web Search, Embedding, RAG (Document Readers), Memory)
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
2. Import the extension in Newelle: Open the hamburger menu in the left sidebar, click on "Choose an Extension", pick the file you have just downloaded and it's installed.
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
Extensions cache files can be found in `$HOME/.var/app/io.github.qwersyk.Newelle/config/extensions_cache`
### What if an extension broke my Newelle Installation?
You should be able to get Newelle running by deleting these three folders:
```bash
rm -rf $HOME/.var/app/io.github.qwersyk.Newelle/config/extensions
rm -rf $HOME/.var/app/io.github.qwersyk.Newelle/config/extensions_cache
rm -rf $HOME/.var/app/io.github.qwersyk.Newelle/config/pip
```

This will delete all your installed extensions, extensions cache and dependencies that might interfere with Newelle.
In extreme cases, you might need to reset Newelle.
```bash
rm -rf $HOME/.var/app/io.github.qwersyk.Newelle/
```
