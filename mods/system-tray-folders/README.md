# System Tray Folders (fork)

> Group icons in the Windows 11 "Show hidden icons" tray flyout into folders — with an extra **expanded groups** style that shows each folder's icons directly under a header, no click needed, and a right-click menu to hide icons.

Fork of [System Tray Folders](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/system-tray-folders.wh.cpp) 1.0.0 by [Ris Peng](https://github.com/RisPNG). The first commit of this folder is the unchanged upstream file, the changes sit on top of it, so `git diff` against that commit shows exactly what this fork adds.

**License:** GPL-3.0-only, like the original. The repository's WTFPL does not apply to this mod.

## Changes in this fork

- New setting **Folder style**:
  - *Folder tiles* — the original behavior (a tile per folder, click to open).
  - *Expanded groups* — each folder becomes a header row followed by its icons. The header shows the folder name right-aligned and the folder glyph at the far right, in a dimmed text color with a divider below. Headers can't be clicked.
- In groups mode a divider row separates the groups from the icons that aren't in any folder (after the last group with *Before other icons*, before the first one with *After other icons*).
- **Hide icons by right-click.** Right-click an empty spot of the flyout, a group header or a folder tile: a menu lists the apps currently in the flyout. Uncheck an app to hide its icon from the flyout, check it to bring it back. While anything is hidden, the menu's first entry shows the hidden icons until the flyout closes. Hidden apps are matched by app name (from the executable) and kept in the mod's storage, not in the settings. The idea comes from [Tray Icon Toggle](https://github.com/leandroribeir0/tray-icon-toggle) by Leandro Ribeiro; no code was taken from it. The last visible app can't be hidden, and the setting **Ignore hidden apps** shows everything again. Unlike that mod, apps that aren't running don't show up in the menu, and only icons with an app name (from the executable) can be hidden.
- The mod also runs without any folder configured, just for hiding.
- Header and divider use theme resources (`TextFillColorTertiaryBrush`, `DividerStrokeColorDefaultBrush`), so they follow light and dark mode.

## Installing

Disable or uninstall the original System Tray Folders first. Both hook the same flyout, so running them side by side groups the icons twice.

## Use together with Tray Overflow List

The groups style is meant for [Tray Overflow List](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/tray-overflow-list.wh.cpp), which turns the flyout into a one-column list with app names. Both mods must be enabled. Tray Overflow List only restyles real tray icon rows and leaves the headers alone, so each header gets a full-width row. In the plain icon grid a header only gets one cell and is cut off.

The list uses one fixed row height for every item, so headers and the divider row are as tall as an icon row.

## Settings

| Setting | Default | Description |
|---|---|---|
| Folders | — | Name, optional glyph (e.g. `U+E7FC`) and icon patterns (`*`/`?` wildcards) per folder |
| Folder position | Before other icons | Where folders/groups appear relative to icons that aren't in a folder |
| Show empty folders | `false` | Also show folders that currently have no icons |
| Folder style | Folder tiles | *Folder tiles* (original) or *Expanded groups* (this fork) |
| Ignore hidden apps | `false` | Show all icons, including apps hidden through the right-click menu, and turn the menu off (this fork) |

See the readme inside the mod file for how icon patterns are matched.

## Versioning

`<upstream version>-mh.<n>`, e.g. `1.0.0-mh.2` = second revision of this fork on top of upstream 1.0.0.
