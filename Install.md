## What you need

- Windows 10 or 11, 64-bit (x64).
- The **.NET 10 Desktop Runtime**. If you don't have it, open Terminal or PowerShell and run:
  ```
  winget install Microsoft.DotNet.DesktopRuntime.10
  ```
  Or download it from [dotnet.microsoft.com](https://dotnet.microsoft.com/download/dotnet/10.0).
- To play Ogg stations: the **Web Media Extensions**. These come with Windows 11 and are free in the Microsoft Store.

## Install

1. Open [Releases](https://github.com/Joshspeakman/driftwave/releases) and download the zip:
   - `Driftwave-<version>-win-x64.zip` is the main release (Beta 1 for now);
   - `Driftwave-Nightly-<version>-win-x64.zip` is the latest nightly build.
2. Right-click the zip, choose **Extract All…**, then open the extracted folder.
3. Right-click **Install.ps1** and choose **Run with PowerShell**. No admin rights are needed.
4. Start **Driftwave** from the Start menu.

Driftwave installs for your account only:

- the program goes in `%LOCALAPPDATA%\Programs\Driftwave` (or `Driftwave Nightly`);
- there's a Start menu shortcut;
- there's an entry in Settings > Apps.

Driftwave and Driftwave Nightly install side by side. After the first install, new versions come through [Updates](Updates); you don't download zips again.

### "Windows protected your PC"

Driftwave isn't code-signed yet, so SmartScreen may warn you the first time:

1. Choose **More info**.
2. Choose **Run anyway**.

Each release on GitHub has a `.sha256` file next to the zip. If you want to check your download yourself, run this in PowerShell and compare the result with that file:

```
Get-FileHash .\Driftwave-<version>-win-x64.zip
```

### Script blocked?

If PowerShell refuses to run Install.ps1, open PowerShell in the extracted folder and run:

```
powershell -ExecutionPolicy Bypass -File .\Install.ps1
```

## Uninstall

Go to **Settings > Apps > Installed apps > Driftwave > Uninstall**. Your library, settings, themes and saved songs are kept, in case you come back. To remove those too, delete:

- `%APPDATA%\Driftwave`
- `%LOCALAPPDATA%\Driftwave`
- `Music\Driftwave`

## Where things are

| | |
|---|---|
| Library, covers, settings, your themes | `%APPDATA%\Driftwave` |
| Saved songs (default) | `Music\Driftwave` (change it in Settings > Recording) |
| Station logos cache, recordings in progress, update downloads | `%LOCALAPPDATA%\Driftwave` |
