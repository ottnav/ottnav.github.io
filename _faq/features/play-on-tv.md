---
title: "Sending a video from your phone to a TV (Play on TV)"
section: features
order: 300
legacy: [want-to-stream-video-from-phone-to-my-tv-how-to-do-it]
summary: "Play on TV: cast a channel or a movie from a phone or tablet to a Chromecast or a DLNA / UPnP smart TV (Samsung, LG, Sony)."
---

On a phone or a tablet, press `Play on TV` in the player (since 1.7.5.2). It works for live channels, the archive and
the media library, and needs [Premium]({% link _faq/premium/what-premium-unlocks.md %}).

## How to send a video

1. Connect the phone and the TV to the same Wi-Fi network, and turn the TV on.
2. Start the channel or the movie on the phone and press `Play on TV` in the player.
3. The list `TVs in the network` fills in while the TVs answer. It shows both `DLNA` TVs (most Samsung, LG, Sony and
   other smart TVs) and `Chromecast` devices. A TV that supports both is listed once.
4. Choose your TV. If the TV asks, allow the phone to connect.

Press `Play on TV` again to `Pause` / `Resume`, to `Play on this device` (the video comes back to the phone), or to
`Stop playing on TV`.

## The TV is not in the list

- Check that the TV is on and in the same network as the phone (not a guest network, not a different Wi-Fi band
  separated by the router).
- Press `Search again`.
- Choose `Add TV by address` and enter the TV's IP address (you find it in the network settings of the TV).
  If the app answers `No answer from ...`, check the address, and turn on sharing (`DLNA`) in the TV settings.
- A Chromecast is listed only while `Chromecast` is on in
  `Settings > Extended settings > Main screen > Enabled modules` (it is on by default), and only on a phone with
  Google Play services.

## How it works

- The video goes to the TV through your phone, so the phone must stay on and in the same Wi-Fi while the TV plays.
  The app keeps what your provider requires (`User-Agent`, `Referrer`, other headers, a token in the link), and the
  TV does not need access to the provider itself.
- You can send the app to the background: a notification with the controls stays, and the volume keys of the phone
  change the volume of the TV.
- When you switch the channel on the phone, the TV follows. The next episode of a series goes to the TV too, and a
  movie goes on from where you stopped it on the phone.
- The stream on the TV takes a connection of your provider, the same as when it plays on the phone.

## Limitations

- The TV must support the format and codecs of the stream: an older TV may refuse `HEVC`, `4K` or some audio formats.
  The app does not convert the video. The app then says `This stream cannot be played on a TV` or
  `... could not play the stream`.
- DRM-protected streams cannot be sent.
- `Play on TV` is not shown on TV boxes and Android TV devices: they are the TV themselves. If your TV runs Google TV /
  Android TV (including Chromecast with Google TV), it is better to install the app there and use it with the remote:
  [How to install]({% link _faq/basics/install.md %}).

Versions before 1.7.5.2 had two separate options (`send to TV` for UPnP TVs and a Chromecast button). They passed only
the stream link to the TV, so streams that need extra `http` headers, and most `MPEG-TS` streams, did not play.
Update the app if you still see them.
