---
title: "My own background image"
section: features
order: 320
legacy: [i-want-to-use-my-own-background-wallpaper-image]
summary: "Set the background (wallpaper) of the main screen: built-in gallery, random with timed change, or your own image by URL."
---

The background of the main screen is set in `Settings > Visual style > Background image (wallpaper)`:

- `Select from gallery`: one of the built-in images.
- `Random choice`: a random built-in image; `Refresh periodically` changes it every 1 to 12 hours.
- `URL address`: your own image from the internet ([Premium]({% link _faq/premium/what-premium-unlocks.md %})).
- `Disable`: no background image.

## Using your own image

The app needs a direct link to the image file, not to a web page that shows it. Upload the image to any image hosting
or cloud storage that gives a direct link, for example:

1. Open `https://imgur.com/upload` and upload your image.
2. Open the uploaded image, right-click it (or long tap on a phone) and copy the image address. A direct link looks like
   `https://i.imgur.com/SomeID.jpg`.
3. In the app choose `URL address` and paste the link.

The app loads the image before saving the link. If it cannot load it, you get `Error occurred` and the input opens
again: check that the link opens the picture itself in a browser.

To change the picture later without touching the device, keep the same link and replace the file behind it. A link
with parameters (`...?something`) is not cached, so the app picks up the new picture.
