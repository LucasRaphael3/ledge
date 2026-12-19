# Ledge

A notch for Windows. Ledge sits at the top centre of the screen as a small pill and opens into a panel with your music, lyrics and quick controls.

- **Now playing** from Spotify, YouTube in a browser or any player that uses Windows' media controls: cover, seek bar, play/pause, next and previous
- **Synced lyrics** on the Music page, or one floating line above the taskbar
- **Short notices** when the song, the volume, an audio device or the network changes
- English and Português (Brasil)

Ledge is in early development. The source code is private for now.

## Lyrics

Ledge looks up synced lyrics on [LRCLIB](https://lrclib.net), a free lyrics database. For each new song it sends one request with the title, artist, album and length, and names itself in the User-Agent as `Ledge v<version> (https://github.com/LucasRaphael3/ledge)`. Answers are kept on the PC, so each song is looked up once; a song LRCLIB doesn't have yet is asked again after three days. Lyrics can be turned off in Settings → Music.

## Contact

Questions or problems, including from the LRCLIB team: open an [issue](https://github.com/LucasRaphael3/ledge/issues).
