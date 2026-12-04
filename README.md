# Peekaboo for Windows

macOS-style full screen for Windows 11. When Chrome, Edge or File Explorer is maximized, Peekaboo hides its top
part (tabs, address bar, bookmarks bar, title bar, toolbar) above the screen edge and auto-hides the taskbar, so the
page starts at the very top of the screen. Touch the top edge with the mouse and the top part slides back down;
move away and it slides back up.

## [Download for Windows](https://github.com/celalcelikkaya/peekaboo-releases/releases/latest)

![Peekaboo hiding the top part of a maximized browser](media/peekaboo-demo.gif)

*Click the tray icon: the taskbar switches to auto-hide and the top part of Chrome or File Explorer slides above the screen. Touch the top edge and it slides back; address bar suggestions keep it open; move away and it hides again.*

| Off: the usual Windows | On: the whole screen is the page |
| --- | --- |
| ![Peekaboo off](media/peekaboo-off.png) | ![Peekaboo on](media/peekaboo-on.png) |
| **File Explorer too** | **Tray menu** |
| ![File Explorer with Peekaboo on](media/peekaboo-explorer.png) | ![Tray menu](media/peekaboo-menu.png) |

## Install

Download `PeekabooSetup-1.0.0.exe` and run it. It installs for your user only and needs no administrator rights.
It needs the free .NET 8 Desktop Runtime; the setup tells you if it is missing.

The installer is not code signed yet, so Windows SmartScreen may say it does not recognise the app.
Click **More info**, then **Run anyway**.

## Use

Peekaboo lives in the tray. Left click its icon to turn it on or off. Right click for the menu:

- **Peekaboo**: on or off. Off puts every window back and returns your own taskbar setting.
- **Chrome**, **Edge**, **File Explorer**: which apps it works in.
- **Start with Windows**
- **Quit**: puts every window back and returns your own taskbar setting.

## About

Built with C# on .NET 8 by [Celal Çelikkaya](https://celalcelikkaya.github.io/#peekaboo).
This repository only hosts the installer; the source code is private.

## License

Copyright © 2026 Celal Çelikkaya. All rights reserved. Peekaboo for Windows is proprietary software: free to
download and use, but it may not be copied, modified, redistributed or sold without written permission.
See [LICENSE](LICENSE).
