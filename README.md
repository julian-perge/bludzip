# bludzip

bludzip will be a TorrentZip tool written in [Blood](https://github.com/anomalyco/blood).

**This is an early setup. It does not convert or check zip files yet.** The program prints its name and version, and nothing else.

## What TorrentZip is

TorrentZip is a strict way to write a zip file. It prescribes the file order, the dates and the compression settings, so the same content always gives the same bytes. People who build the same zip on different computers can then share it in one torrent.

The goal of bludzip is to write the same bytes as [trrntzip](https://github.com/0-wiz-0/trrntzip), the C tool that it is modelled on.

## Build

You need macOS on Apple silicon or Linux on x86-64, and Clang 16 or newer.

```sh
git clone https://github.com/julian-perge/bludzip
cd bludzip
./blood build -o bludzip
./bludzip
```

`./blood` runs the Blood version that this project pins. When that version is missing, it prints the commands that install it into `~/.local/share`. It does not touch a Blood that you already have in `~/.blood`.

Run the tests with `./blood test`.

## Credits

- [0-wiz-0/trrntzip](https://github.com/0-wiz-0/trrntzip) is the maintained C version of TorrentZip, and the model for this tool.
- The original TorrentZip team wrote [trrntzip](https://sourceforge.net/projects/trrntzip/): r3nh03k, shindakun, StatMat, Ultrasubmarine and goosecreature.
- trrntzip uses minizip to read and write zip files.
- [zlib](https://zlib.net/) defines the compressed bytes that every TorrentZip file must have.
