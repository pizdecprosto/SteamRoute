# SteamRoute 2.0

[English](#steamroute-20) · [Русский](#русский) · [Download for Windows x64](https://github.com/pizdecprosto/SteamRoute/releases/latest)

Open Steam links from Discord, Telegram and other apps in the desktop client. Choose which Steam pages stay in your browser. Other websites go to the browser you select.

<img src="docs/home.png" width="49%" alt="SteamRoute routing modes"> <img src="docs/rules.png" width="49%" alt="Only selected pages">

## Getting started

1. Save the single EXE in a permanent folder you can write to. Run it and choose your everyday browser.
2. Follow the guide to select **SteamRoute** for **HTTP** and **HTTPS** in Windows Settings.
3. Test the link to the **viois** Steam profile and tell the guide where it opened. Reopen the guide anytime from **Settings → Setup guide**.

## How links open

- **Home** lets you open Steam links in Steam, always use the browser or hold a key of your choice. Some apps handle shortcuts themselves.
- **Rules** offers two independently saved lists. Exceptions stay in the browser. Only selected limits Steam to the categories you pick. Choose one or more of 21 categories with **+ Add pages**. Rules never override browser-only mode or the key requirement. Unmarked sharedfiles links count as Workshop.
- **History** is off by default. Enable it to search recent Steam links, delete entries or keep them for 7, 30 or 90 days. Sensitive pages such as trades are excluded. Optional previews request public page data from Steam for new eligible entries.
- **Settings** includes four languages (English, Russian, Ukrainian and Polish), two themes, seven accent colors, Windows startup and update checks. Closing the window keeps SteamRoute in the tray.

Browser extensions have separate settings. They offer an **Open in Steam** button on supported pages. Manual setup for Chrome and Firefox is available in Settings. Permanent installation in standard Firefox requires a signed extension.

## Updates and local data

Version 1.0.2 and later can update in place. Choose **Update** to download, verify the size and SHA-256 against the GitHub release, replace the EXE and restart. Earlier versions need one manual replacement. Automatic checks run at launch and every six hours unless disabled.

Settings and optional history are stored in `%LOCALAPPDATA%\SteamRoute` as `settings.ini` and `history.db`. Before removing SteamRoute, restore your browser for HTTP and HTTPS.

Windows 10/11 x64 and the Steam desktop client are required. The EXE is unsigned and may trigger SmartScreen. SteamRoute is independent of Valve Corporation.

[Support](mailto:steamroute.support@gmail.com) · [Release history](https://github.com/pizdecprosto/SteamRoute/releases)

---

## Русский

[**Скачать для Windows x64**](https://github.com/pizdecprosto/SteamRoute/releases/latest)

SteamRoute открывает ссылки Steam из Discord, Telegram и других приложений в клиенте Steam. Вы выбираете, какие страницы Steam оставить в браузере. Остальные сайты открываются в выбранном браузере.

<img src="docs/setup.png" width="49%" alt="Выбор браузера"> <img src="docs/settings.png" width="49%" alt="Настройки SteamRoute">

### Первый запуск

1. Сохраните EXE в постоянной папке, куда у вас есть доступ на запись. Запустите программу и выберите привычный браузер.
2. По инструкции в приложении назначьте **SteamRoute** для **HTTP** и **HTTPS** в параметрах Windows.
3. Проверьте ссылку на профиль **viois** и укажите, где она открылась. Повторить настройку можно в разделе **Настройки → Инструкция**.

### Управление ссылками

- **Главная** позволяет открывать ссылки Steam всегда в клиенте, всегда в браузере или в клиенте при зажатой клавише. Клавишу можно выбрать. Некоторые программы перехватывают сочетания клавиш.
- **Правила** сохраняют два списка независимо. «Исключения» оставляют отмеченные страницы в браузере. «Только выбранные» разрешает открывать в Steam лишь отмеченные категории. Нажмите плюс, выберите одну или несколько категорий из 21 и подтвердите выбор. Основной режим и требование зажать клавишу сохраняются. Ссылки sharedfiles без уточнения типа относятся к мастерской.
- **История** по умолчанию отключена. Доступны поиск, удаление записей и срок хранения 7, 30 или 90 дней. Страницы обмена и другие приватные разделы исключены. Если отдельно включить предпросмотр, программа будет запрашивать у Steam данные общедоступных страниц для новых подходящих записей.
- **Настройки** позволяют выбрать русский, английский, украинский или польский язык, светлую или тёмную тему и один из семи акцентных цветов. Здесь же можно включить автозапуск и проверить обновления. При закрытии окна программа остаётся в трее.

Внутри браузера расширение предлагает открыть поддерживаемую страницу в Steam. У расширений свои настройки. Инструкции по ручной установке для Chrome и Firefox доступны в приложении. Для постоянной установки в обычном Firefox нужна подпись Mozilla.

### Обновления и локальные данные

Начиная с 1.0.2 нажмите **Обновить**. Программа скачает файл, сверит размер и SHA-256 с данными релиза GitHub, заменит EXE и перезапустится. В более ранних версиях один раз замените EXE вручную. Автоматическую проверку при запуске и каждые шесть часов можно отключить.

Настройки и история хранятся в `%LOCALAPPDATA%\SteamRoute` в файлах `settings.ini` и `history.db`. Перед удалением программы верните браузер для HTTP и HTTPS.

Для работы нужны Windows 10/11 x64 и клиент Steam. У EXE нет цифровой подписи, поэтому возможно предупреждение SmartScreen. SteamRoute — независимая утилита, не связанная с Valve Corporation.

[Поддержка](mailto:steamroute.support@gmail.com) · [История версий](https://github.com/pizdecprosto/SteamRoute/releases)
