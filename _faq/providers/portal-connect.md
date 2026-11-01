---
title: "A portal does not connect, but works in another app"
section: providers
order: 110
legacy: [fail-to-connect-to-the-portal-however-it-works-well-in-the-other-app]
summary: "Stalker / MAC portal or Xtream Codes fails here but works in STBEmu: check the address, MAC, device_id, User-Agent."
---

Usually the provider expects exactly what the other app sends: an exact device, a `device_id`, a
particular `User-Agent`. Go through these steps.

## 1. Check what you typed

- `URL address`: exactly as the provider gave it, including `http://` or `https://`, the port, and the path
  (`/stalker_portal/c/`, `/c/`). A missing or extra `/c/` is the most common mistake.
- `MAC`: the one registered with your provider, not the one the app filled in, unless you registered that one.
- `Login` and `Password` (Stalker Portal, Xtream Codes): upper and lower case matter.
- Choose the right template: [Which provider template to choose]({% link _faq/providers/choose-template.md %}).

To edit, open `Settings > Provider`, select the provider and choose `Edit`.

## 2. Copy the device details from the working app

Many portals check what box is connecting. On the provider editing screen open `Provider properties` and enter the
same values the working app uses: `device_id`, `device_id2`, `sn` (serial number), `stb_type` (for example `MAG250`),
`hw_version`, `signature`, and `User-Agent (API)` / `User-Agent (Content)` if the provider requires particular ones.
Then choose `Save`.

Look for these values in the profile settings of the working app.

## 3. Check the account itself

- A portal may allow one device at a time: if another app or box is connected with the same MAC address, close it.
- Make sure the subscription is still active.
- If channels load but do not play, see [Streams do not play: 401, 403, other 4xx and 5xx errors]({% link _faq/connection/http-errors.md %}).

## 4. Still not working: send us a network capture

Record what the working app sends, so support can be added for your provider:

1. Install a network capture tool or a proxy, such as `Wireshark`, and start recording.
2. Open the app that works with your provider (STBEmu preferred).
3. Log in, open the channel list, play a channel, open a movie list.
4. Stop recording and send the capture file to the support email of the app, with the name of your provider and the
   template you tried. Contacts: [Contacts and community]({% link _faq/about/contacts.md %}).

A capture contains your login data: send it only to the app's support.
