# Benchmarks

These benchmarks compare the time that bludzip and [trrntzip](https://github.com/0-wiz-0/trrntzip) take to convert the same zip file. They follow the benchmarks in the source of [Blood](https://github.com/anomalyco/blood/tree/v0.0.29/bench), at a smaller size.

Run this command in the root of the repository:

```sh
./blood run bludzip.bench.main
```

It builds the programs, makes the data, checks the outputs, times the programs, prints a table and writes a JSON report. The first run needs a network connection, `git`, `cmake` and a C compiler. The default workloads take about 15 minutes on an Apple M2 Pro.

Everything that it builds and makes is in one cache folder, `bludzip-bench` in the cache folder of your account. Set `BLUDZIP_BENCH_CACHE` to use another folder. The cache takes about 500 MB, and `disc-4g` adds 2.4 GB and up to 5 GB more while it runs. Delete the folder when you are done.

## Compare two versions

Save a report, change the code, and give the saved report to the next run:

```sh
./blood run bludzip.bench.main -- --out before.json
./blood run bludzip.bench.main -- --out after.json --compare before.json
```

The second run prints the change for each program, with a p-value. It compares only workloads that have the same input in both reports. The code of trrntzip is the same in both runs. When its time changes too, the computer was not in the same state, and the runner calls the comparison inconclusive.

`--only disc,text` runs some of the workloads, and `--list` shows them all. `--help` shows the other options.

## What counts

- **The programs must write the same bytes.** Before the timing, each program converts the input once, and the runner compares the SHA-256 of the outputs. After every timed run it checks the output again. A different output or an exit code other than 0 stops the benchmark with exit code 1, and no report is written.
- **Every run converts.** Each run gets a new copy of the input, written outside the timed part. The input has a broken seal, and its deflate streams start with an extra empty block. A program that skips the file or copies the compressed bytes cannot write the right output.
- **bbench does the timing.** It is Blood's own benchmark program, pinned in [bbench/package.lock](bbench/package.lock). It changes the order of the programs in each round, starts with one warm-up, and names a winner only after at least 6 rounds and a difference above the noise.
- **A busy computer gives no winner.** The runner waits up to 15 minutes for a load average below 8. A workload that sees a higher load is inconclusive.

## The programs

All programs are release builds for the same CPU: `apple-m1` on a Mac and `x86-64-v3` on Linux, or the value of `BLOOD_CPU`. [manifest.json](manifest.json) pins the commits of trrntzip and zlib.

| Program | Build |
|---|---|
| bludzip | `./blood build` of your checkout |
| trrntzip with zlib 1.3.2 | `-O3`, linked to a static zlib that is also built with `-O3` |
| trrntzip with Apple's zlib | The same, linked to the zlib of macOS. Only on a Mac |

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

A change to [corpus.blood](corpus.blood) changes the inputs. Update the hashes in the manifest then, and delete the `corpus` folder in the cache. A test fails when the hash of `smoke` is out of date.

## The encoder alone

```sh
./blood bench                  # 1 MiB of each kind of data
./blood bench --save before    # then change the code
./blood bench --compare before
```

These functions are in [deflate_bench.blood](deflate_bench.blood). They measure only the deflate encoder, without reading or writing files.
