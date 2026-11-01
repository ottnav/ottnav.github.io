---
title: "Recording takes a connection of the provider"
section: recording
order: 390
legacy: [recording-takes-a-connection-of-my-provider]
summary: "\"Not enough connections\" while recording: watching another channel of a one-connection provider, what the app asks and why."
---

A recording is a stream like any other, so it takes one of the connections your provider allows. With a provider that
allows a single connection, you cannot record one channel and watch another channel of the same provider at the same
time.

## Watching while recording

- **The channel being recorded**: you can watch it. The app plays it from the recording instead of opening a second
  stream, and pause and rewind work within what is recorded.
- **Another channel of the same provider**: if the recordings already use all the connections, the app shows
  `Not enough connections` (`Recordings already take ... of the ... connections this provider allows`) and offers:
  - `Watch the recorded channel`: switch to the channel being recorded.
  - `Stop the recording and watch`: the recording ends, and the channel you picked opens.
  - `Watch anyway`: open the channel anyway. The extra stream may be refused, or the provider may block the
    account. The app does not ask again for this provider until it restarts.
- **Channels of other providers** are not affected.

## When you start or schedule a recording

- With a single-connection provider, the record menu reminds you:
  `Your provider allows one connection: while recording, other channels of this provider may not play`.
- If, at the time of the recording, more streams of this provider would run at once than it allows (other recordings,
  the channel on screen, a stream sent to a TV), the app asks first: `At this time ... streams of this provider would
  run at once, and it allows .... Record anyway?`

## Set the right number of connections

The app reads the limit from the provider when it can; otherwise it assumes one connection. If your plan allows more,
set it in `Settings > Provider`, choose your provider, then
`Provider properties > Maximum allowed connections` (see
[Studio mode and Picture-in-Picture]({% link _faq/features/studio-pip.md %}#trying-pip--studio-mode-but-app-says-that-connections-limit-reached)).

If a recording fails with `The provider refused the stream. Maybe the connection limit is reached`, something else was
using the connection: another device with the same subscription, or another player.
