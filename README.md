<p align="center">
  <img src="assets/app-icon.png" width="100" alt="Multi-Instance CRD icon" />
</p>

# Multi_Instance_CRD

[![Platform](https://img.shields.io/badge/Platform-Windows%2011%20(ARM64%20%7C%20x64)-blue.svg)](https://github.com/zaczzk/Multi_Instance_CRD)
[![Build Status](https://github.com/zaczzk/Multi_Instance_CRD/actions/workflows/build.yml/badge.svg)](https://github.com/zaczzk/Multi_Instance_CRD/actions/workflows/build.yml)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A small Windows app for using **Chrome Remote Desktop** with several computers at once: each one gets its own session, without browser tabs, address bars or borders in the way.

Runs natively on **Windows on ARM (Snapdragon X)** and **x64 (Intel / AMD)**.

> Not affiliated with Google. It hosts the regular Chrome Remote Desktop web app (remotedesktop.google.com) in Microsoft Edge WebView2 and signs in with your normal Google account.

---

## Features

- **Three sessions, instant switching.** Each slot stays connected in the background; switch with a click or `Ctrl + Alt + 1/2/3`.
- **Side by side.** Two computers at once, with a draggable divider. The split button on the top bar opens a small menu to turn it on and pick which session goes on the left and which on the right (picking the other side's session swaps them). `Ctrl + Alt + C` turns it on or off. The layout, the pair and the divider position are remembered next time. On a 32:9 ultrawide, **Equal widths** gives two 16:9 halves.
- **Top bar, pinned open by default.** Unpin it (pin button or Settings) to make it auto-hide. When unpinned, rest the pointer at the top edge of the window, near the middle, to show it. If another monitor sits directly above, the pointer doesn't stop at that edge, so resting it just past the edge (up to about 40 px into the monitor above) also shows the bar. You can also press `Ctrl + Alt + B` or use **Show the top bar** in the tray menu.
- **Live status.** Each session tab shows connected / connecting / not connected. Hover a tab for latency, frame rate and a preview of background sessions.
- **Reconnects where you left off.** Each slot remembers the last computer it connected to.
- **Send keys** such as Ctrl + Alt + Del, Ctrl + Shift + Esc and the Windows key to the remote computer.
- **Saves power.** Video in background sessions is paused (the connection stays open), and only the focused session plays sound.
- **Clipboard sync.** Copy and paste between this PC and the remote computers, in both panes of side by side. Chrome Remote Desktop sends your clipboard to a computer when you click into its session. Text copied on a remote computer lands on this PC's clipboard, even from the pane you are not working in, as long as the app is in front. Hidden background sessions never read or change your clipboard. Clipboard access is granted to the Chrome Remote Desktop site as a whole (remotedesktop.google.com), not only to session pages. In side by side, both computers share this PC's clipboard: text copied on one reaches the other when you click into it.
- **Minimise and tray.** Minimising (the — button on the top bar, or the title bar) sends the window to the taskbar as usual. Closing it keeps it running in the tray with no taskbar button; `Ctrl + Alt + R` or the tray icon brings it back. In Settings you can make minimising go to the tray too, or make closing quit the app. With minimise-to-tray on, `Win + M` and `Win + D` also send the app to the tray, and `Win + Shift + M` or a second `Win + D` will not bring it back; use the tray icon or `Ctrl + Alt + R`.

---

## Download

Get the latest version from [**GitHub Releases**](https://github.com/zaczzk/Multi_Instance_CRD/releases):

| Package | What it is |
| :--- | :--- |
| **Setup (.NET included)** — recommended | Installer with everything it needs. |
| **Setup (Lightweight)** | Much smaller installer if you already have the [.NET 9 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/9.0). |
| **Portable ZIP** | No installation. Extract and run `Run-CRD.cmd`. |

The installer updates an existing installation in place and warns before installing an older version.

---

## Shortcuts

These work while the app is in front. They use `Ctrl + Alt` so they rarely clash with apps on the remote computer.

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Alt + 1` / `2` / `3` | Switch to session 1, 2 or 3 |
| `Ctrl + Alt + Tab` | Next session |
| `Ctrl + Alt + C` | Side by side on / off |
| `Ctrl + Alt + F` | Fullscreen on / off |
| `Ctrl + Alt + B` | Show / hide the top bar |
| `Ctrl + Alt + R` | Show / hide the app (works from anywhere) |

To fill the window without black bars, turn on **Resize desktop to fit** in Chrome Remote Desktop's own side panel (the arrow on the right edge of the session). The same panel picks which of the remote computer's monitors to show.

---

## Settings

Open **Settings** from the gear on the top bar or from the tray icon menu. You can name each session (leave it blank to use the remote computer's name), set its start page, and choose whether background video pauses, whether the bar stays pinned, and how the window starts.

Settings and sign-in data are stored in `%LOCALAPPDATA%\CRDLightweightARM\`. Problems are logged to `crash.log` in the same folder.

---

## Building from source

Requirements: Windows 10/11 and the [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0).

```cmd
:: Build and run (add -Arch x64 on Intel / AMD)
build.cmd -Run

:: Build all release packages and installers (installers need Inno Setup 6)
powershell .\build.ps1 -BuildInstallers -Version 1.2.0
```

---

## License

[MIT](LICENSE). Copyright (c) 2026 zaczzk.
