---
title: "A scheduled recording did not start, or parts are missing"
section: recording
order: 400
legacy: [scheduled-recording-did-not-start-or-some-parts-are-missing]
summary: "Recording \"Missed\", \"Interrupted\", \"Partly recorded\": the device slept, the app was closed, or the stream broke off."
---

## The device must stay on

A recording stops when the device turns off or goes to deep sleep, and a scheduled one does not start then (it is
marked `Missed`). On many TV boxes the power button of the remote only turns the screen off, and recording goes on.
But some devices cut the network in standby (Google TV low power standby, Fire TV), and then nothing records.

When you start a recording, the app tells you what it knows about your device:

- `This device turns off the network in standby: a recording stops when it goes to sleep. Turn off only the TV, or
  change the energy mode in the system settings`
- `On this device a recording already broke off while the screen was off: keep the device on while it records`

What helps: turn off only the TV (not the box), or change the energy / standby mode of the device in its system
settings so that it keeps the network on.

## The app was closed at the start time

On some devices Android does not start a closed app at the scheduled time:

- If `Settings > Recordings` shows `Start recordings on time`, choose it and allow the permission (Android 12 and newer).
  Without it a scheduled recording may not start while the app is closed.
- Allow notifications for the app when it asks: Android shows a recording in a notification while it runs.
- If it still fails, exclude the app from battery optimization, or just leave the app running.

When you leave the app with Back while something records, the recording goes on in the background.

## Parts are missing

When the stream breaks while recording, the app reconnects (with a fresh link from the provider) and goes on writing
the same recording. The missing part is marked, and if the channel has an archive, the app fills it from the archive
after the recording ends.

A recording with missing parts is shown as `Partly recorded`, with
`The stream broke off, some parts are missing`. Open the recording and choose `Details` to see when and why it broke.

## What the states mean

| State | Meaning |
|---|---|
| `Scheduled` | waits for its start time |
| `Recording` / `Downloading` | being recorded now / being saved from the archive |
| `Recorded` | complete |
| `Partly recorded` | complete, but some parts are missing (see above) |
| `Missed` | `The device was off or asleep at the start time` |
| `Not recorded` | failed; the reason is shown below it (see [A channel cannot be recorded]({% link _faq/recording/cannot-record.md %})) |

`Interrupted: the app or the device was turned off` means the recording stopped in the middle because the app or the
device stopped.
