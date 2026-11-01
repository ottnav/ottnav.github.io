---
title: "SSL errors: hostname not verified, chain validation failed"
section: connection
order: 180
legacy: [hostname--not-verified--chain-validation-failed--ssl-error-when-trying-to-playback]
summary: "\"SSL (HTTPS) certificate is invalid\", hostname not verified, trust anchor not found: check the clock, or allow invalid certificates."
---

When a channel does not play because of a certificate, the app shows
`SSL (HTTPS) certificate is invalid. Contact your provider.` followed by details from Android, such as
`Hostname ... not verified`, `Chain validation failed` or `Trust anchor for certification path not found`. When the
playlist or the TV guide fails for this reason, the load report says `The server cannot be reached`.

It means the secure (`https`) connection to the server failed: the server's certificate is expired, self-signed,
issued for another name, or not trusted by your device.

## What to try

1. **Check the date and time of the device.** If the clock is far off, every certificate looks invalid. Turn on the
   automatic date and time in the Android settings.
2. **Old devices** may not trust some newer certificates. If other `https` sites also fail on the device, that is
   likely the cause; the options below still help.
3. **Ask your provider** to fix the certificate, or for an `http://` link instead of `https://`.
4. **Let the app accept invalid certificates**:
   1. Switch to `Expert mode`: `Settings > Extended settings > User experience level > Expert mode`.
   2. Turn on `Settings > Extended settings > System settings > Network > Allow invalid SSL certificates`.
   3. Restart the app (fully close it and open it again).

   The app then no longer checks certificates of any server, so a forged server would not be noticed. Use it only when
   you trust your network and your provider.
