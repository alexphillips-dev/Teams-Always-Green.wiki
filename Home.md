# Teams Always Green for Windows

Teams Always Green is a small, portable tray app for hands-off work such as reading or watching a presentation. While running in an available Windows session, it attempts two Scroll Lock taps every 60 seconds. **The green dot describes the app's schedule.** Microsoft Teams determines your presence independently.

[Download v2.0.0 for Windows x64](https://github.com/alexphillips-dev/Teams-Always-Green/releases/download/v2.0.0/Teams-Always-Green-v2.0.0-windows-x64.zip) · [Release details and checksum](https://github.com/alexphillips-dev/Teams-Always-Green/releases/tag/v2.0.0) · [Source code](https://github.com/alexphillips-dev/Teams-Always-Green/tree/v2.0.0)

## First launch

1. Use Windows 10 version 1607 or later, or Windows 11, on x64. Exit any older copy from its tray menu.
2. Extract the ZIP. Open **Teams Always Green.exe**. The app starts running in the notification area by the clock.
3. Right-click the green dot to see the next scheduled run. Choose **Stop** to pause automatic taps or **Exit** to close the app.

If you used the old VBS launcher, [replace your Startup shortcut](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Installation-and-upgrades). An older copy can prevent the new one from opening.

## Find a guide

| I want to… | Where to go |
| --- | --- |
| Check a download, upgrade from v1.x, launch at sign-in or uninstall | [Installation and upgrades](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Installation-and-upgrades) |
| Understand the dot, countdown, Last run or Run Once Now | [Tray controls](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Tray-controls) |
| Understand lock, remote sessions, sleep and restart recovery | [Timing and sessions](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Timing-and-sessions) |
| Check what the app sends, reads or saves | [Keyboard and privacy](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Keyboard-and-privacy) |
| Recover a missing icon or resolve a warning | [Troubleshooting](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Troubleshooting) |
| See what changed since v1.0.2 | [Release history](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Release-history) |
| Compare the script and native versions | [Performance](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Performance) |
| Compile, test or package the app | [Building and testing](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Building-and-testing) |
| Trace the code behind a tray action | [How the app works](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/How-the-app-works) |

## Before you use it

Scroll Lock events can affect the foreground application. If you see **Check Scroll Lock**, inspect the key state before choosing **Start**. Use the app only where permitted. It does not connect to Teams, read messages or verify a presence change.

[Report a problem or ask a question](https://github.com/alexphillips-dev/Teams-Always-Green/issues/new/choose) · [MIT license](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/LICENSE)
