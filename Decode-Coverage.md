# Decode coverage — how it is measured and what it found

Moved here from the README (2026-09-03) so the README stays a short overview. Figures are the
ones measured at the time each paragraph was written; the current headline numbers are in the README
and the day-by-day history in the [Changelog](Changelog). Last updated 2026-09-23.

## State on 2026-09-23

Re-run on 2026-09-23 for v0.17.0-pre (tagged at 5be60d5), and again the same day for v0.17.1-pre
(tagged at 0728ff3). v0.17.1-pre also fixed a decode failure: `t -t1` refused the original's own valid
`-cc -p12` archive (code 101). The cause was that CM_Init chose its first hash slot before clearing its
table, so a second CM object in the same process could start from what the previous one left in memory
(1b1e8d4). The new `tests/encode/parallel_readback.sh` gives 16/16 (v0.17.0-pre 6/16). Two of its checks
are `t -t1` of the original's `-cc -p12` and `-p16` archives; the other fourteen are encode checks. Every
row below gave the same figure in both runs, including 243/243 on each of the four v0.17.1-pre binaries
(the two Windows ones on a real Windows 10 machine), with two exceptions: the truncation sweep, 104/152
in the v0.17.1-pre run, where only the original's own report changed; and the damaged parallel-container
suite, which the v0.17.0-pre run did not measure (it passed a directory where the script takes fixture
tags and printed `FILES SAME 7/7` over empty trees), so its 34/35 is from the corrected run later that
day. The other figures below are from the v0.17.0-pre run:

