---
title: "iPhone says it can shoot 24MP. We left it off the scanner's menu, because that photo doesn't exist yet when you press the shutter"
date: 2026-12-29T09:30:23+09:00
app: "superscanner"
tags: ["devlog", "image-processing"]
summary: "You can now choose the photo size on the capture screen, but not 24MP on iPhone. It is composited later rather than read off the sensor, and getting it would send every scanned page through the photo library."
---

SuperScanner now lets you choose the photo size as you shoot: larger for small print, smaller for a quick note. An iPhone with a 48MP camera should offer 5, 8, 12 and 48MP. From iPhone 15 on, the camera also lists 24MP. We left that one out on purpose.

## The menu only offers what really works

Sizes are shown as numbers, not "high, medium, low", which would mean something different on every phone. The list starts from what the camera reports, minus anything too large for this device's memory. If only one size is left, there is no button. Until you choose, photos come out at the same size as before.

By that rule 24MP belonged on the menu: iOS lists 5712 × 4284.

## 24MP is not a size the sensor produces

| Size | How it is made |
|---|---|
| 12MP | Pixels are read in groups of four: more light, less noise |
| 48MP | Every pixel is read on its own: more detail |
| 24MP | A 12MP image fused from several frames, with detail added from one 48MP frame |

That takes time. Apple only offers it when a capture prioritizes quality, and the `AVCapturePhotoOutput` header adds another condition: 24MP is only delivered through deferred photo delivery.

## Getting it would send every scan through the photo library

With deferred delivery, the app gets a lightweight stand-in when the shutter fires. The finished photo is made only after that stand-in is saved to the user's photo library, either when someone asks the library for it or when the system decides heat and battery allow.

That suits a camera app. A scanner needs the photo right away, to find the page and flatten it. It would also leave a picture of every receipt and contract in the photo library, and need permission to read the library to get the result back. Today the app adds a picture there only when you ask it to.

## Three alternatives that lost

- **Offer 24MP and take whatever arrives.** The size is a request, and a smaller photo may come back. The number on the button would be wrong.
- **Flatten the stand-in, then redo it when the final photo arrives.** It still goes through the library, and the photo changes underneath corners and colors you have already set.
- **Shoot 48MP and scale it to 24MP.** This works, and it is how the app makes 8MP and 5MP from 12MP. It won't match Apple's composite, and it should take as long to shoot as 48MP. What it saves is storage, so it waits until 48MP files prove to be a burden.

## Being on the list was not enough

A size in `supportedMaxPhotoDimensions` is one you may ask for, not one you will get. The condition for 24MP was a single line at the end of the notes on `maxPhotoDimensions`.

## Where it stands

The menu is in both the iOS and Android apps. The simulator has no camera, so we have yet to check on a real iPhone that 48MP is saved at full size, and how long it takes. Apple's documentation doesn't say what size arrives if you ask for 24MP without deferred delivery, and we haven't measured it.

Reference: [WWDC26, "Implement high resolution photo capture"](https://developer.apple.com/videos/play/wwdc2026/304/)
