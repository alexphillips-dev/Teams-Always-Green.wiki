## Start with what you can see

Right-click the tray icon and check **Status**, **Next run** and **Last run** together. These are local indicators. If an application reacts unexpectedly to Scroll Lock, choose **Stop** or **Exit** before investigating.

| Symptom | What to check |
| --- | --- |
| I see source files but no EXE | Download the [Windows x64 release ZIP](https://github.com/alexphillips-dev/Teams-Always-Green/releases/download/v2.0.0/Teams-Always-Green-v2.0.0-windows-x64.zip) from Assets and extract it. |
| A console or script prompt appears | Check the shortcut target. The v2.0.0 app launches directly from **Teams Always Green.exe**. A VBS or PS1 path belongs to v1.x. |
| I opened the EXE but nothing appeared | Look in the hidden-icons menu beside the clock. The app has no main window. A second launch exits if another copy already owns this session. |
| The old version keeps starting | Exit the existing tray app. Check **Win + R → shell:startup** for a shortcut to the old VBS file. Replace it with a shortcut to the extracted EXE. |
| Windows blocks the app | Check that you are using the x64 ZIP from the official release. [Verify the checksum](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Installation-and-upgrades). The EXE is unsigned. Respect device policy and contact your administrator if software approval is required. |
| The dot is green but the timer is paused | A lock, disconnect, suspend or unknown session state can pause automatic taps. Reconnect and unlock. Allow time for session recovery, then a fresh minute. |
| The countdown says **scheduled** | The countdown display could not start. Close and reopen the menu. The automatic timer runs separately. |
| The countdown restarts after a manual run | **Run Once Now** starts a new interval while running. **Stop** first if you want only one attempt. |
| **Last run** stays at **never** | Allow a full minute in an available session. Release Scroll Lock and modifier keys. Check for **paused**, **stopped** or the keyboard warning. Windows may block input. |
| **Run Once Now** is disabled | Check for **Check Scroll Lock**. [Inspect the key state](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Keyboard-and-privacy) before selecting **Start**. |
| **Restart** is unavailable | A replacement is pending. Close the menu so the transfer can finish. The original process waits up to 15 seconds. |
| The icon vanished after Explorer restarted | Check the hidden-icons area and allow the app to retry. If recovery fails and the app closes, relaunch it once the taskbar is working. |
| The app is running but Teams is Away | The app records only local input accepted by Windows. It has no Teams account access. Teams manages its own presence. |

## A short local check

Use an unlocked desktop and a foreground application where Scroll Lock will have no unwanted effect.

1. Launch one copy. Open the tray menu and confirm **Running** with a countdown.
2. Choose **Stop**, wait a few seconds and confirm **Next run: stopped**.
3. With all modifiers released, choose **Run Once Now**. If Windows accepts the sequence, Last run updates and Status stays Stopped.
4. Choose **Restart** and close the menu. Confirm the replacement is still Stopped and Last run is **never**.
5. Choose **Start** and allow a full minute. Check Last run again. Choose **Exit** when done.

If a keyboard warning appears, stop this check and inspect Scroll Lock. For checks without real keyboard events, contributors can use the [isolated test probe](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Building-and-testing).

## Ask for help

[Report a bug](https://github.com/alexphillips-dev/Teams-Always-Green/issues/new?template=bug_report.yml) · [Ask a support question](https://github.com/alexphillips-dev/Teams-Always-Green/issues/new?template=support_question.yml) · [Suggest a feature](https://github.com/alexphillips-dev/Teams-Always-Green/issues/new?template=feature_request.yml)

Search [existing issues](https://github.com/alexphillips-dev/Teams-Always-Green/issues) first. Include only the details relevant to the failure. This template is safe to fill in without attaching diagnostic files.

```text
App version from Properties > Details
Windows version and system type
Launch method (EXE, Startup shortcut or legacy script)
Local or remote session
Steps to reproduce
Expected result
Observed result and exact tray labels
Whether lock, sleep, reconnect, Restart or an Explorer restart came first
How often it happens
```

There are no v2.0.0 application logs to collect. Omit account names, private chats, organization details and personal paths. Crop screenshots to the relevant tray menu or error message before posting.
