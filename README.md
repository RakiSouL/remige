<p align="center"><img src="LOGO.png" width="112" alt="Remige logo"></p>

<h1 align="center">Remige</h1>

<p align="center">A light music player for Windows. Search and play music from YouTube Music, no account needed.</p>

## Download

Get **Remige-Setup** from the [latest release](https://github.com/RakiSouL/remige/releases/latest) and run it.

- The installer is not signed, so Windows may show "Windows protected your PC": click **More info**, then **Run anyway**.
- On first start Remige downloads [yt-dlp](https://github.com/yt-dlp/yt-dlp) (about 40 MB, only once) from its official releases and checks its SHA-256 before using it.
- Remige updates itself: new versions come only from this repository's releases, are checked against the SHA-256 GitHub reports, and install when you close the app. You can turn this off in Settings > Updates and system.

## What it does

- **A Home of your own**: mixes of the day from your most played artists, what your friends are playing, your songs on repeat, new releases from your artists, similar artists and songs to rediscover, with the country's trends at the bottom
- Search with suggestions, artist, album and playlist pages, the Top 100
- Synced lyrics: the line being sung lights up, word by word if you like, click a line to jump there
- 10-band equalizer with presets, volume boost with a limiter, speed and pitch
- Library: liked songs, your playlists, saved albums, followed artists, history
- **Playlist maker**: a mix from the artists you pick (one or several, with similar artists if you like), from moods and genres, or from a few words of your own
- Import playlists from Spotify, Deezer, Apple Music, YouTube or YouTube Music links, or from a CSV/M3U file
- **Jam**: listen together with friends, everyone hears the same song at the same moment
- **Shared playlists** that everyone with the code can edit
- **Linked devices**: the same library, playlists, history, profile and friends on every PC you link, with a key or its QR code
- **Friends**: add friends with their friend code or QR, see who is online and what they are listening to, open their profile with their most played artists and songs, invite them to your Jam
- **Discord**: your Discord profile shows "Listening to Remige" with the song and its cover while you play
- Profile with your most played artists and songs
- Tray icon, media keys, Windows media controls, English and Italian

## Privacy

Remige has no accounts and collects no data about you. Your library, profile and settings stay on your PC, in `%APPDATA%\Remige`.

To work, it connects to:

- **YouTube Music**: search, lyrics, and audio through yt-dlp
- **LRCLIB**: synced lyrics
- **GitHub**: updates for Remige and yt-dlp
- **Public Nostr relays**: Jam, shared playlists, linked devices and friends only. Everything is end-to-end encrypted with a key that is part of the code, so only people with the code can read it. Keep your link key to yourself; your friend code is meant to be shared and shows your profile, what you are listening to and your most played artists and songs (Settings > Friends and devices > Show friends what I listen to turns the last two off).

- **The page of a link you import**: Spotify, Deezer, Apple Music or YouTube, read only to list the songs

If the Discord app is open on your PC, Remige tells it what you are playing so your profile can show it; it goes nowhere else. Settings > Friends and devices > Show on Discord turns it off.

The webcam is used only to read QR codes, inside the Scan QR window. The microphone is never used.

## Problems and ideas

[Open an issue](https://github.com/RakiSouL/remige/issues). In the app, Settings > About > Privacy and legal has the same link.

## Legal

Remige is free and comes as is, without any warranty. It is an independent app, not affiliated with, endorsed by or connected to YouTube, Google, Spotify, Deezer, Apple, LRCLIB or yt-dlp: their names only say which service a feature talks to. Use it in line with the terms of the services it connects to. Third-party licenses are in `THIRD-PARTY-NOTICES.txt` in the install folder.

---

### In italiano

Remige è un lettore musicale per Windows: cerchi e ascolti la musica di YouTube Music, senza account. Scarica **Remige-Setup** dall'[ultima release](https://github.com/RakiSouL/remige/releases/latest). Se Windows mostra "PC protetto da Windows", clicca **Ulteriori informazioni** e poi **Esegui comunque**. Al primo avvio Remige scarica yt-dlp dal sito ufficiale, una volta sola. Si aggiorna da solo. Con i dispositivi collegati hai la stessa libreria su più PC (una chiave o il suo QR), e con il codice amico vedi cosa ascoltano i tuoi amici e li inviti nella tua Jam. Apri il profilo di un amico per vedere i suoi artisti e brani più ascoltati, e segui il testo parola per parola. Puoi creare playlist dagli artisti che scegli, da un genere o da parole tue, e mostrare su Discord cosa stai ascoltando. La home è fatta da quello che ascolti: mix del giorno, novità dai tuoi artisti, cosa ascoltano i tuoi amici. L'interfaccia è in italiano e in inglese. Per problemi o idee [apri una segnalazione](https://github.com/RakiSouL/remige/issues).
