---
title: "Starting the app when the device boots"
section: features
order: 350
legacy: [auto-start-on-device-reboot]
summary: "Start application on device boot: open the app after a TV box reboots or wakes up; Android 10+ permissions."
---

On a TV, a box or a tablet, turn on
`Settings > Extended settings > System settings > Start application on device boot`
([Premium]({% link _faq/premium/what-premium-unlocks.md %})). The app then opens after the device boots, and also when
the device wakes up from standby while the app is not on screen.

- The option is not offered on phones.
- `System settings` is hidden in `Simplified mode`: switch to `Normal mode` in
  `Settings > Extended settings > User experience level` first.

## The app does not start

Android limits apps that open a screen from the background, more with each new version, and whether the start works
depends on the firmware of your device. Check, in this order:

1. When you turn the option on, the app asks for permissions. On Android 10 and newer it opens the system screen
   `Display over other apps` (`Appear on top`): allow it for OTT Navigator. Without it the start is dropped.
2. Open the app once by hand after installing or updating it: Android does not start an app that was never opened.
3. If it still does not start, enable the developer options of the device (in the device settings, `About` >
   `Build number`, press it 7 times), then in `Developer options` turn on `Allow background activity starts`, if your
   device has it.

If you want the app to open a channel by itself after it starts, see
`Settings > Extended settings > Automatically start last played channel`.
