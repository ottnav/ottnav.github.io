---
title: "New channels do not appear: reloading the playlist and the TV guide"
section: providers
order: 95
legacy: []
summary: "The provider changed the playlist or the guide: reload it by hand, or set how often the app reloads it by itself."
---

## Reload by hand

- **All providers**: `Settings > Provider`, then the `Reload data` button at the top.
- **One provider**: `Settings > Provider`, select the provider, `Reload data`.
- **The TV guide**: `Settings > EPG teleguide > Reload EPG teleguide…`.

Each shows a report of what loaded and what went wrong.

## When the app reloads by itself

- **The channel list** is loaded when the app starts. While it runs, it is loaded again when the playlist asks for it
  (the playlist's own refresh time, see [M3U playlist format]({% link _faq/formats/m3u.md %})), or on the schedule you
  set in `Provider properties > Reload data (Provider - All channels)` (premium).
- **The TV guide** is loaded again every 18 hours by default: `Settings > EPG teleguide > Update frequency (in hours)`
  (`Expert mode`, premium). With `Reload data when new video channels has been detected` it is also loaded when the
  playlist gets new channels.

## Still the old list after a reload

- A playlist added with `Playlist from file` never changes: the app keeps the copy it made when you added it. Add the
  playlist as a link: [Where to keep your playlist]({% link _faq/providers/playlist-hosting.md %}).
- `Settings > Extended settings > Provider settings > Reuse cache for quick app start from the previous launch` shows
  the previous list at start until the new one loads. If a provider behaves oddly with it, switch it off.
- Check the provider's filters: `Provider properties > Remove some categories from provider data (Live stream)` keeps
  new categories out unless you check them.
- Channels you hid stay hidden after a reload; channels with the same name may be folded into one (see
  [Managing channels of several providers]({% link _faq/providers/multiple-providers.md %})).
