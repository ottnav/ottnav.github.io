---
title: "Backup and restore"
section: features
order: 340
legacy: [how-can-i-backup-andor-restore-data-to-a-different-device]
legacy_inner: [how-long-does-backup-in-a-cloud-available]
summary: "Save providers, settings and favorites by a backup code, to your ottnav account, a file or your own server."
---

A backup keeps your providers, settings and channel properties (favorites, hidden channels, numbers and so on), so you
can move them to another device or restore them after reinstalling the app. All options are in
`Settings > Extended settings > Backup and restore` (hidden in `Simplified mode`: switch to `Normal mode` in
`Settings > Extended settings > User experience level`).

## Backup by a code

1. Choose `Backup current configuration`.
2. Choose what to keep: `Everything`, or mark the parts yourself (`All active providers`, `Settings`,
   `channel properties`, `Media library`) and press `Apply`.
   - `Do you wish to add a password to protect the data?`: the backup is encrypted, and the password is asked when it
     is restored.
   - `Delete backup data immediately after restore (only allow restoring once)`: the code works only once.
3. Write down the code the app shows (it is also copied to the clipboard).

To restore, on the other device open the same section, choose `Load a previously made configuration backup` and enter
the code. Then choose what to restore: `Everything`, only the providers (`Provider`, or `Provider (Merge data)` to add
them to the providers you already have), `Settings` or `channel properties`. The app restarts after restoring settings.

Anyone who knows the code can restore the backup, so do not share it, or protect it with a password.

## How long a backup is kept {#how-long-does-backup-in-a-cloud-available}

- **A backup by a code** is kept for at least 7 days (the exact time may vary). Restore it within that time, or
  keep one of the other kinds for longer.
- **A backup in your ottnav account** (since 1.7.5.2): one backup per device of your account. It is kept while the
  device is in your account and your Premium is active, and only you can restore it.
- **A backup on your own server** is kept as long as you keep it.

## Backup in your ottnav account

Open `Settings > Extended settings > Backup and restore > Premium (Backup and restore)` (or `Settings > Premium`) and
log in. The `Backup and restore` section of the account menu lists the backups of your devices with their dates:

- `Backup current configuration` saves everything of this device (it replaces its previous backup).
- Choose the backup of any of your devices to `Load a previously made configuration backup` from it, or to delete it.

See also [Moving to a new device]({% link _faq/basics/move-to-new-device.md %}).

## Other backup options

`Other backup options` has:

- `Use user-provided server for storing data (API)`: sends the backup to a link of your own server and loads it from
  there. How to set up such a server: [Backups on your own server]({% link _faq/business/own-backup-server.md %}).
- `File on the current device`: saves the backup to a file and loads it from a file. Only in the version of the app
  from our website, and on a TV only in `Expert mode`: most Android TV devices cannot pick files reliably, see
  [Local files for playlists, backups and more]({% link _faq/features/local-files.md %}).

## Restoring does not work

- `Password does not match`: the backup was made with a password; enter it exactly.
- `Error occurred` right after entering the code: the code is wrong or the backup has expired.
- After restoring providers, the app may open a provider and ask for your login or password: the person who made the
  backup left them out for you to fill in.
