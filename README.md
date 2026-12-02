# SmartCam for Rokid AI Glasses

**SmartCam turns Rokid AI Glasses into a hands-free camera that records continuously, keeps the moments you care about, and exports them as one finished video.**

Instead of filling the library with many short interval clips, SmartCam records in the background and combines the selected moments automatically. You can mark highlights while they happen, recover recent moments after they happen with Total Recall, add music, create a smooth 3× accelerated edit, or export a centered 4:3 landscape crop with Pro.

[Download the signed APK](https://github.com/ShaBP/smartcam-rokid-apk/releases/download/v2.2.10/SmartCam-Freemium-v2.2.10.apk) · [Activate Pro](https://smartcam-pro.pages.dev/)

## SmartCam in action

<p align="center">
  <img src="assets/smartcam-dolomites-preview.png" alt="Four green SmartCam interface views over a Dolomites hiking trail: recording modes, Total Recall, live recording controls, and export settings" width="720">
</p>

*SmartCam interface preview with an edited outdoor background.*

## How it works

1. **Start recording.** SmartCam records in one-minute background segments.
2. **Keep the useful moments.** In timed mode it automatically keeps short clips at your chosen interval. Press **NOW** to add an immediate clip.
3. **Mark highlights.** Pro users can press **MARK** to preserve approximately ten seconds before and ten seconds after the moment. Additional marks can extend the highlight.
4. **Choose what to save.** Save the timed edit, marked moments only, or use **Total Recall** to retain roughly the last three minutes in full together with earlier highlights.
5. **Export one video.** SmartCam joins the selected clips into a single file, avoiding a gallery full of separate interval recordings.

You can pause and resume a session before exporting. All finished videos are written to the glasses' media library under `Movies/Camera`.

## Combine clips recorded by Rokid

On Android 11 or later, open **Combine Interval Clips** and grant **All files access**. Select a session recorded with Rokid’s built-in Interval Recording. SmartCam joins the clips in order into one MP4 with fades between clips and shows export progress.

Free combines at **1×** without added music. Pro adds **Chill** or **Upbeat** music, **3×** export at 30 fps, and a centered **4:3 landscape** crop. Accelerated exports mute the original audio.

**Combine & Replace** removes the original clips after SmartCam verifies the saved MP4. Copy the originals first if you want to keep them.

## Free and Pro

| Feature | Free | Pro |
|---|:---:|:---:|
| Constant Recording (approximately 10 seconds saved per minute in Free) | ✓ | ✓ |
| Combine a Rokid interval session at 1× without added music | ✓ | ✓ |
| Five-second timed clips every minute | ✓ | ✓ |
| **NOW** — capture an extra timed clip | ✓ | ✓ |
| Pause, resume, stop and automatic joining | ✓ | ✓ |
| **MARK** — keep the action around a highlight | — | ✓ |
| **Marked only** export | — | ✓ |
| **Total Recall** — recover the recent past | — | ✓ |
| Additional 3- and 5-minute interval choices | — | ✓ |
| Chill or upbeat soundtrack | — | ✓ |
| 3× accelerated export at 30 fps | — | ✓ |
| Centered 4:3 landscape export | — | ✓ |

SmartCam trims the first second from videos recorded in SmartCam to remove the camera's black fade-in, so gallery thumbnails begin with visible footage. Very short clips retain enough footage to remain playable.

## Export in 4:3 landscape (Pro)

In the save menu or **Combine Interval Clips**, use the format control below music to switch from **Format: Portrait** to **Format: Landscape 4:3**. SmartCam keeps the width of Rokid footage and crops the top and bottom evenly (1080 × 1920 becomes 1080 × 810). Free still exports portrait; **Aspect Ratio Pro** opens activation.

## Music and accelerated export

Pro exports can include one of the bundled offline soundtrack collections:

- **Chill** for a quieter edit
- **Upbeat** for a more energetic edit

The soundtrack runs continuously across cuts and is fitted to the final video's duration. **Accelerate ×3** produces a 30 fps time-lapse-style export without the original audio; it can be used with or without music.

## Download and install

Download the signed APK from the [v2.2.10 release](https://github.com/ShaBP/smartcam-rokid-apk/releases/tag/v2.2.10).

- Version: **2.2.10**
- Version code: **46**
- Android package: `com.shabp.rokid.intervalrecorder`
- SHA-256: `e031adae1f70d65097049ec4df28e601e7be18551e63febcc5ec8fa76b3c340b`

You can install the APK wirelessly from **Toolbox** in the Hi Rokid app. For an ADB installation, enable developer access on the glasses, connect them to your computer, and run:

```sh
adb devices
adb install -r SmartCam-Freemium-v2.2.10.apk
```

Use `adb install -r` when updating an existing SmartCam installation. This APK uses the original SmartCam signing certificate, so an in-place update keeps the app's existing data. Grant camera and microphone permissions when prompted.

## Activate Pro

1. Open SmartCam's **Pro** screen on the glasses.
2. Note the device activation code.
3. Open the SmartCam website linked above on a phone or computer.
4. Enter the code and complete the one-time purchase.
5. Return to SmartCam; activation is detected automatically.

The limited-time launch price is **$4.99 USD**, paid once. No subscription is required.

## Compatibility, storage and privacy

- Designed for **Rokid AI Glasses** with APK sideloading enabled.
- SmartCam records in portrait **9:16** format.
- Video and audio processing happens locally on the glasses.
- Finished videos are saved to `Movies/Camera`.
- Internet access is used for Pro activation and entitlement checks, not for uploading recordings.
- Temporary recording segments are managed by the app and are not intended as permanent gallery files.
- Camera and microphone permission are required for video recording with sound.

Recording and audio-consent laws vary by location. Use SmartCam responsibly and respect the privacy of people around you.

## About this repository

This repository is the official public distribution point for the signed SmartCam APK and installation documentation. It does not contain the proprietary application source code.

Copyright © 2026 ShaBP Labs. SmartCam is proprietary software.
