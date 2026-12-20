## When the next attempt happens

The normal interval is **60 seconds**. The app uses elapsed time for scheduling and local clock time for **Last run**. Windows can deliver a timer late. After an attempt, the app schedules the next interval instead of sending a burst to make up for delays.

| Event | Result |
| --- | --- |
| Fresh launch or **Start** in an available session | The next automatic attempt is due in 60 seconds. |
| **Run Once Now** while running and available | One attempt now and a new minute until the next automatic attempt. |
| **Run Once Now** while stopped | One attempt if available. The automatic timer stays off. |
| Modifier or Scroll Lock held at the deadline | The attempt is skipped. Last run stays unchanged. |
| **Stop** | Cancels the automatic deadline. Unlocking, reconnecting or waking leaves it stopped. |
| Lock, remote or console disconnect, or suspend | Automatic taps pause. Manual taps also wait for an available session. |
| Final blocking condition clears | A running app starts a fresh 60-second interval. |
| Duplicate unlock, resume or reconnect | The existing deadline stays in place if the session remained available. |
| Session status is unknown | The app pauses. If notification registration or querying failed, a running, awake app retries every five seconds. |

### Example with overlapping events

Suppose **Next run** shows 12 seconds when you lock Windows. The computer then sleeps. Waking it leaves the lock in place, so no tap is due. Unlocking with a connected session starts a fresh minute. A second unlock notification three seconds later leaves about 57 seconds, even if the original deadline has already passed.

The five-second retry is a fallback. It stops when session notifications and queries are healthy, when the app is stopped or while the machine sleeps. If notification tracking is unavailable, a manual request checks session state again before attempting input.

## What Restart does

1. The original process keeps its tray icon while the replacement prepares its window, icons and timers. The Restart command is disabled while another restart is pending.
2. If the menu is open, the transfer waits for it to close. A change such as **Stop** during preparation cancels the pending restart.
3. The original gives up the icon and suspends its automatic timer. The replacement registers the icon, completes the handoff and checks registration again. Neither side sends input during the transfer.
4. On success the replacement keeps the running or stopped state, preserves any keyboard warning and clears Last run. A running, available session starts a new minute.

The original waits up to 15 seconds for the replacement. If preparation fails, it stays in control. If the transfer fails later, it tries to restore the icon and reuses a future deadline. An expired deadline starts a new minute after recovery. A session lock or manual Stop still takes precedence.

## If Windows Explorer restarts

The app responds to Windows rebuilding the notification area, including while a replacement is waiting to take over. It suspends taps until Windows confirms the icon is registered. Failed registration triggers one-second retries. If the retries run out or Windows cannot create the retry timer, the app closes. Once Explorer is working again, [relaunch the app if necessary](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Troubleshooting).

[Tray controls](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Tray-controls) · [Native implementation](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/How-the-app-works)
