## What happens at a scheduled run

The app checks whether Scroll Lock, Ctrl, Shift, Alt or either Windows key is down. If any is held, it skips the attempt. Otherwise it asks Windows to accept a batch of four events.

| Event | Key |
| --- | --- |
| 1 | Scroll Lock down |
| 2 | Scroll Lock up |
| 3 | Scroll Lock down |
| 4 | Scroll Lock up |

Two complete taps normally return the toggle to its original state, whether Scroll Lock started on or off. A foreground application can still react to either tap. If a spreadsheet, remote desktop or another application uses Scroll Lock, choose **Stop** or **Exit** before working in it.

## If you see Check Scroll Lock

Windows accepted part of a batch and the app could not finish it. The app tries the remaining events without repeating those already accepted. It makes a limited retry and attempts to release a key left down. Windows can reject the release as well.

1. Leave the app stopped. **Run Once Now** is disabled while the warning is displayed.
2. Release held keys. Check your keyboard's Scroll Lock indicator or open Windows **On-Screen Keyboard** to inspect **ScrLk**. Restore the state you want.
3. Return to an application where Scroll Lock is harmless. Choose **Start** only when you are ready to resume.
4. If the warning returns, choose **Exit**. [Report the sequence](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Troubleshooting) and mention whether the session was local or remote.

An in-app Restart keeps the warning. A completely blocked batch or a skipped attempt leaves Last run unchanged. Successful recovery of the whole sequence counts as a completed run.

## What the app can see

| Area | v2.0.0 behavior |
| --- | --- |
| Keyboard | Checks the listed keys at the time of an attempt. It has no typing history or background keyboard recorder. |
| Windows session | Uses lock, connection and power information to decide when to pause. |
| Appearance | Reads system menu fonts, monitor scaling, high contrast and the Windows app theme preference. |
| Last run | Keeps the most recent complete run time in process memory. It disappears when that process exits. |
| Files and settings | Writes no app log, history, configuration file or automatic startup registration. Shortcuts are user-created. |
| Network and Teams | Makes no app network requests and sends no telemetry. It does not sign in to Teams, access chats or query presence. |
| Test builds | The separate test probe counts simulated batches. Test commands and performance measurements are excluded from the shipping executable. |

Earlier releases before v1.0.2 could leave log files in `%LOCALAPPDATA%\TeamsAlwaysGreen\Logs`. Updating does not remove old files. The current app has no log viewer or log export.

These statements describe the app's own behavior. Windows, security software and organization-managed devices may maintain their own records. Follow the policies for your device. For implementation details, see the [keyboard code](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/native/tray.h) and [Windows integration](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/native/main.cpp).
