---
title: "The TV guide is empty for some channels"
section: providers
order: 92
legacy: []
summary: "\"No EPG teleguide\" on some channels: how channels are matched to the guide (tvg-id, name) and how to map one by hand."
---

The guide is there, but some channels show `No EPG teleguide`. Either the source has no programmes for them, or the
app could not tell which of its channels is yours.

## How the app matches channels to the guide

An XMLTV guide lists its own channels, each with an id and one or more names. The app matches them to your channels:

- **By `tvg-id`**: the `tvg-id` of a playlist channel equals the guide's channel id, exactly (case
  matters). Only for sources of the provider: the playlist's own guide, the guide of an Xtream Codes or Stalker
  provider, and `EPG source 1`-`5` in `Provider properties`.
- **By name**: the channel name, or its `tvg-name`, equals one of the guide's names for that channel (upper and
  lower case do not matter). For every source, and the only way for `User-provided EPG sources`.

So `Sport 1 HD` in the playlist does not match `Sport 1` in a general guide. The fix is either the right source or a
manual mapping.

## Fixes, in order

1. **Reload the guide**: `Settings > EPG teleguide > Reload EPG teleguide…`, and check the report: which sources
   loaded and how many channels got a guide. What its messages mean: [EPG (TV guide) setup]({% link _faq/providers/epg-setup.md %}).
2. **Ask your provider for the guide made for their playlist**, and add it to the provider (`Provider properties >
   EPG source 1`), not to the general list: then `tvg-id` matching works.
3. **Map the channel by hand** (below).
4. Still nothing: the source has no programmes for that channel. Find another source that has it.

## Map a channel to the guide by hand {#manual-mapping}

1. Open the channel menu: press and hold OK on the channel (on touch, a long tap).
2. Choose `EPG teleguide`, then `Map channel to EPG`.
3. Choose the source: the provider's ones are listed as `Provider ...`, your general ones as `Global ...`.
4. Pick the guide channel from `Best matches`, or look through `Everything` (sorted A to Z).
5. The mapping applies with the next guide load (`Changes will be applied on next EPG teleguide reload.`): reload the
   guide.

The menu item is not shown in `Simplified mode`.

## Related

- The guide is there but shifted by some hours: [TV guide shows the wrong time]({% link _faq/providers/epg-time.md %}).
- Logos missing too: [My own channel logos]({% link _faq/providers/channel-logos.md %}).
