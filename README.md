# Stream Goat

<p align="center"><img src="packaging/linux/cloudstream-linux.png" width="128" alt="Stream Goat logo: a white goat head on black"></p>

<p align="center"><b>Movies, series, anime and Live TV on Android phones, tablets and TV, Windows, Mac, Linux and the web.</b><br>
Created by <b>Syed Ali Hamza</b></p>

![Stream Goat: Home](docs/screenshots/home.jpg)

> **14.0 is out.** Everything below marked 14.0 is in the latest release. The big additions are in the Android app; the computer apps get fixes. The Mac and Linux apps are built and checked automatically but haven't been tested by hand yet, so please report anything odd.

> [!IMPORTANT]
> **Disclaimer: use legal sources.** Stream Goat is only a media player and organiser. It does not host, provide,
> link to or endorse any movies, shows, channels or other content, it ships with **no content sources**, and it is
> **not affiliated with any extension, add-on, repository, playlist or website**. You add your own, and you are
> responsible for having the rights to whatever you add and play under the laws where you live.
>
> - **Use legal, licensed sources.** Piracy hurts the people who make what you watch. Prefer official services, free
>   and legal channels (many are in the free Live TV lists), and repositories whose content you're allowed to use.
> - **The developer doesn't control, check or support third-party sources**, and won't build pirated sites into the
>   app or help with them. "Your websites" only opens sites *you* add, after a warning, and is your responsibility.
> - Titles, posters, logos and channel names belong to their owners and appear in the screenshots only to show how the
>   app looks.
> - Rights holders with a concern about this repository: please open an issue.

Stream Goat runs **CloudStream extensions and Stremio add-ons**, from the same repositories the official CloudStream
Android app uses, with no changes to the extensions. *(Formerly "CloudStream for Linux"; your extensions, profiles,
library and downloads carry over.)*

> [!NOTE]
> **This is a personal project, and it isn't perfect.** I add features and fix things over time, so some parts may
> not work as expected yet. If something breaks or you have an idea, please
> **report it / create an issue**. In the app you can also use
> *Report a glitch* (Settings → About, shake your phone, or F12 on a computer), which fills in your version, device and a screenshot for you.

## What it does

