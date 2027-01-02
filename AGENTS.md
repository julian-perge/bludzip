# bludzip

A TorrentZip tool in Blood. The goal is output that is byte-identical to [trrntzip](https://github.com/0-wiz-0/trrntzip).

- Always run `./blood`, never plain `blood`. The plain command can be another version with a shared store.
- `./blood` reads the Blood 0.0.30 pin from `package.blood`. Keep `bench/bbench/package.blood` and `BLOOD_VERSION` in `.github/workflows/ci.yml` in sync. Verify `INSTALLER_SHA256` against the tagged installer. From `bench/bbench`, run `../../blood pkg update` to refresh the lock.
- Start each source file with the two licence lines of `main.blood`. A file that ports code from trrntzip also keeps the copyright line of the TorrentZip Team, and a file that ports code from zlib or minizip keeps the notice of that file.
- `./blood guide` explains the language, and `./blood guide std` lists the standard library.
- `main.blood` reads the options, `batch.blood` lists the files and shares them among the workers, `zip*.blood` converts one zip file, `sevenzip*.blood` makes a zip file from one `.7z` file, `owner.blood` keeps the owner, `deflate*.blood` compresses, and `lzma*.blood` unpacks.
- In the `.7z` code, `sevenzip_read.blood` parses the headers and refuses what bludzip does not support. `sevenzip_repack.blood` turns the data into zip entries, and `sevenzip.blood` decides which file appears or goes.
- `bench/` has the benchmarks. After a change to `bench/corpus.blood`, update the hashes in `bench/manifest.json`.
- When you change an option or a message, also change the help text in `main.blood` and the section "Use it" in `README.md`.
- A tag such as `v0.1.0` starts `.github/workflows/release.yml`, which runs CI and publishes the programs. Before the tag, set the version in `main.blood`, `main_tests.blood` and `README.md`, and add its section to `CHANGELOG.md`. That section becomes the release notes. Only the maintainer decides to release.

Run these checks before each commit:

```sh
shellcheck blood
./blood check
./blood lint
./blood test
./blood build -o bludzip && ./bludzip -v
```

After a change to `zip*.blood` or `deflate*.blood`, also compare with a trrntzip program that you built. The test converts 3,200 random archives with both programs and compares the files:

```sh
BLOOD_NO_VERDICT_CACHE=1 BLUDZIP_TRRNTZIP=/path/to/trrntzip ./blood test zip_reference_tests.blood
```

After a change to `sevenzip*.blood`, `lzma*.blood`, `zip*.blood` or `deflate*.blood`, run the same comparison for `.7z` files. It needs 7zz and zip too. The test packs 640 random folders with 7zz and with zip, and compares what bludzip makes of the `.7z` file with what trrntzip makes of the zip file:

```sh
BLOOD_NO_VERDICT_CACHE=1 BLUDZIP_TRRNTZIP=/path/to/trrntzip BLUDZIP_7ZZ=/path/to/7zz ./blood test sevenzip_reference_tests.blood
```

Blood stops a test case after 30 seconds. On a busy computer, these two tests can take longer and then fail with "case timed out". Put `BLOOD_TEST_TIMEOUT_MS=400000` in front of the command then.

The archives in `fixtures/7z/` come from 7zz 26.07, and `files.tzip` is what trrntzip makes of a zip of the same files.
