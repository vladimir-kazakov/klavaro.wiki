# Supported versions of Linux
Any distribution and version that uses [XKB](https://en.wikipedia.org/wiki/X_keyboard_extension) (X keyboard extension), currently supported by its developer. If you have the `/usr/share/X11/xkb` directory, then your Linux should be supported.

FreeBSD may be supported as well, but it's not tested yet.

# Installation
1. Download a layout for `linux` from the [releases](https://github.com/vladimir-kazakov/klavaro/releases) page.
1. Extracts the contents of the downloaded `.zip` archive.
1. Run `install-system.sh` to install the keyboard layout (in a terminal, navigate to a directory with this file, and execute `./install-system.sh`). This file is the installer.
   - Since the installer uses Python, you may see an error that looks like `/usr/bin/env: ‘python’: No such file or directory`. On Ubuntu, you can install `python-is-python3` to solve this problem. The installer should work with both Python 2 and 3.
1. After successful installation, log out, and then log in again. After that, you can find the installed keyboard layout in the list of available layouts, in the keyboard options (search for `esperanto`).

# Removal
1. Remove the layout from the keyboard options.
1. In the same folder next to the installer (`install-system.sh`), there is also the uninstaller - `uninstall.sh`. Run it the same way as the installer.
1. After successful removal, log out, and the log in again.

# Updating
Remove the previous version and install the new one.