[🇧🇷 Português](README.md) · 🇺🇸 English

# Pomar Apps

All your apps full screen, in pages, with folders, type-to-search and an edit mode.

Part of **[Pomar OS](https://github.com/Pomar-OS/pomar-os)**, which brings the Mac way of working to any computer running Ubuntu 24.04, especially old Macs. Development happens in `pomar-os`; this repository is a copy synced on every release, for anyone who wants to study or reuse just this program. The interface is in Brazilian Portuguese (in Pomar OS this app is called **Apps**).

![Apps](https://raw.githubusercontent.com/Pomar-OS/pomar-os/main/docs/imagens/apps.webp)

## What it does

- Pages that slide with two fingers, the mouse wheel, ⌘←/→ or the page dots
- Type to search, accent-insensitive and by keyword, inside folders too
- Drag to rearrange; drop one app on another to create a folder named after the category
- Hold an icon (or the Option key) to make the icons jiggle; the X removes apps you installed
- A blue dot marks new apps until they are first opened; drag an app to the Dock to add it there
- Opens with a four-finger pinch on the trackpad or from its Dock icon
- Category folders like the macOS Tahoe Apps view: Productivity & Finance, Creativity, Entertainment, Utilities…
- New apps land in the right folder on their own, with the blue dot
- Right-click empty space ▸ Organize by Category, keeping your own folders

## Shortcuts

| Shortcut | What it does |
|---|---|
| 4-finger pinch | open |
| ⌘← / ⌘→ | change page |
| Esc | close |

## Use

The easiest way is to install the whole of Pomar OS: see the [install guide](https://github.com/Pomar-OS/pomar-os/blob/main/docs/INSTALL.en.md).

To study or run just this program on Ubuntu 24.04 with KDE Plasma 5, the code is in `src/` (with `src/comum/`, the library shared by the apps). Dependencies for each app are listed in step `75-macos.sh` of pomar-os.

The names shown on screen come from the brand package (`src/comum/marca.py`).

## Tests

The `teste_*.py` files run headless (`QT_QPA_PLATFORM=offscreen`) with fake data and services.

## License and authors

GPL-3.0. Created by **Alan Grossi** and **Claude** (Anthropic), 2026.

