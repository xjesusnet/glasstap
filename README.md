<p align="center">
  <img src="docs/images/hero.jpg" alt="Meta glasses sending a tap to Gemini on a phone" width="100%">
</p>

<h1 align="center">GlassTap</h1>

<p align="center">
  <b>Free your Meta glasses from Meta's defaults. Your glasses, your apps.</b><br>
  Meta only lets the temple tap talk to Meta AI. GlassTap takes the tap back:
  tap for <b>Gemini</b> (quick question or Gemini Live), tap for your music
  (<b>YouTube Music</b>, <b>Spotify</b>, Amazon Music… playback resumes on open),
  or assign single, double and triple tap to any AI app, any music app,
  or any installed app at all.<br>
  A tiny, free, unofficial Android app. The phone can stay in your pocket.
</p>

<p align="center">
  <a href="https://github.com/xjesusnet/glasstap/releases/latest/download/GlassTap.apk"><img src="https://img.shields.io/badge/Download-latest%20APK-6750A4?style=for-the-badge&logo=android&logoColor=white" alt="Download the latest APK"></a><br>
  <a href="https://github.com/xjesusnet/glasstap/releases/latest">Latest release</a> ·
  <a href="https://github.com/xjesusnet/glasstap/releases/latest/download/GlassTap.apk">GlassTap.apk</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/for-Meta%20glasses-0866FF" alt="For Meta glasses">
  <img src="https://img.shields.io/badge/Android-13%2B-3DDC84?logo=android&logoColor=white" alt="Android 13+">
  <img src="https://img.shields.io/badge/size-~125%20KB-informational" alt="About 125 KB">
  <img src="https://img.shields.io/badge/internet%20access-none-success" alt="No internet access">
  <img src="https://img.shields.io/badge/ads%20%26%20tracking-none-success" alt="No ads or tracking">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license">
</p>

---

## This fork

