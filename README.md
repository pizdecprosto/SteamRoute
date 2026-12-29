# SteamRoute

[English](#steamroute) · [Русский](#русский)

Open Steam links directly in the desktop client.

[**Download the latest Windows x64 release**](https://github.com/pizdecprosto/SteamRoute/releases/latest) · [Release history](https://github.com/pizdecprosto/SteamRoute/releases)

## Features

- Open Steam Community, Workshop and Store links from external applications in Steam.
- Choose automatic routing, Ctrl + Click or browser-only mode.
- Browser extensions: Chrome is not yet available; Firefox is awaiting approval (separate settings).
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

---

## Русский

Открывайте ссылки Steam непосредственно в клиенте Steam.

[**Скачать последнюю версию для Windows x64**](https://github.com/pizdecprosto/SteamRoute/releases/latest) · [История версий](https://github.com/pizdecprosto/SteamRoute/releases)

### Возможности

- Открытие ссылок магазина, сообщества и мастерской Steam из других приложений непосредственно в Steam.
- Автоматическое перенаправление, открытие при зажатой Ctrl или только в браузере.
- Расширения для браузеров: Chrome пока недоступен, Firefox ожидает одобрения (отдельные настройки).
- Светлая и тёмная темы; английский, русский, украинский и польский языки.
- Системный трей, опциональный автозапуск с Windows и обновления внутри приложения.
- Бесплатное портативное приложение для Windows x64 в одном EXE-файле.

### Начало работы

1. Скачайте EXE из раздела **Releases** и сохраните его в постоянной папке.
2. Запустите SteamRoute. Для обработки системных ссылок откройте настройку системных ссылок и назначьте SteamRoute для протоколов HTTP и HTTPS в настройках Windows. Для браузерных расширений этот шаг необязателен.
3. Выберите режим перенаправления и воспользуйтесь кнопкой проверки ссылки.
4. Начиная с версии 1.0.2, нажмите кнопку обновления при появлении новой версии. Программа скачает, проверит и заменит EXE, затем перезапустится. Настройки хранятся в `%LOCALAPPDATA%\SteamRoute`. Для обновления с более ранних версий необходимо один раз заменить EXE вручную.

SteamRoute проверяет наличие обновлений при запуске и каждые шесть часов работы, если автоматическая проверка не отключена. Обновления устанавливаются только после нажатия кнопки обновления. Программа проверяет размер и контрольную сумму SHA-256 файла релиза на GitHub и пытается восстановить предыдущий EXE, если новая версия не запускается. Храните приложение в папке, доступной для записи вашему пользователю Windows.

### Системные требования

Windows 10/11 x64 и установленный клиент Steam. EXE не имеет цифровой подписи, поэтому Windows может показать предупреждение SmartScreen. Автоматическая проверка обновлений использует GitHub. Программа не собирает историю посещений и аналитику.

SteamRoute — независимая утилита, не связанная с Valve Corporation.
