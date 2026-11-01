---
title: "Supported playlist formats"
section: providers
order: 70
legacy: [what-playlist-formats-are-supported]
summary: "M3U / M3U8 (best), OTC JSON, XSPF, LG WebOS webtv XML, Samsung Tizen XML, Enigma2 .tv bouquets, simple .txt lists."
---

Use **M3U / M3U8** when you can: it is the format every provider has, and the app supports the most features in it
(TV guide link, archive, logos, headers, DRM). Its tags: [M3U playlist format]({% link _faq/formats/m3u.md %}).

The app also reads these formats; support for them is more basic:

| Format | How the app recognizes it |
|---|---|
| [OTC]({% link _faq/formats/otc.md %}), the app's own JSON format | `.otc` link, or JSON with a provider and categories |
| XSPF | `.xspf` link, or XML with `<trackList>` and `<track>` |
| LG WebOS webtv list | XML with `<webtvs>` and `<webtv ...>` |
| Samsung Tizen list | XML with `<items>` and `<category>` |
| Enigma2 bouquet | `.tv` link, or lines starting with `#SERVICE` |
| Plain text list | `.txt` link with `Name,URL` lines (and group lines) |
| A list of playlists | XML of `<list>` / `<item>` / `<key>` / `<value>`: each listed playlist is added as a provider of its own |

Anything else is read as M3U.

A link must lead to the playlist itself, not to a web page about it (for Dropbox links, see [Where to keep your playlist]({% link _faq/providers/playlist-hosting.md %})).

For a media library (movies and series) there is the [OTV format]({% link _faq/formats/otv.md %}).
