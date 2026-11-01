---
title: "Studio mode and Picture-in-Picture"
section: features
order: 310
legacy: [want-to-use-studio-mode-up-to-9-videos-at-the-same-time-or-picture-in-picture-but-cannot-find-how-to-enable-them]
legacy_inner: [trying-pip--studio-mode-but-app-says-that-connections-limit-reached]
summary: "Several channels at once: Studio mode (up to 20 screens) and PiP. Missing button, \"does not allow that many connections\"."
---

`Studio mode` shows several channels on one screen (up to 20, if your device can decode that many), and
`Picture-in-picture` shows a second channel in a small window over the player. Both need
[Premium]({% link _faq/premium/what-premium-unlocks.md %}) and more than one stream at a time: either a provider that
allows several connections, or several providers.

## Where to find them

- `Studio mode`: a button on the main screen.
- `Picture-in-picture`: an item of the player menu. From its menu you can also `Open in Studio Mode`,
  `Swap main channel and PiP one` and `Swap sound between main screen and PiP`.

## The button or the menu item is missing

They are shown only when all of this is true:

1. Premium is active.
2. Your providers allow more than one stream at a time (see the next section).
3. The modules are on: `Settings > Extended settings > Main screen > Enabled modules`, `Studio mode` and
   `Picture-in-picture`. On phones both are off by default. A shortcut to the `Main screen` settings: press and hold OK on a
   button of the main screen such as `Settings` (on a touch screen: long tap it).
4. The settings are not in `Simplified mode` (`Settings > Extended settings > User experience level`): it hides
   `Studio mode` and the `Enabled modules` screen.

If the module is on but `Picture-in-picture` is still not in the player menu, the item may be hidden: in the player
menu, press and hold OK on any item (long tap on a touch screen) and turn the item on.

## "Your provider does not allow that many connections" {#trying-pip--studio-mode-but-app-says-that-connections-limit-reached}

The app counts the streams of each provider, so that you are not banned for opening more than your subscription
allows. It reads the limit from the provider (`Xtream Codes` and some others report it); when the provider does not
tell, the app assumes a single connection. The message shows how many are in use and the limit, for example `[1/1]`.

If your subscription allows more, set the limit yourself:
`Settings > Provider`, choose your provider, then `Provider properties > Maximum allowed connections` (in the
`Network` group), and pick the number from your provider's plan.

- Each provider is counted separately: with two single-connection providers you can still watch two channels, one from
  each.
- If the same channel is in another provider with a free connection, the app switches to that copy by itself.
- Setting more connections than your plan allows does not give you more: the provider may refuse the extra stream or
  block the account.
- Recordings take connections too: [Recording takes a connection of the provider]({% link _faq/recording/connections.md %}).

## System picture-in-picture

This is a different thing: the Android small window that keeps playing when you leave the app. On devices that
support it (Android 8 and newer), `Settings > Extended settings > System settings > ⌂ Automatically enter system
picture-in-picture mode when switching from player to home screen` turns it on or off.
