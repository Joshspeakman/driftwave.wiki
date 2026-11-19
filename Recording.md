Driftwave can save each song a station plays as its own file:

- **MP3 stations** give `.mp3` files with a title and artist tag.
- **AAC stations** give `.m4a` files.

Recording copies the station's audio exactly, without re-encoding, so the saved song sounds just like the stream. Driftwave splits songs where the station's song title changes.

## Choose how it records

**Settings > Recording** offers three modes:

| Mode | What happens |
|---|---|
| **Save All Tracks** | Every complete song is saved to your track folder automatically |
| **Decide for Each Track** (default) | Songs are recorded temporarily, and you choose which to keep |
| **Record Nothing** | Stations just play |

With **Decide for Each Track**, each song in the player's played list has a **Save** button. Click a song for its details. While it's still recording, you can tick **Save this track when recording is complete**.

## What gets recorded

- **Only whole songs.** The song that's playing when you tune in started before you arrived, so it shows *Not Recorded*. Recording starts with the next song.
- **Minimum duration** (30 seconds by default): shorter pieces, such as jingles and station IDs, are dropped. They show as *Below Threshold*.
- **Maximum duration** (15 minutes by default): recording stops there, for stations that never change the title.
- **Cancel Recording** is in the song's details, while it's recording.
- **Interrupted streams:** if the stream drops, the song being recorded is discarded (*Interrupted*), because it would be incomplete.

Each song in the list shows its state: *Recording…*, *Recorded*, *Not Recorded*, *Below Threshold*, *Cancelled* or *Interrupted*. Click it for an explanation.

## Which stations can be recorded

MP3 and AAC streams can be recorded. HLS and Ogg streams play, but aren't recorded.

Songs are recognised from the titles the station sends. A station that sends no titles, or the same title all the time, can't be split into songs.

## Where songs go

Saved songs go to `Music\Driftwave` unless you choose another folder with **Settings > Recording > Track Folder > Choose…**. Files are named after the song title as the station sends it (usually "Artist - Title"), with characters Windows doesn't allow replaced. When a name is taken, Driftwave adds " (2)", " (3)" and so on, so it never overwrites anything.

Please respect the stations' terms and copyright: recordings are for your own listening.
