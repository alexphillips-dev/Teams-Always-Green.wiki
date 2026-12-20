Right-click the icon in the Windows notification area near the clock. If it is hidden, open the overflow menu first. You can also focus the notification area with **Win + B**, select the icon with the arrow keys and press **Enter**.

## Read the status

| What you see | Meaning |
| --- | --- |
| Green dot, **Status: Running** | Automatic tapping is enabled. Check **Next run** to see whether the session is available. |
| Red dot, **Status: Stopped** | Automatic tapping is off. A keyboard warning may require attention. |
| **Next run: 42s** | About 42 seconds remain. The visible countdown updates once per second while the menu is open. |
| **Next run: now** | The deadline has arrived. Windows still needs to dispatch the timer. |
| **Next run: paused** | The schedule is enabled and waiting for a usable session. |
| **Next run: stopped** | No automatic run is scheduled. |
| **Next run: scheduled** | Windows could not start the display timer. The automatic timer is separate. Close and reopen the menu to retry the countdown. |
| **Check Scroll Lock** | Windows accepted only part of a sequence and recovery did not complete. [Check the keyboard state](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Keyboard-and-privacy) before restarting the schedule. |
| **Last run: never** | This process has not completed a sequence yet. A successful Restart clears the previous time. |
| **Last run** with a time | Windows accepted a complete sequence at that local time, including any successful recovery. |
| **Last run: unavailable** | The app has a completion time but could not format it for display. |

The text labels also identify the status if you cannot distinguish the colors. The menu uses system fonts and scaling, supports high contrast and provides accessible names for its items.

## Choose an action

| Command | What happens next |
| --- | --- |
| **Stop** | Cancels automatic runs. The icon stays in the tray and Last run stays in memory. |
| **Start** | Enables automatic taps. In an active session the first one is a minute away. Start also acknowledges a keyboard warning. |
| **Run Once Now** | Attempts one pair of Scroll Lock taps. If running, it resets the interval. If stopped, it leaves the app stopped. Unavailable sessions, held keys or blocked input can prevent a successful run. |
| **Restart** | Replaces the current process and keeps the running or stopped choice. A successful restart clears Last run. Any keyboard warning carries over. |
| **Exit** | Removes the tray icon and closes the process. The next ordinary launch starts Running. |

## Three common tasks

**Take a break.** Choose **Stop**. If you want to try a single run later without resuming automatic taps, use **Run Once Now** in a foreground application where Scroll Lock is harmless. Check that Status still says Stopped.

**Check the minute timer.** Open the menu and note Next run. Close it, wait a few seconds and reopen it. The remaining time should have decreased. Closing the menu stops only the visible countdown.

**Restart without resuming.** Choose **Stop** and then **Restart**. Let the menu close while the replacement initializes. Reopen it and look for **Stopped** and **Last run: never**. For a failed restart, see [Timing and sessions](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Timing-and-sessions).

There is no interval editor or persistent settings dialog in v2.0.0. [Troubleshooting](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Troubleshooting) covers missing icons and unexpected states.
