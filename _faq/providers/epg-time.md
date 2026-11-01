---
title: "TV guide shows the wrong time"
section: providers
order: 100
legacy: [time-is-shown-incorrectly-on-epg-how-to-fix-that]
summary: "Programmes shifted by an hour or more: fix the device time zone first, then shift the guide per channel, provider or app."
---

## 1. Check the device clock and time zone

Almost always the cause is the device: a wrong time zone, or the time set by hand. Open the Android settings of the
device (`Date & time`), turn on the automatic time and time zone, or pick the time zone of your region. Then restart the
app.

## 2. Shift the guide in the app

If the device clock is right and the guide is still off, shift it where the problem is:

- **Some channels only**: open the channel menu (press and hold OK on the channel, or a long tap), choose
  `EPG teleguide`, then `Difference from system time (TZ)` (premium).
- **All channels of one provider**: `Settings > Provider`, select the provider, `Provider properties`, then
  `Difference from system time` in the `EPG teleguide` part.
- **The whole app** (`Expert mode` only, premium):
  `Settings > Extended settings > System settings > Timezone`:
  - `Difference from system time (internal value)` moves the app's own clock: what it treats as "now" for the guide,
    the archive and everything else.
  - `Difference from system time (displayed value)` changes only the clock the app shows.

After changing a shift, reload the guide: `Settings > EPG teleguide > Reload EPG teleguide…`.

Playlist authors can set the shift of a channel in the playlist itself (`tvg-shift` in [M3U]({% link _faq/formats/m3u.md %})).
