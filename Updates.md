Settings > Updates shows your version and has a **Check for Updates** button. When there's a newer release for your channel (Driftwave or Driftwave Nightly), it shows what's new and offers **Download and Install**.

With **Check for updates automatically** on (the default), Driftwave checks quietly at launch, at most once a day. If it finds something new, a banner offers **Update Now**.

## What happens when you update

1. Driftwave downloads the release zip from this repository, over HTTPS.
2. It checks the zip against the release's `.sha256` file.
3. It closes, and a small script backs up the install folder and puts the new version in.
4. Driftwave starts again. A station that was playing carries on.

If anything goes wrong while the files are copied, the script puts the previous version back.

Your library, settings and saved songs aren't touched.

## Privacy

The check reads this repository's public release list from GitHub. Nothing about you or your library is sent.
