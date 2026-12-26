# Good Good Study Card

**[中文文档](README.zh-CN.md)** | English

<p align="center">
  <img src="docs/og.png" alt="Good Good Study Card" width="720">
</p>

<p align="center">
  <strong>Remember anything, efficiently, with spaced repetition.</strong><br>
  Android · iOS · HarmonyOS · Windows · macOS · Linux
</p>

---

**Good Good Study Card** (好好学习卡片) is a cross-platform flashcard app built around one idea: *make memory stick*. Create Markdown cards, attach images, and share decks across platforms — offline-first, no account required, your data stays on your device.

## Highlights

- **Spaced repetition, fully transparent** — a simplified SM-2 algorithm schedules each card's optimal review time. Every rating button previews its resulting interval.
- **Four study modes** — deck study, global due cards, favorites, and single-card study, plus a New / Learning / Mastered board for the whole library at a glance.
- **Rich card content** — Markdown on both sides, up to 8 images per card, and 9 category colors to keep topics distinguishable.
- **Cross-platform sharing** — export a `.ggsdeck` / `.ggscard` file and import it on Android, iOS, HarmonyOS, Windows, macOS, or Linux. No account, no server in between.
- **Home-screen widgets** — flip through cards right from the home or lock screen, no need to open the app.
- **Study statistics** — streaks, study time, accuracy, a daily activity timeline, and per-deck performance.
- **Offline-first, your data** — no sign-up; data lives on your device by default. A recycle bin keeps deleted content recoverable for 30 days.
- **Three kinds of reminders** — per-card timed reminders, a daily study reminder, and periodic backup reminders.
- **Platform exclusives** — iOS: iCloud sync and Siri shortcuts. HarmonyOS: HUAWEI Cloud backup and tap-to-share.

## Downloads

Beta builds are published on [GitHub Releases](https://github.com/codepromax-cn/ggsc/releases) and mirrored on [Gitee Releases](https://gitee.com/codepromax-cn/ggsc/releases) where available (recommended for users in mainland China). Linux and Windows `20261226` builds are currently GitHub-only. Store listings for the stable release are on the way.

| Platform | Build | Download | SHA-256 |
|---|---|---|---|
| Android | `1.0-test.20261226` (beta) | [ggsc-release-20261226.apk](https://github.com/codepromax-cn/ggsc/releases/download/v1.0-test.20261226/ggsc-release-20261226.apk) (29.1 MB) · [Gitee mirror](https://gitee.com/codepromax-cn/ggsc/releases/download/v1.0-test.20261226/ggsc-release-20261226.apk) | `cd2fca68f7143ea28e517cb7381123be9ed567d86f0c10bd60770f0bcb557e36` |
| Linux (x64) | `1.0.0-test.20261226` (beta) | [ggsc-1.0.0-test.20261226-x64.AppImage](https://github.com/codepromax-cn/ggsc/releases/download/v1.0.0-test.20261226/ggsc-1.0.0-test.20261226-x64.AppImage) (121.5 MB) | `59eb9ee9fc6cd4d5461cf595aac262c9abdfbff2005ff18b944145fe04f6eda0` |
| Windows (x64) | `0.1.0-test.20261226` (beta) | [GoodGoodStudyCard-Setup-0.1.0-test.20261226.exe](https://github.com/codepromax-cn/ggsc/releases/download/v0.1.0-test.20261226/GoodGoodStudyCard-Setup-0.1.0-test.20261226.exe) (47.8 MB) | `11be9824c33e4b8473510bc85b59cfd6bd884b914fd9e78abff86c0f1d331de2` |
| macOS (arm64) | `1.0-test.20261226` (beta) | [GoodGoodStudyCard-1.0-test.20261226-arm64.dmg](https://github.com/codepromax-cn/ggsc/releases/download/v1.0-test.20261226/GoodGoodStudyCard-1.0-test.20261226-arm64.dmg) (6.2 MB) · [Gitee mirror](https://gitee.com/codepromax-cn/ggsc/releases/download/v1.0-test.20261226/GoodGoodStudyCard-1.0-test.20261226-arm64.dmg) | `3fe9750854ddedf43cdb958d5603f8eef0a8146edf52ccb8cc1b90522a28d049` |
| iOS | — | Coming soon | — |
| HarmonyOS | — | Coming soon | — |

**Install notes**

Before installing or bypassing OS warnings, verify the downloaded file against the SHA-256 checksum above:

- **macOS**: `shasum -a 256 <file>`
- **Linux**: `sha256sum <file>`
- **Windows (PowerShell)**: `Get-FileHash <file> -Algorithm SHA256`

Then follow the steps for your platform:

- **Android**: the APK is signed outside Play Store — allow "install unknown apps" for your browser when prompted.
- **Linux**: make the AppImage executable, then run it:
  ```bash
  chmod +x ggsc-1.0.0-test.20261226-x64.AppImage
  ./ggsc-1.0.0-test.20261226-x64.AppImage
  ```
- **Windows**: run the NSIS installer (no administrator rights needed). On first launch, Windows SmartScreen will warn about an unknown publisher — click **More info → Run anyway** to continue. Requires Windows 10 1909 or later, x64.
- **macOS**: open the DMG and drag the app into **Applications**. The build is unsigned — on first launch macOS blocks it: open **System Settings → Privacy & Security** and click **Open Anyway** (or run `xattr -dr com.apple.quarantine /Applications/GoodGoodStudyCard.app` in Terminal). Requires macOS 14.0 or later, Apple Silicon.

## Website & deck gallery

Visit **[ggscard.cn](https://ggscard.cn)** — the project's home on the web:

- Browse the **deck gallery**, download `.ggsdeck` files, or import a deck straight into the app by its short ID (e.g. `AB3X9K`).
- Illustrated **tutorials** for every feature, in English and Chinese.
- A live in-browser **demo** of the real study interaction — try it before you install.

## About this repository

This repository hosts **release binaries and release notes** for Good Good Study Card. Going forward, each release uses a per-platform annotated tag (`<platform>-v<version>`, where `<platform>` is `android`, `ios`, `harmonyos`, `windows`, `macos`, or `linux`; earlier releases retain their original `v<version>` tags so existing links remain valid), with SHA-256 checksums in the release notes, published on [GitHub Releases](https://github.com/codepromax-cn/ggsc/releases) with [Gitee Releases](https://gitee.com/codepromax-cn/ggsc/releases) mirrors where available. For the product website, deck gallery, and documentation, see [ggscard.cn](https://ggscard.cn).
