# T3 Status

A small floating desktop widget for **T3 Code + Claude** on Windows.

- Every chat T3 is running right now (and its subagents), with step progress.
- Amber when a chat is waiting for your answer or approval.
- Claude usage (5-hour and weekly) for **every Claude account** on your PC, found automatically.
- Context % of the chat open in T3.
- A Windows notification when a chat finishes or needs you (click it to open the chat).
- Hides itself in games and fullscreen apps.
- Tells you when there's a new version, and updates in one click.

Native Windows app (Rust), about 2 MB, ~10 MB of memory.

## Install

**Easiest:** download [`t3-status.exe`](https://github.com/BliksemCode1/t3-status/releases/latest/download/t3-status.exe)
and double-click it. It asks to install itself for your Windows user (programs folder, starts with Windows, Start
menu entry "T3 Status"), then offers to let your Claude agents report their steps (a short rule in your Claude
`CLAUDE.md`). Windows may say *"Windows protected your PC"* the first time because the app isn't signed: click
**More info → Run anyway**.

**Or let Claude do it:** open **T3 Code**, start a new chat with **Claude**, and paste this:

```
Install or update the T3 Status widget on this PC from https://github.com/BliksemCode1/t3-status - follow INSTALL.md there.
```

## Updates

When a new version is out, the widget shows a small blue dot. Right-click the tray icon (or click **⋯** on the
widget) → **Update to vX now**. It downloads the new version from this page's Releases, checks it against GitHub's
checksum, swaps it in and restarts. Press **↻** to check for a new version right away; otherwise it checks every hour.

## Using it

- **Ctrl+Alt+U** shows or hides it. Right-click the tray icon for the menu.
- Drag it anywhere; it snaps to screen edges and to the T3 window.
- Tray menu → **Stick to T3**: it follows the T3 window and hides when T3 is minimized (works with T3 maximized too).
- **▾** expands it, hover a row for details, click a task to open its chat in T3.
- Agents keep their place and colour while they run; one waiting on you turns amber.
- Notifications: menu → *Notify when a chat finishes or needs you*.
- Games: it hides while a fullscreen app runs (menu → *Hide in games and fullscreen apps*). A game that runs in a
  window can be added by its exe name in `%USERPROFILE%\.t3-status-widget\settings.json`: `"games": ["mygame.exe"]`.
- Something looks wrong? Menu → **Copy troubleshooting info** and paste it to whoever helps you (no file paths or
  keys in it). If the widget ever crashes it restarts itself and notes why in `%USERPROFILE%\.t3-status-widget\crash.log`.

## Privacy

It only reads files on your own PC. It makes two kinds of internet calls: Anthropic (your own Claude usage,
with your own sign-in) and GitHub (is there a newer version?). Nothing about you or your PC is sent anywhere.

## Remove

Tray icon menu → **Uninstall T3 Status…** (removes autostart, the Start menu entry, the program and, if you
want, its settings).

Needs Windows 10/11 and T3 Code desktop with Claude signed in.
