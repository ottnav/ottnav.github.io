---
title: "Which provider template to choose"
section: providers
order: 60
legacy: [which-provider-template-should-i-choose]
summary: "Playlist, Xtream Codes, MAC Portal or Stalker Portal: which one fits the link or login your IPTV provider gave you."
---

Look at what your IPTV provider gave you and pick the matching item in `Settings > Provider > Add provider`:

| You have | Choose |
|---|---|
| A link to a playlist (`.m3u`, `.m3u8`, or any other link that returns a list of channels) | `Playlist` |
| A link like `http://host:port/get.php?username=...&password=...&type=m3u_plus...`, or a server address with a username and a password | `Xtream Codes` |
| A portal address and a MAC address (often `00:1A:79:...`), for example `http://host/stalker_portal/c/` | `MAC Portal` |
| A portal address with a login and a password (and maybe a MAC address too) | `Stalker Portal` |
| A playlist file on the device | `Playlist from file` (better: put the file online, see below) |

`Xtream Codes`, `MAC Portal` and `Stalker Portal` are under `Generic middleware server` in that list. Step-by-step:
[Adding an Xtream Codes or Stalker / MAC portal provider]({% link _faq/providers/add-xtream-stalker.md %}).

## The app helps you pick

When you choose `Playlist` and enter the link, the app checks what it looks like. For an Xtream Codes link
(`get.php?username=...&password=...&type=m3u_plus`) or a portal link with a MAC address at the end
(`http://host:port/c/00:1A:79:...`) it shows `Seems that there is a better template for your provider` and offers to
switch. Choose `Apply`: the address, login, password or MAC address are moved into the right fields for you.

If you choose `Xtream Codes` and paste the whole `get.php` link into `URL address`, the app also takes the login and
the password out of it.

## Which one is better

- For an Xtream Codes provider, `Xtream Codes` gives more than its playlist link: the media library (movies and
  series), the archive, the TV guide of each channel and the expiration date of your subscription.
- A `Playlist` link is better than `Playlist from file`. The app copies a file once and never updates it, a file is not
  included in a backup, and file access is limited on Android TV. Keep the playlist online instead:
  [Where to keep your playlist]({% link _faq/providers/playlist-hosting.md %}).

## Other items in the list

- `Via QR code on your phone` (on a TV): scan the code and type the provider details on your phone instead of the remote.
- `Load a previously made configuration backup`: shown while no provider is added. See
  [Backup and restore]({% link _faq/features/backup.md %}).
- `Cesbo Astra`: for a Cesbo Astra server.
