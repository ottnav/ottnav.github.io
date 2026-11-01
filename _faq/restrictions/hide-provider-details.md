---
title: "Preparing a device for someone else: hiding provider details"
section: restrictions
order: 530
legacy: [preparing-devices-for-other-users-and-wish-to-hide-provider-details]
summary: "Set up a device for a client or relative and hide the provider settings, names and links behind a service code."
---

If you set up the app for someone else (a client, a relative), you can hide the provider details so they are not
changed or copied. This needs [Premium]({% link _faq/premium/what-premium-unlocks.md %}) on that device.

## Turn it on

1. Set up the providers and everything else first.
2. Open `Settings > Extended settings`. The first line shows the app version (`... released ... days ago`).
3. Press and hold OK on that line (long tap on a touch screen). The `Service` panel opens.
4. Turn on `Hide provider details`.
5. Set a `Service code` (4 digits), so that only you can open the panel again. Without a code, anyone who knows this
   trick can open it.

From now on, a long press on the version line asks for the `Service code` first.

## What it hides

- The `Provider` item of the settings and the provider settings, so providers cannot be added, edited or viewed.
- The `EPG teleguide` and `Media library` sections of the settings, and the external player option.
- Provider names: they are shown as `Provider`, and channels do not show which provider they come from.
- The buttons that lead to the provider settings when a playlist cannot be loaded.

The rest of the app works as usual. To make changes later, open the panel with your code, turn the option off, and turn
it on again when you are done.

To hand over providers without showing the login, you can also prepare a
[backup]({% link _faq/features/backup.md %}) where the login or the password is a single `?`: after restoring it, the app
asks the user to enter their own.

For more protection, also lock the settings with a code:
[Parental control]({% link _faq/restrictions/parental-control.md %}).
