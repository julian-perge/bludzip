# bludzip

**bludzip rewrites zip files as TorrentZip files, so that people who zip the same files on different computers can seed the same torrent.** It is written in [Blood](https://github.com/anomalyco/blood).

[![CI](https://github.com/julian-perge/bludzip/actions/workflows/ci.yml/badge.svg)](https://github.com/julian-perge/bludzip/actions/workflows/ci.yml)

> [!WARNING]
> bludzip replaces the zip file that you give it, and the tool is young. Keep a copy of every file that you cannot replace.

## Download it

[The newest release](https://github.com/julian-perge/bludzip/releases/latest) has two programs. [CHANGELOG.md](CHANGELOG.md) says what changed.

| File | Runs on |
|---|---|
| `bludzip-macos-arm64.tar.gz` | macOS 15 or newer with Apple silicon |
| `bludzip-linux-x86-64.tar.gz` | Linux with any x86-64 CPU and glibc 2.34 or newer, such as Ubuntu 22.04, Debian 12 or RHEL 9 |

On a Mac, run these commands:

```sh
curl -fLO https://github.com/julian-perge/bludzip/releases/latest/download/bludzip-macos-arm64.tar.gz
curl -fLO https://github.com/julian-perge/bludzip/releases/latest/download/SHA256SUMS
shasum -a 256 --check --ignore-missing SHA256SUMS
tar -xzf bludzip-macos-arm64.tar.gz
./bludzip-macos-arm64/bludzip -v
```

On Linux, write `linux-x86-64` instead of `macos-arm64`, and `sha256sum` instead of `shasum -a 256`.

The Mac program is not notarised by Apple. The commands above work as they are. When you download the file with a browser and unpack it in Finder, macOS refuses to run the program. Check the sum first, and then run `xattr -d com.apple.quarantine bludzip-macos-arm64/bludzip` once.

## Build it

You need Clang 16 or newer, on macOS with Apple silicon or on Linux x86-64. You also need the Blood version that this project pins. When it is missing, `./blood` stops and prints the two commands that install it into `~/.local/share`. They do not change a Blood that is already installed in `~/.blood`.

```sh
git clone https://github.com/julian-perge/bludzip
cd bludzip
./blood build -o bludzip
./bludzip -v               # prints "bludzip 0.1.0"
```

On an x86-64 computer, this program needs a CPU with AVX2. Put `BLOOD_CPU=generic` before `./blood build` to build for an older CPU, as the published Linux program is.

## Use it

```sh
./bludzip files.zip             # converts one file in place
./bludzip -j4 -llogs folder     # converts every .zip file in folder and its sub-folders, 4 at a time
```

`./bludzip -h` lists all options. Those of trrntzip mean the same here, with these differences:

- bludzip writes log files only when you ask for them with `-e` or `-l`, and one log for the whole run.
- `-jN` is new. It converts N files at the same time.
- An option that bludzip does not know stops it before it changes a file.
- The exit status is 1 when a file could not be converted. trrntzip exits with 0.

One bad file does not stop the others. At the end, bludzip counts the files that it converted, that were TorrentZip files already, that it refused because of what they are, and that failed because of a read or write error.

bludzip writes each new file next to the old one, and replaces the old one when the new one is complete. Keep enough free space for the files that it converts at the same time. The new file keeps the permissions of the old one. It belongs to the user who runs bludzip, but when root runs it, the new file keeps the owner and the group. When you press Ctrl-C, the program gets SIGTERM or SIGHUP, or nobody reads its output any more, as after `| head`, it removes its temporary files and leaves the old files as they were. After SIGKILL or a power failure, a file such as `bludzip-123-456.tmp` can stay, and the next run reports it. You can delete it when no other program changed the zip files in that folder. Otherwise compare it with them first, because it can be the only copy of a newer file.

Do not change a file while bludzip converts it. When another program does, bludzip notices, counts the file as failed and leaves the version of the other program in place. To notice it, bludzip compares the size, the times and the file number of the old file right before and right after the two files trade places. Where a file system gives no steady file numbers, the size and the times decide alone. A tiny window remains in two cases, and a change in it is lost:

- The file system cannot exchange two files in one step, as on many network and merged drives. The window is between the last check and the rename.
- A program opened the file before, and writes to it after the last check.

A third case loses nothing but needs your care. When another program replaces the file just before the two files trade places, and SIGKILL or a power failure stops bludzip right after that, the version of the other program is in the `bludzip-*.tmp` file.

Links stay as they are:

- **Symbolic links:** when you name a link, bludzip converts the file that it points to. In a folder, it skips links and says so.
- **Hard links:** bludzip refuses to convert a file that has more than one name, because the other names would keep the old file. To convert it anyway, make a copy first.
- Two names for the same file count as one file.

bludzip refuses some damaged or contradictory files that trrntzip converts, because the new file would lack some of their data. The comment at the top of [zip.blood](zip.blood) lists these cases.

## Speed

bludzip converts a 256 MiB disc image in 6.2 s, and trrntzip with zlib 1.3.2 needs 7.4 s for the same bytes. Each time is the median of 10 runs on an Apple M2 Pro, with synthetic data. The gain depends on the data, from 1.1 times the speed for tables to 2.3 times for empty space. For a 4.2 GiB image, no winner is known yet, because the computer was busy during that measurement. Both programs use one CPU core and less than 6 MiB of memory for one file.

You can repeat the measurement with `./blood run bludzip.bench.main`. It stops when the two programs do not write the same bytes. [bench/README.md](bench/README.md) explains the workloads and how to compare two versions.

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
- [x] Deflate encoder that gives the same bytes as zlib at level 9. The encoder in Blood's standard library compresses well, but its output differs from zlib's.
- [x] Zip reader and writer that stream, for disc images larger than 4 GB
- [x] `bludzip FILE`, which converts one zip file in place
- [x] Command line with the flags of trrntzip
- [x] Benchmarks against trrntzip that count only when both programs write the same bytes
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
