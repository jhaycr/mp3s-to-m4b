# mp3s-to-m4b

Merge a folder of per-chapter MP3s into a single chapterized `.m4b` audiobook.

Made for DRM-free audiobooks sold as one-MP3-per-chapter (e.g. from
[Cory Doctorow's store](https://craphound.com/shop/)), for use with Apple
Books, Audiobookshelf, or any player that understands m4b chapters.

## What it does

- Sorts all MP3s in a directory in natural order (`1, 2, ..., 10`)
- Reads chapter titles from each file's ID3 `title` tag (falls back to
  "Chapter N")
- Pulls book-level metadata (title, author, year, genre, copyright, comments)
  from the first file's tags
- Auto-detects cover art (first `.jpg`/`.jpeg`/`.png` in the folder) and
  embeds it once
- Tags the output as an audiobook (iTunes `stik=2`) so library apps shelve it
  correctly
- Concatenates and encodes everything to a single AAC `.m4b` with chapter
  markers

## Requirements

`ffmpeg` and `ffprobe` on your PATH.

## Usage

```bash
mp3s-to-m4b [options] [directory]     # default: current directory
```

| Option | Description |
|--------|-------------|
| `-n` | Dry run: preview detected chapters and metadata without encoding |
| `-o FILE` | Output path (default: `<Book Title>.m4b` inside the directory) |
| `-b BITRATE` | AAC bitrate (default `96k`; `64k` for smaller, `128k` for cautious) |
| `-c FILE` | Cover image (default: auto-detected) |
| `-t TITLE` | Override book title |
| `-a AUTHOR` | Override author |
| `-h` | Help |

### Example

```bash
# Always preview first — catches publisher typos in chapter tags
mp3s-to-m4b -n ~/Downloads/some-audiobook/

# Looks good? Encode.
mp3s-to-m4b ~/Downloads/some-audiobook/
```

## Notes

- 96 kbps AAC is generally comparable to 128 kbps MP3 for spoken word; the
  output is typically ~35% smaller than the source MP3s.
- Source files are never modified.
- Assumes all MP3s in the folder share the same sample rate/channel layout
  (true of every per-chapter release I've seen).

## License

MIT