Based on [hyperchat99999/glasstap](https://github.com/hyperchat99999/glasstap)
and the double-tap fix from
[tilarso/glasstap](https://github.com/tilarso/glasstap/tree/fix/end-live-on-double-tap).
The point of this fork: **your glasses, your apps.** Meta's own options for
the temple are basically Meta AI or a short custom instruction to Meta AI.
Here every tap is yours to assign — a different AI, your music, whatever
you actually use — on any Android 13+ phone. And because it works by
listening for standard Bluetooth media-button taps, it may well work with
other smart glasses or Bluetooth headphones that send the same
play / next / previous commands, although that is not fully tested yet.

- **Single, double and triple tap** can each start a quick Gemini question,
  Gemini Live, any installed app (searchable picker), or nothing.
  Defaults: single tap = quick question, double tap = Gemini Live,
  triple tap = nothing.
- **Per-tap sound feedback**: none, beep, double beep, or a spoken word.
- **Music apps resume playback** when opened from a tap: if the chosen app
  looks like a music app (YouTube Music and variants, Spotify, Amazon Music,
  or a package ending in `.music`), GlassTap steps aside and sends PLAY so
  what you had paused starts again.
- **Music grace period** after pausing: None, 5-300 seconds, or custom,
  before taps go back to Gemini.
- The home screen always shows what each tap currently does.
  To leave Gemini Live, say "exit".

No accessibility service and no notification access are used.

## At a glance

| | |
|---|---|
| 👆 **Tap once** | By default, a quick Gemini question. Change it in Settings. |
| ✌️ **Double-tap** | By default, a Gemini Live conversation. Say "exit" to leave it. |
| 👆👆👆 **Triple-tap** | Nothing by default. Assign any installed app, for example your music app, and playback resumes when it opens. |
| 🔒 **Phone locked or in a pocket?** | Live starts without unlocking if your glasses are a trusted device (see below). Otherwise Gemini answers a quick question or asks you to unlock. While the phone is covered, the screen stays off. |
| 🎵 **Music or a call?** | Taps control them as usual. Gemini only answers when nothing else is playing. |
| 🔋 **Battery** | It sleeps while your glasses are away and wakes when they connect. |

<p align="center">
  <img src="docs/images/screen-setup.png" width="30%" alt="Setup: a few quick permissions">
</p>

## Why this exists

Meta's smart glasses are great for keeping your hands free and your eyes up, but their built-in assistant isn't the one everyone wants. If you use **Gemini**, the way to reach it hands-free was missing: you had to pull out your phone, unlock it and press a button.

GlassTap fills that gap. One tap on the frame, and you're talking to Gemini.

## What you can do with it

- **Ask anything while walking, cooking or carrying things**, without touching your phone.
- **Have a real back-and-forth.** Gemini Live is a full conversation, so you can interrupt and ask follow-ups.
- **Keep your phone in your pocket or bag.** While the phone is covered, the app uses the proximity sensor to keep the screen off, so nothing gets pressed by accident.
- **Choose what each tap does:** single, double and triple tap can each start a quick Gemini question, a Gemini Live conversation, any installed app, or nothing, with an optional beep or spoken word so you know which tap landed.
- **Choose what happens when you finish:** go back to the home screen, or keep the conversation on screen.
- **Switch it on or off from Quick Settings** with its own tile.

## How it works

```mermaid
flowchart LR
    A["👓 Tap on your glasses"] --> B["📱 GlassTap<br/>hears the tap"]
    B --> C["✨ The action you chose<br/>for that tap runs"]
    C --> D["🎵 Music or a call starts"]
    D --> E["⏸️ GlassTap steps aside,<br/>taps control playback"]
```

In plain words:

1. **A tap on your glasses is a "play" button.** When nothing is playing, GlassTap quietly holds that button, so a tap reaches it instead of a music app.
2. **When a tap arrives, it runs the action you chose for it**: a quick Gemini question, Gemini Live (through Gemini's own widget, the same way you would start it yourself), any installed app, or nothing.
3. **To leave Gemini Live, say "exit".** On some phones a double-tap hang-up does not close Live, so this fork does not rely on it.
4. **When music plays or a call comes in, the app steps aside**, so your taps play and pause as normal.

The app has **no internet permission and no microphone permission**. It never hears what you say; Gemini does, as it always would.

## Get started

1. **Get the app file.** Download the [latest APK](https://github.com/xjesusnet/glasstap/releases/latest/download/GlassTap.apk) and open it on your phone. (Every push is also built by GitHub Actions as the `GlassTap-debug` artifact, and you can build it yourself, see below.)
   - Android will ask you to allow installs from your browser or file manager, and **Google Play Protect** may warn that the app isn't from the Play Store. Both are normal for apps installed outside the store.
2. **Open GlassTap** and go through the four setup items:
   - **Open Gemini from any screen** (Android calls it *Display over other apps*): lets the app open Gemini while you're in another app or on the lock screen. If the switch is greyed out as a "restricted setting", open **Settings → Apps → GlassTap**, tap **⋮** at the top right, choose **Allow restricted settings**, and try again.
   - **Connect to Gemini Live**: a one-time OK to use Gemini's own Live widget button.
   - **Keep working in the background** (recommended): stops your phone from putting the app to sleep.
   - **Show a small status notification** (recommended): helps Android keep the app running while your glasses are connected.
3. **Connect your glasses** and **tap once** to ask Gemini a quick question. 👋
4. **Double-tap** for a Gemini Live conversation, and say **"exit"** to leave it. In **Settings** you can reassign every tap, including triple-tap.

> [!TIP]
> **Want Gemini Live without unlocking your phone?** Add your glasses as a trusted device in your phone's lock-screen settings (**Extend Unlock**, **Smart Lock** or similar). Gemini Live can't run on a locked phone, so this is what makes it work from your pocket. Keep in mind that it keeps your phone unlocked while your glasses are connected and nearby. If you'd rather not, choose **Settings → If your phone asks to unlock**: ask a quick question instead, or unlock first.

> [!IMPORTANT]
> **Some phone brands (vivo, iQOO, Xiaomi, OPPO, OnePlus, Samsung and others) put background apps to sleep aggressively.** If taps stop working when your phone is in your pocket, open the app's battery settings and allow it to run in the background. The app's setup screen links straight there.

<details>
<summary><b>How to check the app file and its permissions</b></summary>

- **Permissions:** the app's [`AndroidManifest.xml`](AndroidManifest.xml) declares neither `INTERNET` nor `RECORD_AUDIO`. On your phone, **Settings → Apps → GlassTap → Permissions** shows no microphone access.
- **File check:** build the APK yourself from this code (see below) if you want to be sure what you install matches the source.
</details>

## What you need

| | |
|---|---|
| **Phone** | Android 13 or newer |
| **Gemini** | The Google Gemini app, signed in, with Gemini Live available in your region |
| **Glasses** | **Meta smart glasses only**, such as Ray-Ban Meta. The app wakes up when glasses with "Meta" in their Bluetooth name connect. If you've renamed yours, switch **Settings → Works with** to **Any Bluetooth headset** |

**Tested so far:** the original on Ray-Ban Meta glasses with a vivo / iQOO phone on Android 17; this fork's configurable taps and music autoplay on Meta Adventurer glasses with an Honor Magic V5.

Other phones and Android versions should work but haven't been checked yet.

> [!NOTE]
> **Updates can break it.** GlassTap starts Live through Gemini's own home-screen widget and listens for the tap your Meta glasses send. A future Gemini, Meta glasses or Android update could change either, and the app may stop working until a matching GlassTap update arrives here.

 If it works (or doesn't) on your setup, open an issue in this repository saying which phone and glasses you use, so this list can grow.

## Questions

<details>
<summary><b>Do my glasses' other features still work?</b></summary>

Yes. When nothing is playing (and once the music grace period you set has passed since you paused), taps run the actions you chose. Your glasses' own voice assistant, camera and calls work as before, and so do music controls while something is playing: while music plays, double-tap is "next track" and triple-tap is "previous track", as usual.
</details>

<details>
<summary><b>Does it drain my battery?</b></summary>

Not noticeably. While your glasses are disconnected it rests completely. While they're connected it waits quietly for a tap and uses very little. Gemini Live itself uses what it always uses.
</details>

<details>
<summary><b>Does it listen to me or send anything anywhere?</b></summary>

No. The app has no internet access and no microphone access. It can't send data anywhere, and it collects nothing. Your conversation is between you and Gemini, under Google's own Gemini privacy terms.
</details>

<details>
<summary><b>I tapped, but nothing happened.</b></summary>

- Check that the app shows **Ready** and your glasses are connected.
- Make sure no music or video was paused recently: for the grace period you set in Settings (30 seconds by default), taps still go back to the music.
- Allow **background running** for the app (see the note under "Get started").
- Try **Settings → Test without the glasses**, which opens Gemini after 10 seconds so you can lock your phone first.
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

Like any other app: long-press its icon and choose **Uninstall**. That removes its permissions and its Quick Settings tile too. If you added your glasses as a trusted device for Extend Unlock or Smart Lock, remove them there as well if you no longer want the phone to stay unlocked near them.
</details>

<details>
<summary><b>Why isn't it on the Play Store?</b></summary>

It's a small, free community project. Installing the APK from the Actions artifact takes a minute, and you can build it yourself from this code if you prefer.
</details>

## Build it yourself

No Android Studio or Gradle needed: one script and the Android SDK command-line tools.

```bash
# needs JDK 17+, Python 3, and an Android SDK with "platforms;android-36" and "build-tools"
export ANDROID_HOME=/path/to/android/sdk
bash build.sh            # -> GlassTap.apk (signed with your debug key)
adb install -r GlassTap.apk
```

To sign with your own release key, set `RELEASE_KEYSTORE`, `RELEASE_KEY_ALIAS` and `RELEASE_KEYSTORE_PASS` before running `build.sh`. Every push is also built by GitHub Actions.

**Where things live:**

| File | What it does |
|---|---|
| `TapService.java` | Holds the glasses' taps, runs the action chosen for each, steps aside for music and calls, resumes music apps |
| `AssistActivity.java` | Opens Gemini from any screen, including the lock screen |
| `LiveWidget.java` | Presses Gemini's own "Live" widget button |
| `MainActivity.java` | The app's three screens: setup, home and settings |
| `GlassesTile.java` | The Quick Settings tile |

## Make it better

This is free for anyone to use, change and share. Ideas and fixes are very welcome:

- 🐛 **Found a problem?** Open an issue in this repository and say which phone and glasses you use.
- 👓 **Using a different Meta glasses model or phone?** Tell us how it went, so the list of tested devices can grow.
- 🛠️ **Want to add something?** Fork it and send a pull request.

Ideas for later:
- **One tap per turn:** each tap asks one question in the same conversation, with nothing listening in between.
- More tested Meta glasses models and phone brands.
- Translations.

## License

[MIT](LICENSE): free to use, copy, modify and share, including in your own projects.

---

<sub>GlassTap is an independent, unofficial project. It is not affiliated with, endorsed by or sponsored by Google, Meta or EssilorLuxottica. Gemini and Android are trademarks of Google LLC. Ray-Ban is a trademark of Luxottica Group S.p.A. Meta is a trademark of Meta Platforms, Inc. Product names are used only to describe what the app works with.</sub>
