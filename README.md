<p align="center"><img src="screenshots/logo.png" alt="djay Pro 6.0.3 logo" width="96"></p>
<h1 align="center">djay Pro 6.0.3</h1>
<p align="center">DJ software for Windows that reads the structure of every track, places cue points automatically and mixes stems with Neural Mix</p>
<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-MPL--2.0-blue">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6">
  <img alt="Version" src="https://img.shields.io/badge/version-6.0.3-informational">
</p>

<p align="center">
  <a href="https://software-expert.cv/download_djay-pro-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

djay Pro 6.0.3 is the current Windows build of Algoriddim's DJ software, published on 18 December 2026. Algoriddim lists Windows 10 (version 22H2) and later as the minimum, with 8 GB of RAM and an Intel Core i5 11th generation or AMD Ryzen 5 4000 series processor; 16 GB and a Core i7 or Ryzen 7 are recommended. The same media library holds streaming catalogues from Spotify, Apple Music, TIDAL, SoundCloud and Beatport next to local files, and the app talks to club gear such as CDJs, the DJM-S11 mixer and RANE controllers.

djay Pro 6, released on 1 December 2026, is built around TrackSense, an analysis system that finds the structure of every track: intro, verse, chorus, buildup, breakdown, drop and outro. The sections are drawn in colour on the waveform, beat and key tracking follow changes through the song, and loudness is measured. On top of that sit Magic Cue Points placed at section boundaries with user-defined rules, Phrase Sync with the Phrase Meter, Pre-Triggering of playback, cue points, loops and stem actions for the next phrase, Phrase Looping, the Track Slicer for triggering individual sections, Live Edits for rearranging a song in real time, fluid waveforms with continuous zoom and Automix 2.0 with phrase-aligned transitions. Neural Mix splits a track into vocals, instruments and drums so parts can be removed, swapped or scheduled.

The December updates were narrower. Version 6.0.1 added Match with Spotify track recommendations, searching My Collection by BPM, key and year, smart playlists for bookmarks and OneLibrary folders browsable from a connected controller. Version 6.0.2 added Edit Beatgrid and Edit Song Structure to Four Decks mode and a setting for continuous or section-based bar numbering. Version 6.0.3 added four Instant FX (Vocal Echo, Instrumental Echo, Instrumental Braker, Drums Echo), MIDI actions for library sorting, a simplified Automix Tempo Mode menu with new playback range options, faster track loading, better Phrase Sync near phrase boundaries, Instant Double on CDJs, library sorting on the DJM-S11 and pad and OLED fixes for RANE controllers. This repository covers the Windows edition: requirements, features, a walkthrough, official screenshots and a short FAQ. The download button above leads to our own download page.

## Screenshots

![djay Pro 6.0.3 with color-coded TrackSense Sections in the waveforms of both decks](screenshots/djay-pro-2026-sections.png)

![Automix in djay Pro 6 with the Sections of both songs and the transition between them](screenshots/djay-pro-2026-automix.png)

![The djay Pro media library for Windows with album covers, playlists and streaming sources](screenshots/djay-pro-2026-library.png)

![The views of djay Pro 6: Starter, Two Decks with turntables, Four Decks, waveforms on top, Automix and Two Decks](screenshots/djay-pro-2026-views.png)

<p align="center">
  <a href="https://software-expert.cv/download_djay-pro-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## What's inside

- **TrackSense music intelligence:** Song structure detection, beat detection, key detection that follows key changes through a track, and loudness analysis, all shown on colour-coded waveforms.

- **Magic Cue Points:** Cue points appear at section boundaries automatically; you can write your own rules and let djay learn the placement from your existing playlists. The points adapt to the number of pads on a connected controller.

- **Phrase Sync and Phrase Meter:** Musical phrases are aligned between decks automatically, and the Phrase Meter shows where each deck is in its phrase so transitions land on the bar.

- **Pre-Triggering:** Schedule playback, cue points, loops and stem actions for the next musical phrase, so they fire on time while you mix.

- **Phrase Looping and Track Slicer:** Create loops that follow the structure of the track, or trigger individual song sections from the pads for live edits.

- **Live Edits:** Rearrange song sections in real time to build a new arrangement on the fly, with the Sections view on both decks.

- **Fluid waveforms:** New waveforms with continuous zoom, adjustable playhead positioning and detailed musical information, including bar numbering that can follow sections.

- **Automix 2.0:** Automix was rebuilt with intelligent playlist sorting, phrase-aligned transitions and music-aware mixing; 6.0.3 simplified the settings to one Tempo Mode menu and longer transitions.

- **Neural Mix stems:** Split a song into vocals, instruments and drums, then mute, swap or schedule parts on the pads; 6.0.3 fixes stem scheduling on the Hercules Inpulse T10.

- **Instant FX (6.0.3):** Four new effects, Vocal Echo, Instrumental Echo, Instrumental Braker and Drums Echo, join the existing Instant FX bank.

- **Streaming and local library:** Spotify, Apple Music, TIDAL, SoundCloud and Beatport catalogues sit in the same library as local folders, playlists and OneLibrary exports.

- **Club and controller support:** MIDI mapping, OLED and pad feedback on RANE controllers, library sorting on the DJM-S11, Instant Double on CDJs, and native display support on XDJ players.

- **Four Decks and Beatgrid editing:** Four-deck mode for layered sets, with Edit Beatgrid and Edit Song Structure tools added in 6.0.2 and a choice between continuous and section-based bar numbering.

- **Match with Spotify (6.0.1):** Match suggests tracks that fit the current mix and now includes Spotify track recommendations; My Collection searches by BPM, musical key and year.

