---
title: "The provider does not load"
section: connection
order: 155
legacy: []
summary: "\"Playlist with channels failed to load\", \"The server cannot be reached\", \"The provider returned no channels\": what to do."
---

When a provider does not load, the app shows a report: `Playlist with channels failed to load`, or the report after
`Connect` or `Reload data`. Each source in it has its result, and the top tells you where to look:

- `Problem on the provider's side`: contact your IPTV provider and show them the screen.
- `Check the settings`: something you entered is likely wrong; `Edit settings` takes you to the field.
- `No internet connection`: the device is offline.

## What the messages mean

| Message | What to do |
|---|---|
| `The server cannot be reached` | The address is wrong, the server is down, your network blocks it, or the secure connection failed. Check the address; try another network; for `https` links see [SSL errors]({% link _faq/connection/ssl-errors.md %}); for blocks see [proxy, DNS, VPN]({% link _faq/connection/network-proxy-dns-vpn.md %}). |
| `The server returned an error` | The server answered with an error code (the TV guide report shows it, like `HTTP 403 Forbidden`). See [Streams do not play: 401, 403, other 4xx and 5xx errors]({% link _faq/connection/http-errors.md %}). |
| `Provider source does not respond` | No answer in time: the server is slow or overloaded. Try again later. |
| `The provider returned no channels` | The server answered, but with no channels: wrong login, password or MAC, an expired subscription, or the wrong template ([Which provider template to choose]({% link _faq/providers/choose-template.md %})). |
| `... contains no supported live channels. Check username/key/password/url.` | The same: check what you entered. |
| `Login or password is not filled in` | Fill in the missing field. |
| `The provider is unavailable` | The provider reports your account as blocked or expired. |
| `No response, the saved copy is used` | The app shows the channels it loaded last time; it will try again. |
| `Not allowed in the current user profile` | The provider is hidden from this profile. See [profiles]({% link _faq/restrictions/profiles.md %}). |
| `Message from the provider: ...` | Your provider's own text, often about the subscription. |

## Also check

- Open the playlist link in a browser on another device: if it does not download there either, the link is wrong or
  dead.
- A playlist larger than the limit (150 MB by default) is refused or cut: `Settings > Extended settings >
  Provider settings > Maximum allowed playlist file size` (`Expert mode`).

For a portal that works in another app: [A portal does not connect, but works in another app]({% link _faq/providers/portal-connect.md %}).
