---
title: "Where to keep your playlist"
section: providers
order: 80
legacy: [playlist-setup]
summary: "Put your M3U playlist online (m3u4u, m3u.in, Dropbox, cloud storage) and add it as a link, not a file. iptv.local for admins."
---

Add a playlist as a **link**, not a file. A link is loaded again whenever the app updates the provider, so your
changes reach every device; it is included in a backup; and it works on Android TV, where file access is very limited.
A file is copied into the app once and never updated.

## Options

- **A playlist service** such as [m3u4u](https://m3u4u.com/) or [m3u.in](https://app.m3u.in/): upload or edit your
  playlist there and add the link it gives you.
- **Cloud storage**. For example, Dropbox:
  1. Put the playlist file into your Dropbox.
  2. In its menu choose `Copy link`.
  3. In the link, replace `dl=0` with `dl=1`. Without this the link opens a web page about the file, not the file.
- **Set it up on your phone, then move it to the TV**: add the provider on the phone (as a link), make a backup and
  load it on the TV. See [Backup and restore]({% link _faq/features/backup.md %}).
- **A file on the device** (not recommended): `Settings > Provider > Add provider > Playlist from file`. You can pick the
  file with the system picker or from `Downloads`. Many Android TV devices have no working file picker, and the copy
  does not follow changes to the file. More: [Local files for playlists, backups and more]({% link _faq/features/local-files.md %}).

## For network admins: automatic setup with `iptv.local` {#iptv-local}

If a web server in your local network answers at `http://iptv.local/playlist.m3u` with an M3U playlist (starting
with `#EXTM3U`), a fresh installation finds it by itself: when `Settings > Provider` is opened with no provider added,
the app checks that address and, if the playlist is there, adds it as a provider named `Internet Provider`. Make the
name `iptv.local` resolve in your network (DNS) to that server.
