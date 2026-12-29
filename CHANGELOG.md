# Changelog

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 0.3.0 — 2026-12-30

### Added
- Named arrangements can restore automatically when switching monitor setups.
  Enable "Restore on screen change" in Arrangements.

### Fixed
- Programmatic moves and resizes no longer overwrite the last manual geometry.
- Failed saves are retried every two seconds and shown in the window.
- Arrangement restore matches window titles before assigning remaining windows
  by application.

## 0.2.1 — 2026-12-14

### Fixed
- A compact view of a program (another title and a different smallest size,
  such as a mini or summary window) opened with the remembered size of its
  main window. It now keeps its own size and gets its own entry. Entries saved
  earlier learn the smallest size the next time the main window is open.

## 0.2.0 — 2026-11-14

### Added
- Automatic tiling, off by default (Settings → Automatic tiling or
  Meta+Ctrl+Alt+A). Each new window takes half of the focused one, split along
  its longer side. Adjustable gaps, swapping with Meta+Shift+Alt+Arrows or by
  dragging, floating single windows with Meta+Ctrl+Alt+F, changing the split
  direction with Meta+Ctrl+Alt+J. Programs left alone stay floating.
- "Center Window" in the window menu (right click on the title bar or
  Alt+F3, under Extensions). Takes the window out of its zone or maximised
  state and centres it on its screen.

### Security
- Linux: the updater downloaded into a folder with a fixed name in the shared
  temporary directory. Another local user could prepare that folder and swap
  the file between the checksum check and the installation. The folder is now
  created anew for each update, with an unpredictable name and for this user
  only.

## 0.1.2 — 2026-11-09

### Changed
- Size and position are only remembered when they were set by hand. Programs
  otherwise keep their own size, and KWin places them as usual.
- A second window of a program with a different title (a friends list, a
  launcher's splash) no longer takes the main window's place.

### Fixed
- Windows in a zone had the zone's size saved as their own, so they later
  opened almost full screen.
- Windows that resize themselves after opening were forced back to the saved
  size several times.
- Places saved by earlier versions without this distinction no longer change
  size or position.

## 0.1.1 — 2026-11-09

### Fixed
- Closing a window did not reach the service, so the next window of that
  program found its remembered place still taken and opened where KWin put it.
- An updated KWin script could stay unstarted after other scripts had been
  turned off in the same session.

## 0.1.0 — 2026-11-09

### Added
- Zone editor: templates (columns, rows, grid, priority, main + stack),
  splitting by click, dividers to drag, spacing, saved layouts, undo.
  Layouts are applied as KWin tiles per screen and virtual desktop.
- Windows open where they were last closed: position, size, screen, virtual
  desktop, zone, maximised and full-screen state. Several windows per program.
- Per program: remember, always open in a fixed zone, or leave alone.
- Arrangements: save every window's place under a name and restore it, from
  the window, the tray menu, a shortcut or the command line.
- A maximised window returns to its zone when it is restored.
- Shortcuts for moving the active window between zones.
- Tray icon, start at login, updates from the settings.