- **Bookmarks and playlists:** Bookmarks support smart playlists and OneLibrary playlists, and OneLibrary folders and tracks can be browsed from a connected controller.

## How it works

1. Press the download button on this page and open the djay for Windows page on the landing site to get the installer for djay Pro 6.0.3.
2. Install djay Pro on Windows 10 (22H2) or later, start it and let it scan your local music folders; connect a Spotify, Apple Music, TIDAL, SoundCloud or Beatport account for streaming catalogues.
3. Load a track onto a deck. TrackSense analyses it on import and draws its sections, tempo and key; the first analysis takes a few seconds per track.
4. Mix with the standard controls, let Magic Cue Points and Phrase Sync handle the timing, use the pads for Neural Mix stems, loops and the Track Slicer, or switch a deck to Four Decks mode.
5. Plug in a controller or CDJ system to use MIDI mapping and hardware displays, save sets as OneLibrary exports, and use Automix when a playlist has to run by itself.

## Requirements

| Component | Supported | Preferred |
|---|---|---|
| Operating system | Windows 10 (version 22H2) or later, Windows 11 | Windows 11 with current updates |
| Processor | Intel Core i5 11th generation, AMD Ryzen 5 4000 series or better | Intel Core i7 or AMD Ryzen 7 |
| Memory | 8 GB RAM | 16 GB RAM |
| Architecture | 64-bit Windows | x64 desktop or laptop |
| Audio interface | The built-in sound device, or an external interface or controller with its own outputs for cueing | DJ controller or 2-channel interface |
| Streaming accounts | Spotify, Apple Music, TIDAL, SoundCloud or Beatport account for streaming catalogues, or local files | Local library for offline sets |
| Controllers | MIDI controllers and club gear, including CDJ players, DJM-S11, XDJ-AZ, XDJ-RX, RANE One Mk2, System One, RANE Four and Performer, AlphaTheta DDJ-FLX2, Hercules Inpulse T10 | Officially mapped controller for plug-and-play |

## Compatibility

- Windows 10 (version 22H2) or later and Windows 11, 64-bit
- Streaming services: Spotify, Apple Music, TIDAL, SoundCloud and Beatport, next to a local library
- DJ hardware from AlphaTheta, Pioneer DJ, RANE and Hercules, including CDJ players, DJM-S11, XDJ-AZ, XDJ-RX, RANE One Mk2, System One, RANE Four and Performer, DDJ-FLX2 and Inpulse T10
- MIDI controllers through the mapping editor, with MIDI actions for library sorting added in 6.0.3
- OneLibrary exports for preparing sets and moving them to other gear
- Also available on macOS, iOS, Android and Apple Vision Pro, with the same djay Pro 6 feature set where the platform allows

## FAQ

<details>
<summary>What is the newest version of djay Pro for Windows?</summary>

Version 6.0.3, published on 18 December 2026. It was preceded by 6.0.2 on 4 December and 6.0.1 on 2 December 2026; djay Pro 6.0 itself arrived on 1 December 2026.

</details>

<details>
<summary>What is TrackSense?</summary>

A music analysis system introduced in djay Pro 6. It finds the sections of a track (intro, verse, chorus, buildup, breakdown, drop, outro), draws them as colour-coded sections in the waveform, tracks tempo and key changes, and measures loudness.

</details>

<details>
<summary>What changed in 6.0.3?</summary>

Four new Instant FX (Vocal Echo, Instrumental Echo, Instrumental Braker, Drums Echo), MIDI actions for library sorting, a simplified Automix Tempo Mode menu with new playback range options, faster track loading, better Phrase Sync near phrase boundaries, Instant Double on CDJs, library sorting on the DJM-S11 and pad and OLED fixes for RANE controllers.

</details>

<details>
<summary>Which Windows version do I need?</summary>

Windows 10 version 22H2 or later, or Windows 11, on a 64-bit PC with 8 GB of RAM and an Intel Core i5 11th generation or AMD Ryzen 5 4000 series processor. Algoriddim recommends 16 GB and a Core i7 or Ryzen 7.

</details>

<details>
<summary>Can I mix from streaming services?</summary>

Yes. Spotify, Apple Music, TIDAL, SoundCloud and Beatport catalogues appear in the same media library as local files, and Match with Spotify track recommendations arrived in 6.0.1.

</details>

<details>
<summary>Does djay Pro work with CDJs and controllers?</summary>

It supports MIDI controllers with a mapping editor and works with club gear including CDJ players, the DJM-S11, XDJ-AZ, XDJ-RX, RANE One Mk2, System One, RANE Four and Performer, AlphaTheta DDJ-FLX2 and Hercules Inpulse T10.

</details>

<details>
<summary>Is djay Pro for Windows free?</summary>

Algoriddim offers a free download for Windows on its djay page; the features available in the free tier and the Pro options are shown in the app and on the vendor's store page.

</details>

<details>
<summary>Can I edit the beatgrid and song structure?</summary>

Yes. Version 6.0.2 added Edit Beatgrid and Edit Song Structure tools to Four Decks mode, and 6.0.3 fixed reanalysis overwriting a manually edited BPM.

</details>

## Notes

Independent build. This Windows package was assembled by independent maintainers and is not an official release from the vendor named above. Product names and logos belong to their owners, and nothing here implies endorsement. The build is provided as is, without warranty of any kind.

<p align="center">
  <a href="https://software-expert.cv/download_djay-pro-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## License

Released under the MPL-2.0 License. Copyright (c) 2026 Hannah Weiss.
