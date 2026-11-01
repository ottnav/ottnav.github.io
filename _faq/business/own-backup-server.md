---
title: "Backups on your own server"
section: business
order: 490
legacy: [backup-directly-to-your-server-for-you-andor-your-clients]
summary: "Save app backups to a URL on your own server (HTTP POST) and restore them from a URL, for you or your clients."
---

The app can save a backup to your own server instead of ours, so you keep the data under your control, for yourself or
for your clients.

The option is in `Settings > Extended settings > Backup and restore > Other backup options > Use user-provided server
for storing data (API)`. It is in the standalone and Aptoide builds; the Google Play and Huawei AppGallery builds do
not have it. `Backup and restore` is hidden in `Simplified mode`.

## Saving a backup

Choose `Backup current configuration`, enter the URL of your script, choose what to include (and, if you like, a
password) and confirm. The app sends the backup as the body of an HTTP `POST` request
(`Content-Type: text/plain; charset=utf-8`). It reports success only when your server answers with HTTP status `200`.

A minimal acceptor script in PHP that saves the backup to a `backup.nav` file next to it:

```php
<?php
$data = file_get_contents("php://input"); // the body of the POST request
file_put_contents("backup.nav", $data);   // overwrites backup.nav in the script's folder
```

## Restoring a backup

Choose `Load a previously made configuration backup` and enter a URL that returns the saved backup on a plain `GET`
request, for example the address of the saved file: `https://example.com/backups/backup.nav`. The app downloads it and
asks what to restore. If the backup has a password, the app asks for it.

Keep in mind that a backup contains provider logins and passwords: protect the folder on your server, or give the
backup a password.

Other kinds of backups: [Backup and restore]({% link _faq/features/backup.md %}).
