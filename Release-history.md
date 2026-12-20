## Current stable release

**[Teams Always Green 2.0.0](https://github.com/alexphillips-dev/Teams-Always-Green/releases/tag/v2.0.0)** is the first native Windows x64 release. It combines the work developed since the previous stable release, v1.0.2. Users can [upgrade directly](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Installation-and-upgrades).

[Download the ZIP](https://github.com/alexphillips-dev/Teams-Always-Green/releases/download/v2.0.0/Teams-Always-Green-v2.0.0-windows-x64.zip) · [Full release notes](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/RELEASE_NOTES.md) · [Compare v1.0.2 with v2.0.0](https://github.com/alexphillips-dev/Teams-Always-Green/compare/v1.0.2...v2.0.0) · [Release PR #16](https://github.com/alexphillips-dev/Teams-Always-Green/pull/16)

### What changes for v1.0.2 users

| Area | v2.0.0 |
| --- | --- |
| Launch | Extract the ZIP and open the EXE. Retire the VBS shortcut. The icon, license resource and C++ runtime are embedded. |
| Controls | The tray retains Start, Stop, Run Once Now, Restart and Exit. Text labels, high contrast and accessible menu names complement the status colors. |
| Timing | The interval stays at 60 seconds. Lock, sleep and disconnect pause the schedule. Returning to an available session starts a fresh minute. |
| Keyboard | Two taps are submitted together. Held modifiers skip the attempt. A failed partial sequence stops the schedule and prompts the user to inspect Scroll Lock. |
| Restart | The original process prepares a replacement before yielding the tray. A manual Stop and keyboard warning survive replacement. A failed restart preserves a future deadline. |
| Explorer | Registration is checked during handoff. Input waits for the icon to return. |
| Privacy | The no-logging behavior from v1.0.2 continues. The app stores the last completed run in memory and makes no network requests. |
| Distribution | CMake builds an x64 executable and produces the ZIP and SHA-256 file. Support forms ask for the app version and launch method. |

### Development milestones included in v2.0.0

These milestones were developed on `dev` and shipped together in v2.0.0. There is no intermediate installation step.

| Revision | Work |
| --- | --- |
| [v1.0.3 · 18985d5](https://github.com/alexphillips-dev/Teams-Always-Green/commit/18985d5) | Improved script restart reliability, session awareness, held-key checks and completion tracking. |
| [v1.0.4 · 967d992](https://github.com/alexphillips-dev/Teams-Always-Green/commit/967d992) | Preserved the v1.0.3 runtime and added isolated performance trials for both PowerShell architectures. |
| [00286a0](https://github.com/alexphillips-dev/Teams-Always-Green/commit/00286a0) | Introduced the standalone C++ tray app, native build, packaging and test targets. Retained the script baseline under `legacy/v1.0.4`. |
| [fc15af0](https://github.com/alexphillips-dev/Teams-Always-Green/commit/fc15af0) | Improved restart, partial keyboard input handling and session recovery. |
| [bf394be](https://github.com/alexphillips-dev/Teams-Always-Green/commit/bf394be) | Kept the replacement responsive during open menus, preserved timing and reduced tray overhead. |
| [37443fb](https://github.com/alexphillips-dev/Teams-Always-Green/commit/37443fb) | Covered duplicate session notifications, timer drift, missed runs and x64 package verification. |
| [c94d244](https://github.com/alexphillips-dev/Teams-Always-Green/commit/c94d244) | Shared icon rendering, status text and tray update recovery code. |
| [27414ac](https://github.com/alexphillips-dev/Teams-Always-Green/commit/27414ac) | Rechecked registration during restart, preserved rollback deadlines and added failure scenarios for overlapping events. |
| [172d87c](https://github.com/alexphillips-dev/Teams-Always-Green/commit/172d87c) | Consolidated upgrade steps and the release-wide change history. |

### Earlier published versions

- **[v1.0.2](https://github.com/alexphillips-dev/Teams-Always-Green/releases/tag/v1.0.2)** removed application logging, reduced idle timer updates, skipped duplicate startup work and revised documentation and support forms.
- **[v1.0.1](https://github.com/alexphillips-dev/Teams-Always-Green/releases/tag/v1.0.1)** improved downloaded-script handling, launch errors and compatibility when starting from PowerShell 7.
- **[v1.0.0](https://github.com/alexphillips-dev/Teams-Always-Green/releases/tag/v1.0.0)** introduced the Windows tray menu, VBS launcher, PowerShell runtime and 60-second schedule. Early versions wrote dated logs.

[Performance comparison](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Performance) · [Browse all published releases](https://github.com/alexphillips-dev/Teams-Always-Green/releases)
