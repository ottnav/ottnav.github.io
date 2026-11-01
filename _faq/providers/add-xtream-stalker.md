---
title: "Adding an Xtream Codes or Stalker / MAC portal provider"
section: providers
order: 65
legacy: []
summary: "Step by step: server URL, username and password for Xtream Codes; portal URL and MAC address for MAC / Stalker Portal."
---

## Xtream Codes

Your provider gives you a server address (like `http://example.com:8080`), a username and a password, or a playlist
link with all three in it: `http://example.com:8080/get.php?username=...&password=...&type=m3u_plus`.

1. Open `Settings > Provider > Add provider` and choose `Xtream Codes` (under `Generic middleware server`).
2. `URL address`: the server address with the port, without anything after it. You can also paste the whole `get.php`
   link: the app takes the username and the password out of it and keeps only the server address.
3. `Login` and `Password`: as the provider gave them. Mind upper and lower case.
4. `API version`: leave `v2`. Try `v1` only if `v2` does not load anything.
5. Choose `Connect`.

The app moves from one empty field to the next by itself: type a value, confirm it, and the next field opens.

## MAC Portal

Your provider gives you a portal address and registers a MAC address for you (it usually starts with `00:1A:79`).

1. `Settings > Provider > Add provider > MAC Portal`.
2. `URL address`: the portal address exactly as given, for example `http://example.com/stalker_portal/c/` or
   `http://example.com:8080/c/`.
3. `MAC`: the app fills in a MAC address made for this device. If your provider registered another one, replace it
   with yours. If the provider asks you which MAC address to register, give them the one the app shows.
4. Choose `Connect`.

Tip: if you got one link like `http://example.com:8080/c/00:1A:79:12:34:56`, you can add it as a `Playlist`: the app
suggests switching to `MAC Portal` and splits the link into the address and the MAC for you.

## Stalker Portal

The same as `MAC Portal`, plus `Login` and `Password`. Fill them in if your provider gave them to you; with a MAC
address only, leave them empty.

### Device details some portals require {#portal-device-details}

Some portals accept only a particular set-top box. Open `Provider properties` on the provider editing screen (it shows
how many of them are set) and fill in what your provider asks for: `device_id`, `sn`, `device_id2`, `stb_type`,
`hw_version`, `signature`, the image and portal versions, `User-Agent (API)` and `User-Agent (Content)`. Leave the rest
empty.

## After `Connect`

The app loads the provider and shows a report: how many channels came, and what went wrong if nothing did. If the
report shows a problem, `Edit settings` takes you back to the field that most likely caused it. What the messages mean:
[The provider does not load]({% link _faq/connection/provider-not-loading.md %}).

Several providers active at the same time need premium
(`Premium required to have several active providers at the same time`). See
[Managing channels of several providers]({% link _faq/providers/multiple-providers.md %}).

Still does not connect, while the same portal works in another app? See
[A portal does not connect, but works in another app]({% link _faq/providers/portal-connect.md %}).
