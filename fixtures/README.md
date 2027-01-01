# Test archives

## Zip files

The `.zip` and `.tzip` files in this folder are from the `regress` folder of [trrntzip](https://github.com/0-wiz-0/trrntzip) at commit fff9b0c. They are under the GNU General Public License, version 2 or later.

A `.zip` file is an input. A `.tzip` file is what trrntzip writes. `zip_tests.blood` says which input gives which output, as the `.test` files of trrntzip do.

## LZMA streams

The `.lzma` and `.lzma2` files are made for this project. The top of `lzma_tests.blood` has the commands.

## 7z files

The archives in `7z/` are made for this project with 7zz 26.07. These five hold the same files with synthetic contents, and `files.tzip` is what trrntzip makes of a zip of those files:

| Archive | Switches of `7zz a`, after `-mtm- -mtc- -mta-` |
|---|---|
| `stored.7z` | `-mx0 -mhc=off` |
| `lzma.7z` | `-mx9 -m0=LZMA:d=64k -mhc=off` |
| `lzma2.7z` | `-mx9 -m0=LZMA2:d=64k` |
| `folders.7z` | `-mx9 -ms=off -m0=LZMA:d=64k` |
| `no-attributes.7z` | `-mx9 -mtr- -m0=LZMA2:d=64k` |

bludzip refuses the other ones. Each holds one line of text, and `link.7z` a symbolic link too:

| Archive | Switches |
|---|---|
| `arm64.7z` | `-mhc=off -mf=ARM64` |
| `bcj2.7z` | `-mhc=off -mf=BCJ2` |
| `ppmd.7z` | `-mhc=off -m0=PPMd` |
| `encrypted.7z` | `-mhc=off -psecret` |
| `encrypted-header.7z` | `-psecret -mhe=on` |
| `link.7z` | `-mhc=off -mx0 -snl` |