> **New in 14.0 (Android):** **YouTube built in** (your account, subscriptions, smooth live streams, mixes, a
> full-screen player with gestures), **Podcasts** (search, follow, recommendations, a half-screen player),
> **AI subtitles on your own key** (translation, and live subtitles for podcasts), **Your websites** (open a site you
> add yourself, with pop-ups blocked and its video played in Stream Goat's player), downloads that **pick the audio
> language** and convert properly, the **remote checked on every new screen**, and many fixes.

- **One app on every screen:** Android phones, tablets and TV, Windows, Mac (Apple Silicon and Intel), Linux and the
  web, with the same look: a floating top bar on TVs, tablets and computers, chips and a floating bar on phones.
- **Your own sources:** CloudStream extensions and repositories, Stremio add-ons, and Live TV from M3U playlists,
  Xtream Codes logins or the free iptv-org lists by country. The app comes with none: you add what you use.
- **Live TV** with a TV guide, favourites, region-lock detection and an automatic check that hides channels with broken
  links.
- **Find something to watch:** Discover (TMDB or IMDb charts by genre and streaming service), Up next for your shows,
  your WeTrakr and MDBList lists on Home, and extensions you pin to the top.
- **Sports and music:** live scores for every big sport (score cards, timelines, a match calendar, Watch on Live TV),
  and music with the top songs in your country and languages, moods, playlists, liked songs and background play.
  YouTube (ads removed) has its own tab: its phone site on phones and tablets, its TV app on TVs.
- **Two players (ExoPlayer and VLC):** subtitles from the source or online, subtitle style and sync, audio sync, translation of
  subtitles, skip intro, next-episode countdown, anime enhance and HDR. Your audio and subtitle choice is remembered
  for each show, and the source list can search your other extensions for the same title.
- **Downloads** for offline watching, with fast multi-connection downloading and quality choice.
- **Profiles** with avatars you can customise (hair, face, expression, glasses, background colour), PINs and kids
  profiles.
- **Look:** 8 ready-made themes (Goat Gold, Rose, Aurora and Ocean Glass, Crimson Night, Emerald Black, Deep Sea,
  Matchday), Cinema, Dark, AMOLED, Midnight and Liquid Glass backgrounds, any accent colour, a second colour for
  gradients, colours from the artwork and your own saved themes.
- **8 app languages:** English, Urdu, Arabic, Hindi, Spanish, French, Portuguese, Turkish and Indonesian.
- **Light on old TVs:** Memory use picks Saver, Balanced or Performance by the device's RAM, so 1–2 GB sticks stay
  smooth; adult content stays hidden until you turn it on, including adult catalogs inside ordinary extensions.
- **Sync and backup:** WeTrakr scrobbling (now watching and watched at 80%), Google Drive backup every few minutes that
  keeps every device in sync (library, extensions, themes, TMDB key and lists), and a backup file that moves between
  devices; restoring brings back your extensions too.
- **Metadata:** TMDB ratings, backdrops, cast and trailers, IMDb ratings and AniList scores.
- **Report a glitch:** shake the phone, press F12 (⌘⇧R on a Mac) or use the menu. It opens a filled-in GitHub issue
  with a screenshot; nothing is sent by the app. If the app closed unexpectedly, it offers the report next time.

## Screenshots

Taken on an Android tablet with 12.0; the TV and the computer apps look the same.

| | |
|---|---|
| ![Home in Rose Glass](docs/screenshots/home.jpg) | ![Home in Aurora Glass](docs/screenshots/home-aurora.jpg) |
| ![Home in Crimson](docs/screenshots/home-crimson.jpg) | ![Home in Deep Sea](docs/screenshots/home-deep-sea.jpg) |
| ![Home in Emerald](docs/screenshots/home-emerald.jpg) | ![Sports: choose the game, live scores and the match schedule](docs/screenshots/sports.jpg) |
| ![Music, with the player beside the list](docs/screenshots/music.jpg) | ![YouTube](docs/screenshots/youtube.jpg) |
| ![Settings: Appearance (themes, colours, language)](docs/screenshots/settings-appearance.jpg) | ![Settings: Player](docs/screenshots/settings-player.jpg) |
| ![Settings: Metadata & integrations (MDBList, TMDB)](docs/screenshots/settings-metadata.jpg) | ![Settings: Music](docs/screenshots/settings-music.jpg) |
| ![Settings: Profiles](docs/screenshots/settings-profiles.jpg) | ![Settings: YouTube](docs/screenshots/settings-youtube.jpg) |
| ![About](docs/screenshots/about.jpg) | |

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [streamgoat-windows-x64.7z](../../releases) | Run installer → launch Stream Goat |
| **Linux x64** | [streamgoat-linux-x64.run](../../releases) | `chmod +x` → run installer |

Java and **VLC are included**, so there's nothing else to install. The Windows installer isn't code-signed yet: if Windows says
*"Windows protected your PC"*, click **More info → Run anyway**. Your data lives in `%APPDATA%\Stream Goat`; installing
a newer installer updates in place.

Use the Apple Silicon `.dmg` on Macs with an M1 chip or newer, and the Intel `.dmg` on Macs with an Intel chip (from 12.0).
The app isn't signed with an Apple certificate yet: the first time, macOS blocks it. Open **System Settings → Privacy &
Security**, scroll down and click **Open Anyway** (once).

## License

GPL-3.0, the same as CloudStream, whose library sources this project compiles. Credits and the licences of the
other free software it uses are listed in THIRD_PARTY_NOTICES.md.

The **Stream Goat name and goat logo** are not covered by the GPL: forks are welcome under the GPL-3.0, with their own
name and icon. See TRADEMARK.md. Official builds are only those on this repository's releases page and
website.

The built-in player uses libVLC (LGPL-2.1, from your system's VLC packages) through vlcj (GPL-3.0). Online subtitles come from the OpenSubtitles Stremio addon.

Made by Tennant Creek.
