---
title: "ENOENT (FileNotFoundException) when playing a channel"
section: connection
order: 200
legacy: [experiencing-enoent-filenotfoundexception-while-trying-to-play-a-channel]
summary: "\"ENOENT (No such file or directory)\" on a channel: the stream points to a path without a server, a provider error."
---

The stream's playlist (on the provider's server) lists a part of the stream as a bare path, like
`/videos/12345/segment12345.ts`, instead of a full address with the server name. The player then looks for that path
as a file on your device, finds nothing and reports `ENOENT` (`FileNotFoundException`, "no such file or directory").

What to try:

1. Close the app fully (the exit button, or restart the device) and play the channel again. A provider that had trouble
   loading may have sent a broken link.
2. Reload the provider: `Settings > Provider`, select it, `Reload data`.
3. If it keeps happening, tell your provider: the error is in their stream, and the app cannot fix it.
