# nanozip-re wiki

Detailed reverse-engineering notes and history for [nanozip-re](https://github.com/YadeWira/nanozip-re) — a
byte-exact C++17 reconstruction of the NanoZip 0.09a archiver, decoder and encoder, with no dependency on
the original binary at runtime, except that `w32c` reads the original's `nz_w32c.sfx` stub. The program is
`nz-re`; up to v0.12.1-pre it was called `nz_recon`.

Start with the [README](https://github.com/YadeWira/nanozip-re#readme) for the overview, status table, usage,
build and license. This wiki holds the detail:

- **[Decode Coverage](Decode-Coverage)** — how decode is measured (synthetic, multi-file, real-world and the
  3000-file stratified sweep) and the bugs each corpus found.
- **[Console Parity](Console-Parity) · [Performance](Performance)** — the console matrices, damaged-archive
  behaviour, robustness/fuzzing; speed and memory against the original.
- **[Architecture](Architecture)** — source layout, the decode path and the encode path.
- **[Component Status](Component-Status)** — decode and encode status of every engine, model, filter and
  command, with the measured result; where the encoder's output still differs from the original's, and why.
- **[Format notes for the encoder](Format-Notes-for-Encode)** — the container, block and metadata format the
  encoder writes, first collected at the end of the decode phase (2026-09-05), now with what each writer
  reproduces.
- **[Reverse Engineering Notes](Reverse-Engineering-Notes)** — tools, workflow, and the specific findings
  (addresses, formulas, table contents) discovered along the way.
- **[Changelog](Changelog)** — day-by-day history of every codec's path from "bridges to the original binary" to
  "byte-exact native", including every bug found and fixed.

## Where it stands (2026-12-23, v1.0.0-rc1)

The latest release is **v1.0.0-rc1** (2026-12-23), the release candidate for 1.0.0 (published as a pre-release).
It bounds what a damaged or forged archive can make the reader allocate, and follows the original on switch values at
and past their limits (`tests/parity/option_matrix.py` 193/193; v0.18.9-pre 78 of the 149 without the `p`/`P` variants): `-pN` is capped at 16, and
archives of only empty files under `-co`/`-cO`/`-cc` close with the original's empty record. With ordinary switch values other
archives are unchanged.
`-cdp`, `-cdP`, `-cDp` and `-cDP` are written too, since this release: all twelve compressor settings compress, and at
`-t1` these four write the original's bytes on every file compared (616/616 mixed files, 356/356 images and others).
A fuzz campaign of about 13 000 damaged inputs over the 64- and 32-bit builds (ASan + UBSan, and ThreadSanitizer on
304 of them) found no invalid memory access and no data race, but two signed overflows and three sizes taken at
their word: a forged file table made `-cf`/`-cF` use 22 GB (now 71 MiB), a `-cc` filter grew without limit
(5.2 GB, now 135 MiB), and a false `-cf`/`-cF` window was filled whole (up to 32 GB).
Until 1.0.0, planned for 2026-12-31, only fixes go in.

**v0.18.9-pre** (2026-12-18), tagged at fd2c74e.
Three memory fixes, archives unchanged: `t`/`x` of `-cf`/`-cF` parallel archives of several files hand their
output over one 1 MiB record at a time (`t -t8` of six files 2.57 GiB -> 545 MiB, original 550 MiB); tight
`ulimit -v` limits end in `Out of memory!` instead of an abort, a crash or a false `Archive corrupted`; and
`a -co`/`-cO` need about a quarter less memory (`-co` of 100 MB at one thread 1.07 GiB -> 789 MiB, original
508 MiB).

**v0.18.8-pre** (2026-12-18), tagged at 3fe937f.
It fixes an encoder bug in the chess/PGN text transform that made `a` refuse some bracketed text ("Self-check
failed") with `-cd`, `-cD`, `-co`, `-cO` and `-cc` (found on a Mathematica notebook; new test
`tests/encode/chess_tag_cache.sh`, 30/30 against the original), and `t`/`x` of parallel archives of several files
now stream to disk: `t -t8` of six files, `-cd` 1.71 GiB -> 389 MiB (original 374 MiB), `-co` 594 -> 253 MiB.

**v0.18.7-pre** (2026-12-17), tagged at 6a6d163.
Above one thread it writes a parallel archive as the original does: each worker writes its records as it produces
them (quirk 14), so the stream records interleave and two runs can differ in their order; `-t1` is unchanged and
byte-identical. `a`'s check and `l` no longer assemble the whole decoded file, and the `-cf`/`-cF` parallel reader
reads its chunks in place. On a 4.6 GB DVD image at the default thread count, 64-bit `a` went from 4.5-8.0 GiB to
576 MiB-1.21 GiB, and the 32-bit builds now compress, check, list and read it with `-cf`, `-cF`, `-cd`, `-cD` and
`-co` (before: out of memory and a partial archive left).

**v0.18.6-pre** (2026-12-11), tagged at a185ecd. It
writes the same archives as v0.18.5-pre and fixes reading archives over 4 GiB: on the 32-bit builds, `-cf`/`-cF`
no longer crash and `-cd`/`-cD` no longer fail their self-check; `t`/`x` of a `-cc` archive read it one record at a
time instead of copying it whole into memory (a 4.2 GB archive: 32-bit out of memory before, 64-bit over 4.4 GiB;
now about 530 MiB). Still open: the 32-bit builds run out of memory at the default thread count on such files.

**v0.18.5-pre** (2026-12-10), tagged at 769d8fd. It
writes the same archives as v0.18.4-pre with less memory and time: `-co`/`-cO` on random or already-compressed data
about half the memory (64 MiB: 3.3 GB -> 1.6 GB) and up to 3x faster, `-cn` half the memory. The original still uses
much less memory on multi-GB inputs.

**v0.18.4-pre** (2026-12-04), tagged at 9429b7b. It fixes
silent corruption when extracting a parallel archive in which one file larger than 4 GiB is split across the
compressors (every earlier version wrote the part past 4 GiB in the wrong place). Known: the 32-bit builds run out
of memory on such files; use the 64-bit builds.

**v0.18.3-pre** (2026-12-04), tagged at 3385b42: `a -r`
of a folder of 3977 small files now writes the original's archive at one thread with every method, at `-p4` and `-p1`
(and `-cc` above one thread too): the `-pN` split, where each method stops a read at a file end, the read-ahead thread
and the permission records now follow the original
([quirks 82 and 84](https://github.com/YadeWira/nanozip-re/blob/main/docs/ORIGINAL_QUIRKS.md)). Still differing: `-cO`
above one thread on that folder (about 3 KB of 2.9 MB, in the threaded compressor). Not matchable: `-co` above one
thread on large inputs, where the original's own output changes from run to run.

**v0.18.2-pre** (2026-12-03), tagged at 6f2337b: `-co`/`-cO` reproduce the memory pool the original never clears between
blocks (quirk 72); corpus `-co`/`-cO`/`-cc` 294/294 at one, two and eight threads.

**v0.18.1** (2026-10-30), tagged at a925c32. It writes
the same archives as v0.18.0 and closes issue #3's measured items:

- **CRC-32 (`-hC`)** folded with PCLMULQDQ where the CPU has it, otherwise slicing-by-8: `t` of a 32 MB `-cn -hC`
  archive 0.10-0.12 -> 0.014-0.017 s of CPU.
- **`-cd`/`-cD` `MatchLen`** compares 8 bytes at a time; same lengths, no measurable change on the release binaries.
- **The BWT read-back** under the self-check was measured (no gain) and kept, as the guard for the bucket coder.

**v0.18.0** (2026-10-29), tagged at 99bf2e5. Its main changes:

- **Threaded archives.** `-co`, `-cO` and `-cc` above one thread write the original's threaded archives
  ([quirk 82](https://github.com/YadeWira/nanozip-re/blob/main/docs/ORIGINAL_QUIRKS.md)): the cut search in two jobs,
  metadata where the reader thread is, the async `-co`/`-cO` match finder, BWT bucket splitting.
  - `-cc` is byte-identical to the original at `-t2`/`-t8`.
  - `-co`/`-cO` are identical on a 63-file corpus (252/252), with residuals on larger inputs.
  - `-t1` writes exactly what v0.17.13-pre wrote.
- **The self-check runs during compression.** With threads, `-co`/`-cO`/`-cc` decode each stream on its own thread
  while it is written. `a -cc` of 16 MB on Linux went from 36-72 to 22-24 s, at about twice the memory (445 -> 880 MiB).
- **Windows.**
  - Zips with NanoZip 0.09a's `nz_w32c.sfx`.
  - The 32-bit `.exe` runs on Windows XP SP3 (`src/nz_xp_compat.cpp`) and is large-address-aware.
- **Faster checksums** (issue #3): the stage check uses the SSE2 Fletcher-32, and CRC-16 a table.

**v0.17.13-pre** (2026-10-16), tagged at fb03f12: the same archives as v0.17.12-pre, less memory
to decompress (`t -t1` of 128 MB: `-cf` 163 -> 136 MiB, `-cd` 141 -> 117, `-cO` 304 -> 277, `-cc` 577 -> 484; 1 MiB
archive windows, the `-cc` window and the `-cO` model state on fresh zero pages), damaged archives reported the
original's way more often (45/48 flips and cuts, was 35; 129-130/152 cut points, was 122), and the cause of quirk 78
found (the original's `-co` match finder never clears its tables; at `-m4m` they reuse heap the `-r` walk left).

**v0.17.12-pre** (2026-10-15), tagged at 8c712e9: `081_AWSOFTWA.PLA_` becomes byte-identical
under `-co`/`-cO` (param1 now sees what the original's BWT wrap leaves in front of the block, quirk 75; the files still
different are the quirk-72 class), and decompressing takes less memory (`t -t1` of 128 MB: `-cn` 131 -> 35 MiB, `-co`
339 -> 269, the others 6-15 less) -- stage buffers and the window no longer zero-filled, the archive read through an
8 MiB window by default. Before it, the same and the previous day: v0.17.11-pre (8dba6e6) and v0.17.10-pre (2aae48f).

**v0.17.11-pre** (2026-10-14), tagged at 8dba6e6: the same archives as v0.17.10-pre; the
banner's MHz is now measured the original's way (on Windows it is a random number, as in the original), and a
multi-thread checksum mismatch reported in the Win64 original was measured and not reproduced (quirks 80, 81).
Before it, the same day: v0.17.10-pre (2aae48f), described next.

**v0.17.10-pre** (2026-10-14), tagged at 2aae48f: the same archives as v0.17.9-pre, finishing
the CPU/RAM review of issue #2 -- with several worker streams `a` releases each stream's engines once it is done and
writes serial streams block by block (`a -cF -p8 -t1` of 128 MB: 554 -> 154 MiB), decompression shares the thread
budget with the inverse BWT, `-co`/`-cO` compare matches 8 bytes at a time (3-7 % fewer cycles), and a `-cn -pN`
archive of only empty files opens. Before it: v0.17.9-pre (6344732, 2026-10-13), the first two groups of that review.
Then v0.17.8-pre (ab06c55, 2026-10-09), faster compression and decompression of the other methods,
and the same day v0.17.7-pre (20d7365), the overwrite question under `-pN` and the names `a` stores. Then v0.17.6-pre
(2042462, 2026-10-01), v0.17.5-pre (b43a85e, 2026-09-25), v0.17.4-pre (5e02d8f, 2026-09-24), and v0.17.3-pre (177b47a),
v0.17.2-pre (1cf95a1), v0.17.1-pre (0728ff3) and v0.17.0-pre (5be60d5) on 2026-09-23. Every release before
1.0.0 is a pre-release.

- **Decode.** All eight methods (`-cn -cf -cF -cd -cD -co -cO -cc`) decode natively with `l`, `t` and `x`.
  `tests/native_only_v2.sh` 96/96 byte-exact; `tests/multifile_v2.sh` 144 trees and 72 listings byte-exact;
  the release verification package 245/245 on each of the four v0.17.5-pre binaries, the two Windows ones
  on a real Windows 10 machine; ASan + UBSan fuzzing over 2268 corrupt and non-archive inputs, 0 sanitizer
  findings, 0 timeouts, 0 signals, 35 ending in the reproduced `Internal error` exit (2026-09-24).
  Up to v0.17.2-pre, a `-co` archive of the original's in which a stored LZ block reaches the end of the
  window's ring (a small `-m`, or an input past the window) could fail at the next LZ block with code 100:
  the original copies a stored block into the ring in 32 KB pieces, the port used the window feed, and
  the two leave the ring in different places unless the pieces happen to end where the feed does (the
  whole `-m4m` blocks tested before did).
  Fixed in v0.17.3-pre (54d6edd); the package carries such an archive. Fixed in v0.17.4-pre: an
  archive of no files (every input excluded or unreadable; 27 to 29 bytes, 33 to 37 with `-p2`) opens as
  it does in the original, `Decompressed 0 bytes` / `Total of 0 files, 0 bytes.` (f9483b9), where this
  port said `Legacy filename table encoding is not recognized.`; and the `-cD` bit reader no longer reads
  up to 3 bytes past its buffer (f67155c, found by ASan). Fixed in v0.17.5-pre: `-cf`/`-cF` archives whose
  window wraps twice or more (a small `-m`, `-cF`, many worker streams) failed a checksum, because the
  reader zeroed the ring's tail (from the cursor to 32 KB past the capacity) on every lap where the
  original does it on the first only (2971b74,
  `tests/lzpf_ring_laps.sh` 30/30, v0.17.4-pre 15/30); v0.17.4-pre's self-check refused good `-cF`
  archives of folders of many files because of it.
- **Extraction.** Since v0.17.0-pre each output file is closed as soon as it is complete, and files are
  created in entry order. Before, on every path that streams to disk (all `-co`/`-cO`/`-cc` single
  containers and all parallel containers), an archive of more than about a thousand files on Linux, or
  about 2048 on Windows, wrote the first ones and printed `Cannot write` for the rest, and `-forceout` or
  `-sp` could truncate a real file to 0 bytes. On the 48-variant damaged-archive suite the files written
  match the original's in 47/48 (2026-09-23, on the fixtures the harness builds).
- **Encode.** `a` writes all twelve methods: `-cn`, `-cf/-cF` and `-cd` since v0.10.0-pre, `-cD` since
  v0.11.0-pre, `-co` since v0.12.0-pre, `-cO` and `-cc` since v0.15.0-pre, `-cdp`, `-cdP`, `-cDp` and `-cDP` since v1.0.0-rc1. `s` and `w32c` work since
  2026-09-13. The encode oracle (`tests/encode/oracle.sh`) writes 179/179 archives byte-identical to the
  original's own `a` with the same switches, both sides under `-t1`, and each binary reads the other's
  179/179 (2026-12-23).
- **Multi-file `-co`/`-cO`/`-cc` archives from v0.15.2-pre to v0.16.0-pre.** Those three releases could
  write an archive that neither binary reads when a file spans more than one block and another file
  follows (two 3 MB files are enough). Fixed in v0.17.0-pre; `nz-re t archive.nz` tells whether an archive
  is affected. `tests/encode/multifile_sizes.sh` now writes five such shapes with all twelve codecs, 60/60
  byte-identical to the original and read back by it. Single-file archives and the other five methods were
  not affected by that defect.
- **`-co`/`-cO`/`-cc` parallel containers written by v0.15.0-pre (`-cc`) or v0.15.1-pre (`-co`/`-cO`) to
  v0.17.0-pre.** From an input of 8 MB or more on a machine with more than one thread the work was split
  across worker streams, and with an explicit `-pN` above 1 it was split at any size and any `-t`
  (measured 2026-09-23: v0.17.0-pre `a -co -t1 -p3` of a 360 KB file, then `t`, gives code 100). In both
  cases the last worker's header was written with the store era's two-byte codec record, so neither binary
  reads the archive, single-file archives included (the original on Windows hangs on it, quirk 77). Fixed in v0.17.1-pre (10d902c);
  `nz-re t archive.nz` tells, and the fixed build cannot read them either. Without an explicit `-pN`,
  `-t1` and inputs under 8 MB were not affected; `-cn`/`-cf`/`-cF`/`-cd`/`-cD` never were.
  `tests/encode/parallel_readback.sh` 20/20 (v0.17.0-pre: 6 of the 16 cases it had).
- **Encode on real files** (2026-12-23), byte-identical to the original under `-t1`: 45 BMP/TGA/TIFF/PNM
  images, 45/45 with `-cn`, `-cf`, `-cF`, `-cd`, `-cD` and `-cc`, 44/45 with `-co` and `-cO`
  (`i19_lighthouse_rgb48.ppm` is the one left); 127 mixed real files, 126/126 with `-co`, `-cO` and `-cc`. The 127th
  has `[1]` in its name, which the original reads as a glob character class and does not find. The original extracts
  every one of those archives back to the source bytes.
- **The self-check.** (Since v0.18.0, `-co`/`-cO`/`-cc` with more than one thread make this decode WHILE they
  compress, one decoder thread per stream, and then read back only the container.) Since v0.17.4-pre `a` and `w32c` also decode the WHOLE archive they have just
  written, in-process, before keeping it (an archive being replaced is written beside it and renamed
  over it only after the check), and compare every entry with what was read from disk: the same names,
  the same sizes, the same CRC-64 of the content. That covers the container, which the per-block
  read-back of `-co`/`-cO` never saw, and for the other six methods it is the first read-back of any
  kind; on a failure no archive is left (one being replaced stays as it was), and `NZ_NO_SELFCHECK=1`
  skips it.
  It costs a decode: on 12 MB of real files at `-t1`, `-cn` +14 %, `-cf` +59 %, `-cF` +100 %, `-cd` +34 %,
  `-cD` +17 %, `-co` +17 %, `-cO` +21 %, `-cc` +92 % (4d91f4a; `tests/encode/selfcheck.sh` 78/78).
- **Policy.** The maintainer's rule (2026-09-24, 0b8a8f3) is that every defect of the original is
  reproduced. Three are permanent exceptions, because each would harm the user (5e02d8f): no write
  outside the extraction directory (quirk 29), an archive of only empty files extracts instead of
  crashing (quirk 28), and the overwrite question takes the end of input as No instead of asking forever
  (quirk 3). Some others are still not reproduced, each with its reason in the quirks catalogue (for
  example 26, 27, 77 and 78).
- **Not done.** Above one thread, the original's own
  output that changes from run to run cannot be reproduced
  ([quirk 58](https://github.com/YadeWira/nanozip-re/blob/main/docs/ORIGINAL_QUIRKS.md)); this port
  writes, for a given number of worker streams, the `-t1 -pN` archive at every thread count, except with
  `-co`, `-cO`, `-cc` and the `p`/`P` variants, whose engines follow `-t` as the original's do (without `-pN`, `-t` still sets that number from 8 MB, as in the original), and since v0.17.5-pre it compresses
  the streams at the same time. Most of the `-co`/`-cO` differences came from quirk 72, how the
  original's compressor reuses scratch memory between passes, reproduced since v0.18.2-pre; of the files measured on
  2026-12-23 only `i19_lighthouse_rgb48.ppm` still differs, and it reads back correctly. Since v0.17.3-pre `-co`
  writes the stored LZ block form, the raw block the original falls back to when its LZ engine cannot
  shrink one; before, `-co` declined the inputs that need it (a 12 MB folder of 21 corpus files, an 8 MB
  slice of real data, `PowerPacker.pp`, which is now byte-identical). A decline writes nothing, and since
  v0.17.1-pre an existing archive of that name is left as it was. Found on the way: with `a -co -t1 -m4m -r`
  (or `-cO`) the original wrote an archive of that folder its own `t` rejects; at the default `-m` it is
  readable (quirk 78). Fixed in v0.17.2-pre:
  `a` asks before overwriting an archive, as the original does (quirk 3); `-co`/`-cO` archives with a
  window of 2 GiB or more decode (the ring was indexed with a signed 32-bit value; checked on a 2.4 GB
  archive the Win64 original wrote with `-co -t1 -m8g`); `Out of memory!` comes where the original prints
  it, with status 255; the `-co`/`-cO` `[N MB]` line follows the original's formula; and
  `Warning: only N MB free!` is printed when the budget exceeds free memory.
  Single-threaded, the port compresses slower than the original on every method (1.29x to 1.85x, measured
  before the self-check; with it on, as by default, add its cost above). At the default thread count,
  since v0.17.5-pre, the compression itself is faster wherever the input is split into streams: with the
  self-check off, 0.28x to 0.72x of the original's time on 128 MB and sixteen streams for `-cf`, `-cF`,
  `-cd`, `-cD` and `-co`; with it on, as by default, `-cF` and `-cd` are still slower
  ([Performance](Performance#several-threads-compression-128-mb-2026-09-25)). It
  decompresses level with it on `-cn` (1.02x) and `-cF` (0.99x) and slower on the rest (1.08x to 1.59x):
  128 MB of real files, `-t1`, best of 2, v0.17.0-pre, 2026-09-23; see [Performance](Performance). It also
  needs more memory to decompress: on 128 MB of real files, `-cd` 359 MB and `-cD` 352 MB against the original's 109 MB each
  (ce56cdb, 2026-09-22), `-cf` 179 MB and `-cF` 239 MB against 133 and 195 MB (5be60d5, v0.17.0-pre).
