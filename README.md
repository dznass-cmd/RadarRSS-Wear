<p align="center">
  <img src="images/banner.jpg" alt="Radar RSS Wear Banner" width="100%" />
</p>

<h1 align="center">
  <img src="images/icon.jpg" alt="Radar RSS Wear Icon" width="38" align="absmiddle" />
  Radar RSS Wear
</h1>

<p align="center">
  <strong>Native Wear OS RSS reader for Samsung Galaxy Watch 7</strong><br/>
  Hybrid standalone &amp; phone-synced news reader with Tiles, Complications, rich image notifications, and RSS auto-discovery.
</p>

<p align="center">
  <a href="README.md"><strong>🇺🇸 English</strong></a> ·
  <a href="README.pt-BR.md"><strong>🇧🇷 Português (BR)</strong></a>
</p>

<p align="center">
  <a href="https://github.com/dznass-cmd/RadarRSS-Wear/actions/workflows/build.yml"><img src="https://github.com/dznass-cmd/RadarRSS-Wear/actions/workflows/build.yml/badge.svg" alt="Build Status" /></a>
  <img src="https://img.shields.io/badge/Wear%20OS-3%2B%20%7C%20API%2030--35-F97316?style=flat&logo=wearos&logoColor=white" alt="Wear OS" />
  <img src="https://img.shields.io/badge/Kotlin-2.1-7F52FF?style=flat&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-Wear-10B981?style=flat" alt="Jetpack Compose for Wear OS" />
  <img src="https://img.shields.io/badge/APK%20(perf)-~4.0%20MB-3B82F6?style=flat" alt="APK size" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-zinc?style=flat" alt="MIT License" /></a>
</p>

---

