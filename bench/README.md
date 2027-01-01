# Benchmarks

These benchmarks compare the time that bludzip and [trrntzip](https://github.com/0-wiz-0/trrntzip) take to convert the same zip file. For a [`.7z` file](#the-7z-workloads), they compare bludzip with 7-Zip and trrntzip together. They follow the benchmarks in the source of [Blood](https://github.com/anomalyco/blood/tree/v0.0.29/bench), at a smaller size.

Run this command in the root of the repository:

```sh
./blood run bludzip.bench.main
```

It builds the programs, makes the data, checks the outputs, times the programs, prints a table and writes a JSON report. The first run needs a network connection, `git`, `cmake` and a C compiler. The `.7z` workloads also need [7-Zip](https://www.7-zip.org/), as `7zz` or `7z` in the `PATH`. Without it, the runner leaves these workloads out and says so. The default workloads take about 25 minutes on an Apple M2 Pro, and the `.7z` ones are about 10 minutes of that.

Everything that it builds and makes is in one cache folder, `bludzip-bench` in the cache folder of your account. Set `BLUDZIP_BENCH_CACHE` to use another folder. The cache takes about 700 MB, and up to 500 MB more while it runs. `disc-4g` adds 2.4 GB and up to 5 GB more while it runs. `7z-4g` adds 2.1 GB and up to 14 GB more while it runs, because 7-Zip unpacks the data and then stores it in a zip. Delete the folder when you are done.

## Compare two versions

Save a report, change the code, and give the saved report to the next run:

```sh
./blood run bludzip.bench.main -- --out before.json
./blood run bludzip.bench.main -- --out after.json --compare before.json
```

The second run prints the change for each program, with a p-value. It compares only workloads that have the same input in both reports. The code of trrntzip is the same in both runs. When its time changes too, the computer was not in the same state, and the runner calls the comparison inconclusive.

`--only disc,text` runs some of the workloads, and `--list` shows them all. When 7-Zip is missing and `--only` names a `.7z` workload, the exit code is 1. `--help` shows the other options.

## What counts

- **The programs must write the same bytes.** Before the timing, each program converts the input once, and the runner compares the SHA-256 of the outputs. After every timed run it checks the output again. A different output or an exit code other than 0 stops the benchmark with exit code 1, and no report is written.
- **Every run converts.** Each run gets a new folder with only a copy of the input, made outside the timed part. A zip input has a broken seal, and its deflate streams start with an extra empty block. A program that skips the file or copies the compressed bytes cannot write the right output.
- **bbench does the timing.** It is Blood's own benchmark program, pinned in [bbench/package.lock](bbench/package.lock). It changes the order of the programs in each round, starts with one warm-up, and names a winner only after at least 6 rounds and a difference above the noise.
- **A busy computer gives no winner.** The runner waits up to 15 minutes for a load average below 8. A workload that sees a higher load is inconclusive.

## The programs

All programs are release builds for the same CPU: `apple-m1` on a Mac and `x86-64-v3` on Linux, or the value of `BLOOD_CPU`. [manifest.json](manifest.json) pins the commits of trrntzip and zlib.

| Program | Build |
|---|---|
| bludzip | `./blood build` of your checkout |
| trrntzip with zlib 1.3.2 | `-O3`, linked to a static zlib that is also built with `-O3` |
| trrntzip with Apple's zlib | The same, linked to the zlib of macOS. Only on a Mac |
| 7-Zip | As installed, from the `PATH`. Only for the `.7z` workloads |

trrntzip runs without its log files. bludzip asks the disk to order its writes before it replaces the file, and trrntzip does not, so bludzip does slightly more work.

## The data

The data comes from fixed seeds, and the manifest has the SHA-256 of each input.

| Workload | Data | Why |
|---|---|---|
| `text` | 64 MiB of words | Common, with short matches |
| `random` | 128 MiB | Nothing to compress, like video or encrypted data |
| `zeros` | 512 MiB | The longest matches |
| `four-letters` | 4 MiB of A, C, G and T | Many candidates for each match, and the slowest data for each byte |
| `tables` | 16 MiB of records with 16 bytes | Almost as slow, from long runs of candidates that do not match |
| `small-files` | 2,000 files of 0 to 8 KiB | The cost of each file. trrntzip searches the whole archive for each name |
| `disc` | 256 MiB, a mix of the data above | Closest to a disc image |
| `disc-4g` | 4.2 GiB of the same mix | A file that needs zip64 records. Opt-in, and takes about an hour |
| `smoke` | 1 MiB | Shows that the runner works. Opt-in, and too short to compare |

A change to [corpus.blood](corpus.blood) changes the inputs. Update the hashes in the manifest then, and delete the `corpus` folder in the cache. A test fails when the hash of `smoke` or `7z-smoke` is out of date.

## The .7z workloads

| Workload | Data | Why |
|---|---|---|
| `7z-lzma` | The first 128 MiB of `disc`, LZMA with a 16 MiB dictionary | The older method, which many archives have |
| `7z-lzma2` | The same data, LZMA2 with a 64 MiB dictionary | The default method of 7-Zip, at its highest level |
| `7z-files` | 8 files of 0 to 32 MiB in one solid block, LZMA2 with a 16 MiB dictionary | The files come out in another order than the zip needs |
| `7z-4g` | The data of `disc-4g`, LZMA2 with a 64 MiB dictionary | A zip that needs zip64 records. Opt-in, and takes more than an hour |
| `7z-smoke` | 1 MiB in 3 files | Shows that the runner works. Opt-in, and too short to compare |

In `7z-files`, the names have two extensions. 7-Zip sorts by extension, and TorrentZip does not, so bludzip has to keep most of the files in a second temporary file.

### The input

7-Zip packs the data on your computer, and another version can write other bytes. So the manifest does not have the hash of the `.7z` file. These things keep the input the same:

- **The data is pinned by the zip file that comes out.** A TorrentZip file depends only on the names and the data of its files, not on how they were packed. The manifest has its SHA-256, and both sides must write exactly that file.
- **The manifest has the method, the level and the size of the dictionary.** The other switches are in [sevenzip.blood](sevenzip.blood). The archive has no times, and 7-Zip always packs with two threads, so the same version writes the same bytes again.
- **The runner looks at the archive.** It stops when the archive has another method, a filter or more than one block, or when its files have the order of a TorrentZip file already.
- **The report has the version of 7-Zip, the switches, the method and the SHA-256 of the archive.** `--compare` compares two reports only when all of these are the same.

### The other side

Without bludzip, you unpack the archive, make a zip and convert that. The runner times these three programs as one command:

```sh
7zz x -mmt1 -onew in.7z
cd new && 7zz a -tzip -mx0 -mmt1 ../in.zip '*'
trrntzip in.zip
```

- **The zip is stored, not compressed.** In a measurement with the data of `7z-lzma`, this took less time in total than the fastest deflate level, both with 7-Zip and with Info-ZIP.
- **Every program has one thread.** bludzip and trrntzip use one thread for each file, so 7-Zip gets `-mmt1`. The CPU column has the CPU time of the three programs together, as a share of the time that passed.
- **The peak memory is that of the largest of the three programs,** because they run one after the other. It is not the sum. The disk space for the unpacked files and the stored zip is not in the table. bludzip does not need it.
- **Cleaning up is not timed.** The unpacked files and the stored zip are deleted after the clock stops.

## The encoder alone

```sh
./blood bench                  # 1 MiB of each kind of data
./blood bench --save before    # then change the code
./blood bench --compare before
```

These functions are in [deflate_bench.blood](deflate_bench.blood). They measure only the deflate encoder, without reading or writing files.
