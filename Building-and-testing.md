## Build the tagged version

Use Windows x64, Git, Visual Studio 2022 or newer with the MSVC x64 C++ build tools and Windows SDK, and CMake 3.24 or newer with a generator for your Visual Studio version. The project uses C++20 and the Windows resource compiler.

Use a Git checkout for the full suite. The repository marks `tests` and `legacy` for exclusion from source archives. GitHub's portable release ZIP contains the application and license only.

```powershell
git clone --branch v2.0.0 https://github.com/alexphillips-dev/Teams-Always-Green.git
Set-Location Teams-Always-Green
cmake -S . -B build/native -A x64 -DBUILD_TESTING=ON
cmake --build build/native --config Release --parallel
ctest --test-dir build/native -C Release --output-on-failure
```

The tag gives you the release snapshot. For ongoing development, switch to `dev` and use a separate working branch for changes. To build only the app, use a fresh build directory and omit `-DBUILD_TESTING=ON`.

### Identify the binaries

| File in `build/native/Release` | Role |
| --- | --- |
| `Teams Always Green.exe` | Production app. Sends real keyboard input. |
| `tag_probe.exe` | Isolated tray app with simulated keyboard submissions, a separate window class and a separate instance name. |
| `tag_tests.exe` | Test driver for unit tests, desktop checks and optional resource measurements. |

Only the production executable ships. Keep the desktop unlocked with Explorer running for interactive tests. Let the suite open and close its own menus. Run one copy at a time.

## What each test checks

| CTest name | Coverage |
| --- | --- |
| `unit` | Deadlines, held keys, both original toggle states, partial submissions, interrupted recovery, delivery counts and simulated long-term timer drift. |
| `architecture` | Confirms the Windows binary has the AMD64 machine type. |
| `reject_x86` | Runs the same check against a known 32-bit Windows executable when available. Rejection is the expected result. |
| `desktop` | Exercises the isolated tray, real menus and accessibility names, session and power notifications, timer failures, restart cancellation and tray registration loss. |

On a noninteractive runner use the same selection as the [Windows x64 workflow](https://github.com/alexphillips-dev/Teams-Always-Green/actions/workflows/native.yml).

```powershell
ctest --test-dir build/native -C Release -E '^desktop$' --output-on-failure
```

The workflow builds on Windows, runs these checks, stages the portable files and uploads **Teams-Always-Green-windows-x64**. A successful run covers the selected revision. It does not run the desktop suite or publish a GitHub release.

### Repeat or isolate a desktop failure

```powershell
ctest --test-dir build/native -C Release -R '^desktop$' -V
ctest --test-dir build/native -C Release --repeat until-fail:3 --output-on-failure
```

If the driver reports that a probe is already running, let the existing run finish. Confirm the session is unlocked and the notification area is available. For the optional 100-launch and timed trials, see [Performance](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Performance).

## Stage a portable package

```powershell
cmake --install build/native --config Release --prefix dist
cpack --config build/native/CPackConfig.cmake -C Release -B build/packages
Get-ChildItem dist, build/packages
```

The install step stages the executable and `LICENSE` in `dist`. CPack independently stages the package and writes the ZIP and SHA-256 file under `build/packages`. Both paths run the [architecture check](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/cmake/VerifyX64.cmake). The [VERSION file](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/VERSION) supplies the product version used by CMake and the EXE resources.

A local rebuild can differ in bytes from the published package. Verify the published ZIP against its own companion checksum. For a local build, check the digest generated for that local ZIP.

## Before shipping a change

- Confirm the release commit, EXE product version, x64 architecture and package filenames agree. Confirm that the ZIP contains only the executable and license.
- Run unit and desktop tests. Exercise the extracted production app's tray menu, duplicate launch, stopped restart and clean exit.
- On an appropriate test machine check physical Scroll Lock behavior, apps that consume the key, real sleep and lock, remote reconnect, Explorer restart, display scaling, light and dark themes and high contrast. Treat Teams presence as a separate observation.
- Check the release notes against the last published tag. Verify the uploaded ZIP and checksum by downloading both again.

[Native test guide](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/tests/native/README.md) · [Build definition](https://github.com/alexphillips-dev/Teams-Always-Green/blob/v2.0.0/CMakeLists.txt) · [Code walkthrough](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/How-the-app-works)
