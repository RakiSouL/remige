<p align="center"><img src="LOGO.png" width="112" alt="Remige logo"></p>

<h1 align="center">Remige</h1>

<p align="center">A light music player for Windows. Search and play music from YouTube Music, no account needed.</p>

## Download

Get **Remige-Setup** from the [latest release](https://github.com/RakiSouL/remige/releases/latest) and run it.

- The installer is not signed, so Windows may show "Windows protected your PC": click **More info**, then **Run anyway**.
- On first start Remige downloads [yt-dlp](https://github.com/yt-dlp/yt-dlp) (about 40 MB, only once) from its official releases and checks its SHA-256 before using it.
- Remige updates itself: new versions come only from this repository's releases, are checked against the SHA-256 GitHub reports, and install when you close the app. You can turn this off in Settings > Updates.

## What it does

- Search with suggestions, artist, album and playlist pages, a Top 100 home page
- Synced lyrics: the line being sung lights up, click a line to jump there
- 10-band equalizer with presets, volume boost with a limiter, speed and pitch
- Library: liked songs, your playlists, saved albums, followed artists, history
- Import playlists from Spotify, Deezer, Apple Music, YouTube or YouTube Music links, or from a CSV/M3U file
- **Jam**: listen together with friends, everyone hears the same song at the same moment
- **Shared playlists** that everyone with the code can edit
- Profile with your most played artists and songs
- Tray icon, media keys, Windows media controls, English and Italian

## Privacy

Remige has no accounts and collects no data about you. Your library, profile and settings stay on your PC, in `%APPDATA%\Remige`.

To work, it connects to:

- **YouTube Music**: search and audio, through yt-dlp
- **LRCLIB**: synced lyrics
- **GitHub**: updates for Remige and yt-dlp
- **Public Nostr relays**: Jam and shared playlists only. Messages are end-to-end encrypted with a key that is part of the invite code, so only people with the code can read them.
- **The page of a link you import**: Spotify, Deezer, Apple Music or YouTube, read only to list the songs

## Problems and ideas

[Open an issue](https://github.com/RakiSouL/remige/issues). In the app, Settings > Privacy and legal has the same link.

## Legal

Remige is free and comes as is, without any warranty. It is an independent app, not affiliated with, endorsed by or connected to YouTube, Google, Spotify, Deezer, Apple, LRCLIB or yt-dlp: their names only say which service a feature talks to. Use it in line with the terms of the services it connects to. Third-party licenses are in `THIRD-PARTY-NOTICES.txt` in the install folder.

---

### In italiano

Remige è un lettore musicale per Windows: cerchi e ascolti la musica di YouTube Music, senza account. Scarica **Remige-Setup** dall'[ultima release](https://github.com/RakiSouL/remige/releases/latest). Se Windows mostra "PC protetto da Windows", clicca **Ulteriori informazioni** e poi **Esegui comunque**. Al primo avvio Remige scarica yt-dlp dal sito ufficiale, una volta sola. Si aggiorna da solo. L'interfaccia è in italiano e in inglese. Per problemi o idee [apri una segnalazione](https://github.com/RakiSouL/remige/issues).
