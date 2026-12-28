# Changelog

All notable changes to **Radar RSS Wear** are documented in this file.

## [0.2.1] - 2026-12-28

### Added
- Standalone Wear OS application for **Samsung Galaxy Watch 7** (Wear OS 3+ / API 30–35) extracted into its own repository.
- Hybrid RSS engine: direct Wi-Fi/LTE fetching (`RssXmlParser`, `RssFetcher`, 17 default feeds) plus optional Google Play Services Wearable Data Layer sync (`DataLayerContract`, `PhoneSyncManager`, `WearDataListenerService`).
- Circular AMOLED Jetpack Compose UI with rotary bezel/touch scrolling (`HomeScreen`, `CategoriesScreen`, `DiscoverFeedsScreen`, `ArticleScreen`, `SettingsScreen`).
- Watch Face **Tile** (`RadarTileService`) displaying the top 3 headlines, unread count, deep-links, and manual refresh.
- Watch Face **Complication** (`RadarComplicationService`) supporting `SHORT_TEXT` (unread count) and `LONG_TEXT` (latest unread headline).
- Watch-tuned **article images** via Coil (`RGB_565`, downsampled thumbnails and reader hero banner, 12% RAM / 12 MB disk cap).
- Rich **breaking-news notifications** (`BigPictureStyle`) with silent first-run seeding, deduplication, anti-flood batch caps, Android 13+ permission prompt, and 30-minute background `FeedRefreshWorker`.
- **Discover & Add RSS** screen with a 33-feed global catalog, native Wear OS input (voice, keyboard, or phone), and automatic RSS/Atom/RDF feed discovery (`RssDiscoveryEngine`).
- Full English and Brazilian Portuguese localization (`values/strings.xml`, `values-pt-rBR/strings.xml`) and bilingual documentation (`README.md`, `README.pt-BR.md`).
- R8-minified, resource-shrunk `perf` build type (~4.0 MB APK) with compiled ART baseline profiles (`androidx.profileinstaller`).
- Unit tests covering RSS/Atom parsing, image extraction, notification policy, Data Layer serialization, and RSS auto-discovery (15/15 passing).
- GitHub Actions workflow building, testing, uploading APK artifacts, and publishing tagged releases.
