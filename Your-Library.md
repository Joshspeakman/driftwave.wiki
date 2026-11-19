The **Library** (Ctrl+1) holds the stations you've added.

![Library](https://raw.githubusercontent.com/Joshspeakman/driftwave/main/images/library-dark.png)

- **Sort** with the menu at the top right: by name, language, country, state, codec, votes or bitrate, in either direction.
- **Play** a station by clicking it and choosing Play. Ctrl+Left and Ctrl+Right step through the library while one is playing.
- **Remove** a station from its details (**Remove from Library**).

Driftwave keeps a copy of each station's details. A station that disappears from radio-browser.info stays in your library, marked *Orphaned station*, and keeps playing for as long as its stream works.

## Add your own stream

Have a stream address that isn't in the directory? Choose **Add Local Station** (Ctrl+N):

1. Give it a name.
2. Paste the stream address. Playlist links (`.pls`, `.m3u`) work too.
3. Optionally, choose a cover image (PNG or JPEG).

![Add Local Station](https://raw.githubusercontent.com/Joshspeakman/driftwave/main/images/add-station.png)

Local stations are marked *Local station*. Change them later with **Edit Station…** in their details.

## Covers

Driftwave shows each station's logo from the directory. When a station has none, it draws a coloured cover with an antenna instead. Local stations can have a cover you choose.

## Import and export

Move your library to another PC, or share it, with a file:

- **Export Stations** (Ctrl+Shift+E) saves your stations, with their custom covers, to `Driftwave Stations.json`.
- **Import Stations** (Ctrl+Shift+I) adds the stations from such a file:
  - stations you already have are skipped;
  - nothing in your library is changed or removed;
  - Driftwave tells you what it added.

The file format is shared with the Mac version of the app this one grew from. A `library.json` from it can be imported too.
