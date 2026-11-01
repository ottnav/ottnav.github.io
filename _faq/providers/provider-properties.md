---
title: "Provider properties: what each option does"
section: providers
order: 85
legacy: []
summary: "Per-provider options: codec, reload interval, categories, catch-up, User-Agent, Referer, HTTP headers, connections, EPG sources."
---

Each provider has options of its own that apply only to its channels. Open `Settings > Provider`, select the provider
and choose `Provider properties`. Which options are listed depends on the provider type.

## General

- `Codecs settings`: the player for this provider's channels, if it should differ from the app's default. See
  [Choosing a codec]({% link _faq/playback/codecs.md %}).
- `Stream technology (if available)` (Xtream Codes): `HLS` or `MPEG-TS`. MPEG-TS works better with most Xtream Codes
  servers.
- `Do not show expiration status`: hides the subscription end date of this provider.
- `Reload data (Provider - All channels)`: how often the channel list is loaded again while the app runs (premium). By
  default the app follows the playlist (an M3U playlist may ask for it, see
  [M3U playlist format]({% link _faq/formats/m3u.md %})).

## Access

- `Allow access` (when there are several profiles): which profiles see this provider. See
  [Several users on one device (profiles)]({% link _faq/restrictions/profiles.md %}).
- `Editing this element is prohibited`: locks the provider against editing. This cannot be undone without deleting
  and adding the provider again.

## Enabled modules

- `Live stream`: the provider's live channels. Switch it off to use the provider only for its media library.
- `Remove some categories from provider data (Live stream)`: keep only the categories you check (premium).
- `Rename categories from provider data (Live stream)`: give the provider's categories names of your own (premium).
- `Media library`: the provider's movies and series.

## Shows archive

- For a playlist: `Catchup days` and `Catchup type`, when the playlist does not say it has an archive or says it
  wrongly.
- For Xtream Codes: `API (try changing if not working)` (`Standard` or `XUI`) when the archive does not play, and
  `stream duration` for MPEG-TS archives.

## Network

- `HTTP User Agent (API)`: the User-Agent for loading the channel list and other data.
- `HTTP User Agent (Content)`: the User-Agent for playing streams.
- `HTTP Referer`: when the provider requires one.
- `Maximum allowed connections` (1 to 20): how many streams of this provider the app may open at once (the list preview,
  multiview, recording). Set it to what your subscription allows.
- `Custom HTTP attributes`: extra HTTP headers sent to this provider, as name and value.
- `Disable video preview`: no preview in the list for this provider (shown while the preview is on).

The app-wide User-Agent is in `Settings > Extended settings > System settings > Network > HTTP User-Agent`. What the
app sends by default: [The app's default User-Agent]({% link _faq/formats/user-agent.md %}).

## Lists settings

- `Use plain channels list (with no categories)`.
- `Replace provider channel order to order by alphabet`.

## EPG teleguide

- `Difference from system time`: shifts the guide of all this provider's channels. See
  [TV guide shows the wrong time]({% link _faq/providers/epg-time.md %}).
- `Disable provider EPG sources, using user-provided only`.
- `EPG source 1` to `EPG source 5`: guide links for this provider (several need premium). See
  [EPG (TV guide) setup]({% link _faq/providers/epg-setup.md %}).

The login, password, address and portal device details are not here: select the provider and choose `Edit`.
