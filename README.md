# SteamRoute

Open Steam links directly in the desktop client.

[**Download the latest Windows x64 release**](https://github.com/pizdecprosto/SteamRoute/releases/latest) · [Release history](https://github.com/pizdecprosto/SteamRoute/releases)

## Features

- Open Steam Community, Workshop and Store links from external applications in Steam.
- Choose automatic routing, Ctrl + Click or browser-only mode.
- Browser extensions for Chrome and Firefox (separate settings).
- Light and dark themes; English, Russian, Ukrainian and Polish.
- System tray, optional Windows startup and in-app updates.
- Portable single-file Windows x64 executable — free to use.

## Getting started

1. Download the EXE from **Releases** and save it in a permanent location.
2. Run SteamRoute. For system-wide link handling, use **Configure system links** and select SteamRoute for HTTP and HTTPS in Windows Settings. This step is optional for browser extensions.
3. Choose your routing mode. Click **Test link** to test your configuration.
4. Starting with 1.0.2, click **Update** when a new release is available. The app downloads, verifies, replaces the EXE and restarts. Settings are saved in `%LOCALAPPDATA%\SteamRoute`. To upgrade from older versions, replace the EXE manually once.

SteamRoute checks for releases when it starts and every six hours while running, unless automatic checks are disabled. Updates are installed only after you click Update. SteamRoute checks the matching release asset's size and SHA-256 digest from GitHub and attempts to restore the previous EXE if the new one cannot launch. Keep the executable in a folder writable by your Windows user.

## Requirements

Windows 10/11 x64 and the installed Steam client. The executable is unsigned, and Windows may show a SmartScreen prompt. Automatic checks use GitHub; the utility does not collect browsing history or analytics.

SteamRoute is an independent utility, not affiliated with Valve Corporation.
