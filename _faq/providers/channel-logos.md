---
title: "My own channel logos"
section: providers
order: 150
legacy: [want-to-use-my-own-set-of-channel-logos]
summary: "Use your own logos: a logo pack URL (zip of PNG/JPG/GIF named after the channels), or pick a logo for a channel."
---

## A logo pack (since 1.7.5.2)

Give the app a link to a `zip` archive with logos: `Settings > Lists settings > Channels >
Preferred source of channel icons > Logo pack URL` (`Expert mode`, premium).

- The images are `png`, `jpg` or `gif` files named after the channels: `Sport 1.png`. Folders inside the archive do
  not matter.
- The app downloads and unpacks the archive, and checks it for a newer version once each time the app starts (the
  server should send `Last-Modified` for this to work without downloading it again).
- A file matches a channel by the channel name or its `tvg-name` (in any case), or by its `tvg-id`. If no file has the exact
  name, the app tries shorter forms: `Sport 1 HD` finds `Sport 1.png` or `sport1.png`.
- `Ignored words` in the same menu lists words to drop from channel names when matching (separated by spaces or commas).

To remove the pack, clear the link.

## Which logo is shown

`Preferred source of channel icons` in the same menu decides between `Icon from provider`, `Icon from local directory`
(your files and the logo pack), `Icon from EPG` and `Choose automatically`. With `Choose automatically` your own files
come first, then the provider's logo, then the TV guide's.

## Logos from a folder on the device

On devices where the app can use files, `Directory with channel icons` in the same menu points the app to a folder of
logo files, named the same way. Its files win over the logo pack.

To give one channel a logo from that folder: open the channel menu (press and hold OK, or a long tap), choose
`EPG teleguide`, then `Select channel logo`. The most likely files are listed first.
