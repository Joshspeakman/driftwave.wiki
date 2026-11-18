## Requirements

- Windows 10 or 11, x64
- The .NET 10 Desktop Runtime: `winget install Microsoft.DotNet.DesktopRuntime.10`
- Ogg stations need the *Web Media Extensions*, which come with Windows 11.

## Steps

1. Download `Driftwave-…-win-x64.zip` from [Releases](https://github.com/Joshspeakman/driftwave/releases). Nightly builds are marked *Pre-release*.
2. Unzip it.
3. Right-click **Install.ps1** and choose **Run with PowerShell**. No admin rights are needed.
4. Start **Driftwave** from the Start menu.

Driftwave installs to `%LOCALAPPDATA%\Programs\Driftwave`, or `Driftwave Nightly` for nightly builds. The two can be installed side by side.

The builds aren't code-signed yet, so SmartScreen may ask before running them.

## Uninstall

Use Settings > Apps > Driftwave > Uninstall. Your library and settings in `%APPDATA%\Driftwave` are kept.

## Where things are

| | |
|---|---|
| Library, covers, settings, themes | `%APPDATA%\Driftwave` |
| Saved songs (default) | `Music\Driftwave` |
| Caches and update downloads | `%LOCALAPPDATA%\Driftwave` |