| check | result |
|---|---|
| `tests/native_only_v2.sh` — 12 fixtures × 8 methods, no original binary | **96/96** byte-exact |
| `tests/multifile_v2.sh` — 9 shapes × 12 selectors, whole trees and listings | **144 trees + 72 listings** byte-exact |
| `tests/checksum_modes.sh` — every codec × every `-h` mode × single and parallel container | **240/240** |
| Release verification package (242 expected hashes plus one content check) | **243/243** on each of the four v0.17.0-pre binaries, the two Windows ones on a real Windows 10 machine |
| Encode oracle, the other direction: this decoder reads the original's archives | **135/135** (and the original reads ours, 135/135) |
| `tests/sfx_exe.sh` — one self-extracting `.exe` per codec, made by the original | 8/8 |
| `tests/parity/sink_files.sh` — 28 extraction cases over `-cf`/`-co`/`-cc`/`-cd`, single and `-p4` (see [below](#extraction-fixes-2026-09-22-and-2026-09-23)) | 28/28 (6/28 before dc9b912) |
| `tests/parity/multiblock_attrs.sh` — 7 shapes × `-cn`/`-cf`/`-cd`/`-co`/`-cc` × plain/`-np`/`-nt`, files and listing | 105/105 (69/105 before efb84ac) |
| `tests/parity/filter_checksum.sh` — `x` and `t` under four file filters on a damaged archive | 8/8 (4/8 before d65471b) |
| `tests/parity/corrupt_compare_all.sh` — 48 damaged variants: each codec's multi-file archive with one byte flipped at 30/60/80/90/99 % and cut at 85 % | identical file sets **47/48**; identical report lines on `x` 34/48, on `l` 47/48, on `t` 34/48 |
| `tests/parity/corrupt_compare_parallel.sh` — five `-p4` fixtures × seven damages (flips at 30/50/60/80/90/99 %, cut at 85 %) | 34/35 write the original's files; v0.16.0-pre, v0.17.0-pre and v0.17.1-pre give the same reports (run correctly later that day, see below) |
| `tests/parity/truncation_sweep.sh` — 8 codecs × 19 cuts, the report line of `t` | 105/152 identical in the v0.17.0-pre release run and 104/152 in the v0.17.1-pre one (103 to 105 across the night's runs up to the v0.17.0-pre release, because the original's own report varies); our output identical run to run in all 152 |
| Fuzz, ASan + UBSan, 2242 corrupt and non-archive inputs | 0 sanitizer findings, 0 timeouts, 0 signals; 31 end in the reproduced `Internal error` exit (255) |

The package's 243rd check is `acc/acc_cp1250.nz`, an archive whose stored name is not valid UTF-8; it
is checked by content, not by hash. That is why the v0.16.0-pre notes say "242 expected hashes" while
the v0.15.x notes and the 2026-09-23 run say 243/243. Its `arc/` directory holds 86 `.nz` and 8
self-extracting `.exe` archives (the 242 hashes); `acc/acc_cp1250.nz` is the 95th archive.

The single-container damaged-archive suite gave identical output before and after the changes of
2026-09-23, and before and after d65471b (2026-09-22). It was measured on the harness-built fixtures
(`tests/parity/make_fixtures.sh`, whose 48 variants come from archives the original built on 2026-09-11
at 13:18 and not rebuilt since); v0.14.0-pre's 47/48 is on that set. The v0.14.2-pre figures (42/48
identical file sets, 38/48 identical `x` reports) were measured on the release package's `m_*.nz`, a
different set, not re-run on 2026-09-23. The script has not changed since 2026-09-09. On the release
package's fixtures instead of the harness's, the `-cf`/`-cF` part gave 9/12 identical file sets on
2026-09-22 (12/12 on the harness's fixtures the same day).

The damaged parallel-container suite (`corrupt_compare_parallel.sh`) had last been measured correctly on
2026-09-04 (104/112 identical trees on the release package's `pf_*`/`pmf_*` fixtures, see
[Parallel containers](#parallel-containers-single--and-multi-file-2026-09-04)), and it was next measured
correctly on 2026-09-23. Its default tags named two fixtures that `make_fixtures.sh` does not write (`pf_D_D`,
`pf_F_F`), a tag with no fixture compared two empty trees and counted them as identical, and the first
run that day passed a directory as the tag (`FILES SAME 7/7`, no archives compared); 317d423
(2026-09-23) changed the defaults to the real fixtures and made a missing fixture fatal. On five `-p4`
fixtures (`pf_c`, `pf_d`, `pf_Du`, `pf_f`, `pf_Fu`) × seven damages, 34/35 cases write the original's
files, and v0.16.0-pre, v0.17.0-pre and v0.17.1-pre give identical reports. The one difference is `pf_f`
flipped at 50 %: both print `Error decoding (code 1027)`, but the original leaves 1 875 000 bytes of
`mixed.bin` and this port 2 432 056. v0.14.0-pre's 35/35 (2026-09-11) was on the script's old default
tags, two of which had no fixture, so 14 of its 35 cases compared two empty trees.

In the truncation sweep the original is the one that varies: on three truncated `-cd` archives (the
cuts of `m_d.nz` at 188 632, 200 417 and 212 203 bytes) its own report changes between runs,
`Error decoding (code 4096)` in one and `Internal error: 22563525!` in another (quirk 39 records that
id on some truncated `-cd` archives). Ours is the same in every run. So the count moves: four
verification runs, from 2026-09-22 20:58 to the v0.17.0-pre release battery that ended at 01:07 on
2026-09-23, gave 105, 103, 104 and 105, and the v0.17.1-pre battery gave 104 with both binaries. At
188 632 and 200 417 bytes ours prints code 4096 every time, so each cut matches only in a run where the
original prints 4096. In the four v0.17.0-pre sweeps whose per-cut lines were kept (two with the
published binary, two with the new one) the line that changed the count was 188 632; in the
v0.17.1-pre battery it was 200 417. At 212 203 ours prints code 1280, which matches neither. The
per-cut lines of the run that gave 103 were not kept.

**Archives this port wrote with v0.15.0-pre to v0.17.0-pre.** Two encoder defects, both fixed, and this
decoder reads neither kind of archive. The first, with v0.15.2-pre, v0.15.3-pre or v0.16.0-pre: `a -co`,
`a -cO` and `a -cc` of several files could write an archive that neither this decoder nor the original reads (`Archive
corrupted. Unexpected end of file.`); two files of 3 MB were enough. That is an encoder defect, fixed in
e7c8973 (v0.17.0-pre). The decoder does not recover such an archive: its data blocks are intact and only
its file table repeats an entry, so a salvage is possible in principle, but none is attempted.
`nz-re t archive.nz` finds them; they have to be re-created from their source files. Single-file
archives, and `-cn`, `-cf`, `-cF`, `-cd` and `-cD`, are not affected by this one.

The second, with v0.15.0-pre (`-cc`) or v0.15.1-pre (`-co`, `-cO`) up to v0.17.0-pre: every parallel
container that `a -co` (the default), `a -cO` or `a -cc` wrote had its last worker's header built with
the store era's two-byte codec record, one byte short (two for `-cc`), single files included. Without
`-p`, that happens on a machine with more than one thread when the input is 8 MB or more, because the
compressor then splits the input across worker streams. With an explicit `-pN` (N > 1) it happens at
any size and thread count (v0.17.0-pre, `a -co -t1 -p3` of a 360 KB file, then `t`: code 100). The original
prints `Internal error: 99723465!` on such an archive and on Windows then hangs (quirk 77); this decoder
says `Archive corrupted. Error decoding (code 100)`. One header writer now serves every stream: 10d902c
(v0.17.1-pre, 2026-09-23). Not affected: `-cn`, `-cf`, `-cF`, `-cd`, `-cD`, and, without an explicit
`-p`, `-t1` and inputs under 8 MB. `nz-re t archive.nz` finds them; re-create them from their source
files with v0.17.1-pre or later.

Measured at earlier releases and not re-run on 2026-09-23:

| check | result | when |
|---|---|---|
| 61-file real corpus × 8 codecs | 488/488 | v0.9.9-pre |
| Large files, 20–300 MB, 8 codecs | 744 pairs, no open failure | v0.9.9-pre |
| The same 96 native decodes on a 32-bit build | 96/96 | v0.14.0-pre |
| An entry over 4 GB, all 8 codecs, `t` and `x`, 64-bit builds | byte-identical on a 4.5 GB entry | v0.14.0-pre |
| A user's 4.6 GB `-cO` archive on a 32-bit build | 4 823 005 184 bytes, checksum verified | v0.14.2-pre |

## The synthetic and multi-file suites

The honest metric is how much decodes **byte-exact with no original binary at runtime**.
`tests/native_only_v2.sh` runs extraction and diffs against the legacy oracle (the
`NZ_NO_BRIDGE=1` it still exports dates from when a fallback to the original existed;
there is none any more). On a mixed
corpus (random, text, source, repeats, zeros, audio, a mixed audio/text/high-entropy
file, and a 1.1 MB mixed-entropy file; 12 fixtures × 8 methods):

| method | native byte-exact | method | native byte-exact |
|--------|-------------------|--------|-------------------|
| `-cn` (store)      | 12/12 | `-cd` (lzhd)        | 12/12 |
| `-cf` (lzpf A)     | 12/12 | `-cD` (lzhd strong) | 12/12 |
| `-cF` (lzpf B)     | 12/12 | `-co` (optimum1)    | 12/12 |
| `-cc` (cm)         | 12/12 | `-cO` (optimum2)    | 12/12 |

**96/96 (100%) byte-exact native** on this fixture set, re-run on 2026-09-23 — see the wide real-world
sweep below for the numbers that actually characterise the decode. The whole post-filter chain is native —
param2, param1, **all seven** text-transform bits the encoder emits (including `0x40`, the PGN/chess
transform, which the community reference never implemented either),
and the `dece` x86 exe-filter — and so is every block/chunk kind the four `0x2b`-family
codecs emit, including the prefilter sub-chunk and `decr_param==2` audio blocks. `-co`/`-cO` decode
single-container and parallel-container LZ/CM content plus `decr_param==0` (BWT) blocks in both shapes (raw-stored
output, the 256-bucket MTF/arithmetic entropy layer, and buckets the encoder stored verbatim) with the BWT-only
`param14`/`param15` follow-ons.

On a 61-file real-world corpus (`tests/real_corpus_sweep.sh`, same corpus for every codec):
**488/488**, every codec 61/61. That corpus is now saturated, so it cannot detect anything on its own —
the honest figure comes from the wider sweep below.

`tests/multifile_v2.sh` covers what neither of those can: they build **one-file** archives and compare **one**
extracted file. It runs **all twelve** compressor selectors the binary's own usage lists — `-cdp`/`-cdP`/`-cDp`/`-cDP`
are encoder-parallelism variants of `-cd`/`-cD`, and testing only eight of them hid a real bug — across nine
archive shapes, comparing whole extracted **trees** (contents, permissions *and* timestamps), plus extraction under
the metadata switches and 72 listings. Each shape forces a different branch: distinct versus repeated permissions,
70 equal modes, setuid/sticky, an all-0600 input (whose permission record the encoder omits entirely), a
multi-block mix, a `-r` recursive tree, a `-p4` single-file container and a `-p4` **multi-file** one.
**108/108 extract · 36/36 switches · 12/12 in a bare user environment · 72/72 listings.** The script's
summary line counts the extractions and the switch runs together: on 2026-09-23 it reported
**144 trees + 72 listings byte-exact**. It passed the whole time a multi-block archive in which one block
holds only 0600 files was mis-read; that case has its own suite now (see
[below](#extraction-fixes-2026-09-22-and-2026-09-23)).

That suite is also where a *flaky* case turned out to be a real defect. NanoZip is multi-threaded by
default, and each worker writes its own self-describing record run into the container — in
**thread-scheduling order**, not stream order. About one archive in twenty came out with the runs
reordered, which this decoder rejected outright as a corrupt header. A flaky test is a defect report:
re-running until green would have buried a layout that a user hits 5% of the time.

## Measured the way a user runs it

There is **no fallback to the original binary** in this program: nothing searches for an `nz`, nothing
shells out, and a stream no native decoder accepts is reported as corrupt. Earlier versions carried an
"extract bridge" that could silently run an original found near the working directory or on `$PATH`;
it was removed once every corpus decoded natively, after an audit under `strace` (zero foreign
`execve`, zero probes of an original binary, with one reachable and the bridge still enabled) and a
run with the originals made unreadable (95/95). `tests/multifile_v2.sh` also runs a copy of the
binary under `env -i`, with no variables set, and compares against the oracle.

## Real-world corpora, and the bugs they found

A 61-file corpus at 488/488 proves nothing by itself; an earlier release quoted one at 479/480 while
`-cO` was in fact failing about **7.5% of real files**, because that corpus happened to contain exactly
one of them. The figure below therefore comes from a **fresh 155-file real-world corpus** (63 MB across
eight format categories), swept with all eight codecs: **1240/1240 byte-exact**.

| method | pass | fail | | method | pass | fail |
|--------|------|------|---|--------|------|------|
| `-cn`  | 155  | 0    | | `-cd`  | 155  | 0    |
| `-cf`  | 155  | 0    | | `-cD`  | 155  | 0    |
| `-cF`  | 155  | 0    | | `-co`  | 155  | 0    |
| `-cc`  | 155  | 0    | | `-cO`  | 155  | 0    |

The last cause standing on this corpus, **the image model, is ported** (`NzImageModel`, `nz_audio.cpp`).
NanoZip's encoder runs four image detectors (BMP, and the same model is reached by PGM/PPM/TGA and
uncompressed TIFF) and puts a recognised block on `decr_param = 3`; every codec then decodes it with
the same function — the CM family's mode 3, `-cd/-cD`'s `0xf` sub-chunk, `-cf/-cF`'s prefilter-slot
block with bit 3 set. The community reference treats that value as ordinary CM without reset, which
is why every uncompressed bitmap failed its checksum in every codec. The model is the audio
decoder's two-dimensional sibling: per-channel LMS planes and the same residual coder, a four-stage
sign-sign cascade fed by the four rows above, and an eight-mode pixel predictor over the left,
above, above-left and above-right neighbours. It decodes byte-exact in all seven codecs on 37 real
BMPs, on 8/16/24/32-bit and PGM/PPM/TGA/TIFF images, and in mixed archives with audio and text.

The BMP sweep also surfaced two `-co/-cO` declines outside this corpus that never entered the image
model, and both were one cause, now fixed: a BWT block's `param15` pass names its match sources as
positions in the LZ window — the *pre-post-filter* bytes, not the final output (they are ring
positions, not offsets into a flat stream, as a 200 MB `-co` archive showed on 2026-09-04). The port sourced them from the final output, which the `param1` delta filter had
already rewritten almost byte for byte, so the copied bytes were wrong and so was the window the next
LZ block read. Found by dumping the original's window at the failing block's entry and asking where
its bytes came from: its own window, where ours came from the file.

The `-cd`/`-cD` cluster that stood here earlier the same day (12 failures) was three causes, all now
closed: the prefilter state was not reset after a pure-literal LZ chunk (the original resets on every
LZ chunk); the LZ ring was sized `round(total / 64 KB)` where the real rule is `bytefloat(p1 + 1)` —
the same mantissa/exponent byte the `-cc` window and the lzpf dictionary use — for single-container
and per-stream parallel rings alike; and a match reaching back across the ring end is copied
*linearly* into the zeroed slack past the ring, not modulo the ring.

`-cO`'s own literal model — the long-standing failure this project quoted for months — is **closed**. It
was two ring-lifetime bugs: the wrap's LZP-table sweep started 64 bytes too low, leaving its last 16
entries uncleared for the life of the archive, and the window-feed path collapsed four cases into one, so
a feed crossing the ring end left the cursor in the wrong place and skipped the reset. Because that table
feeds exactly one of eight mixer inputs, a stale entry moved a single probability by about 1% and flipped
a bit only where the coder already sat on a decision boundary — one wrong byte with tens of thousands of
byte-exact bytes on either side.

See the wiki's **[Component Status](https://github.com/YadeWira/nanozip-re/wiki/Component-Status)** page for the
full per-codec breakdown and what still differs.



## The 3000-file stratified sweep (2026-09-03)

`tests/corpus_select.sh` samples ~3000 files (4 KB–20 MB, every category of a 36 000-file format
collection, all PGM/PPM/TGA/TIFF/BMP images and executables included) and `tests/sweep_run.sh` runs
`real_corpus_sweep.sh` as resumable background shards over all eight codecs; `NZ_TRACE_CONSTRUCTS=1`
records which format constructs each decode met. First run: 24 201 of 24 296 pairs byte-exact, 71
failures in 21 files, all six causes fixed the same day (`-cd`/`-cD` exe filter + block-RLE chunks; `-cc`
stored blocks skipping their post-filters; the `-cD` literal-model reset rule (pure-literal chunks > 255
bytes); the chess transform's literal `[` consuming its two hashed bytes; the exe filter restarting at an
embedded MZ/ELF executable; the chess resync digit class). Final: **24 272/24 272** (24 pairs skipped: three
files the original itself refuses). Constructs observed: every image detector (BMP24, TGA24, PGM 8/16, PPM),
predictor mode 2 only, `-cd` chunk kinds 0x0–0x9, 0xc, 0xf (never 0xd/0xe), text params 0x01/0x08/0x09/0x20/
0x21/0x28/0x29/0x40/0x41/0x88/0x89/0xc8/0xc9.

## Parallel containers, single- and multi-file (2026-09-04)

Eight `pf_*` (one 2.5 MB file, `-p4`) and eight `pmf_*` (seven files including an empty and a 6-byte
one, `-p4`) fixtures made by the original, one per codec, decode byte-exact in `x` and `t`; the
multi-file ones failed in all seven compressed codecs until the filename-table fix. Damaged variants
(flips at 30/50/60/80/90/99 %, cut at 85 %): 104/112 identical trees against the original, report
line identical in 96/112 when first measured on 2026-09-04 (`corrupt_compare_parallel.sh`); at
v0.9.9-pre (2026-09-04) the reports were 102/112, trees still 104/112. v0.14.0-pre (2026-09-11)
reported 35/35 parallel-container trees identical, on a damaged set of a different size (the script's
default tags then, five × seven variants; two of the tags had no fixture, so 14 of the 35 cases compared two empty trees). A 16-stream 2.5 GB `-cf` archive extracted in 5.8 s with the
workers writing as they finish; peak RSS was then 6.7 GB, because the archive was read whole and each
worker held its stream. The per-worker buffering has since been removed (369c334, v0.14.2-pre). A 64-bit
build still maps the archive whole; it reads it in windows only when the whole file cannot be mapped
(b05a6c6). 5be60d5 names that flat mapping as the rest of the `-cf`/`-cF` gap — see
[Decode memory](#decode-memory-2026-09-11-to-2026-09-23).
The damaged parallel containers were re-measured on 2026-09-23, after dc9b912 had rewritten how the
sink writes them: five `-p4` fixtures × seven damages, 34/35 write the original's files, and v0.16.0-pre,
v0.17.0-pre and v0.17.1-pre give the same reports (see [State on 2026-09-23](#state-on-2026-09-23)).

## Checksum settings (v0.9.9-pre)

No parallel container written with `-hn` (no checksums) could be decoded, in any of the eight codecs:
the container was recognised by a raw byte that only held when a checksum record came first. Fixed in
v0.9.9-pre. The suite added with it (`tests/checksum_modes.sh`) builds every codec at every checksum
setting in both container shapes and compares `l`, `t` and the extracted tree with the original:
240/240 identical.

## Windows-made archives (2026-09-04)

The Windows binaries of 0.09a decode as well as the Linux ones, and they exercise one thing no Linux
archive does: **file attributes** instead of POSIX permissions (record type 3). Eight codecs archived
with the 32-bit Windows original and one set with the 64-bit one, each extracted and listed against
the original's own output:

| checked | result |
|---|---|
| Contents and listings, 8 codecs, through wine | identical to the Linux original's extraction |
| Contents, sizes and **attributes**, 8 codecs, on a real Windows 10 machine | identical to the Windows original's extraction, our 32- and 64-bit builds (47 of 48 checks identical, the remaining one a progress-tick difference) |
| `l` and `t` console, our builds vs the Windows original | identical (32 comparisons through wine, and the same on the VM) |
| `Threads:` | identical on Linux, under wine and on Windows -- it comes from the CPU, not the OS |
| Timestamps across zones | identical in both directions (writer and reader zones varied) |

The attribute record is omitted for a block whose files are all plain, so a multi-block archive
carries it for some blocks only; the entries it does not cover list as plain. `-cd` and `-cf`
archives, which have two metadata runs where `-cc` has one, are what made that visible. The POSIX
permission record (type 4) follows the same rule block by block; reading that form was fixed only in
efb84ac (see [below](#extraction-fixes-2026-09-22-and-2026-09-23)).

**Names that are not plain ASCII (v0.14.1-pre, v0.15.1-pre).** Every fixture behind the 240 checks of the verification
package had ASCII names, so a Windows defect went unseen until a user reported it: v0.14.0-pre crashed
on any entry whose name was not plain ASCII (`filesystem error: Cannot convert character sequence`).
The Windows original uses the ANSI API, so a stored name is bytes in the active code page (CP1250 for
Hungarian, CP1251 for Russian); MinGW's `std::filesystem::path(std::string)` wants UTF-8. Paths now
convert through the active code page both ways. On a fixture built by the original with a raw CP1250
name, v0.14.0-pre crashed on a real Windows 7 x64 and wrote nothing; v0.14.1-pre prints `Decompressed
60 000 bytes` and writes the file. The package gained that archive (the content check above). A second
bug, found by the same user on v0.15.0-pre, was on the extraction sink that `-co`/`-cO`/`-cc` use: it
wrote the name as UTF-8. Fixed in v0.15.1-pre; archive and extracted names are identical to the
original in the three codecs on both Windows binaries.

## Large files (2026-09-04)

`tests/real_corpus_sweep.sh` over the 20-300 MB stratified set, four shards of one frozen binary: **744
file x codec pairs**. The run reported four failures; all four were closed by that day's commits -- three
by fixes that landed while the sweep ran (re-tested byte-exact with the current binary: `audio_026_Intro`
and `image_019_church-raw.dng` under `-cc`, `poly_011_DDS-DuplexHouse` under `-cc`) and one by a new
rule the sweep itself exposed: a stored LZ block cold-starts the `-co`/`-cO` model (`other_003_data1.cab`,
130 MB, `-co -p16`; fixture `co_stlz.nz`). Re-test a sweep's failures with the CURRENT binary before
investigating them.

## Decode fixes the encoder found

Writing the compressor meant reading the original's encoder, and reading back what this port writes: five
times that showed a decode rule or a decode defect no failing file had:

* **The image model's reset rule differs per codec family** (v0.10.0-pre): lzpf resets it on LZ and
  literal blocks only, `-cd`/`-cD` on every non-image chunk. All seven codecs now follow the original.
* **The `dece` filter's run base is masked to 23 bits** (v0.13.0-pre), as the compressor does, so a run
  of consecutive exe-filtered blocks past 8 MB of output no longer drifts out of step. Found by reading
  the compressor, not by a failing file.
* **A stored LZ block goes into the ring through the engine's store, not the window feed**
  (v0.17.3-pre, 54d6edd): 32 KB pieces from the current cursor, where the feed, given a block longer than
  the ring, kept the last `capacity` bytes and parked the cursor at `capacity`. It showed when the new stored-block writer's read-back
  refused a block the original had written the same way; the original's own archive then failed in the
  released decoder too (a 578 206-byte stored block in a 64 KB ring). No earlier fixture could show it:
  their stored blocks were whole `-m4m` blocks (1 114 112 bytes, 17 x 64 KB) entered at the ring's end,
  where both ways end at the same place.
* **An archive of no files** (v0.17.4-pre, f9483b9): every input excluded or unreadable leaves a
  prologue and one stream header per worker, and no table or data record. The original reads it as
  `Decompressed 0 bytes` / `Total of 0 files, 0 bytes.`; this port refused it. Found by the self-check,
  which would have deleted such an archive.
* **The `-cD` bit reader read past its buffer** (v0.17.4-pre, f67155c): a whole-word load at a
  rate-bit stream's partial last word, up to 3 bytes beyond; ASan found it in the self-check's decode
  of a valid archive (`a -cD` of the same 200 KB text twice). A plain `t`/`x` of that archive takes the
  same path, so earlier releases read those bytes too. The last word is now its bytes and zeros; no
  output changes.

## Archives and entries over 4 GB (v0.12.1-pre to v0.14.2-pre)

**The report.** A user's archive, one 4 600 MB (4 709 966 KB) MPG compressed with `-cO`, tested fine
in NanoZip 0.09a and failed in v0.12.0-pre with `Archive corrupted. Error decoding (Code 25600)`. Reproduced: the published
32-bit binary printed that line on a 4.4 GB `-co` archive made by the original at defaults; the 64-bit
binary decoded it byte-exact in 69 seconds. The 32-bit build held the archive whole and indexed it with
`size_t`; the original, also 32-bit, streams. The reporter's own archive (4 617 294 329 bytes) had
not arrived yet; the 4.4 GB `-co` archive stood in for it.

**v0.12.1-pre** fixed four archive-reading defects: the length narrowed to `size_t` (above 4 GB a 32-bit
build called a sound archive corrupt, the reported failure); between 2 and 4 GB on 32-bit the mapping
failed and the fallback threw `std::length_error`; the header walk tables were unbounded (see
[Console Parity](Console-Parity#robustness-against-input-that-is-not-a-valid-archive)); and the message
probe copied the whole archive. An archive the build cannot hold reports the original's `Out of memory!`
instead of "corrupt". The same release fixed a store-only case: an archive holding 256 MB or more in
one record (a payload of 2^28 bytes or more) was refused with `Data corrupted while reading headers!` (the tag `(size<<4)|type` was
narrowed to 32 bits). Only `-cn` writes such records; the compressing codecs cut a record per block
(a 4.4 GB `-co` archive has 3950 data records, the largest 1 114 132 bytes). Windows gained a file
mapping; before, every archive was read into the heap.

**v0.14.0-pre, 64-bit.** The reporter's own archive then arrived (4 617 294 329 bytes of `-cO`), and
the 64-bit build called it corrupt too. Three causes: five 32-bit
caps in the post-filter chain wrapped past 4 GB; the clamp that fixed them wrapped a text-transform
buffer sum into a 15-byte allocation (a heap overflow, caught by ASan before release); and `param15`
resolved its match sources against a flat buffer instead of the LZ ring. All eight codecs pass `t` and
extract byte-identical on a 4.5 GB entry, that archive included.

**v0.14.2-pre, 32-bit.** The 4.6 GB archive decodes on a 32-bit build: 4 823 005 184 bytes, no error,
checksum verified. It took seven separate narrowings: six of the decoded-output total, and one on the
input side (the data records stored file offsets as `size_t`, which wrapped past 4 GB). A `size_t`
record cursor also made `l` print the stored checksum from the wrong place, so a correct extraction was
reported as a mismatch. Every position in an archive is 64-bit on every build now, swept with
`-Wconversion` on the 32-bit compiler.

## Extraction fixes (2026-09-22 and 2026-09-23)

Three commits changed what extraction writes or reports, each measured against the original and each covered by
a new suite that fails on the previous binary. The older suites had passed throughout; as dc9b912 notes,
none of them ran with a normal descriptor limit, a name collision, a damaged empty entry or a full disk.

**Output files closed as they complete (dc9b912).** The streaming sink (psink), which then wrote every
`-co`/`-cO`/`-cc` single-container archive and every parallel container (since 5be60d5 also `-cf`/`-cF`
single containers), kept every output file open until the end. A `-co` archive of 2000 files, extracted under a 256-descriptor limit, wrote 253 of
them and printed `Cannot write` for the other 1747. The usual soft limit on Linux is 1024; on Windows the
C runtime stops at about 2048 (2045 of a 3000-file archive, measured on Windows 10). The original writes
them all. A file is now closed the moment its last byte is written, its timestamp and attributes applied
then, and reopened without truncating if a rewound stream writes it again. All 3000 come out on Windows
and all 2000 under the 256 limit on Linux.

**Files created in entry order (dc9b912).** The sink created every file a range reached before writing
any of them, and an empty entry only at the very end, so its truncation wiped a same-named file written
meanwhile: `x -forceout` of a `-co` archive left a 0-byte file where the original leaves the last
entry's 2 000 000 bytes, and `-sp` collisions could do the same. Each slice is now created and written
before the next is created, and an empty entry is created as the stream passes it. `-forceout` over a
parallel container still differs, and is not tested: there the original's own result changes from run to
run (the last worker to finish wins).

**Multi-block permission records (efb84ac).** With `-t1` a file of about a megabyte or more gets a block
of its own, and each block carries its own table and attribute records. A block whose files are all
0600 omits its type-4 permission record, the whole-archive rule applied block by block. This port read
the records as one run per archive, found them covering fewer entries than the tables named, and refused
the whole set; what followed called an intact archive corrupt (`a -cf -t1` of a 300 KB file and a 1.5 MB
one: `Archive corrupted`) or gave every file mode 0664 and a date in 1997 (`-cd`, `-cc`). The defect had
been in every release since the multi-block layout existed. The records are still read as one run per
stream first, which is how every layout that parsed before is read; parallel containers need it, because
a stream's single permission record covers all its tables. Only when that reading is not consistent is each
permission record placed in the block of the last table before it, and the blocks without one given
0600. The original's `l` does not do that alignment, and that is reproduced for `l` only (quirk 76, see
[Console Parity](Console-Parity#round-9-2026-09-22-and-2026-09-23-what-extraction-checks-and-writes)).
`tests/parity/multiblock_attrs.sh`: 105/105 archives with files and listing identical, against 69/105.

**A file filter decides what is written, not what is checked (d65471b).** The original judges every
entry's checksum, selected or not. This port skipped the entries a filter left out before judging them,
in the buffered extractor only; the sink already judged every entry, so the two paths disagreed on
filtered extractions of damaged archives. They agree now, and with the original. dc9b912 also brought
the empty entry's checksum rule and `Out of disk space!`; those are console rules, on
[Console Parity](Console-Parity#round-9-2026-09-22-and-2026-09-23-what-extraction-checks-and-writes).

`tests/parity/sink_files.sh` builds 28 cases with the original (2000 files under `ulimit -n 256`,
`-forceout`, `-sp` collisions, a damaged empty checksum in `x` and `t`, two outputs on `/dev/full`) over
`-cf`/`-co`/`-cc`/`-cd`, single and `-p4`: 6/28 before dc9b912, 20/28 after it (the 8 left were the
multi-block permission defect), 28/28 after efb84ac.

## Decode memory (2026-09-11 to 2026-09-23)

The original streams both ends: it writes each file while its streams decode. This port assembled
output in memory, and each round below removed one reason it had to. The last, 5be60d5, did it for
`-cf`/`-cF` single containers. On 128 MB of real files every codec measured still peaks above the
original (the last two rounds).

**Round 1, v0.14.0-pre.** A 1.6 GB container of 4 500 000 000 bytes in 16 worker streams:

| | peak RSS | peak virtual | anonymous | time |
|---|---|---|---|---|
| v0.13.0-pre | 8898 MB | 16311 MB | 11983 MB | 93.0 s |
| v0.14.0-pre | 3387 MB | 8083 MB | 3810 MB | 53.0 s |
| the original | 278 MB | 371 MB | 369 MB | 61.0 s |

It was `t` of a `-co` container (`mix_co.nz`), run with 16 threads by both programs (every harness log
of 2026-09-11 says `Threads: 16`, the default on that host); the v0.14.0-pre release notes name neither. Single-threaded timings
against the original are on the [Performance](Performance) page.

It was three independent causes: every worker held its whole decoded output in memory; every
text-transform stage allocated scratch sized from the whole *remaining output* of its stream (281 MB,
zero-filled, for the first block of each worker); and every worker concatenated its compressed chunk
records before decoding. The 4.5 GB extraction was checked byte for byte. `NzTextTransformDict` had
ignored its `allocated` bound, which is why those buffers had been sized from the remaining output; it
now honours it.

**Windowed mapping, v0.14.1-pre (b05a6c6).** An archive that cannot be mapped whole (a 32-bit build's
address space) is mapped 8 MB at a time; a 64-bit build still maps it whole unless `NZ_MAP_WINDOW=1`
forces the windows. Forced, it verified byte-exact against the flat path; peak 2847 MB instead of 3387 MB on the same 4.5 GB container.

**Round 2, v0.14.2-pre.** The decoder no longer holds a worker's whole output: each block goes out as
it is produced, a stored payload is described instead of copied, and post-filter scratch is sized per
block. Decoding a 4.5 GB output, anonymous memory at peak:

| method | before | v0.14.2-pre | the original |
|---|---|---|---|
| `-cd` | 13 330 MB | 599 MB | 481 MB |
| `-cD` | ~13 000 MB | 521 MB | 401 MB |
| `-co` | 4 012 MB | 714 MB | 369 MB |
| `-cf` | 6 155 MB | 1 886 MB | 655 MB |
| `-cF` | 7 846 MB | 3 586 MB | 1 136 MB |
| `-cn` (store) | 4 292 MB | 0 MB | 543 MB |
| `-cc` (400 MB out) | 1 683 MB | 923 MB | 554 MB |

`-cd` also got faster there: 11.1 s to 3.0 s, against the original's 5.7 s (the notes do not restate
the fixture or the thread count; single-threaded, `-cd` took 1.49x the original's decode time at ce56cdb and 1.59x at v0.17.0-pre on
128 MB, see [Performance](Performance)). Two damaged-archive
differences came out of the same work and were fixed: the first output file was created before
decoding, so it was left behind when nothing was produced; and a single-container archive put every
file in one flush group, so the file a stopped decode stands in was never created empty. Against the
original on 48 damaged variants: 33/48 to 42/48 identical file sets, message parity on `x` 37/48 to
38/48. (These figures are on the release package's `m_*.nz`. v0.14.0-pre's published 47/48 trees are on
a different set, the harness-built fixtures of `tests/parity/make_fixtures.sh`, and so are the 2026-09-23
figures in the table at the top.)

**2026-09-22, `-cd`/`-cD` buffers (97220ed, ce56cdb).** The `-cd` LZ ring (sized for the whole archive,
or per worker stream in a parallel container) and the text pipeline's two work buffers (sized for the
whole remaining stream) now come from `calloc` through `include/nz_zeroed.h`. They are still zero
wherever nothing was written, but the kernel no longer zeroes the pages up front; kernel `clear_page_erms`
had been 11% of a `-cd` decode. The window is handed over with a swap instead of copied. Separately,
`NzImageModel` is built on its first decode instead of with its owner: every `-cf`/`-cF`/`-cd`/`-cD`
decode and every optimum stream owns one, most archives carry no image block, and building it zeroes a
few MB of rings and models. Configure and Reset calls made before then are replayed in order, so the
state matches the eager model exactly. `x -t1` on 128 MB of distinct real corpus files, best of 3, peak
resident memory, from 19744ba to ce56cdb:

| method | 19744ba | ce56cdb | the original |
|---|---|---|---|
| `-cd` | 1.27 s / 765 MB | 1.10 s / 359 MB | 0.74 s / 109 MB |
| `-cD` | 1.58 s / 759 MB | 1.41 s / 352 MB | 1.06 s / 109 MB |
| `-cf` | 1.06 s / 436 MB | 1.10 s / 433 MB | 0.88 s / 133 MB |
| `-cF` | 2.13 s / 495 MB | 2.08 s / 492 MB | 1.89 s / 195 MB |

`-cf`/`-cF` did not move with these two commits: their window is filled by the stream anyway, and a
trial of the same change confirmed it. Their single-container path still held the whole output in
memory plus the window; since 5be60d5 (below) that output goes to disk as it is decoded. Verified with
both commits: release package 243/243, native decode 96/96, 144 trees + 72 listings, encode oracle
135/135, fuzz over 2242 corrupt archives with no finding, timeout or signal. The 128 MB table is not
comparable with the 4.5 GB ones above: it uses a different fixture from both, and it counts peak
resident memory where the v0.14.2-pre table counts anonymous memory. Timings are on the
[Performance](Performance) page.

**2026-09-23, `-cf`/`-cF` single containers stream to disk (5be60d5).** The single-container chain
decoded the whole output into memory during the parse, and the extractor wrote it afterwards. It now goes
through the streaming sink, which is handed each data record as it completes. That is the unit the
single-container original uses, measured: with a flip 88 % of the way into record 4 of a chain of 1 MB
records, it writes exactly 4 194 304 bytes, not the ~0.9 MB of blocks before the flip that a per-block
flush would leave. A failed decode drops the record in flight.

The new path is taken only where its outcome cannot differ from the buffered one: the sink is up (not
`l`, not `NZ_SAFE`), the entries tile the output, every entry that has a checksum is judged on its own (or
none has one), and the output fits `size_t`. The buffered decoder tries up to five window capacities
for an lzpf member, the one derived from the codec record's `p1` byte first and four older guesses as a
fallback, and keeps the first decode that verifies (`DecodeLzpfMember` in `src/sfx_archive.cpp`). The
streaming path decodes the derived capacity only. The fallback candidates never decided an outcome that
was measured: 31/31 adoptions on intact archives were candidate 0, and on the 12 damaged `-cf`/`-cF`
cases of the corruption suite candidate 0 completed or failed at the same byte as the rest. If nothing is
handed over, nothing was written, and the buffered decode runs exactly as before. Separately, the
completed members of the first candidate, kept for a damaged archive, used to be copied before the
verdict: 127 MB of a 128 MB file on every successful decode. They are now kept only once that candidate
has failed.

128 MB, one thread, as 5be60d5 reports it (the before figures come from a different run than the
ce56cdb column above):

| method | before 5be60d5 | 5be60d5 | the original |
|---|---|---|---|
| `-cf` | 1.15 s / 433 MB | 1.01 s / 179 MB | 0.92 s / 133 MB |
| `-cF` | 2.16 s / 492 MB | 2.14 s / 239 MB | 195 MB (time not stated) |

The commit puts the rest of the gap in the flat mapping of the archive. The damaged-archive suite is
identical before and after, and all 12 damaged `-cf`/`-cF` cases were confirmed to take the new path.
