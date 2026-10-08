# iPad Second Display

[简体中文](README.md) | English

**Turn an iPad into a Windows second screen over USB or Wi-Fi.**

Use the Windows desktop, taskbar and apps on your iPad, with touch, scrolling and Apple Pencil input.

Current release: **0.3.0-preview**. [Download](https://github.com/tukitohosi/ipad-second-display/releases/tag/v0.3.0-preview)

## Features

- Native Windows extended desktop with normal display arrangement and scaling.
- USB and Wi-Fi, receiver discovery, manual addresses and quality presets.
- Stable device IDs and prioritized fallback between configured receivers.
- Bonjour discovery and network-scoped MAC-assisted address lookup.
- Reconnection, device switching, a system tray and redacted diagnostics.

## Install and connect

Download the Windows x64 installer or portable EXE from the [release page](https://github.com/tukitohosi/ipad-second-display/releases/tag/v0.3.0-preview). Checksums are in SHA256SUMS-0.3.0-preview.txt.

Install [OpenDisplay](https://github.com/peetzweg/opendisplay) on the iPad and the separate Parsec Virtual Display Driver on Windows. USB also requires Apple device services. The application installer does not install or remove drivers.

Keep OpenDisplay in the foreground, start the Windows app, select the iPad and connect. Use Windows display settings to arrange the new screen. Closing the main window keeps the app in the tray; Exit stops it.

See the [setup guide](docs/使用说明.md) and [driver instructions](docs/驱动安全与回滚.md).

## Limitations

- The app connects and streams to one iPad at a time; other configured devices serve as fallbacks.
- The receiver must stay in the foreground.
- Wi-Fi requires a trusted private network. OpenDisplay v3 TCP traffic is not encrypted or authenticated.
- Audio, clipboard sharing and control of native iPadOS apps are not supported.
- H.264 video is compressed; lossless output and full HDR are not supported.
- The Parsec driver integration uses a third-party interface rather than an official Parsec integration.

## Build and license

Requires Visual Studio C++ build tools, a Windows SDK and CMake 3.25 or newer.

~~~powershell
cmake --preset vs2022-x64
cmake --build --preset release
~~~

Based on [OpenDisplay Windows sender](https://github.com/martinhoess/opendisplay-win), under [GPL-3.0-or-later](LICENSE). See [third-party notices](THIRD_PARTY_NOTICES.txt).
