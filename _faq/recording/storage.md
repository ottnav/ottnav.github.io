---
title: "Where recordings are stored"
section: recording
order: 380
legacy: [where-are-recordings-stored]
summary: "Keep recordings on internal storage, a USB drive or SD card, a chosen folder, an SMB network share (NAS, PC) or WebDAV."
---

Choose the storage in `Settings > Recordings > Where to keep recordings`. Each option shows the free space.

- `Internal storage` or `USB drive or SD card`: the app's own folder on that drive. No permissions are needed, but
  Android deletes this folder, with the recordings, when the app is uninstalled.
- `Choose a folder`: any folder picked in the system file picker. It keeps the recordings when the app is uninstalled.
  Most Android TV devices have no file picker; the app then says
  `This device has no folder picker: use internal storage or a USB drive`.
- `Network folder (SMB)`: a shared folder of your PC or NAS. Enter its address, for example
  `smb://192.168.1.10/share/Recordings`, then the login and the password (leave the login empty for guest access).
- `WebDAV folder`: enter its address, for example `https://nas.local:5006/Recordings`, then the login and the password.
- `Do not record`: turns recording off. The recordings already made stay where they are.

The app checks that it can write to the folder. `Cannot write to this folder. Check the address, login and password`
means it could not: check the address, the login, and the write permissions of the share. Shares with a login and guest
shares both work.

## Network folders

The recording is written to the device first, in parts, and each part is uploaded when it is complete. So a
short network drop delays the upload instead of breaking the recording, but the device still needs some free space for a
couple of parts. Uploads that did not finish are retried, also after the app restarts.

A WebDAV server does not report its free space, so the space settings below cannot watch it.

## Large recordings and FAT32

Recordings are split into files under 4 GB, so USB drives formatted as `FAT32` are fine. The app plays the parts as one
video.

## Free space

In `Settings > Recordings`:

- `Keep free on the storage` (1 GB by default; 1, 2, 5, 10 or 20 GB): a recording stops before the drive gets fuller
  than that, with `Not enough free space`.
- `Delete old recordings when space runs low` (off by default): instead of stopping, the app deletes the oldest finished
  recordings, before a recording starts and while it records.

When you start or schedule a recording that may not fit, the app warns: `The recording may not fit: about ... needed,
... free`.

## Recordings from another device or an earlier install

If you choose a folder that already has recordings (made on another device, or before the app was reinstalled), the app
adds them to the list by itself. To look for them again, use `Settings > Recordings > Find recordings in the folder`.

If the app says `The recordings folder is not available. Is the drive connected?`, connect the USB drive again, or check
that the network folder is reachable.
