**Settings > Updates** keeps Driftwave current.

![Settings > Updates](https://raw.githubusercontent.com/Joshspeakman/driftwave/main/images/settings-updates.png)

*The picture shows what an available update looks like; "Beta 2" there is an example.*

The section shows:

- **Your version**.
- **Check for Updates**, to look right away.
- **Download and Install**, when there's something new, with its release notes.
- **Check for updates automatically** (on by default): a quiet check when Driftwave starts, at most once a day. When it finds something, a banner offers **Update Now**.

## Channels

Each install follows its own channel:

- **Driftwave** gets the main releases: Beta 1, Beta 2 and so on, then 1.0.
- **Driftwave Nightly** gets the nightly builds.

A beta always counts as newer than the release before it, and the final release as newer than its betas.

## What happens when you update

1. Driftwave downloads the new version from this project's GitHub releases, over HTTPS.
2. It checks the download against the release's `.sha256` file. A damaged download is refused, and you're asked to try again.
3. Driftwave closes. A small script backs up the program folder and puts the new version in.
4. Driftwave starts again. A station that was playing carries on.

If anything goes wrong while the files are replaced, the script puts the previous version back and starts it. Your library, settings, themes and saved songs are never touched by an update.

## Privacy

The check reads this project's public list of releases from GitHub. Nothing about you, your library or your listening is sent.
