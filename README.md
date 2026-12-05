# Taskpin

A lightweight to-do list for Windows that organizes tasks under headings and keeps due dates, reminders and Outlook mail in one place.

목차와 하위 항목으로 정리하고, 기한과 Outlook 메일까지 한곳에서 챙기는 Windows용 할 일 메모예요.

![Taskpin](screenshot.png)

## Download / 받기

- **Microsoft Store** (recommended, automatic updates): <Store 링크를 여기에>
- **Portable zip** (no installation, lets you replace the Qt libraries): see [Releases](../../releases)

## Features / 기능

- Headings and nested subtasks, start / due / done dates, reminders
- Date calculator that skips weekends and public holidays (KR, AU, NZ, SG, US)
- Shortcuts to Outlook mail, folders, files and web pages; new mail badge for pinned threads (classic Outlook)
- Board windows, Outlook calendar, backup and undo, light and dark themes
- English and Korean interface

## Privacy / 개인정보

Taskpin stores everything on your PC and does not collect or send personal data. See [PRIVACY.md](PRIVACY.md).

## Open-source licenses (LGPL) / 오픈소스 라이선스

Taskpin uses **Qt for Python (PySide6)** and the **Qt** libraries, licensed under the **GNU LGPL v3**. Taskpin does not modify them.

To let you exercise your rights under the LGPL, each release on the [Releases](../../releases) page includes:

| File | What it is |
|---|---|
| `Taskpin-<version>-portable-win64.zip` | Portable edition. The Qt and PySide6 libraries are separate files in `Taskpin\_internal\PySide6\` and can be replaced with your own builds. |
| `pyside-setup-everywhere-src-<version>.tar.xz` | Complete source code of the PySide6 version used |
| `qt-everywhere-src-<version>.tar.xz` | Complete source code of the Qt version used |

License texts (LGPL v3, GPL v3 and other third-party notices) are included in the app under **Settings > Open-source licenses**.

Qt is a registered trademark of The Qt Company Ltd.

## Support / 문의

Please open an [issue](../../issues). If the app showed an error message, attach the file it mentions.
