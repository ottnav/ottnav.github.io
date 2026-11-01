---
title: "The provider blocks my IP (403)"
section: connection
order: 170
legacy: [getting-ip-blocked-by-provider-or-403-error]
summary: "403 or a ban after zapping: too many connections or requests. Set the connection limit, use MPEG-TS, turn off previews."
---

Many providers limit how many streams you may open at once and how often you may connect, and block your IP or
account for a while when you go over it (often answering `403`). Opening a channel preview, picture-in-picture or a
recording opens another stream. Reduce what the app opens:

1. **Set the connection limit**: `Settings > Provider`, select the provider, `Provider properties >
   Maximum allowed connections`. Set it to the number your subscription allows (often 1). The app keeps to it in
   multiview and for recordings; when you ask for more, it says
   `Your provider does not allow that many connections.`
2. **Use MPEG-TS for Xtream Codes**: in `Provider properties`, set `Stream technology (if available)` to `MPEG-TS`, or for
   all providers in `Settings > Extended settings > Provider settings > Stream technology (if available)`
   (`Expert mode`). HLS works poorly on many Xtream Codes servers.
3. **Turn off the video preview in the list**: `Settings > Lists settings > Show selected video preview in description`
   (or `Disable video preview` in `Provider properties` for one provider). With a single-connection provider, also see
   `Enable support for provider that has only a single connection` there.
4. **Turn off the preview on the Android TV home screen**, if you turned it on:
   `Settings > Extended settings > Android TV > Show selected video preview in description`.
5. **Turn off MediaSession**: `Settings > Extended settings > System settings > MediaSession` and
   `MediaSession (Notification)` (`Expert mode`).
6. **Do not zap too fast** through many channels in a row, and close the app on other devices that use the same
   account.

If the block stays, contact your provider: only they can lift it. Recording and connections:
[Recording takes a connection of the provider]({% link _faq/recording/connections.md %}).
