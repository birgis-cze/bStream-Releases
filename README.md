<!-- BSTREAM-WEB-START -->
[Official website](https://birgis-cze.github.io/bStream-Releases/)
<!-- BSTREAM-WEB-END -->

<!-- BSTREAM-PUB-START -->
![b:Stream](assets/bstream/banner-en.png)

[English](README.md) | [Cesky](README.cs.md) | [Slovensky](README.sk.md)

[![Latest release](https://img.shields.io/github/v/release/birgis-cze/bStream-Releases)](https://github.com/birgis-cze/bStream-Releases/releases/latest) [![Downloads](https://img.shields.io/github/downloads/birgis-cze/bStream-Releases/total)](https://github.com/birgis-cze/bStream-Releases/releases) [![Download APK](https://img.shields.io/badge/Download-APK-168C83?style=for-the-badge)](https://github.com/birgis-cze/bStream-Releases/releases/latest/download/bStream.apk)
<!-- BSTREAM-PUB-END -->
# b:Stream — Internet Radio for Android

**Your radio. Your rules. Your music.**

[Česky](README.cs.md) · [API documentation](docs/bStream_API_v1.md) · [**Download APK**](https://github.com/birgis-cze/bStream-Releases/releases/latest)

![Android](https://img.shields.io/badge/Android-13%2B-3DDC84) ![Widgets](https://img.shields.io/badge/Widgets-6-168C83) ![API](https://img.shields.io/badge/Local_API-v1-168C83)

b:Stream brings personal control to live internet radio. Built for phones, tablets and Android car multimedia systems, it combines a clean player with customizable station lists, flexible widgets and intelligent filtering of unwanted music. Keep the simplicity of radio without giving up control over your listening experience.

## Screenshots

### Player and stations

| Player | Favorites | Quick presets |
| :---: | :---: | :---: |
| <img src="screenshots/04-player.png" alt="Player" width="250"> | <img src="screenshots/05-favorites.png" alt="Favorites" width="250"> | <img src="screenshots/06-presets.png" alt="Quick presets" width="250"> |

| Station directory | Listening history | Liked tracks |
| :---: | :---: | :---: |
| <img src="screenshots/07-catalog.png" alt="Station directory" width="250"> | <img src="screenshots/08-history.png" alt="Listening history" width="250"> | <img src="screenshots/09-liked-tracks.png" alt="Liked tracks" width="250"> |

### Widgets

| Compact · Extended · Four · Eight | XL · High-resolution displays |
| :---: | :---: |
| <img src="screenshots/01-widgets.png" alt="Compact · Extended · Four · Eight" width="250"> | <img src="screenshots/02-widget-xl.png" alt="XL · High-resolution displays" width="250"> |

<img src="screenshots/03-widget-max.png" alt="MAX" width="760">

### TBox dashboard

<img src="screenshots/13-max_widget.png" alt="TBox dashboard" width="760">

*The clock shown is not part of b:Stream, but belongs to b:CarHome, an application currently under development.*

### Settings and personalization

| Blocking rules | Settings | Synchronization |
| :---: | :---: | :---: |
| <img src="screenshots/10-blocking.png" alt="Blocking rules" width="250"> | <img src="screenshots/11-settings.png" alt="Settings" width="250"> | <img src="screenshots/12-synchronization.png" alt="Synchronization" width="250"> |

## Your music, your rules

Live radio is not an on-demand playlist. Instead of pretending to skip a broadcast track, b:Stream can react to unwanted content in three ways: mute the audio, switch to another favorite station, or switch within your quick presets. Optional return monitoring can bring you back to the original station when acceptable content is detected.

Block a particular song, an artist, or a text expression. Matching ignores case and diacritics and searches the available metadata. Filtering depends on timely, accurate identification; it cannot guarantee that every unwanted track is detected before it starts. Alternative metadata sources and fallback acoustic recognition help when stream metadata is insufficient.

## Designed for everyday listening — and the car

Six widget layouts cover compact controls, four or eight presets, large high-resolution layouts and MAX for wide dashboard displays. MAX combines prominent station artwork, readable track information and large controls. Configure your layout before driving and use it only when safe.

## Make it yours

- Arrange favorites in your own order and assign eight device-specific quick presets.
- Customize station names, logos, colors, alternate stream URLs and metadata sources.
- Tune a temporary station without adding it to favorites.
- Adjust accent colors, font sizes and widget transparency.
- View track information, artwork, liked songs and local listening history.
- Monitor reception using a playback-buffer indicator, not a network speed meter.

## Listening that fits your devices

Background playback, Android media controls and automatic recovery after connection loss make everyday listening convenient. Optional Bluetooth resume is designed to reconnect to the same previously used device. Device behavior can vary with Android firmware and power management.

Google account integration offers shared synchronization or separate device backups. Favorites, station configuration and blocking rules can follow you across devices; quick presets and appearance can remain individual. Listening history stays local. Automatic synchronization is scheduled daily, with manual synchronization available when needed.

## Build your own integration

The standard Android MediaSession interface publishes playback state and metadata. The local b:Stream API v1 extends this with station identifiers, logos, favorite lists, eight preset slots and playback commands. Integrate the radio into your own launcher or dashboard without scraping notification text or running an HTTP server. The API does not require an API key; local apps can access it as described in the [technical documentation](docs/bStream_API_v1.md).

## Installation and updates

Download the APK from GitHub Releases. Requires Android 13 or later. Android may require permission to install from the selected source. Updates are also available from within the app.

[**Latest release**](https://github.com/birgis-cze/bStream-Releases/releases/latest)

---

**Jirka Birgis Zeman** · b:Stream
