# Adwaita Framework for macOS

This project provides a simple way to build [GTK](https://www.gtk.org/)
and [libadwaita](https://gnome.pages.gitlab.gnome.org/libadwaita/) on macOS.

## Why?

Why Adwaita Framework? A valid question. The answer is twofold:

1. Since all GNOME projects are built with Meson, it seemed like a nice experiment to see
   if all projects can be built in one go. Well... that works

2. You can install everything from Homebrew. This approach gives you more control of the
   libraries you use (e.g. Cairo in homebrew depends on X11). The idea is to create a lean
   GTK/libadwaita setup.

## Installation

We need some tools from Homebrew:

* Cargo to build the Rust dependencies
* gobject-introspection for `g-ir-scanner`

```sh
brew install cargo-c rust gobject-introspection
```

Then, all can be built:

```sh
meson setup _build
meson compile -C _build
```

To disable introspection (typelib) to be build, add the option `-Dintrospection=disabled` to the `meson setup` command.

You can take a build from CI (GitHub actions). This build is supposed to be installed as `/opt/adwaita`.

## Introspection

To use dynamic introspection, such as [PyGObject](https://pygobject.gnome.org) and [gjs](https://gitlab.gnome.org/GNOME/gjs/),
set the following environment variables:

```sh
export DYLD_LIBRARY_PATH=/opt/adwaita/lib
```

If you compiled against Homebrew's glib version, update the typelib path:

```sh
export GI_TYPELIB_PATH=/opt/adwaita/lib/girepository-1.0
```

## Caveats

If you installed Python packages before, using dependencies from Homebrew, make sure
to clear the cache, so C-based dependencies (pycairo, pygobject) are compiled with
libraries from `/opt/adwaita`:

```sh
poetry clear cache --all
pip cache purge
```

## Wish list

- [x] Introspection
- [x] Add glycin image loader
- [ ] Enable Vulkan GDK backend (mesa, macOS 26+)
- [ ] Enable Accesskit
- [ ] Package with readme
- [ ] Test with PyInstaller

## License

This stuff is licensed under the GNU General Public License v3 or later.
