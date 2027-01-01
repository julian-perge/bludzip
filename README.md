# bludzip

**bludzip will rewrite zip files as TorrentZip files, so that people who zip the same files on different computers can seed the same torrent.** It is written in [Blood](https://github.com/anomalyco/blood).

[![CI](https://github.com/julian-perge/bludzip/actions/workflows/ci.yml/badge.svg)](https://github.com/julian-perge/bludzip/actions/workflows/ci.yml)

> [!WARNING]
> bludzip does not read or write zip files yet. The program prints its name and version, and nothing else. To convert files today, use [trrntzip](https://github.com/0-wiz-0/trrntzip).

## Build it

You need Clang 16 or newer, on macOS with Apple silicon or on Linux x86-64. You also need the Blood version that this project pins. When it is missing, `./blood` stops and prints the two commands that install it into `~/.local/share`. They do not change a Blood that is already installed in `~/.blood`.

```sh
git clone https://github.com/julian-perge/bludzip
cd bludzip
./blood build -o bludzip
./bludzip                  # prints "bludzip 0.0.1"
```

## What a TorrentZip file is

Two people who zip the same files usually get two different zip files. The dates, the file order and the compression settings differ. BitTorrent checks a hash of the bytes, so those two people cannot seed the same torrent.

TorrentZip removes the differences by fixing each of these values:

| Part of the zip | TorrentZip value |
|---|---|
| File order | Sorted by lowercase name |
| Directory entries | Kept only for empty directories |
| Date of every file | 1996-12-24 23:32 |
| Compression | Deflate, with the exact output of zlib at level 9 |
| Archive comment | `TORRENTZIPPED-` and the CRC32 of the central directory, as eight uppercase hex digits |

The [TorrentZip specification](https://www.romvault.com/trrntzip_explained.pdf) by GordonJ describes the full format.

## Roadmap

bludzip is done when it writes the same bytes as trrntzip.

- [x] Project setup, with CI on macOS and Linux
- [ ] Deflate encoder that gives the same bytes as zlib at level 9. The encoder in Blood's standard library compresses well, but its output differs from zlib's.
- [ ] Zip reader and writer that stream, for disc images larger than 4 GB
- [ ] Command line with the flags of trrntzip
- [ ] Maybe later: read `.7z` files directly

## Work on it

Run these checks before each commit:

```sh
shellcheck blood
./blood check
./blood lint
./blood test
```

[AGENTS.md](AGENTS.md) has the rules for coding agents, and explains how to change the pinned Blood version.

## Credits

- [0-wiz-0/trrntzip](https://github.com/0-wiz-0/trrntzip) is the maintained C version of TorrentZip and the model for bludzip.
- The TorrentZip Team wrote [the original trrntzip](https://sourceforge.net/projects/trrntzip/) and its later versions. Its source names StatMat, shindakun, Ultrasubmarine, r3nh03k, goosecreature, gordonj, 0-wiz-0 and A.Miller.
- [zlib](https://zlib.net/), by Jean-loup Gailly and Mark Adler, defines the compressed bytes of every TorrentZip file. Its minizip code reads and writes the zip files in trrntzip.

## Licence

bludzip is free software under the GNU General Public License, version 3 or, at your option, any later version. See [LICENSE](LICENSE). trrntzip is under version 2 or later of the same licence.
