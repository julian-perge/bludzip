# Changelog

## Unreleased

- `bludzip game.7z` makes `game.zip` from a `.7z` file, with the bytes that a zip of the same files gets. It reads stored, LZMA and LZMA2 data, and refuses filters, encryption and other methods by name. It never replaces a zip file that exists.
- `-7` takes the `.7z` files in folders too.
- `-r` removes each `.7z` file after a check of every entry in its zip file.

## 0.1.0 (2027-01-01)

The first release. bludzip rewrites zip files as TorrentZip files, with the same bytes that [trrntzip](https://github.com/0-wiz-0/trrntzip) writes.

- It converts one file, several files, or every `.zip` file in a folder and its sub-folders. `-jN` converts N files at the same time.
- It takes the options of trrntzip. [The README](https://github.com/julian-perge/bludzip/blob/v0.1.0/README.md#use-it) lists the differences.
- Disc images larger than 4 GiB work. The memory for a file does not grow with its size, only with the number of files in the zip.
- The old file stays until the new one is complete. A failed or stopped conversion leaves it as it was.

Known limits:

- bludzip replaces the zip file that you give it, and the tool is young. Keep a copy of every file that you cannot replace.
- It refuses some damaged or contradictory zip files that trrntzip converts, because the new file would lack some of their data. [zip.blood](https://github.com/julian-perge/bludzip/blob/v0.1.0/zip.blood) lists the cases.
- It reads entries that are stored or compressed with deflate. It refuses encrypted entries and other compression methods.
- It keeps the bytes of each file name, as trrntzip does. RomVault encodes names outside ASCII in another way, so its zip file differs for such names.
- It refuses a file that has more than one hard link, and skips symbolic links in folders.
- Another program can change a file while bludzip converts it. bludzip notices that and keeps the changed file, except in [the short windows that the README describes](https://github.com/julian-perge/bludzip/blob/v0.1.0/README.md#use-it).
- The programs run on macOS 15 or newer with Apple silicon, and on x86-64 Linux with glibc 2.34 or newer. The Mac program is not notarised. [The README](https://github.com/julian-perge/bludzip/blob/v0.1.0/README.md#download-it) says what to do.

Credits:

- [0-wiz-0/trrntzip](https://github.com/0-wiz-0/trrntzip) is the maintained C version of TorrentZip and the model for bludzip.
- The TorrentZip Team wrote [the original trrntzip](https://sourceforge.net/projects/trrntzip/).
- [zlib](https://zlib.net/), by Jean-loup Gailly and Mark Adler, defines the compressed bytes of every TorrentZip file.
