## SteamRoute 1.0.2

- Added in-app updates from GitHub Releases. SteamRoute detects a new stable release and offers an **Update** button; it never installs silently.
- Downloads the matching Windows x64 EXE over HTTPS and checks its size, SHA-256 digest and executable format before replacing the running application.
- Restarts automatically, preserving the existing EXE path, AppData settings, language, theme, link routing, and autostart. Keeps a temporary backup and attempts rollback if the new version fails to launch.
- Browser extensions and all previous routing features are unchanged.

**Upgrading from 1.0.0 or 1.0.1:** exit SteamRoute in the tray, replace the EXE once, and launch 1.0.2. Subsequent releases can be installed from the app. A writable application folder is required.

Windows x64, unsigned executable. Release parsing, build and resource checks passed; the Windows update flow still needs a live runtime test.
