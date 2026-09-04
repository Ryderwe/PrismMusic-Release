<div align="center">

[简体中文](README.md) · [English](README_EN.md)

# PrismMusic

An Android music player built for local libraries and self-hosted music collections.

Bring the music stored on your phone, NAS, and private media servers into one polished, customizable listening space.

[![Latest Release](https://img.shields.io/github/v/release/Ryderwe/PrismMusic-Release?display_name=tag&style=for-the-badge&color=5B78FF)](https://github.com/Ryderwe/PrismMusic-Release/releases/latest)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Ryderwe/PrismMusic-Release/releases/latest)
[![Total Release Downloads](https://img.shields.io/github/downloads/Ryderwe/PrismMusic-Release/total?style=for-the-badge&color=F08AA8&label=Total%20Release%20Downloads)](https://github.com/Ryderwe/PrismMusic-Release/releases)
![Repository Views](https://visitor-badge.laobi.icu/badge?page_id=Ryderwe.PrismMusic-Release&left_text=Repository%20Views&left_color=%235B78FF&right_color=%23F08AA8)

### [Download the Latest APK](https://github.com/Ryderwe/PrismMusic-Release/releases/latest)

This repository contains the official app introduction and release packages only. Application source code is not included.

</div>

---

## About PrismMusic

PrismMusic is an Android player centered around personal music libraries. It can manage music stored on your phone and connect to private sources such as WebDAV, Jellyfin, Emby, Navidrome, and SMB, giving you one place to browse, search, organize, favorite, and play your collection.

The app focuses on more than basic playback. Multiple player layouts, immersive artwork backgrounds, word-synced lyrics, audio visualizers, theme and font customization, listening statistics, and an editable playback queue let you shape the experience around the way you listen.

## Highlights

### Local Music Library

- Scan on-device music and browse it by song, album, artist, genre, or folder.
- Search your library and access favorites, playback history, most-played music, recently added tracks, and daily recommendations.
- Create playlists and open dedicated song, album, and artist pages.
- Manage authorized folders, scan filters, hidden items, and duplicate tracks.
- Handle common audio formats together with special formats such as APE, WavPack, DSF, and DFF.

### Private Music Sources

- Connect to WebDAV services such as Nutstore, Nextcloud, and Alist.
- Connect to BaiduNetDisk.
- Connect to Jellyfin and Emby media servers, plus Navidrome through its Subsonic/OpenSubsonic-compatible API.
- Browse music over SMB shares on your local network.
- Browse, search, and play remote tracks. WebDAV also supports favorite folders, favorite tracks, and separate playlists.
- WebDAV playback supports progressive buffering, forced refreshes, and embedded metadata from remote files.

> PrismMusic does not provide or bundle third-party music. You are responsible for deploying and authorizing remote sources and for having the appropriate rights to the content you access.

### Multiple Player Experiences

- Classic, Gramophone, Apple Music-inspired, immersive artwork, Wave Core, poster lyrics, and DIY player layouts.
- Artwork-derived colors, blurred or animated backgrounds, and circular, square, or rounded artwork styles.
- Standard and waveform progress bars with multiple audio visualization effects.
- Adaptive layouts for landscape screens and larger displays.

### Lyrics

- Read embedded and external lyric files with a configurable source priority.
- Line-synced and word-synced lyrics, karaoke-style sweep effects, and tap-to-seek.
- Translation and romanization can be shown together, with adjustable font, size, alignment, spacing, and color.
- Floating desktop lyrics plus Bluetooth, car display, and status-bar lyric output.
- Select lyric lines and create shareable lyric posters.

### Playback and Audio

- Locate the current song, sort, reorder, and remove items from the playback queue.
- Sequential, shuffle, repeat-all, and repeat-one playback modes.
- Gapless playback, track transitions, intro/outro skipping, playback speed, and a sleep timer.
- Equalizer, preamp, reverb, and ReplayGain loudness control.
- Background playback, media notifications, lock-screen controls, headset controls, and Bluetooth media controls.

### Appearance and Personalization

- Light, dark, and system modes with optional colors sampled from album artwork.
- Adjustable liquid-glass materials, blur, refraction, surface opacity, and global backgrounds.
- Custom font import, alternate launcher icons, and configurable bottom navigation and mini-player styles.
- Import, export, and reset theme configurations for backup and migration.
- Interface languages include Simplified Chinese, Traditional Chinese, English, Japanese, and Korean.

### Listening Statistics and Tools

- Track total listening time, play count, songs, albums, artists, and active days.
- Activity heatmaps and rankings for the last 7, 30, and 90 days or the last year.
- Top songs, albums, and artists, with listening-statistics backup support.
- Built-in update checking, diagnostic export, and log viewing for troubleshooting.

## Screenshots

### Library and Private Sources

<table>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/01-home.jpg" width="230" alt="PrismMusic home"><br><sub>Home · Library overview</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/02-search.jpg" width="230" alt="Search"><br><sub>Search · Find content quickly</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/03-song-library.jpg" width="230" alt="Song library"><br><sub>Songs · Manage local music</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/04-albums.jpg" width="230" alt="Albums"><br><sub>Albums · Artwork grid</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/05-album-detail.jpg" width="230" alt="Album detail"><br><sub>Album details and tracks</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/06-artists.jpg" width="230" alt="Artists"><br><sub>Artists · Browse by creator</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/07-playlists.jpg" width="230" alt="Playlists"><br><sub>Playlists · Personal collections</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/08-history.jpg" width="230" alt="Playback history"><br><sub>History · Recently played</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/09-music-sources.jpg" width="230" alt="Private music sources"><br><sub>WebDAV, Jellyfin, Emby, Navidrome, SMB</sub></td>
  </tr>
</table>

### Playback, Lyrics, and Visualization

<table>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/10-classic-player.jpg" width="230" alt="Classic player"><br><sub>Classic player</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/11-classic-lyrics.jpg" width="230" alt="Classic lyrics"><br><sub>Classic lyrics page</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/12-gramophone-player.jpg" width="230" alt="Gramophone player"><br><sub>Gramophone player</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/13-apple-music-player.jpg" width="230" alt="Apple Music-inspired player"><br><sub>Apple Music-inspired player</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/14-wave-core-player.jpg" width="230" alt="Wave Core player"><br><sub>Wave Core player</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/15-immersive-player.jpg" width="230" alt="Immersive artwork player"><br><sub>Immersive artwork player</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/16-lyrics-detail.jpg" width="230" alt="Lyrics detail"><br><sub>Translation and word highlighting</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/17-playback-queue.jpg" width="230" alt="Playback queue"><br><sub>Queue sorting and removal</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/18-visualizer-settings.jpg" width="230" alt="Visualizer settings"><br><sub>Progress bar and visualizers</sub></td>
  </tr>
</table>

### Statistics and Settings

<table>
  <tr>
    <td width="33%" align="center"><img src="assets/screenshots/19-listening-stats.jpg" width="230" alt="Listening statistics"><br><sub>Heatmap and rankings</sub></td>
    <td width="33%" align="center"><img src="assets/screenshots/20-settings.jpg" width="230" alt="Settings center"><br><sub>Centralized settings</sub></td>
    <td width="33%" align="center"></td>
  </tr>
</table>

## Download and Install

1. Open the [latest release](https://github.com/Ryderwe/PrismMusic-Release/releases/latest).
2. Download the `.apk` file listed under **Assets**.
3. Open the APK on your Android device and follow the system installation prompts.

System requirement: Android 8.0 (API 26) or later.

> If Android blocks installation from unknown sources, temporarily allow installation for the browser or file manager you are using. You can disable that permission again after installation.

## Updates and Feedback

- New APK packages and release notes are published through [GitHub Releases](https://github.com/Ryderwe/PrismMusic-Release/releases).
- For crashes, scanning problems, playback failures, or UI issues, open an [Issue](https://github.com/Ryderwe/PrismMusic-Release/issues).
- Please include your device model, Android version, PrismMusic version, and reproduction steps. An exported diagnostic package is also helpful when available.

## Repository Notice

This is the official PrismMusic release repository. It stores the app introduction, screenshots, release notes, and APK packages only; application source code is not provided. Download builds from this repository's Releases page and avoid unofficial repackaged versions.

---

<div align="center">

If PrismMusic makes your personal library more enjoyable, consider leaving a Star.

</div>
