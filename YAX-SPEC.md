# YAX format, version 0.1 (draft)

A `.yax` file is a ZIP archive holding one song and everything about it.

    song.yax
    ├── manifest.json      required
    ├── audio.<ext>        required (mp3, m4a, ogg, opus, flac, wav)
    ├── cover.<ext>        optional (jpg, png, webp)
    └── lyrics.lrc         optional (UTF-8)

## manifest.json

```json
{
  "format": "yax",
  "version": "0.1",
  "title": "Song title",
  "artist": { "name": "Artist", "bio": "Short bio" },
  "audio": "audio.mp3",
  "cover": "cover.jpg",
  "lyrics": "lyrics.lrc",
  "license": "Who owns this and how it may be shared"
}
```

`format`, `version`, `title` and `audio` are required. Paths are relative to the ZIP root.

## Lyrics

Standard LRC: `[mm:ss.xx] line of text`. Lines without a time are shown but not highlighted.

## Rules for players

- Ignore unknown files and manifest keys, so newer files still open.
- Treat all text as plain text, never as HTML.
- Never run code found inside a file.
