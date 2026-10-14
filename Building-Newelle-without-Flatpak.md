Newelle can be installed without Flatpak using Meson. The commands below are for manual use from the repository root.

## Dependencies

Install Python 3, PyGObject, GTK 4, libadwaita, Meson, Ninja, and the required libraries from your distribution. [modules/requirements.txt](https://github.com/qwersyk/Newelle/blob/master/modules/requirements.txt) lists Python packages and some non-Python dependencies, including VTE, WebKitGTK 6, and PortAudio. The [Flatpak manifest](https://github.com/qwersyk/Newelle/blob/master/io.github.qwersyk.Newelle.json) and [Nix package](https://github.com/qwersyk/Newelle/blob/master/package.nix) are additional packaging references.

Newelle adds its own local pip directory to Python's search path. Optional handler dependencies can be installed from the application; package maintainers can also ship them with the application.

## How to build and install

```bash
meson setup builddir --prefix=/usr/local
meson compile -C builddir
sudo meson install -C builddir
```

The prefix is an installation root, such as `/usr/local` or `/usr`, rather than the `bin` directory itself. Meson installs the launcher under the prefix's `bindir`, Python modules and resources under `share/newelle`, the GSettings schema under `share/glib-2.0/schemas`, and translations under the configured locale directory.

After installation, launch `newelle` from your installed `bindir`. The generated `builddir/src/newelle` launcher contains the configured **installation** data paths; running it before installation does not by itself make resources or schemas available from the build tree.

For packaging, a staged install can use `DESTDIR`:

```bash
DESTDIR="$PWD/staging" meson install -C builddir
```

A staging directory is a package image; the launcher still refers to the configured final prefix.

## Adding source files

`src/meson.build` is the explicit list of Python modules to install. Add every new built-in Python file to the appropriate `_sources` list. Also update the provider or integration registry when adding a built-in capability; see the [Developer guide](Developer-guide).
