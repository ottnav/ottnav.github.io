---
title: "Updates, beta and alpha versions"
section: basics
order: 40
legacy: [cannot-update-to-a-newer-version-or-how-to-update-to-beta-versions]
summary: "How the app updates, how to check for updates, and how to get beta or alpha versions (standalone build only)."
---

Store builds (Google Play, Aptoide, Huawei AppGallery) are updated by their store. The standalone build updates
itself. Beta and alpha versions exist only for the standalone build.

## Release stages

- **alpha**: an early test version, often skipped.
- **beta**: a test version of the next release.
- **stable**: the release for everyone, in all stores.

## Checking for updates in the standalone build

The standalone build checks for a new version by itself from time to time, downloads it and starts the installation
(Android may ask you to confirm). To check right now: `Settings > About app > Check for updates`.

## Getting beta or alpha versions

1. Install the standalone build: [Where to get the app]({% link _faq/about/downloads.md %}).
2. Open `Settings > About app > Update source` and choose `beta` or `alpha`.
3. Choose `Check for updates`.

To go back, choose `stable` there. The next stable release that is newer than the beta you have will install as
usual; Android does not allow installing an older version over a newer one.

`Update source` and `Check for updates` are there on Android 7 and newer. `Update source` is hidden in
`Simplified mode` (`Settings > Extended settings > User experience level`).
