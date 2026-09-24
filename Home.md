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

## Where it stands (2026-09-23, v0.17.2-pre, commit 1cf95a1)

The latest release is **v0.17.2-pre** (2026-09-23), tagged at 1cf95a1; v0.17.1-pre (0728ff3) and
v0.17.0-pre (5be60d5) were published earlier the same day. Every release so far is a pre-release, and stays one until the encoder is complete.

- **Decode.** All eight methods (`-cn -cf -cF -cd -cD -co -cO -cc`) decode natively with `l`, `t` and `x`.
  `tests/native_only_v2.sh` 96/96 byte-exact; `tests/multifile_v2.sh` 144 trees and 72 listings byte-exact;
  the release verification package 243/243 on each of the four v0.17.2-pre binaries, the two Windows ones
  on a real Windows 10 machine; ASan + UBSan fuzzing over 2242 corrupt and non-archive inputs, 0 sanitizer
  findings, 0 timeouts, 0 signals, 31 ending in the reproduced `Internal error` exit (2026-09-23).
- **Extraction.** Since v0.17.0-pre each output file is closed as soon as it is complete, and files are
  created in entry order. Before, on every path that streams to disk (all `-co`/`-cO`/`-cc` single
  containers and all parallel containers), an archive of more than about a thousand files on Linux, or
  about 2048 on Windows, wrote the first ones and printed `Cannot write` for the rest, and `-forceout` or
  `-sp` could truncate a real file to 0 bytes. On the 48-variant damaged-archive suite the files written
  match the original's in 47/48 (2026-09-23, on the fixtures the harness builds).
- **Encode.** `a` writes all eight methods: `-cn`, `-cf/-cF` and `-cd` since v0.10.0-pre, `-cD` since
  v0.11.0-pre, `-co` since v0.12.0-pre, `-cO` and `-cc` since v0.15.0-pre. `s` and `w32c` work since
  2026-09-13. The encode oracle (`tests/encode/oracle.sh`) writes 135/135 archives byte-identical to the
  original's own `a` with the same switches, both sides under `-t1`, and each binary reads the other's
  135/135 (2026-09-23).
- **Multi-file `-co`/`-cO`/`-cc` archives from v0.15.2-pre to v0.16.0-pre.** Those three releases could
  write an archive that neither binary reads when a file spans more than one block and another file
  follows (two 3 MB files are enough). Fixed in v0.17.0-pre; `nz-re t archive.nz` tells whether an archive
  is affected. `tests/encode/multifile_sizes.sh` now writes five such shapes with all eight codecs, 40/40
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
  `tests/encode/parallel_readback.sh` 16/16 (v0.17.0-pre: 6/16).
- **Encode on real files** (2026-09-22), byte-identical to the original under `-t1`: 45 BMP/TGA/TIFF/PNM
  images, `-co` 44/45, `-cO` 43/45, `-cc` 45/45, `-cd` 45/45, `-cf` 45/45; 127 mixed real files, `-co`
  125/127, `-cO` 126/127, `-cc` 126/127. The original extracts every archive written for those two
  corpora back to the source bytes. The one exception is a file whose name contains `[1]`: the original
  cannot extract it from its own archive either, because it reads the brackets as a glob character class.
- **Not done.** Compression is single-threaded at every `-t`: the original's own output cannot be
  reproduced above one thread ([quirk 58](https://github.com/YadeWira/nanozip-re/blob/main/docs/ORIGINAL_QUIRKS.md)).
  Three of the traced `-co`/`-cO` differences come from quirk 72, how the original's compressor reuses
  scratch memory between passes; `i36_fax2d.tif` under `-cO` and `081_AWSOFTWA.PLA_` (quirk 75) have other
  causes, and the rest are not traced. The ones checked read back correctly. The `-co` stored LZ block form
  is not written, so `-co` declines some real inputs (a 12 MB folder of 21 corpus files and an 8 MB slice of
  real data, 2026-09-23; `-cO` and `-cc` write them); nothing is written then, and since v0.17.1-pre an
  existing archive of that name is left as it was (before, a decline deleted it). Fixed in v0.17.2-pre:
  `a` asks before overwriting an archive, as the original does (quirk 3); `-co`/`-cO` archives with a
  window of 2 GiB or more decode (the ring was indexed with a signed 32-bit value; checked on a 2.4 GB
  archive the Win64 original wrote with `-co -t1 -m8g`); `Out of memory!` comes where the original prints
  it, with status 255; the `-co`/`-cO` `[N MB]` line follows the original's formula; and
  `Warning: only N MB free!` is printed when the budget exceeds free memory.
  Single-threaded, the port compresses slower than the original on every method (1.29x to 1.85x). It
  decompresses level with it on `-cn` (1.02x) and `-cF` (0.99x) and slower on the rest (1.08x to 1.59x):
  128 MB of real files, `-t1`, best of 2, v0.17.0-pre, 2026-09-23; see [Performance](Performance). It also
  needs more memory to decompress: on 128 MB of real files, `-cd` 359 MB and `-cD` 352 MB against the original's 109 MB each
  (ce56cdb, 2026-09-22), `-cf` 179 MB and `-cF` 239 MB against 133 and 195 MB (5be60d5, v0.17.0-pre).