Part of the [**Radar RSS**](https://github.com/dznass-cmd/RadarRSS) ecosystem — engineered for the circular AMOLED display and rotary bezel/touch scrolling of the **Samsung Galaxy Watch 7** (Wear OS 5 / One UI 6 Watch, compatible with Wear OS 3+ / API 30+).

## Preview

<p align="center">
  <img src="images/screens-showcase.jpg" alt="Radar RSS Wear Screens Showcase — Headlines, Quick Reader, and Tile" width="100%" />
</p>

<p align="center">
  <img src="images/features-notifications-discover.jpg" alt="Radar RSS Wear Rich Notifications and RSS Discovery" width="100%" />
</p>

<sub>*Concept visuals illustrating the app layout, thumbnails, reader view, watch face Tile, rich breaking-news alerts, and RSS discovery menu.*</sub>

## Features

- **Hybrid RSS Engine**
  - **Standalone**: fetches RSS 2.0, RSS 1.0/RDF, and Atom feeds directly over Wi-Fi or LTE using 17 default feeds (`DefaultFeeds.kt`).
  - **Phone Companion Sync**: supports Google Play Services Wearable Data Layer (`WearDataListenerService` + `PhoneSyncManager`) to receive feeds, articles, settings, bookmarks, and read IDs from the paired [Radar RSS](https://github.com/dznass-cmd/RadarRSS) Android app (`applicationId = com.dznasscmd.radarrss`).
- **Circular AMOLED Interface** (Jetpack Compose for Wear OS)
  - **Headlines**: breaking-news highlights, unread dots, source + relative age, compact `RGB_565` Coil thumbnails (`44×44 dp`, downsampled `96×96 px`), and quick Filter / Refresh / Settings actions.
  - **Categories**: filter by Brazil, Tech, AI, World, Finance, Sports, Culture, or Saved, plus an **Unread only** toggle.
  - **Quick Reader**: summary view with optional hero image banner, **Open on phone** (`RemoteActivityHelper`), bookmark toggle, and mark read/unread.
  - **Settings**: phone connection status, manual sync, **Show images** toggle, **Notifications** controls (Android 13+ permission prompt), 8 Radar RSS accent colors, runtime **PT-BR / EN / System** language switcher, and clear read history.
- **Discover & Add RSS (`DiscoverFeedsScreen`)**
  - Browse a curated catalog of **33+ feeds** (Brazil, Tech, AI, and World news) for one-tap add/remove.
  - Enter any **website domain or feed URL** using native Wear OS input (voice dictation, keyboard, or **Type on phone**).
  - Auto-discovery (`RssDiscoveryEngine.kt`) checks direct XML feeds, HTML `<link rel="alternate">` tags, and common paths (`/feed/`, `/rss.xml`, `/rss`, `/atom.xml`, `/feed.xml`).
  - Pause/enable default feeds, delete custom feeds, or restore defaults anytime.
- **Rich Image Notifications & Background Refresh**
  - `WatchNotificationHelper` posts `BigPictureStyle` alerts (when images are enabled) with silent first-run seeding, deduplication, and anti-flood batch caps (max 2 per check).
  - `FeedRefreshWorker` checks RSS feeds every 30 minutes when notifications are enabled (requires network and non-low battery), plus instant alerts when the phone pushes updates via Bluetooth.
- **Watch Face Tile (`RadarTileService`)**
  - Displays the latest 3 headlines and unread count when swiping the watch face, with one-tap deep-linking straight into the article reader and a manual refresh button.
- **Watch Face Complication (`RadarComplicationService`)**
  - Supports `SHORT_TEXT` (unread count + radar icon) and `LONG_TEXT` (latest unread headline + count).
- **Performance-Tuned for Watch 7**
  - R8-minified, resource-shrunk **`perf` APK (~4.0 MB)** with compiled ART baseline profiles (`androidx.profileinstaller`).
  - `@Immutable` Compose models, zero `Vignette` overdraw, `RotaryScrollableDefaults.behavior` bezel scrolling, off-main-thread cache I/O, and debounced Tile/Complication IPC.
- **Bilingual Localization**: English (`values/strings.xml`) and Brazilian Portuguese (`values-pt-rBR/strings.xml`).

## Install on Samsung Galaxy Watch 7

Download the latest **`Radar-RSS-Wear-<version>-perf.apk`** from [**Releases**](https://github.com/dznass-cmd/RadarRSS-Wear/releases) or [**Actions → Artifacts**](https://github.com/dznass-cmd/RadarRSS-Wear/actions).

1. On the watch: **Settings → About watch → Software information → tap Software version 7 times** to unlock Developer options.
2. Open **Settings → Developer options → ADB debugging** and enable **Wireless debugging**.
3. Install using either method (same Wi-Fi network):
   - **From Android phone (no PC needed)**: use **Wear Installer 2** or **Bugjaeger**, pair with the watch's IP/port/code, and select the downloaded APK.
   - **From computer (`adb`)**:
     ```bash
     adb pair <watch-ip>:<pair-port> <pairing-code>
     adb connect <watch-ip>:<connect-port>
     adb install -r Radar-RSS-Wear-0.2.1-perf.apk
     ```
4. Add the **Radar RSS Headlines** Tile and the **Radar RSS Unread** Complication from the watch face editor or the Galaxy Wearable app.
5. *(Optional)* Open **Settings → Notifications** inside the watch app to enable alerts and grant notification permission.

> **Tip**: If switching from an older `debug` build signed with a different key, uninstall `com.dznasscmd.radarrss` from the watch first. For Bluetooth phone ↔ watch Data Layer sync in production, both APKs must be signed with the same keystore.

## Build & Test

Requirements: **JDK 17+** (CI uses JDK 21) and **Android SDK 35**.

```bash
./gradlew testDebugUnitTest      # Run unit tests (parser, discovery, notification policy, Data Layer)
./gradlew assemblePerf           # Build R8-optimized sideload APK (~4.0 MB, debug-signed)
./gradlew assembleDebug          # Build debug APK
```

Optimized APK output:
`app/build/outputs/apk/perf/app-perf.apk`

For signed release builds, provide `~/.config/RadarRSS/signing.properties`, `signing.properties`, or the `RADARRSS_STORE_FILE`, `RADARRSS_STORE_PASSWORD`, `RADARRSS_KEY_ALIAS`, and `RADARRSS_KEY_PASSWORD` environment variables.

## Wearable Data Layer Contract

Used to sync with the [Radar RSS](https://github.com/dznass-cmd/RadarRSS) Android phone app (`WearSyncPlugin.java` / `src/services/wearSyncService.ts`).

| Path | Type | Direction | Payload |
| --- | --- | --- | --- |
| `/radarrss/feeds` | DataItem (`payload_json`) | Phone → Watch | Array of `{id, title, url, category, icon, active}` |
| `/radarrss/articles` | DataItem or Message | Phone → Watch | Array of `{id, title, link, snippet/contentSnippet, pubDate, timestamp, sourceId, sourceName, sourceCategory, author, imageUrl, isBreaking}` |
| `/radarrss/settings` | DataItem (`payload_json`) | Phone → Watch | `{accentColor, breakingKeywords, language, showImages, notificationsEnabled, notifyAllHeadlines}` |
| `/radarrss/bookmarks` | DataItem (`payload_json`) | Phone → Watch | Array of bookmarked article IDs |
| `/radarrss/read_ids` | DataItem (`payload_json`) | Phone → Watch | Array of read article IDs |
| `/radarrss/request_sync` | Message | Watch → Phone | Empty byte array |
| `/radarrss/toggle_bookmark` | Message | Watch → Phone | `{id, bookmarked}` |

## Project Structure

```text
app/src/main/java/com/dznasscmd/radarrss/wear/
├── MainActivity.kt               # Navigation host, deep-links, live locale override
├── RadarWearApp.kt               # Watch-tuned Coil ImageLoader & worker init
├── complication/                 # Watch face complication (SHORT_TEXT / LONG_TEXT)
├── data/                         # DefaultFeeds, FeedCatalog, RssXmlParser, RssFetcher, RssDiscoveryEngine, RadarCacheStore
├── model/                        # @Immutable WatchFeed, WatchArticle, WatchSettings, WatchUiState
├── notifications/                # WatchNotificationHelper (BigPictureStyle) & FeedRefreshWorker
├── sync/                         # DataLayerContract, PhoneSyncManager, WearDataListenerService
├── tile/                         # RadarTileService & WatchSurfaceUpdater
└── ui/                           # RadarWearViewModel, AMOLED theme, Home/Categories/Discover/Article/Settings screens
```

## License

Licensed under the [MIT License](LICENSE). Copyright (c) 2026 dznass-cmd.
