<div align="center">
  <img src="docs/showcase/app-icon.png" width="96" alt="Origo X">
  <h1>Origo X</h1>
  <p>A cross-platform e-book reader and AI knowledge space</p>
  <p>iOS · Android · macOS · Windows · Linux</p>

  <p>
    <a href="README.md">简体中文</a> ·
    <strong>English</strong>
  </p>

  <p>
    <a href="https://origox.site/en"><strong>Website</strong></a> ·
    <a href="https://github.com/miloquinn/origo-x/releases/latest"><strong>Latest Release</strong></a> ·
    <a href="https://github.com/miloquinn/origo-source-protocol"><strong>ORSP Protocol</strong></a> ·
    <a href="LICENSE"><strong>AGPL-3.0 License</strong></a>
  </p>
</div>

---

## Official Downloads

> This repository serves as the official distribution hub and issue tracker for **Origo X**, while keeping a buildable local-reader core edition in the tracked source tree (see details below).

| Platform / Channel | Notes | Link |
| --- | --- | --- |
| **Official Website** | Installers, release notes, and documentation | [origox.site/en/download](https://origox.site/en/download) |
| **iOS / macOS (App Store)** | Official Apple App Store release | [App Store](https://apps.apple.com/us/app/id6756944051) |
| **iOS Beta (TestFlight)** | Early access to upcoming features and fixes | [Join TestFlight](https://testflight.apple.com/join/zxGMgZ5X) |
| **Android (Google Play)** | Official Google Play release | [Google Play](https://play.google.com/store/apps/details?id=com.niki.xxread) |
| **GitHub Releases** | Android APK · Windows Installer · macOS DMG · Linux · Unsigned IPA | [Releases](https://github.com/miloquinn/origo-x/releases/latest) |

---

## Showcase

<table>
  <tr>
    <td width="25%" align="center"><img src="docs/showcase/en/phone-home.webp" alt="Home & Reading Rhythm" /></td>
    <td width="25%" align="center"><img src="docs/showcase/en/phone-reading.webp" alt="Light & Dark Native Typography" /></td>
    <td width="25%" align="center"><img src="docs/showcase/en/phone-personalize.webp" alt="Themes & Layout Controls" /></td>
    <td width="25%" align="center"><img src="docs/showcase/en/phone-aloud.webp" alt="Listen Aloud Player" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Home & Reading Rhythm</sub></td>
    <td align="center"><sub>Day & Night Pagination</sub></td>
    <td align="center"><sub>Themes & Typography</sub></td>
    <td align="center"><sub>Audio Playback</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/showcase/en/tablet-themes.webp" alt="Tablet Light & Dark Themes" /></td>
    <td width="50%" align="center"><img src="docs/showcase/tablet-reading.webp" alt="Tablet Two-Page Spread" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Tablet Themes & Granular Settings</sub></td>
    <td align="center"><sub>Two-Page Spread Reading</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/showcase/desktop-reading.webp" width="88%" alt="Desktop Two-Page Reading" />
</p>

---

## Highlights

- **Native Reader Engine (No WebView)**: Pure Flutter pagination and layout for TXT and EPUB, variable font weight adjustment (300–700), custom TTF/OTF fonts, multiple page-turn transitions (scroll, slide, page-curl, instant), and adaptive two-page spreads on tablets and desktops.
- **Immersive Read-Aloud**: Supports OS TTS and cloud voices with smooth in-place sentence tracking, background chapter transitions, and sleep timers.
- **Real-Time Multi-Device Sync**: Keep your library, reading progress, bookmarks, and notes synchronized across devices.
- **Origo AI Knowledge Space**: Reading assistance, quick dictionary lookup and translation on text selection, and AI-assisted source diagnostics.
- **Open Book Source Protocol**: Connect to user-added external services implementing the [Origo Source Protocol (ORSP)](https://github.com/miloquinn/origo-source-protocol).

---

## Official Releases vs. Open-Source Edition

To sustain ongoing multi-platform engineering and long-term maintenance, full official builds have been developed privately since `v2.4.6`. The current tracked tree provides a standalone, buildable **local-reader source edition**.

| Capability | Official Release (Origo X) | Repository Source Edition (Local Core) |
| --- | --- | --- |
| **Purpose** | Full cross-platform product for readers | Clean, local-first core for developers |
| **Reading Engine** | Native TXT/EPUB pagination, themes, fonts, bookmarks, notes | Shared native TXT/EPUB pagination, bookmarks, notes, local stats |
| **Text-to-Speech** | OS TTS + Cloud TTS + enhanced background playback | OS-provided TTS (Linux TTS is not supported by plugin) |
| **Book Sources** | ORSP protocol client & compatibility tooling | Excluded from this source tree |
| **Cloud & AI** | Multi-device sync, accounts, Origo AI knowledge space | No accounts, purchases, sync, AI, or backend clients |
| **Availability** | Free core reading with optional paid plans | Open-source under [AGPL-3.0](LICENSE) |

> Full historical open-source snapshots up to `v2.4.5` (and earlier MIT revisions) remain preserved in Git history. In the future, the community open-source edition may move to a dedicated community repository so this repository can focus purely on official releases and user feedback.

### Build the Local Source Edition

Requires Flutter 3.44.4 (Dart 3.12 or newer):

```sh
flutter pub get --enforce-lockfile
flutter gen-l10n
flutter run
```

Platform projects use neutral example identifiers and include no maintainer signing identities. Configure local signing where your target platform requires it. See [PUBLIC_SOURCE_SCOPE.md](PUBLIC_SOURCE_SCOPE.md) for the exact source boundary.

---

## Content Policy & Licensing

- **Third-Party Sources**: Official Origo X distributions do not preinstall, bundle, or recommend any third-party book sources or directories. Every source address is entered directly by the user. See [SOURCE_POLICY.md](SOURCE_POLICY.md).
- **Rights & Complaints**: Report any content or rights concerns via [origox.site/en/complaints](https://origox.site/en/complaints) or [GitHub Issues](https://github.com/miloquinn/origo-x/issues).
- **License**: Reader code is licensed under [AGPL-3.0-only](LICENSE). Historical MIT licensing up to `v1.0.0` remains valid in [LICENSE-MIT-LEGACY](LICENSE-MIT-LEGACY), and bundled font licenses are located in `assets/fonts/licenses/`. See [LICENSING.md](LICENSING.md).
