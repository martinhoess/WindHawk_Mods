# Hyprland Windows (fork)

> Hyprland-style window handling on Windows: move, resize, maximize and close windows with Win + mouse from anywhere on them, hide title bars, color window borders, and go round the virtual desktops with Win+Tab. With a mouse wheel that grows a window on where there is room and keeps it on its monitor.

Fork of [Hyprland Windows](https://github.com/HiWord9/hyprland-windows) 1.2.1 by [hiword9](https://github.com/HiWord9). The first commit of this folder is the unchanged upstream file, the changes sit on top of it, so `git diff` against that commit shows exactly what this fork adds.

**License:** GPL-3.0, like the original. The repository's WTFPL does not apply to this mod.

## Changes in this fork

All of them concern **Win + mouse wheel** (scaling a window):

- A window that reaches the height or width of its monitor's work area stops growing only in that direction and grows on in the other, until it fills the work area. Upstream stops both at once to keep the window's shape.
- Growing, the window is pulled into the work area of the monitor that holds most of it. Upstream scaled around the center without looking at the edges, so a window that was not centered grew past the top or bottom of the screen. A window that stuck out of the monitor, or hung across two monitors, now ends up fully on one.
- Turning the wheel back shrinks the side that grew on alone first, back to the shape the window had, so a notch down still undoes a notch up.
- While a window is being dragged, the wheel scales each side on its own as well. There it is not pulled into the work area, since the cursor holds it.

## Installing

Disable or uninstall the original Hyprland Windows first. Both would take the same mouse input. Settings are not carried over: a local copy is a mod of its own.

## Settings

Unchanged from upstream, see the readme inside the mod file.

## Versioning

`<upstream version>-mh.<n>`, e.g. `1.2.1-mh.1` = first revision of this fork on top of upstream 1.2.1.
