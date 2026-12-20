## From launch to the first run

The [Windows entry point](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/native/main.cpp) creates a session-local single-instance mutex. A second ordinary launch exits before creating tray resources. A requested restart uses a separate handoff between the original and replacement processes.

The app prepares its status icons, creates a hidden window, queries session state and checks the timers needed for operation. It registers a notification icon with Windows Explorer. The window receives menu actions, timers, lock and connection changes, power events and Explorer's notification-area rebuild message. Normal operation waits in the Windows message loop.

### Where to look in the source

| File | Responsibilities |
| --- | --- |
| [native/main.cpp](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/native/main.cpp) | Entry point, icon rendering, single instance, Windows messages, session state, timer dispatch, restart and tray recovery. |
| [native/tray.h](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/native/tray.h) | Schedule state, keyboard submission and recovery, resource owners, shared menu declarations and test-only commands. |
| [native/menu.cpp](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/native/menu.cpp) | Tray popup, labels, accessible names, colors, DPI scaling, countdown updates and resource cleanup. |
| [native/app.rc.in](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/native/app.rc.in) and [manifest](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/native/app.manifest) | Embedded version, icon and license, current-user execution level and monitor awareness. |
| [tests/native/tests.cpp](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/tests/native/tests.cpp) and [cadence.h](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/tests/native/cadence.h) | Isolated probe control, fault scenarios, resource sampling and timing checks. |
| [CMakeLists.txt](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/CMakeLists.txt) | Build targets, static runtime linkage, version selection, tests, staging and ZIP creation. |

## Which timers run

| Timer | Interval | When active |
| --- | --- | --- |
| Automatic run | Normally 60 seconds | Running and available. The timer is checked during initialization and suspended during transfer or tray loss. |
| Countdown display | 1 second | The menu is open and the schedule is active. Closing the menu releases the timer. |
| Session retry | 5 seconds | Session registration or querying failed, the schedule is enabled and Windows is awake. |
| Restart progress | 50 milliseconds | A replacement is pending. The original allows up to 15 seconds. |
| Tray recovery | 1 second | Re-registering failed. The app limits retries and closes on exhaustion. |

The schedule keeps an elapsed-time deadline. An early timer message uses the remaining delay. A stale message cannot trigger a tap while the tray is unavailable. Duplicate session events avoid moving the deadline. Recovery uses a future deadline when possible and renews an expired one.

## Restart handoff

The original creates readiness, approval and cancellation events for one replacement. The two processes retain handles to the same single-instance object during the transfer. Only the tray owner can register its icon.

1. The replacement loads resources and checks its timer before signalling readiness. It continues processing window messages while it waits.
2. When the menu closes, the original removes its icon, releases tray ownership, suspends the scheduled timer and approves the transfer.
3. The replacement obtains ownership, registers the icon and signals readiness a second time.
4. The original approves completion and exits. The replacement checks registration again because Explorer could have rebuilt the notification area during the wait.

On cancellation the original signals the replacement, re-enables Restart and, if necessary, restores the tray. The existing session and keyboard state still apply. The desktop test deliberately removes the probe's icon between the two approvals and checks recovery with Windows.

## Menu and input paths

- The tray builds both colored icons from one base drawing. The popup creates its menu and fonts when opened, shares label text with Microsoft Active Accessibility and releases menu resources when closed. A normal countdown tick redraws the Next run row when possible.
- Automatic and manual requests use the same keyboard path. The input routine skips held keys and retries only the portion of the batch that Windows has not accepted. An incomplete recovery disables further attempts until acknowledgment.
- The isolated probe is built with `TAG_TEST`. Its input function simulates Windows accepting all, some or none of a batch. Production builds exclude the probe interface and timing measurements.

[User-visible timing rules](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Timing-and-sessions) · [Build and test instructions](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Building-and-testing)
