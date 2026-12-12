<p align="center">
  <img src="icon.png" width="128" alt="WideSnap icon">
</p>

<h1 align="center">WideSnap</h1>

<p align="center">
  Window snapping for macOS that adapts to the screen:<br>
  <b>thirds on your ultrawide, halves on your MacBook. Same shortcuts.</b>
</p>

<p align="center">
  <a href="https://github.com/matism/widesnap/releases/latest/download/WideSnap.dmg"><img src="download.svg" width="300" alt="Download WideSnap for macOS"></a>
</p>

<p align="center">
  <sub>Opens <code>WideSnap.dmg</code>: drag WideSnap into Applications and open it.<br>
  The green “Code” button only downloads this page, not the app.</sub>
</p>

---

## Why

Most window managers give you one layout for every screen. On a 32:9 ultrawide, a "left half"
is still a huge window; on a laptop, a "left third" is too narrow. WideSnap looks at the screen
the window is on and picks the layout that fits.

| Shortcut | Ultrawide screen | Normal screen |
|---|---|---|
| <kbd>⌃</kbd><kbd>⌥</kbd><kbd>←</kbd> | left third | left half |
| <kbd>⌃</kbd><kbd>⌥</kbd><kbd>→</kbd> | right third | right half |
| <kbd>⌃</kbd><kbd>⌥</kbd><kbd>↓</kbd> | center third | maximize |
| <kbd>⌃</kbd><kbd>⌥</kbd><kbd>↩</kbd> | maximize | maximize |
| <kbd>⌃</kbd><kbd>⌥</kbd><kbd>⌫</kbd> | restore previous size | restore previous size |
| <kbd>⌃</kbd><kbd>⌥</kbd><kbd>⌘</kbd><kbd>←</kbd> / <kbd>→</kbd> | move to the other display | move to the other display |

Or drag a window against a screen edge: a bordered preview shows where it will snap.

| Drag to | Ultrawide screen | Normal screen |
|---|---|---|
| left edge, or left part of top/bottom edge | left third | left half |
| right edge, or right part of top/bottom edge | right third | right half |
| middle of top or bottom edge | center third (hold briefly: maximize) | maximize |

## Screenshots

<p align="center">
  <img src="screenshots/welcome.png" width="49%" alt="Welcome screen">
  <img src="screenshots/settings-displays.png" width="49%" alt="Displays settings: ultrawide detection per display">
</p>
<p align="center">
  <img src="screenshots/settings-general.png" width="49%" alt="General settings">
  <img src="screenshots/settings-shortcuts.png" width="49%" alt="Shortcut settings">
</p>

## Features

- Detects ultrawide screens automatically (width ≥ 2× height), or set thirds/halves per display
- Drag windows to screen edges to snap them, with a preview of the target area; hold a window at
  the middle of the top or bottom edge to maximize it
- Warns when a shortcut clashes with macOS or another window manager (Magnet, Rectangle, …) and
  lets you pick other keys right away
- All shortcuts can be changed in Settings
- Optional: press a shortcut again to cycle sizes (⅓ → ½ → ⅔)
- Optional gaps between windows
- Ignore apps that need these shortcuts themselves
- Lives in the menu bar, no Dock icon, tiny and fast
- Updates itself (via [Sparkle](https://sparkle-project.org))

## Install

1. [Download WideSnap.dmg](https://github.com/matism/widesnap/releases/latest/download/WideSnap.dmg) and drag WideSnap into Applications.
2. Open it. The welcome screen asks you to allow **Accessibility** access: click
   *Open Privacy Settings* and switch WideSnap on. macOS requires this for any app that moves
   other apps' windows.
3. Done. Try <kbd>⌃</kbd><kbd>⌥</kbd><kbd>←</kbd>.

If you use another window manager (Magnet, Rectangle, …), remove its <kbd>⌃</kbd><kbd>⌥</kbd>
shortcuts or quit it, otherwise it catches the keys first. For drag-to-edge snapping, turn off
macOS's own *Drag windows to screen edges to tile* (System Settings → Desktop & Dock → Windows).

WideSnap is signed and notarized by Apple. It collects no data and makes no network connections
except checking this page for updates.

## Uninstall

1. Quit WideSnap (menu bar icon → Quit WideSnap).
2. Move WideSnap from Applications to the Trash.
3. Optional cleanup in System Settings:
   - Privacy & Security → Accessibility: select WideSnap and click –.
   - General → Login Items: remove WideSnap if it's still listed.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/matism/widesnap/issues).

The source code is not public; this repository hosts the releases.

---

<p align="center">
  Sponsored by <a href="https://www.userbrain.com/en/">Userbrain</a><br>
  Made with ♥ by <a href="https://www.linkedin.com/in/mathiasplacho">Mathias Placho</a>
</p>
