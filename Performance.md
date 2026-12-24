# Performance

Speed and memory against the original, compressing and decompressing. Last updated 2026-09-25.

**Single-threaded, in the tables below (measured 2026-09-22 and 2026-09-23), this port compresses
slower than the original on every method. It decompresses slower on every method too, except `-cn` and `-cF` on the
128 MB table (1.02x and 0.99x) and `-cO` on the 16 MB table (1.02x), which are level with it, and `-cn` on the 16 MB table (0.89x), a row that measures process start-up.** The tables say by how much. An earlier reading that it was faster on some methods came from a 3 MB
fixture on which the fast codecs finish in a few hundredths of a second; it was wrong (see
[How it is measured](#how-it-is-measured)).

**With its default threads (since v0.17.5-pre, which compresses the worker streams at the same time),
the compression itself is faster than the original's wherever the input is split into streams: on 128 MB
and sixteen streams, with the self-check off, it takes 0.28x (`-co`) to 0.72x (`-cd`) of the original's
time, and 0.20x to 0.23x for `-cc` and `-cO` under `-p16`. With the self-check on, as by default, `-cF`
(1.36x) and `-cd` (1.23x) are still slower than the original. The store (`-cn`) stays serial, and `-cO`
and `-cc` keep one stream unless `-pN` asks for more or the input is mostly media files; there threads
change nothing** ([Several threads](#several-threads-compression-128-mb-2026-09-25)).

## How it is measured

* **One thread on both sides (`-t1`).** Above one thread the original's own archive is not
  reproducible run to run (quirk 58, see [Console Parity](Console-Parity#threads-quirk-58)); this port
  writes, for a given number of worker streams, the `-t1 -pN` archive at every `-t`. `-t1` is the setting where both programs do the same work,
  and every table below is at `-t1` except [Several threads](#several-threads-compression-128-mb-2026-09-25),
  which times each program at its default thread count on its own archive (its own notes say what it
  checks and what else was running).
* **Wall time of the whole process, best of N runs.** N is 2 for the 128 MB, 16 MB and 3 MB tables and 3 for the
  ce56cdb 128 MB decode table; 5be60d5's commit message does not state N for its rows. The ratio is
  nz-re's time over the original's: above 1 means slower. In the 128 MB, 16 MB and 3 MB compress/decompress tables it is computed
  before the times are rounded, so it can differ slightly from the quotient of the printed seconds.
* **Every output is checked** (except in [Several threads](#several-threads-compression-128-mb-2026-09-25),
  which compares time only). Each archive this port writes is compared byte for byte with the
  original's, and each extraction is compared with the source, so a time that came from doing less work
  cannot pass unnoticed. In the 16 MB and 3 MB tables decompression times both binaries on the same
  archive, the original's.
* **The binaries.** The original is NanoZip 0.09a's Linux binary (a static 32-bit i386 executable); this port is its
  64-bit Linux build. Same machine, a Xeon E5-2697A v4.
* **A fixture big enough that process start-up does not dominate.** On a 3 MB text file `-cf` and `-cd`
  finish in a tenth of a second or less (0.03–0.10 s, table below). There the port once looked faster than the original, and that was recorded as a
  result for a day; it was start-up and noise. 16 MB is better and still small for the fast codecs:
  they decode it in about 0.2 s, where run-to-run noise is about 10%. The decode A/B therefore uses
  128 MB of *distinct* real files, and so does the full compress/decompress table below (2026-09-23). A file repeated to reach a
  size is no good: `-cd` finds the repeat as one long match.
* **Nothing else runs** (except in [Several threads](#several-threads-compression-128-mb-2026-09-25), see there). Timing during a sweep moved `-co` on text from 1.36x (quiet machine) to 1.31x,
  a larger change than some of the fixes being measured.
* **A change that alters output is a bug, not a speedup.** Every speed commit below is output-identical.

## Several threads: compression, 128 MB (2026-09-25)

`perfenc/mixto128.bin` (below), each program at its default thread count, best of 2, whole-process wall
time, archive on tmpfs, the port's self-check off (`NZ_NO_SELFCHECK=1`) except in the last column.
Measured with the development build just before v0.17.5-pre's last commit (b43a85e, the `getenv`
caching, which changes nothing measurable on Linux). The host has 32 cores and 64 threads; both programs
derive 16 from it (`Threads: 16`), so from 8 MB of input the automatic split gives 16 worker streams to
`-cf`, `-cF`, `-cd`, `-cD` and `-co` and one to `-cn`, `-cO` and `-cc` (counted on both consoles).
Another agent's benchmark kept the load average near 4.5 throughout.

| method | streams | nz-re, one thread (`NZ_THREADS=1`) | nz-re | original | nz-re / original | nz-re with the self-check |
|---|---|---|---|---|---|---|
| `-cn` | 1 | 0.43 s | 0.44 s | 0.21 s | 2.10x | 0.58 s |
| `-cf` | 16 | 1.46 s | 0.25 s | 0.73 s | 0.34x | 0.49 s |
| `-cF` | 16 | 2.16 s | 0.37 s | 0.64 s | 0.58x | 0.87 s |
| `-cd` | 16 | 3.05 s | 0.44 s | 0.61 s | 0.72x | 0.75 s |
| `-cD` | 16 | 7.41 s | 1.00 s | 3.02 s | 0.33x | 1.29 s |
| `-co` | 16 | 77.89 s | 9.21 s | 33.19 s | 0.28x | 11.05 s |
| `-cO` | 1 | 121.30 s | 120.58 s | 82.01 s | 1.47x | 140.98 s |
| `-cc` | 1 | 137.27 s | 144.23 s | 128.12 s | 1.13x | 275.25 s |
| `-cO -p16` | 16 | 100.37 s | 13.20 s | 57.02 s | 0.23x | |
| `-cc -p16` | 16 | 123.83 s | 12.67 s | 63.21 s | 0.20x | |

* **The one-thread column is the same archive**, byte for byte (compared on every run): the pool size
  (`NZ_THREADS`) decides how many streams run at once, never how many there are (that is `-pN`, or the
  `Threads:` count in the automatic split). It is this build running the streams one after another, as
  v0.17.4-pre did; no release binary was timed for it.
* **The original's archives are its own.** For `-cn`, `-cf`, `-cF`, `-cd` and `-cD` they are the same
  size as the port's; for `-co`, `-cO` and `-cc` they differ slightly, as expected above one thread
  (quirk 58) and from quirk 72. This table compares time, not bytes.
* **The original gains less from its streams:** `-cO` takes 82 s with one and 57 s with sixteen. Why is
  not measured here.
* **The self-check** decodes the archive back: on one stream it is a whole second decode, which for the
  CM (`-cc`) costs as much as the compression; on sixteen streams it decodes them in parallel too, by
  the decoder's own thread rule (`NZ_THREADS`, else `-t<n>`, else the logical CPU count). With it on,
  the ratios against the original are `-cf` 0.67x, `-cF` 1.36x, `-cd` 1.23x, `-cD` 0.43x, `-co` 0.33x.
* `-cn` is the store, never compressed concurrently (`-cn -pN` writes N streams, one after another);
  at 0.2-0.4 s it is mostly reading and writing 128 MB.
* **Windows, `-cD`, up to v0.17.4-pre: many times slower than on Linux.** The compressors tested their
  trace switches with a plain `getenv` inside their loops (seven sites in the `-cD` literal loop), and
  the Windows C runtime takes a lock for each call; once the worker streams ran at the same time
  (the development build before b43a85e) they queued on it. Read once since v0.17.5-pre (b43a85e).
  Windows 10, 127 real files (13 MB), same archive: `-cD -t1` 14.10 s in v0.17.4-pre, 12.46 s just
  before the fix, 1.05 s after it (Linux on the same files: 0.75 s); `-cD -p4 -t4` 16.24 → 0.44 s. The
  other methods did not measurably change.

## 128 MB, compress and decompress, all eight methods (2026-09-23)

`perfenc/mixto128.bin`: 579 distinct real corpus files (80 each of text, documents, images, audio, 3D models and the corpus `other` folder, 75 executables, 24 fonts),
128 MB exactly. `-t1`, best of 2, v0.17.0-pre (5be60d5). Decompression times both binaries on the
original's archive.

| method | compress, original | compress, nz-re | ratio | decompress, original | decompress, nz-re | ratio | archive identical |
|---|---|---|---|---|---|---|---|
| `-cn` | 0.22 s | 0.38 s | 1.70x | 0.20 s | 0.20 s | 1.02x | yes |
| `-cf` | 0.79 s | 1.30 s | 1.65x | 0.86 s | 1.00 s | 1.16x | yes |
| `-cF` | 1.12 s | 1.83 s | 1.64x | 2.05 s | 2.03 s | 0.99x | yes |
| `-cd` | 2.17 s | 3.18 s | 1.47x | 0.72 s | 1.15 s | 1.59x | no (fixed in v0.17.1-pre) |
| `-cD` | 4.29 s | 7.74 s | 1.80x | 1.05 s | 1.48 s | 1.41x | yes |
| `-co` | 44.26 s | 81.84 s | 1.85x | 11.19 s | 14.62 s | 1.31x | no |
| `-cO` | 83.71 s | 128.76 s | 1.54x | 18.80 s | 22.30 s | 1.19x | no |
| `-cc` | 128.13 s | 165.52 s | 1.29x | 129.66 s | 140.17 s | 1.08x | yes |

Every extraction matched the source. At this size `-cn` is no longer only start-up. `-cd`: from an input
of 132 087 808 bytes (126 MB - 32 KB) the window, the byte-float nearest the input size, rounds to
128 MB, and a window that size gives the original's match finder a second table (`FUN_0805c260`
allocates it above 0x7ffffff, `FUN_0805c530` probes it at one position in sixteen) that v0.17.0-pre
did not have: its archive differed from the first chunk and its memory line read `[163 MB]` against
the original's `[167 MB]`. Fixed in v0.17.1-pre: byte-identical, with the same memory line, at
132 087 807 and 132 087 808 bytes and at 128, 192, 256 and 328 MB (`tests/encode/large_window.sh`
covers the threshold). The `-co` and `-cO` differences have not been traced on this fixture; on the 16 MB one below
they were the last block (quirk 72, reproduced since v0.18.2-pre).

## 16 MB mixed fixture, compress and decompress (2026-09-22)

`perfenc/mixto16.bin`: 60 real corpus files (text, documents, images, executables, audio), 16 MB.
`-t1`, best of 2. Measured after 3fcc65d and b731ff7, before 8495a53 and every commit after it.

| method | compress, original | compress, nz-re | ratio | decompress, original | decompress, nz-re | ratio | archive identical |
|---|---|---|---|---|---|---|---|
| `-cn` | 0.03 s | 0.05 s | (1.93x) | 0.03 s | 0.02 s | (0.89x) | yes |
| `-cf` | 0.16 s | 0.25 s | 1.56x | 0.19 s | 0.21 s | 1.13x | yes |
| `-cF` | 0.19 s | 0.31 s | 1.57x | 0.37 s | 0.50 s | 1.33x | yes |
| `-cd` | 0.28 s | 0.46 s | 1.62x | 0.15 s | 0.23 s | 1.55x | yes |
| `-cD` | 0.61 s | 1.16 s | 1.92x | 0.23 s | 0.31 s | 1.36x | yes |
| `-co` | 6.92 s | 12.64 s | 1.83x | 1.82 s | 2.38 s | 1.31x | no, last block |
| `-cO` | 11.29 s | 17.72 s | 1.57x | 3.11 s | 3.15 s | 1.02x | no, last block |
| `-cc` | 18.52 s | 21.73 s | 1.17x | 17.71 s | 20.81 s | 1.17x | yes |

`-cn` takes 0.02 to 0.05 s in either program and either direction: that row measures process start-up, not the store, and its ratios are
shown in brackets for that reason. Every extraction matched the source. The `-co` and `-cO` archives
differed from the original's in their last block only (byte-identical at `-t1` since v0.18.2-pre). The cause was `param14` under quirk 72: the original
carves `param14`'s hash tables out of the tail of the block buffer and starts each pass on the previous
pass's leftovers. 8495a53 changed `param14` on this very fixture (its tables no longer start zeroed);
the last block still differed after it (2026-09-22). Both archives extract correctly.

## 3 MB text file, compress and decompress (2026-09-22)

`perfenc/big_text.bin`, same run and conditions as the 16 MB table. Every archive is byte-identical to
the original's.

| method | compress, original | compress, nz-re | ratio | decompress, original | decompress, nz-re | ratio |
|---|---|---|---|---|---|---|
| `-cn` | 0.01 s | 0.02 s | 2.62x | 0.01 s | 0.01 s | 1.42x |
| `-cf` | 0.03 s | 0.05 s | 1.62x | 0.03 s | 0.04 s | 1.23x |
| `-cF` | 0.05 s | 0.07 s | 1.33x | 0.06 s | 0.09 s | 1.51x |
| `-cd` | 0.06 s | 0.10 s | 1.63x | 0.04 s | 0.06 s | 1.44x |
| `-cD` | 0.10 s | 0.17 s | 1.74x | 0.04 s | 0.06 s | 1.45x |
| `-co` | 0.83 s | 1.30 s | 1.57x | 0.16 s | 0.22 s | 1.35x |
| `-cO` | 1.23 s | 1.63 s | 1.33x | 0.16 s | 0.23 s | 1.39x |
| `-cc` | 3.39 s | 3.98 s | 1.18x | 3.29 s | 3.67 s | 1.12x |

The rows that finish in a tenth of a second or less say little about the codec. For `-co`, `-cO` and `-cc` two
harnesses disagree on this file after b731ff7: b731ff7's own measurement (best of 3) gives 1.42x,
1.21x and 1.10x for compression, this table (best of 2, taken later) 1.57x, 1.33x and 1.18x. The differences are not
explained.

## Decompression, 128 MB of distinct real files (2026-09-22 and 2026-09-23)

`perfenc/mixto128.bin`, `x -t1`, best of 3, peak resident memory. 19744ba, built from the repository
clone, against ce56cdb, both against the original. The time ratio is computed from the rounded times
shown:

| method | 19744ba | ce56cdb | the original | time ratio at ce56cdb |
|---|---|---|---|---|
| `-cd` | 1.27 s / 765 MB | 1.10 s / 359 MB | 0.74 s / 109 MB | 1.49x |
| `-cD` | 1.58 s / 759 MB | 1.41 s / 352 MB | 1.06 s / 109 MB | 1.33x |
| `-cf` | 1.06 s / 436 MB | 1.10 s / 433 MB | 0.88 s / 133 MB | 1.25x |
| `-cF` | 2.13 s / 495 MB | 2.08 s / 492 MB | 1.89 s / 195 MB | 1.10x |

What changed (both commits output-identical):

* **97220ed.** The `-cd` LZ ring (sized for the whole archive, or per worker stream in a parallel
  container) and the text pipeline's two work buffers (sized for the whole remaining stream) come from
  `calloc` through `include/nz_zeroed.h`. They are still zero wherever nothing was written, but the kernel
  no longer zeroes every page up front: kernel `clear_page_erms` had been 11% of a `-cd` decode. The
  window is handed over with a swap instead of a copy, and the flattened payload is reserved at its final
  size. A page-fault profile (`perf record -e page-faults`) named the sites in one run.
* **ce56cdb.** `NzImageModel` is built on its first decode instead of with its owner. Every
  `-cf`/`-cF`/`-cd`/`-cD` decode and every optimum stream owns one, most archives carry no image block,
  and building it zeroes a few MB of rings and models: a quarter of the page faults of a `-cf` decode.

`-cf`/`-cF` did not move with those two commits. Their window is filled by the stream anyway, and a
trial of the same change confirmed it. What held their memory was the single-container path: it kept the
whole output in memory plus the window, where the original streams to disk. 5be60d5 changed that on
2026-09-23. 128 MB, one thread, as its commit message reports it:

| method | before 5be60d5 | 5be60d5 | the original | time ratio at 5be60d5 |
|---|---|---|---|---|
| `-cf` | 1.15 s / 433 MB | 1.01 s / 179 MB | 0.92 s / 133 MB | 1.10x |
| `-cF` | 2.16 s / 492 MB | 2.14 s / 239 MB | 195 MB, time not stated | not stated |

The before figures come from a different run than the ce56cdb column above (1.10 s and 2.08 s there, and
0.88 s for the original's `-cf`). The ratio is computed from the rounded times shown.

* **5be60d5.** The single-container chain decoded the whole output into memory during the parse, and
  the extractor wrote it afterwards. It now hands each data record to the streaming sink as it completes,
  the unit the single-container original uses. Separately, the completed members of the first dictionary
  candidate, kept in case the archive is damaged, had been copied before the verdict on every successful
  decode (127 MB of a 128 MB file); they are now kept only once that candidate has failed. The commit
  puts the rest of the memory gap in the flat mapping of the archive. The damaged-archive suite is
  identical before and after, and the release package passes 243/243 at this commit (v0.17.0-pre).

The memory side of this work, including the 4.5 GB rounds and the conditions under which the streaming
path is taken, is on the [Decode Coverage](Decode-Coverage#decode-memory-2026-09-11-to-2026-09-23) page.

## Compression speed work (2026-09-15 to 2026-09-22)

**v0.15.2-pre (2026-09-15).** `perf` put 80% of a 4 MB `-cO` encode in the parser, most of it clearing
the whole 133 KB node array of the dynamic program on every call. It now clears only what the previous
call dirtied; same bytes out. On a 4 MB mixed input (thread count not stated in the notes):

| | v0.15.1-pre | v0.15.2-pre | the original |
|---|---|---|---|
| `a -co` | 2.86 s | 2.28 s | 1.08 s |
| `a -cO` | 11.77 s | 3.83 s | 2.14 s |
| `a -cc` | 5.15 s | 4.44 s | 4.29 s |

**2026-09-22**, four commits, all output-identical:

* **3fcc65d.** The BWT bucket coder answered "next position at or after `pos` holding `sym`" with a
  forward byte scan from two places, quadratic on long runs. It is now a counting-sort index plus a
  cursor per symbol. Each suffix-sort round's second counting sort became a linear pass. Its reported
  ratios are not quoted (see the conflict note below).
* **b731ff7.** The rotation sort is SA-IS over the block written twice, which is linear, instead of prefix
  doubling; on a 3 MB block 43% of rotations were still tied after ten doubling rounds. Sorting suffixes
  is not sorting rotations: where two rotations are equal the orders part, and equal rotations exist
  exactly when the block is a whole number of copies of a shorter one. Such periodic blocks, detected in
  one KMP failure-function pass, keep the doubling code, and so do small blocks. `NZOPT_BWT_DOUBLING=1`
  forces doubling everywhere; `tests/test_bwt_transform.cpp` runs both against a naive rotation sort.
  Separately, the entropy segmenter called `getenv()` once per position for a trace switch, 20% of a
  `-co` encode. Measured against the original, `-t1`, 3 MB text and a 1.9 MB image, best of 3:

  | | before | after |
  |---|---|---|
  | `-co`, text | 1.93x | 1.42x |
  | `-cO`, text | 1.73x | 1.21x |
  | `-co`, image | 2.29x | 2.19x |
  | `-cc`, text | 1.21x | 1.10x |

  The transform alone, 1 MB blocks: text 1.07 s to 0.35 s, image 0.69 s to 0.36 s. Output checked on
  46 000 random blocks, 688 file/block-size pairs, the encode oracle 135/135, the image and mixed corpora,
  144 trees + 72 listings, every archive extracted by the original, and ASan + UBSan.
* **612c572.** The bucket coder walked its run state machine twice, once on copies to find the run counts
  and once to code the ranks. It walks once now and records what the second pass needed.
  `NzBwtEncodeInput` fell from 23.9% to 17.8% of a `-co` encode of the image fixture.
* **19744ba.** When a block does not use all 256 byte values, the suffix sort runs over bytes instead of
  16-bit symbols; the values present are renumbered in order, which frees 0 for the sentinel. The
  transform alone, 1 MB blocks: text 0.355 s to 0.314 s, image 0.363 s to 0.335 s. End to end the change
  is within noise.

**Conflict note.** The ratios 3fcc65d (09:10) reported were taken on the 3 MB text and the 1.9 MB image.
Two hours later b731ff7 (11:07) measured the same kind of file at 1.93x (`-co`) and 1.73x (`-cO`) *before*
its own change, and the 16 MB table the same day found every method slower in both directions, apart from the `-cO` decode (1.02x, level) and the start-up-bound `-cn` decode (0.89x). The
3fcc65d ratios are superseded and not repeated here.

## Where the time goes now

**Compression**, `-co` on the image fixture after 612c572 and 19744ba:

* the rotation sort: `NzBwtTransform` 24.5%, plus 9.8% in the SA-IS recursion;
* about 10% **decoding each written LZ and BWT block to prove it readable**, which the original does not
  do. This is the check that keeps those `-co`/`-cO` blocks readable by this port (see
  [Console Parity](Console-Parity#every-compressor-and-s-and-w32c-to-2026-09-23));
* `ParseNextFlush`, the optimal parser: 7.5% on the image fixture, 14% on text.

A hybrid sort is still open: group-restricted doubling beats SA-IS by about 8% on image-like blocks and
loses by 2x on text, and no cheap predictor of which is which has been found.

**Decompression.** On 128 MB of real files, `-cf`/`-cF` single containers stream to disk since 5be60d5
and peak at 179 and 239 MB, against the original's 133 and 195 MB; the commit puts the rest in the flat
mapping of the archive. `-cd`/`-cD` use 359 and 352 MB (ce56cdb) against the original's 109 MB. `-cf` is
still slower than the original there (1.01 s against 0.92 s), and `-cF`'s time barely moved (2.16 s to
2.14 s).

**If your own build is slow.** A binary built with plain `cmake -B build` before v0.15.0-pre had no
optimisation flag at all and ran 4–5x slower than the released one: 27.08 s against 5.70 s on the same
29 MB archive (the original 5.67 s). `CMAKE_BUILD_TYPE` now defaults to Release.

## Earlier measurements (2026-09-03 to 2026-09-13)

These predate the `-t1` method above and are kept with their conditions. Their thread count is stated
only where a row names it. Several show this port at or below the original's time (`-cd` and `-cf` on
the tar, the 2.29 GB `t`, the 400 MB `-co` at default threads, the 4.5 GB decodes). Single-threaded
measurements reproduce that only at the margin: under `-t1` on 2026-09-22 (16 MB) every method decodes slower than the
original except `-cO` (1.02x, level) and `-cn`, whose row (0.89x) measures process start-up, on different fixtures; on 2026-09-23, at
128 MB, `-cn` (1.02x) and `-cF` (0.99x) are level with it and the other six methods are slower.

**Decoding 4.5 GB (v0.14.0-pre and v0.14.2-pre).** A 1.6 GB container of 4 500 000 000 bytes in 16
worker streams: 93.0 s at v0.13.0-pre, 53.0 s at v0.14.0-pre, the original 61.0 s. On a 4.5 GB output,
`-cd` went from 11.1 s to 3.0 s at v0.14.2-pre, against the original's 5.7 s (the notes do not restate
that fixture).

**Decode, 2026-09-03**, Xeon E5-2697A v4, 64 threads, `t` (test) mode, wall time, one run each. The
suites (release package 95/95, synthetic 96/96, multi-file 144+72, real corpus 488/488, damaged archives
42/48) did not move.

Mixed 137 MB tar (205 real files: text, documents, images, executables, audio, fonts), single container (`-p1`):

| codec | original | nz-re (then `nz_recon`) | ratio |
|---|---|---|---|
| `-co` nz_optimum1 | 18.5 s | 22.1 s | 1.19 |
| `-cO` nz_optimum2 | 34.9 s | 37.4 s | 1.07 |
| `-cc` nz_cm | 146.1 s | 170.2 s | 1.16 |
| `-cd` nz_lzhd | 1.57 s | 1.50 s | 0.95 |
| `-cD` nz_lzhds | 1.71 s | 2.26 s | 1.32 |
| `-cf` nz_lzpf | 1.51 s | 1.49 s | 0.99 |

Large archives:

| archive | original | nz-re (then `nz_recon`) |
|---|---|---|
| 2.29 GB tar, `-cf`, 16 worker streams, `t` | 4.75 s | 4.0 s |
| 2.29 GB tar, `-cf`, 16 worker streams, `x` (writes 2.29 GB) | 4.6 s | 5.5 s |
| 400 MB synthetic, `-cO -p1` (BWT + audio model blocks) | 27.2 s | 30.2 s |
| 400 MB synthetic, `-co`, 8 streams, `-t1` | 29.0 s | 33.3 s |
| 400 MB synthetic, `-co`, 8 streams, default threads | 3.84 s | 3.69 s |

**Correction (2026-09-04 evening).** The `-co` figures first published here (14.2 s on the tar, 32.0 s on
the 400 MB synthetic with `-t1`) were measured on decodes that FAILED part-way with `code 100`: both
archives have a stored LZ block between two LZ blocks, and until 2aa48c4 the model was not cold-started
after it, so the decode stopped early and the benchmark only measured the prefix. The rows above are the
complete decodes, re-measured on a quiet machine; `-co` is 1.19x the original's time, not 0.74x. The
benchmark script now fails a row whose output carries `Archive corrupted` or `Checksum mismatch`.

What that round changed (all found by profiling both binaries on the same archive):

* Fletcher16/32 reduced once per 64 KB block instead of per byte (was 14 % of a `-cf` decode).
* The trace/dump switches were read with `getenv()` inside per-symbol loops: 3–9 % of every decode. Cached
  per call site (`NZ_ENV`).
* The audio sign-LMS predictor is MMX in the original (`paddsw`/`psubsw` update, `pmaddwd` dot product);
  ours was scalar. Now SSE2, bit-identical by construction.
* The inverse BWT was one dependent chain of cache misses. The original (`FUN_0809d370`) walks many
  independent chains and stitches them from the primary index; ported, including its start-detection
  trick (chain id in the start index's low byte) and the cumulative-table symbol lookup, walked
  interleaved and on threads. The 256 BWT buckets, each with its own decoder, are decoded on threads too.
* `-cd`/`-cD`: the text pipeline allocated and zeroed two whole-output buffers per 32 KB chunk (89 % of
  the decode, 15.4 s vs 1.5 s). Persistent per-thread scratch, re-zeroed only where written.
* Parallel `-cf`/`-cF` streams decode straight into their slice of the output; the output buffer is no longer a zeroed `std::vector` (2.3 GB of memset on one thread before any worker could start, every page faulted twice). `t` on the 2.29 GB archive: 5.16 s → 4.0 s.
* The `-cO` mixer (dot product and weight update) is MMX in the original (`pmaddwd`, `pmulhw`/`psraw`/`paddsw`); ours was scalar with 64-bit multiplies. Now SSE2, bit-identical. The trace/dump switches on the per-bit path of both optimum cores compile in only with `-DNZOPT_DEBUG` (the write-watch hook with `-DNZO2_WATCH`). `-cO` 53.8 s → 37.4 s.

The profile of that day: in `-cO` the LZP hash lookup alone was 12 % of the loop and the shared per-bit
tail updated a dozen scratch cells in memory; `-cc`'s CM is inherently slow in both programs; `-cD`'s
cost was the order-32 predictor. Tooling and the profiling recipe (the original is stripped: samples are
aggregated per Ghidra function) are kept with the project's private tooling under `perf/`.
