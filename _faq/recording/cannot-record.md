---
title: "A channel cannot be recorded"
section: recording
order: 410
legacy: [channel-cannot-be-recorded]
summary: "Recording errors: DRM-protected channel, \"format cannot be recorded yet\", \"provider refused the stream\", no space."
---

Open the recording in `Recordings`: the reason is shown under it, and `Details` tells more. The messages and what to do:

- `This channel is protected (DRM) and cannot be recorded`: channels protected with `Widevine` or `PlayReady` cannot be
  recorded. The exception is `ClearKey` with a static key given in the playlist as
  `kid:key` (see [`#KODIPROP` in the M3U format]({% link _faq/formats/m3u.md %}#kodipropparametervalue)): such a channel
  is recorded encrypted and plays with its key. `ClearKey` from a license server cannot be recorded.
- `This stream format cannot be recorded yet`: the app records `MPEG-TS` and `HLS` streams (including `AES-128`
  encrypted ones), `DASH` streams and plain video files over HTTP(S). Other formats and encryptions are not supported.
- `The provider refused the stream. Maybe the connection limit is reached`: the provider answered with an error, or gave
  no stream link. Usually its connection limit is reached (another device or player uses the subscription), see
  [Recording takes a connection of the provider]({% link _faq/recording/connections.md %}). Check that the channel
  plays.
- `No data from the provider`: the stream sent nothing. Check that the channel plays and the network works.
- `Not enough free space` / `Cannot write the file` / `The recordings folder is not available. Is the drive connected?`:
  see [Where recordings are stored]({% link _faq/recording/storage.md %}).
- `The channel is no longer in the playlist`: the provider removed or renamed the channel before a scheduled recording.
- `This feature requires premium`: recording needs
  [Premium]({% link _faq/premium/what-premium-unlocks.md %}).

## What is recorded

- The stream is copied as it is, without converting it, so the recording has the quality the provider sends.
- Of several audio tracks of an `HLS` or `DASH` stream, one is kept: the first of your preferred audio languages in the
  player settings, otherwise the default one. `MPEG-TS` streams keep all their tracks.
- Subtitles of `HLS` / `DASH` streams are not recorded.
- There are no series rules: each show is scheduled separately.
