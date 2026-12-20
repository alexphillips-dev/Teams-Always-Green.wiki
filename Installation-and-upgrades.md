## Choose the right download

**[Windows x64 ZIP for v2.0.0](https://github.com/alexphillips-dev/Teams-Always-Green/releases/download/v2.0.0/Teams-Always-Green-v2.0.0-windows-x64.zip)** · [Matching SHA-256 file](https://github.com/alexphillips-dev/Teams-Always-Green/releases/download/v2.0.0/Teams-Always-Green-v2.0.0-windows-x64.zip.sha256) · [All releases](https://github.com/alexphillips-dev/Teams-Always-Green/releases)

Teams Always Green 2.0.0 targets Windows 10 version 1607 or later and Windows 11 on x64. Check **Settings → System → About → System type** if you are unsure. The project publishes an x64 executable. There is no separate x86 or ARM64 package.

| Download | Purpose |
| --- | --- |
| `Teams-Always-Green-v2.0.0-windows-x64.zip` | The portable app and `LICENSE`. Choose this to run the app. |
| `Teams-Always-Green-v2.0.0-windows-x64.zip.sha256` | A text file containing the expected ZIP checksum. |
| GitHub source archives | Source for compiling the app. For the test suite and legacy comparison, use a Git checkout. |
| Windows x64 workflow artifact | A build of the selected commit. Check the branch and revision before using a development build. |

## Verify the download

Save both release files in the same folder. Open PowerShell in that folder and run the following optional check before extracting.

```powershell
$zip = 'Teams-Always-Green-v2.0.0-windows-x64.zip'
$expected = ((Get-Content -LiteralPath "$zip.sha256" -Raw).Trim() -split '\s+')[0]
$actual = (Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash
if ($actual -ne $expected) { throw 'Checksum mismatch. Do not launch this copy.' }
'ZIP checksum matches'
```

The v2.0.0 release ZIP has SHA-256 `61b0486748415a93b879d543c7aaed41a481b9e5f6ee32fc0737cc6148b17f87`. This is the digest of the downloaded ZIP, before extraction.

The v2.0.0 executable is unsigned. A match confirms the bytes agree with the published checksum. It does not authenticate the publisher. If they differ, download both files again from the [same release](https://github.com/alexphillips-dev/Teams-Always-Green/releases/tag/v2.0.0). Follow your organization's software policies if Windows blocks the file.

## Install or upgrade

1. Right-click the existing tray icon and choose **Exit**. **Stop** leaves the process running. An old process can prevent the new version from opening.
2. Use **Extract All** on the ZIP. Pick a folder you plan to keep, especially if you will create a shortcut.
3. Double-click **Teams Always Green.exe**. Look near the clock, including inside the hidden-icons menu. There is no main window or setup wizard.
4. Right-click the icon. A fresh launch shows **Running**, a countdown and **Last run: never** in an available session.
5. To check the installed version, right-click the EXE in File Explorer and select **Properties → Details**. Product version is **2.0.0** and file version is **2.0.0.0**.

The icon and C++ runtime are built in. PowerShell is optional for the checksum check. The app itself needs no PowerShell, VBScript, .NET, separate runtime installer or elevation. Keep the MIT license with any redistributed copy.

### Moving from v1.x

The old launcher was **Teams Always Green.VBS**. The native version runs directly from its EXE. You can leave the old folder intact until you confirm the upgrade. There are no app settings to import. Update shortcuts before deleting the old files. If you need to return to the [v1.0.2 release](https://github.com/alexphillips-dev/Teams-Always-Green/releases/tag/v1.0.2), exit v2.0.0 first and use the complete old package.

## Optional launch at sign-in

1. Press **Win + R**, type `shell:startup` and press **Enter**.
2. Check for an old Teams Always Green shortcut. Remove or replace only that shortcut.
3. Create a shortcut in this folder pointing to the extracted EXE. Keep the actual EXE in its permanent location.
4. At your next sign-in, check that the tray icon appears. If you move the EXE later, update the shortcut target.

The app does not set up automatic startup. A fresh launch starts Running even if you chose **Stop** before exiting. The in-app **Restart** command preserves Stop.

## Update or uninstall

Check [Releases](https://github.com/alexphillips-dev/Teams-Always-Green/releases/latest) for updates. Exit the app before replacing the files. To uninstall, choose **Exit**, remove any shortcuts you created and delete the extracted app files. The ZIP and checksum can also be removed. No uninstaller runs.

[Read the tray menu](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Tray-controls) · [Resolve startup problems](https://github.com/alexphillips-dev/Teams-Always-Green/wiki/Troubleshooting)
