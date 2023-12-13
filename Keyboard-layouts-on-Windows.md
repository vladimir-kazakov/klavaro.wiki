# Supported versions of Windows
Any 32- and 64-bit x86 version of client and server Windows, currently supported by Microsoft.

Since the way how keyboard layouts work didn't change in Windows for a while, the provided keyboard layouts should work on:
- Client: Windows XP or newer.
- Server: Windows Server 2003 or newer.

# Installation
1. Download a layout for `windows` from the [releases](https://github.com/vladimir-kazakov/klavaro/releases) page.
1. Extracts the contents of the downloaded `.zip` archive.
1. Run `.msi` to install the keyboard layout. This file is the installer. Use `i386` version on a 32-bit Windows, and `amd64` on a 64-bit Windows.
1. Sometimes, after successful installation, keyboard layout selectors in Windows may not show the installed keyboard layout. This means that you have to log out, and then log in again. If that didn't help, restart your computer.

# Removal
Either:
- Run the installer again, choosing an option to remove the keyboard layout.
- Or find the keyboard layout in "add or remove programs", and click "uninstall".

# Updating
Remove the previous version and install the new one.