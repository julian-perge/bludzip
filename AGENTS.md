# bludzip

A TorrentZip tool in Blood. The goal is output that is byte-identical to [trrntzip](https://github.com/0-wiz-0/trrntzip).

- Always run `./blood`, never plain `blood`. The plain command can be another version with a shared store.
- `package.blood` pins Blood 0.0.29, and `./blood` reads the pin from there. To change it, also change `BLOOD_VERSION` and `INSTALLER_SHA256` in `.github/workflows/ci.yml`.
- Start each source file with the two licence lines of `main.blood`. A file that ports code from trrntzip also keeps the copyright line of the TorrentZip Team, and a file that ports code from zlib or minizip keeps the notice of that file.
- `./blood guide` explains the language, and `./blood guide std` lists the standard library.

Run these checks before each commit:

```sh
shellcheck blood
./blood check
./blood lint
./blood test
./blood build -o bludzip && ./bludzip
```
