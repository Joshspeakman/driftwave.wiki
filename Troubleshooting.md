## Driftwave doesn't start

- **Check the .NET 10 Desktop Runtime.** Run `winget install Microsoft.DotNet.DesktopRuntime.10`, or see [Install](Install).
- **SmartScreen blocked it.** Choose *More info* > *Run anyway*. Driftwave isn't code-signed yet.

## A station won't play

- **The station may be offline.** The directory lists many stations that come and go; try another.
- **It's an Ogg stream.** Ogg needs the *Web Media Extensions* from the Microsoft Store (they come with Windows 11).
- **It's a local station.** Check the address with **Edit Station…**. It should start with `http://` or `https://`. A link to a `.pls` or `.m3u` playlist works too.
- **Copy the address and test it.** **Copy Stream URL** in the station's details lets you try it in a browser or another player.

## No sound

- **Check the volume and mute** (Ctrl+Alt+M) in the player.
- **Check the audio output** (the button next to the volume) and the Windows volume mixer.

## No song titles

Some stations don't send titles, or send only their own name. Driftwave can only show (and record by) what the station sends.

## Songs aren't recorded

- **Check the recording mode.** Recording only happens when Settings > Recording isn't set to *Record Nothing*.
- **The first song is never recorded**, because it started before you tuned in.
- **HLS and Ogg stations** play but aren't recorded.
- **Very short pieces** below the minimum duration are dropped.

See [Recording](Recording).

## The update failed

The previous version is put back automatically. Try **Check for Updates** again. If it keeps failing, download the zip from [Releases](https://github.com/Joshspeakman/driftwave/releases) and run Install.ps1. Your library and settings are kept.

## Still stuck?

[Open an issue](https://github.com/Joshspeakman/driftwave/issues) with:

- what you did;
- what happened;
- your Driftwave version (Settings > About).
