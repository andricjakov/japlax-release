# Japlax

**Watch. Discover. Track.**

Japlax is a native iOS app for anime and manga fans. Discover new titles, keep your [MyAnimeList](https://myanimelist.net) library up to date, and watch your favourite anime — all from one app on your iPhone or iPad.

Built with Swift and SwiftUI, Japlax brings anime discovery, library management and video playback together in an interface designed for iOS.

<a href="#"><img src="https://imgur.com/zolu8fO.png" alt="Japlax screenshot" height="500"/></a>
<a href="#"><img src="https://imgur.com/2q8pLFP.png" alt="Japlax screenshot" height="500"/></a>

## Features

### Anime and manga tracking

- Sign in with your MyAnimeList account and sync your library across devices.
- Manage your watching and reading lists, update episode and chapter progress, and rate titles.
- Sort and filter your anime and manga collections.
- Quickly update titles from your recently watched and read lists.
- Explore the app in guest mode without signing in.

### Discovery

- Search the MyAnimeList anime and manga database.
- Browse seasonal anime, rankings, genres, and studios.
- Discover popular titles and personalised recommendations.
- View detailed information, including synopses, characters, staff, reviews, and related works.
- Access additional anime and manga metadata through AniList.

### Video playback

- Watch completed and currently airing anime using supported video sources.
- Play videos while they are being downloaded, with a built-in torrent streaming engine.
- Support for MKV and other compatible video formats through VLC.
- Switch between available audio and subtitle tracks.
- Seek through episodes, skip forward or backward, and switch to fullscreen playback.
- View download progress and playback buffering indicators.

### AirPlay

- Stream compatible videos to Apple TV and other supported AirPlay receivers.
- Control playback, seeking, audio tracks, and subtitles from your iPhone or iPad.
- Automatically prepare an HLS stream after the source video has finished downloading.
- Continue playback on your device when returning from AirPlay, with playback position and track matching.

AirPlay availability depends on the video codec and receiver. Japlax currently supports H.264 and HEVC for AirPlay preparation and disables AirPlay for AV1 sources. Local VLC playback supports a wider range of formats.

### Native iOS experience

- Designed for both iPhone and iPad.
- Dedicated iPad layouts and fullscreen video playback.
- Light and dark appearance support.
- Built-in storage management for downloaded videos and temporary AirPlay streams.

## Installation

Japlax is currently in beta and is distributed as an IPA for sideloading.

- **Requirements:** iPhone or iPad running iOS or iPadOS 17.0 or later.
- **Beta releases:** See the [GitHub Releases](https://github.com/andricjakov/japlax/releases) page when builds are available.
- **AltStore:** Japlax includes an [AltStore source](altstore_source). Add its publicly accessible raw URL to AltStore to discover and install available beta releases.

Beta builds may contain bugs or unfinished features. Compatibility and playback performance can vary depending on the device and video source.

## Technology

| Technology | Purpose |
| --- | --- |
| Swift & SwiftUI | Native app interface and application logic |
| MyAnimeList & AniList APIs | Library synchronisation, discovery, and title metadata |
| libtorrent & libtorrentKit | Torrent downloading and streaming |
| VLCKit | Local video playback |
| FFmpegKit | HLS remuxing, audio conversion, and subtitle extraction |
| AVFoundation | HLS playback and AirPlay integration |
| Network.framework | Local HTTP servers for video and HLS streaming |

## About media sources

Japlax does not include or host anime episodes or manga chapters. Only use media that you own or are authorised to access. Video availability depends on the source, and manga tracking does not include a built-in manga reader.

Japlax is an independent project and is not affiliated with MyAnimeList, AniList, or Apple.

## License

This project is licensed under the [MIT License](LICENSE). Third-party libraries are subject to their respective licenses.

## Author

Developed by [Jakov Andrić](https://github.com/andricjakov).

