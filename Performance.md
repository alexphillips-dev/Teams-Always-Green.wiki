## What changed in the native app

The native version loads its own Windows tray executable and embeds the C++ runtime and icon. That removes the PowerShell host and runtime script compilation from ordinary startup. The normal interval is still 60 seconds. The one-second display timer is used only while an active countdown is visible.

## Windows x64 measurements

These are observations from local Windows tests with simulated input. Startup measures how long the test app takes to become responsive. The release candidate had the same source tree as [v2.0.0](https://github.com/alexphillips-dev/Teams-Always-Green/tree/v2.0.0).

| Measure | v1.0.4 script baseline | Initial native build | v2.0.0 release candidate |
| --- | ---: | ---: | ---: |
| Successful launches and exits | 10 of 10 | 100 of 100 | 100 of 100 |
| Median startup | 1,007 ms | 66.91 ms | 32.73 ms |
| Batches in 125 seconds | 2 | 2 | 2 |
| Private memory at end | 92.46 MiB | 1.55 MiB | 1.566 MiB |
| Peak sampled working set | 120.38 MiB | 11.90 MiB | 11.895 MiB |
| Process handles at end | 675 | 147 | 147 |
| GDI objects | 23 | 10 | 10 |
| USER objects | 18 | 6 | 6 |
| CPU time measured during normal run | 0 ms | 0 ms | 0 ms |
| Batches while stopped for 75 seconds | 0 | 0 | 0 |

The release candidate's 100 launches ranged from 30.75 to 41.77 ms with a 95th percentile of 40.06 ms. The 125-second run reported no misses and no measurable delay against its deadlines. The native release EXE is 157,696 bytes (154 KiB). The ZIP is 77,593 bytes.

### Stress test

The 180-second release-candidate stress run completed 11,681 simulated batches, including warmup. CPU time increased by 203.125 ms over the measured window, about 0.113% of one logical processor. Private memory went from 1.641 to 1.551 MiB. Sampled handles stayed at 147, GDI objects at 10 and USER objects at 6.

### Reading the results

Private memory measures committed private bytes. The working set also includes shared resident pages. A zero CPU reading means the counters showed no measurable increase in the observation window. Peaks between five-second samples can be missed. The PowerShell results include the script test fixture and exclude the VBS launcher. The native tool uses a separate sampling process with a different startup endpoint. Treat comparisons as a guide. Your system may produce different results.

[Script methods and 32-bit results](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/legacy/v1.0.4/tests/performance/README.md) · [Initial native results and methods](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/tests/native/README.md)

## Run the native benchmark

After [building with tests enabled](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Building-and-testing), keep Windows awake and unlocked. Close any other test probe. Let the test menu stay closed.

```powershell
$bin = (Resolve-Path 'build/native/Release').Path
& "$bin\tag_tests.exe" "$bin\tag_probe.exe" 125
```

1. The driver launches and closes 100 isolated processes.
2. It measures normal scheduling for the specified number of seconds. The default example uses 125 seconds to cover two runs.
3. It stops the schedule for 75 seconds and checks for zero submissions.
4. It exercises a 10 ms test timer for 180 seconds. This interval belongs to the probe only.

Each timed phase includes a separate three-second warmup before sampling. Batch counts include warmup. The driver prints results to the console. It measures CPU as a fraction of one logical processor and tracks private bytes, working set, handles, GDI and USER objects.

The final argument accepts 65 through 604800 seconds and controls only the normal running phase. For a dedicated 72-hour trial, use `259200` and allow time for the other phases. The unit suite simulates 72 hours of timing. A simulation cannot establish 72 hours of uninterrupted desktop operation or confirm Teams presence.
