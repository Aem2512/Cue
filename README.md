<div align="center">

# ◉ Cue

**Beautiful, quiet notifications for a sleeping screen.**

When a notification arrives while your phone is locked, Cue gently wakes the screen to show just what matters: the app icon or contact photo, the sender and the message, over pure black or your blurred lock screen. Raise the phone or tap, and it's gone.

[![Release](https://img.shields.io/github/v/release/Aem2512/Cue?label=download&color=34C759)](https://github.com/Aem2512/Cue/releases/latest)
![Android 12+](https://img.shields.io/badge/Android-12%2B-0A84FF)
![Made for ColorOS](https://img.shields.io/badge/style-ColorOS%2017-8E5CF7)

</div>

<p align="center">
  <img src="docs/screenshots/black.jpg" width="260" alt="A notification on a black screen">
  &nbsp;
  <img src="docs/screenshots/blurred.jpg" width="260" alt="A notification over the blurred lock screen">
  &nbsp;
  <img src="docs/screenshots/message.jpg" width="260" alt="Stacked messages with a contact photo">
</p>

## How it feels

The icon grows out of a single point, holds still while you read, then dissolves into your lock screen. No banners, no buzzing lights, nothing to swipe away. Inspired by the ambient notification tweaks of the iOS jailbreak era, rebuilt natively for Android.

## Features

**On the lock screen**
- Wakes the screen only for new notifications, and only while it's off
- **Black or Blurred Background**: the real lock screen blurred behind the icon, with a soft vignette that melts into the bezel
- **Contact photos** for messages, and notifications from the same app **stack** with a red count badge
- **Show Content** per app: hide the message text for the apps you choose
- Follows Android's own lock-screen privacy setting

**Unlocking stays natural**
- Face and fingerprint unlock keep working while Cue is showing
- **Tap Icon to Open**: unlock with your usual method and go straight to that chat or video
- **Dismiss on Raise** and **Return to Sleep** when you're done

**Make it yours**
- Timeout, icon size and text size
- Icon packs and icon shapes (squircle, circle, rounded square or original)
- **Show with Smartwatch Connected** on or off
- **Fine Tuning** with a live preview: blur strength, darkness, vignette, spacing and animation timing
- Works with [Noctis](https://github.com/Aem2512/Noctis): its dots ripple out from the icon when a notification arrives

**Under the hood**
- Battery saver aware: plain black, no blur, when it's on
- **Classic Mode** for phones that won't let the layer wake the screen (used automatically on some Samsung phones)
- In-app updates from GitHub releases, verified against Cue's signing key
- Settings backup, import and reset

## Settings

<p align="center">
  <img src="docs/screenshots/settings.jpg" width="260" alt="Settings">
  &nbsp;
  <img src="docs/screenshots/settings-2.jpg" width="260" alt="Test notifications, Updates and Advanced">
  &nbsp;
  <img src="docs/screenshots/advanced.jpg" width="260" alt="Advanced settings">
</p>

Settings are built with ColorOS 17 style components, with a logo card that breathes in your accent colour and stretches when you pull down. Five test buttons let you preview a notification, a message, a stack, stacked messages and two apps at once.

## Install

1. Download the latest `Cue-x.y.z.apk` from [Releases](https://github.com/Aem2512/Cue/releases/latest) and install it.
2. Open Cue. The setup guide walks you through:
   - **Notification Access**, so Cue can see new notifications
   - **Allow restricted settings**, which Android requires for apps from outside the Play Store: App Info › ⋮ › Allow restricted settings
   - **Accessibility**, so Cue can appear over the lock screen and wake or lock the screen
   - **Battery: Unrestricted**, so the system doesn't stop it
   - On ColorOS, allow Cue in **Phone Manager**, and turn off the system's own "wake screen for notifications" option
3. Tap **Send Test Notification**, then lock your phone.

Later updates install from **Settings › Updates**.

## Privacy

- Notification content never leaves your phone.
- The only internet use is checking GitHub for Cue updates, which you can turn off.
- Debug Logging, when you turn it on, records app names and events only, never what a notification says.

## Building

Cue is native: Java for the lock-screen layer and services, and Kotlin with Jetpack Compose for Settings. The settings screens use [COUI17](https://github.com/TIANLI0/COUI17), a community ColorOS 17 component library.

GitHub Actions builds the app as a module of a pinned COUI17 checkout, then signs and publishes it in a separate job that is the only one with access to the key. See [`.github/workflows/build.yml`](.github/workflows/build.yml). Release notes come from [`CHANGELOG.md`](CHANGELOG.md).

## License

Cue is free software under the [GNU General Public License v3.0](LICENSE). You can use, study, change and share it. If you share a modified version, it must stay open source under the same license.

Cue was called Ambient before version 1.4.0.
