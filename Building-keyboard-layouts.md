This page is intended for developers, or for those, who wants to modify keyboard layouts in this repository. If you're just looking for installers, you can download them on the [releases](https://github.com/vladimir-kazakov/klavaro/releases) page.

# Introduction
The keyboard layouts in this repository are in the [JSON](https://en.wikipedia.org/wiki/JSON) format, which can be used by [klfc](https://github.com/39aldo39/klfc) (Keyboard Layout File Creator) to generate keyboard layouts in other formats.

If you want to contribute your layout or changes to an existing one, make sure that you follow the [rules](https://github.com/vladimir-kazakov/klavaro/wiki/Rules).

# Generating XKB files for Linux
On Linux, you can manage keyboard layouts using [XKB](https://en.wikipedia.org/wiki/X_keyboard_extension) (X keyboard extension), on distributions that use it. This is basically a set of text files in the `/usr/share/X11/xkb` directory, which define a keyboard layout.

To generate XKB files out of a `.json` file in this repository, use klfc: `klfc --from-json example.json --xkb "path/to/some/directory"`. Although it can be done from any operating system that klfc supports, it's recommended generating XKB files on Linux. Otherwise, klfc may generate an unusable XKB files.

After XKB files are successfully generated, it's also recommended to do the following, before installing the keyboard layout:
- Set the correct permissions (644) for files in the `symbols` and `types` folder. You can do it by executing `chmod 644 "symbols/example" "types/example"`. Otherwise, an operating system may not be able to use the keyboard layout and show its preview.
- Set the correct `shortDescription` for the keyboard layout by modifying the "scripts/add-layout-to-xml.py" file. Otherwise, an operating system may show a wrong keyboard layout identifier in the language selector. You can find the correct identifier by configuring your operating system to use the similar layout from the list of build-in keyboard layouts.
- If the keyboard layout uses the <kbd>Alt Gr</kbd> key, modify the file in the "symbols" directory to contain `include "level3(ralt_switch)"` as a last line in the definition of the layout. Otherwise, this key may not work.

# Generating .klc files for Windows
On Windows, keyboard layouts can be created using [MSKLC](https://www.microsoft.com/en-us/download/details.aspx?id=102134) (Microsoft Keyboard Layout Creator). It stores layouts in `.klc` files, and can build installers (`Project > Build DLL and Setup Package`). If you've never worked with it before, it's highly recommended to read its documentation (`Help > Contents...`). It explains everything that you may need to know.

To generate a `.klc` file out of a `.json` file in this repository, use klfc: `klfc --from-json example.json --klc "path\to\some\folder"`. Although it can be done from any operating system that klfc supports, it's recommended generating `.klc` files on Windows. Otherwise, klfc may generate an unusable `.klc`.