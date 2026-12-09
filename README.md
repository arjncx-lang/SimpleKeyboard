<p align="center">
  <img src="https://raw.githubusercontent.com/arjncx-lang/SimpleKeyboard/main/assets/logo.png?v=1" width="120" alt="SimpleKeyboard Logo" />
</p>

<h1 align="center">SimpleKeyboard</h1>

<p align="center">
  A free, open-source, offline, privacy-first Android keyboard APK built on the AOSP LatinIME and HeliBoard engine with zero ads, zero tracking, and no cloud bloat.
</p>

---

## Why SimpleKeyboard

Stock OEM keyboards and cloud keyboards like Gboard consume ~180 MB of RAM, bundle heavy AI/telemetry models, and phone home in the background. **SimpleKeyboard** gives you the stability and speed of AOSP LatinIME and HeliBoard in a clean, offline, customizable package:

- **100% Offline & Zero Bloat:** No internet permission, no ads, no analytics, and no background cloud sync.
- **Rock-Solid Multi-Touch Typing:** Powered by AOSP `PointerTracker` rollover, gap-free key hitboxes, and hardware-accelerated key previews.
- **Quick Emoji Access:** One-tap Emoji key directly to the left of the Spacebar, with populated default recents, categories, and inline emoji search.
- **Customizable Layout & Height:** Resize keyboard height, toggle the dedicated number row, customize themes (Material You, rounded, light/dark), and adjust padding cleanly.
- **Clipboard History & Gesture Controls:** Built-in clipboard manager, Spacebar cursor sliding, Backspace word delete, and optional gesture typing.

## Screenshot

<p align="center">
  <img src="https://raw.githubusercontent.com/arjncx-lang/SimpleKeyboard/main/assets/screenshot.png?v=1" width="320" alt="SimpleKeyboard Screenshot" />
</p>

## Download

Grab the latest `SimpleKeyboard-v1.0.0-release.apk` from the [Releases](https://github.com/arjncx-lang/SimpleKeyboard/releases) tab, install it on Android, enable **SimpleKeyboard** in **Settings -> System -> Keyboard**, and switch to it.

## Build from Source

```bash
./gradlew assembleRelease
```

Built from the open-source [HeliBoard](https://github.com/Helium314/HeliBoard) / AOSP LatinIME foundation (GPL-3.0).

## FAQ

**Is SimpleKeyboard free and open source?**
Yes. SimpleKeyboard is completely free, open-source (GPL-3.0), and contains zero ads, trackers, or in-app purchases.

**Does SimpleKeyboard need internet permission?**
No. Everything runs 100% offline on your device, including typing, emoji recents, clipboard history, and spellcheck.

**How is SimpleKeyboard different from Gboard?**
Gboard bundles cloud services and heavy on-device models that consume around 180 MB of RAM. SimpleKeyboard uses the lean AOSP/HeliBoard engine with zero background tracking, customizable height, and an instant one-tap Emoji key next to Spacebar.

**Can I resize the keyboard height and add a number row?**
Yes. Open SimpleKeyboard Settings to adjust keyboard height, bottom padding, Material You themes, number row visibility, and vibration/sound feedback.
