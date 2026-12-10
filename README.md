<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="TalkShelf">
</p>

<h1 align="center">TalkShelf</h1>

<p align="center">
  <strong>A clock, calendar or note in KakaoTalk for Mac’s ad strip — right from the menu bar</strong><br>
  KakaoTalk for Mac keeps a 400 × 100 strip at the bottom of its main window for ads. TalkShelf stops those ads from loading and puts your own clock, calendar, note or picture there instead. Universal app for Apple silicon and Intel Macs.
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/Joowonoil/TalkShelf?label=Latest%20Release&color=5B5BD6" alt="Latest Release">
  <img src="https://img.shields.io/github/downloads/Joowonoil/TalkShelf/total?label=GitHub%20Downloads&color=green" alt="GitHub Downloads">
  <img src="https://img.shields.io/badge/Price-Free-green" alt="Free">
  <img src="https://img.shields.io/badge/Platform-macOS%2026.0+-blue" alt="Platform macOS 26.0+">
  <img src="https://img.shields.io/badge/Architecture-Apple%20Silicon%20%7C%20Intel-purple" alt="Apple Silicon and Intel">
</p>

<p align="center">
  <a href="https://github.com/Joowonoil/TalkShelf/releases/latest/download/TalkShelf.dmg">Download</a> · <a href="https://ramterstudio.com/talkshelf/">Website</a> · <a href="https://github.com/Joowonoil/TalkShelf/issues">Issues</a>
</p>

<p align="center">
  <a href="https://github.com/sponsors/Joowonoil"><img src="assets/sponsor-hamster.svg" alt="Feed the hamster: sponsor the developer on GitHub Sponsors" height="74"></a>
</p>

<p align="center"><b>English</b> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a></p>

> This is the official distribution, documentation and issue-tracking repository for TalkShelf. The app is free. Its source code is private.
>
> TalkShelf is unofficial and is not affiliated with, endorsed by or connected to Kakao Corp.

<p align="center"><img src="assets/promo.jpg" alt="TalkShelf: your own shelf, where the ads were" width="880"></p>

<p align="center"><img src="assets/banners-en.png" alt="Examples of the strip: clock, month calendar, clock with a note, calendar with a picture, in light and dark" width="860"></p>

## What you can put there

- **Clock and date**: 12- or 24-hour, with or without seconds
- **Calendar**: this month or this week, with today marked
- **Note**: up to 140 characters; the text size adjusts to fit
- **Picture**: PNG, JPEG, HEIC, or an animated GIF or WebP
- **Two at once**: split the strip and choose a widget for each side
- **Updates itself**: new versions install from inside the app (Settings → Updates)
- Five accent colours, four typefaces, light and dark that follow the system, and English, Korean or Japanese

Changes reach KakaoTalk within 30 seconds; you don't need to restart it.

<p align="center"><img src="assets/panel-light.png" alt="TalkShelf panel in light mode" width="380">&nbsp;&nbsp;<img src="assets/panel-dark.png" alt="TalkShelf panel in dark mode" width="380"></p>

## Install

1. Download the DMG, open it, and drag **TalkShelf** to Applications. The app is signed and notarized by Apple.
2. Open TalkShelf from the menu bar and click **Set Up**.
   - macOS asks for an administrator password once, so TalkShelf can add a hosts entry and a small background helper.
   - It then asks you to confirm a certificate trust change. That certificate is created on your Mac and works only for one ad server address.
3. Quit KakaoTalk with ⌘Q and open it again.

TalkShelf turns on **Open at Login**: the strip shows your content while TalkShelf is running. When TalkShelf isn't running, the strip shows KakaoTalk's built-in picture, and ads stay blocked.

## How it works

KakaoTalk is **not modified** in any way. TalkShelf answers KakaoTalk's ad request on your Mac with your own clock, calendar, note or picture, so no ad is downloaded. Nothing promotional is ever shown in the strip.

## What gets installed

- A marked entry in `/etc/hosts`, with a backup at `/etc/hosts.talkshelf-backup`
- A small background helper: `/Library/LaunchDaemons/com.ramster.TalkShelf.relay.plist`
- A certificate created on your Mac, in your login keychain as `TalkShelf local (…)`
- Your settings, note and pictures in `~/Library/Application Support/TalkShelf/`

All of it is removed by **Settings → Undo Setup…**.

## Uninstall

Open **Settings → Undo Setup…** and choose one:

- **Keep ads blocked**: the ad server address keeps pointing nowhere.
- **Restore everything**: TalkShelf's hosts entry is removed.

Either choice removes the background helper and the certificate. Then delete TalkShelf from Applications.

## Privacy

TalkShelf has no analytics and no accounts. Nothing you type or choose leaves your Mac. Besides KakaoTalk on this Mac talking to TalkShelf on this Mac, the only connection is a daily update check to ramterstudio.com, which you can turn off in Settings → Updates.

## FAQ

**Does this modify KakaoTalk?** No. It only changes where one ad address points on your Mac.

**Can the strip itself be removed?** No. KakaoTalk reserves the space and decides its height. TalkShelf fills it instead.

**What if a KakaoTalk update breaks it?**
- If KakaoTalk starts refusing TalkShelf's answer, the strip shows KakaoTalk's built-in picture, and ads are still blocked.
- If Kakao moves its ads to a different address, ads come back until TalkShelf is updated.

**Is it allowed?** TalkShelf is an independent, free tool that runs only on your Mac. Please use it at your own discretion.

**Requirements:** macOS 26 or later (Apple silicon or Intel), and KakaoTalk for Mac.

## License

TalkShelf and the materials in this repository are proprietary. See [LICENSE](LICENSE) for details.

KakaoTalk is a trademark of Kakao Corp. This project is not affiliated with Kakao.

---

Made by [RamterStudio](https://ramterstudio.com). Also from the studio: [MenuPiP](https://ramterstudio.com/menupip/), [LumiMax](https://ramterstudio.com/lumimax/), [Ramter's Vital](https://ramterstudio.com/codex-vitals/).
