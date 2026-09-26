# Component status

Where each part of the decoder and the encoder stands, and what is still taken on faith. For the
measured summary and the quick start see the [README](https://github.com/YadeWira/nanozip-re#readme); for
how each status was reached, the [Changelog](Changelog); for the decode coverage numbers,
[Decode Coverage](Decode-Coverage); for what the original itself gets wrong,
[docs/ORIGINAL_QUIRKS.md](https://github.com/YadeWira/nanozip-re/blob/main/docs/ORIGINAL_QUIRKS.md).

*Rewritten 2026-09-04. The page used to list "known gaps where the bridge is invoked at runtime";
there is no bridge any more -- no code path looks for or runs an original `nz` -- and no codec
declines a real archive, so that framing had become misleading.*

*Updated 2026-09-22 (commit ce56cdb). The encoder now exists for every method, so each row carries a
decode and an encode status. "Byte-identical" on the encode side means the archive equals the one the
original's own `a` writes from the same input with the same switches, both sides under `-t1`.*

*Updated 2026-09-23 for v0.17.0-pre (commit 5be60d5): extraction, the `-cf`/`-cF` single-container
stream, the attribute records of multi-block archives, and multi-file `-co`/`-cO`/`-cc` archives.*

*Updated 2026-09-23 for v0.17.1-pre (tag 0728ff3, code 1b1e8d4..317d423): the parallel container's
last-worker header and the automatic split rule (10d902c), a second CM object in one process (1b1e8d4),
`a` over an existing archive (0166073), `-cd` windows of 128 MB and more (8062e8d), `-co`/`-cO` under
8 bytes (0ffaa7e), `w32c` with no file arguments (7aad106), the lzpf encoder's window pad (6833ae8),
quirk 77, and the damaged parallel-container suite (317d423).*

## The engines

| selector | engine | decode | encode |
|---|---|---|---|
| `-cn` | store | native, including multi-block and parallel reassembly | byte-identical, single stream and `-pN` worker streams (v0.10.0-pre); images 45/45 |
| `-cf` | `nz_lzpf` | native: literal, LZ77 with a side stream, raw-bytecode LZ77, prefilter (mono and stereo), the exe filter, the hash backfill. Since 5be60d5 (v0.17.0-pre) a single container streams to disk one data record at a time, the original's unit, where the outcome cannot differ from the buffered path (conditions in [Architecture](Architecture)); otherwise it is decoded whole into memory first, as before | byte-identical: plain data, the exe filter, audio including stereo LMS, images (v0.10.0-pre); images 45/45 |
| `-cF` | `nz_lzpf_large` | native, variant B of the same engine (8-tap LPC, 24-bit hash); a single container streams to disk like `-cf`, under the same conditions, since 5be60d5 | byte-identical, the same paths as `-cf` (v0.10.0-pre); images 45/45 |
| `-cd` | `nz_lzhd` | native: token LZ, block RLE, exe filter, the text pipeline, the CM and prefilter sub-chunks, the per-archive ring | byte-identical: plain data, the exe and block-RLE filters, the text pipeline (dictionary, chess, line-RLE, CRLF), the audio and image models (v0.10.0-pre); images 45/45 |
| `-cD` | `nz_lzhds` | native, the order-32 literal model of the same front end | byte-identical (v0.11.0-pre): its own match finder and literal coder, order-32 audio predictors; images 45/45 |
| `-co` | `nz_optimum1` | native: the LZ core, BWT with its entropy layer, params 14/15, the text transforms, `dece`, audio and image blocks | every block kind: audio and image blocks since v0.16.0-pre, the stored LZ form since v0.17.3-pre (177b47a). Images 44/45, mixed files 126/127. Multi-file archives in which a file spans two blocks and another follows: readable and byte-identical since v0.17.0-pre (e7c8973); v0.15.2-pre to v0.16.0-pre could write them unreadable (4/40 of `multifile_sizes` on v0.16.0-pre). Parallel containers, single- or multi-file (`a` of 8 MB or more on a machine with more than one thread, or any explicit `-pN` above 1, `-t1` included): unreadable by either program from v0.15.1-pre (`-cc` from v0.15.0-pre) to v0.17.0-pre, because the last worker's header was one byte short (two for `-cc`; quirk 77); fixed in v0.17.1-pre (10d902c), `tests/encode/parallel_readback.sh` 16/16, v0.17.0-pre 6/16 |
| `-cO` | `nz_optimum2` | native, the second LZ/CM core with its own mixer | since v0.15.0-pre; the same block kinds as `-co` (audio and image since v0.16.0-pre, the stored LZ form since v0.17.3-pre through the same code, although no input tried has made the original store a `-cO` LZ block, so that form is untested against it). Images 43/45, mixed files 126/127. Multi-file and parallel containers: as `-co` |
| `-cc` | `nz_cm` | native, the context-mixing engine with its two table exponents. Before 1b1e8d4 (v0.17.1-pre) CM_Init chose its first hash slot before clearing its table, so a second CM object in one process could start from the previous one's leftovers: `t -t1` refused the original's valid `-cc -p12` archive (code 101) | since v0.15.0-pre. Images 45/45, mixed files 126/127. Multi-file: as `-co`. Parallel containers are readable only since v0.17.1-pre: from v0.15.0-pre to v0.17.0-pre, `a` of 8 MB or more with more than one thread, or any explicit `-pN` above 1 at any size and any `-t`, wrote an archive neither program reads (10d902c), and `a -cc -t1 -p16` of 20 MB wrote an unreadable stream (the CM_Init slot, 1b1e8d4). Since 10d902c `-cc` keeps one compressor outside the media rule, as the original does |

"Images" is the 45-file BMP/TGA/TIFF/PNM corpus: measured 2026-09-22 for `-cd`, `-cf`, `-co`, `-cO` and
`-cc`, and in the v0.16.0-pre table (2026-09-21) for `-cn`, `-cF` and `-cD`. "Mixed files" is the 127-file
real corpus, measured 2026-09-23 at v0.17.3-pre (`-co` gained `PowerPacker.pp`; the other counts are
unchanged from 2026-09-22).

## Encode against the original, measured

The encode oracle, `tests/encode/oracle.sh`, has 135 cases: 52 `-cn`, 30 `-cf`, 8 `-cF`, 20 `-cd`,
21 `-cD`, and one or two each for `-co` (2), `-cO` (1) and `-cc` (1). The store, lzpf and lzhd cases
cover, among other shapes: file order in the four `-s` modes, `-r`, `-sp`, `-x`, unreadable files,
`-nt`/`-np`/`-nm`/`-fo`, every checksum kind, block and piece boundaries, `-pN -t1` worker splits,
empty and one-byte inputs, text, random data, an ELF, audio, images, block-RLE data, CRLF text, a PGN
game and a directory tree. `-co`, `-cO` and `-cc` are measured mainly on the real-file corpora below.

On 2026-09-23, at v0.17.0-pre and again at v0.17.1-pre: **135/135 archives byte-identical, and 135/135
read back by the other binary** in both directions; consoles identical in 133/135 at v0.17.0-pre
(`cf_dotdir` and `cd_media` differ) and 134/135 in the v0.17.1-pre release run (`cd_dotdir`). The
case whose console differs changes from run to run: 8495a53 had 135/135 on 2026-09-22, four later runs
that day 134/135 each (`cd_img_mix`, `cf_dotdir`, `cd_dotdir` twice). In the three examined
(`cd_img_mix`, `cf_dotdir`, `cd_media`) ours prints more progress redraws than the original, the
archive being identical; why a run gets them has not been traced (see
[Console Parity](Console-Parity#every-compressor-and-s-and-w32c-to-2026-09-23)).

No test had written an archive in which a file spans more than one block and another file follows;
the oracle's multi-file inputs are small. That shape is where `-co`/`-cO`/`-cc` went wrong (v0.15.2-pre
to v0.16.0-pre; see Containers below).
`tests/encode/multifile_sizes.sh` (e7c8973) writes five multi-file shapes of real size, from generated
data, with all eight codecs: our `-t1` archive against the original's byte for byte, the original
reading ours, and the original reading ours written at the default thread count. 40/40 on 2026-09-23;
4/40 were unreadable on v0.16.0-pre, the 18-file `-co` tree among them.

On real files (– means not measured in that run):

| input | `-cn` | `-cf` | `-cF` | `-cd` | `-cD` | `-co` | `-cO` | `-cc` | measured |
|---|---|---|---|---|---|---|---|---|---|
| 45 BMP/TGA/TIFF/PNM images | 45 | 45 | 45 | 45 | 45 | 44 | 43 | 45 | 2026-09-22; `-cn`/`-cF`/`-cD` at v0.16.0-pre |
| 127 mixed real files | – | – | – | – | – | 126 | 126 | 126 | 2026-09-23 (`-co` 125 on 2026-09-22: `PowerPacker.pp` needed the stored LZ form) |
| 294 corpus files, `-m4m` | – | – | – | – | – | 292 | 292 | 294 | v0.15.2-pre, 2026-09-15 |
| 45 groups of four consecutive corpus files | 45 | 45 | 45 | 44 | 44 | 45 | 44 | 45 | v0.15.1-pre (lzpf, lzhd); v0.15.2-pre (optimum, cm) |
| 16 MB fixture of 60 real files | same | same | same | same | same | last block differs | last block differs | same | 2026-09-22 |

The 294-file run declined nothing. The ORIGINAL binary extracts every archive written for the image and
mixed corpora back to the source bytes; the one exception is a file whose name contains `[1]`, which
the original cannot extract from its own archive either, because it reads the brackets as a glob
character class.

Earlier real-file results, each measured on the release named: under `-cd`, `-cf` and `-cF`, 54 audio
files, 64 mixed-type files and 24 images byte-identical (v0.10.0-pre); under `-cD`, 29 + 64 mixed-type
files, 24 images and 14 + 40 audio files (v0.11.0-pre).

Budgets and platforms: `-m` is honoured since v0.11.0-pre, 100 archives across five codecs and twenty
budgets identical then; the `-co` window and block rules match the original on all 552 points of a
12-input by 46-budget grid (v0.14.0-pre); the `-cc` sizing matches on 91 of 91 points of a 7 x 13 grid
(v0.15.0-pre); at 16, 64 and 256 MB, 3 codecs x 5 files are 45/45 (v0.15.0-pre). The 32-bit encoder
writes the same archives as the 64-bit one (v0.13.0-pre; again on the 294 corpus files in three codecs at
v0.15.0-pre). On Windows, 7 files x 3 codecs x 2 binaries
against the original's own Windows build are 21/21 on each binary (v0.15.0-pre, v0.15.1-pre).

## Shared models, filters and passes

| component | decode | encode |
|---|---|---|
| BWT (`decr_param` 0) | native: inverse transform, the 256-bucket entropy layer, the stored form (`param6 == 0`), params 14/15 | rotation sort by SA-IS over the block written twice (b731ff7), prefix doubling kept for periodic and small blocks; the bucket coder, capacity `block_size*5 + 0x100487` (v0.16.0-pre); stored BWT blocks; param14 (v0.13.0-pre); param15 (`-co` corpus 287/289 when written, 2026-09-11). The rank walk departs from the original on purpose (quirk 70, below) |
| audio model (`decr_param` 2) | native in `-cd`, `-cD`, `-co`, `-cO`, `-cc`, one predictor per decode with the original's reset rule; lzpf's own prefilter (mono and stereo) in `-cf`/`-cF` | lzpf and lzhd: the lzpf audio encoder (v0.10.0-pre). Optimum/CM family: since v0.16.0-pre, both bit-count coder classes byte-identical to the original on every block measured (d0f5a34) |
| image model (`decr_param` 3; BMP, PGM, PPM, TGA, TIFF) | native in all seven codecs that can emit it, with each family's reset rule (v0.10.0-pre); built on its first block since ce56cdb | one encoder with a per-family profile: lzpf (v0.10.0-pre), lzhd, and the optimum/CM family since v0.16.0-pre. It writes predictor mode 2 |
| text transforms | native: CRLF (tt `0x01`), insert-LF (`0x02`), HTML (`0x04`), dictionary (`0x08`), number (`0x10`), escape/line run-length (`0x20`), chess/PGN (`0x40`) | the `-cd` pipeline with its detectors (v0.10.0-pre); the `-co`/`-cO`/`-cc` detector and transforms, policy in [docs/CO_TEXT_TRANSFORM.md](https://github.com/YadeWira/nanozip-re/blob/main/docs/CO_TEXT_TRANSFORM.md); text-transform oracle inputs 12/12 and XML/HTML/SVG files 47/47 (v0.13.0-pre, `-m4m`) |
| exe filter | native: the lzpf/lzhd chunk filter, and `dece` with its run state persisting across consecutive filtered blocks; run base masked to 23 bits (v0.13.0-pre) | the lzpf/lzhd filter (v0.10.0-pre); `dece` with its four repeat-target caches and run state (v0.13.0-pre; executables and DLLs 58/62 at `-m4m` then) |
| param1, param2 | native | param1, the delta filter, and param2, the u32 run collapse (v0.13.0-pre). param1's probes before the block see zeros here where the original sees the previous block's bytes (quirk 75) |
| block driver and segmenter (optimum/CM) | – | the order-1 entropy cut (v0.13.0-pre); the 1 MB staging driver FUN_0808d0b0 (v0.15.2-pre), before which each 1 MB piece was cut on its own |
| optimal parsers (`-co`, `-cO`) | – | `-co`: the original's decisions on every fixture from 300 to 32 700 bytes and on a 388 793-byte source file, 54 072 decisions (v0.12.0-pre). `-cO`: 110 of 111 blocks parsed to the original's decision list (v0.15.0-pre). The match finder's tree is sized from the real block since e250b2c (2026-09-21); it had been half size |
| CM coder | native | the decode loop with the range decoder replaced by a range coder; 513 blocks of 294 archives re-code to the original's payload (v0.15.0-pre) |

## Containers, commands and console

**Decode.** Single-stream, multi-block, and parallel (`-pN`) containers in both the single- and
multi-file layouts, decoded with one thread per worker stream. Self-extracting `.exe` archives are read
like the `.nz` inside them. Entries over 4 GB: all eight codecs pass `t` and extract byte-identically on a
4.5 GB entry, including a reporter's real 4.6 GB `-cO` archive (v0.14.0-pre); a 32-bit build decodes that
archive, 4 823 005 184 bytes, checksum verified (v0.14.2-pre).

**Metadata records of a multi-block archive** (efb84ac, v0.17.0-pre). With `-t1` a file of about a
megabyte or more gets a block of its own, and each block carries its own table and attribute records.
A block whose files are all 0600 omits its type-4 permission record, the whole-archive rule applied
block by block. The records are read as one run per stream first, which is how every layout that
parsed before is read, parallel containers included. Only when that reading is not consistent is each
permission record placed in the block of the last table before it, and the blocks without one given
0600. Before efb84ac such an intact archive was refused (`-cf`: "Archive corrupted") or had every file
extracted with mode 0664 and a date in 1997 (`-cd`, `-cc`); that had been so since the multi-block
layout existed. The original's `l` does not do this alignment: it lists every block after an omitted
record with the next block's modes, while its `x` writes the right ones. That is reproduced for `l`
only ([quirk 76](https://github.com/YadeWira/nanozip-re/blob/main/docs/ORIGINAL_QUIRKS.md)).
`tests/parity/multiblock_attrs.sh`: 105/105 archives with files and listing identical to the original,
against 69/105 before.

**Extraction.** Every `-co`/`-cO`/`-cc` single container, every parallel container and, since 5be60d5,
the `-cf`/`-cF` single containers that meet the conditions listed in [Architecture](Architecture) are
written through the streaming sink; the rest through the buffered extractor. Fixed against the
original in v0.17.0-pre:

- Every output file stayed open until the end, so an extraction of more than about 1024 files on Linux
  (the usual descriptor limit) or about 2048 on Windows wrote the first ones and printed `Cannot write`
  for the rest: 253 of 2000 under a 256-descriptor limit, 2045 of 3000 on Windows 10. Each file is now
  closed once complete; all 2000 and all 3000 come out (dc9b912).
- Files were created in the wrong order, and an empty entry last: its truncation could wipe a same-named
  file already written. `x -forceout` of a `-co` archive left a 0-byte file where the original leaves
  the last entry's 2 000 000 bytes. Files are now created and written in entry order (dc9b912).
- An empty entry's damaged checksum is reported in `x` and not in `t`, as in the original; a full disk
  prints `Out of disk space!` once and extraction goes on with the other files, where it used to be
  silent (dc9b912).
- A file filter decides what is written, not what is checked: with the middle entry's stored checksum
  damaged, `x archive.nz a.txt` writes `a.txt` alone and still prints the other entry's mismatch line,
  as the original does (d65471b).

`tests/parity/sink_files.sh`, 28 cases over `-cf`/`-co`/`-cc`/`-cd`, single and `-p4`: 28/28, against
6/28 on the binary before dc9b912. `tests/parity/filter_checksum.sh`: 8/8, against 4/8 before d65471b,
exactly the four where the damaged entry is filtered out. Still different:
`-forceout` over a parallel container, where the original's own result changes from run to run (the
last worker to finish wins).

On damaged archives, measured 2026-09-23: the 48-variant suite (`tests/parity/corrupt_compare_all.sh`)
leaves the same files as the original in 47/48, with identical report lines in `x` 34/48, `l` 47/48 and
`t` 34/48, and gives identical output before and after the commits above. The damaged parallel-container
suite (`corrupt_compare_parallel.sh`) was run correctly on 2026-09-23, after 317d423 fixed its default
fixture names (given a tag with no fixture it had compared two empty trees): five `-p4` fixtures x seven
damages, 34/35 write the original's files, reports identical across v0.16.0-pre, v0.17.0-pre and
v0.17.1-pre. v0.14.0-pre's 35/35 was measured at the old default tags, two of which named no fixture,
so 14 of its 35 cases compared two empty trees. The last run in which every tag named a real fixture, before 2026-09-23, was on
2026-09-04: 104/112 identical trees on the release package's `pf_*`/`pmf_*`. Detail in
[Console Parity](Console-Parity).

**Encode.** The container writer reproduces the tables, the metadata records, every checksum kind and
the `-pN -t1` worker splits with slices (the oracle above, for `-cn`/`-cf`/`-cF`; for `-co`/`-cO`/`-cc`
only since v0.17.1-pre, 10d902c and 1b1e8d4: `a -t1 -p3` and `-p16` byte-identical on the test's inputs,
`tests/encode/parallel_readback.sh` 16/16 against 6/16 on v0.17.0-pre, whose last-worker header made
every such archive unreadable). Since v0.17.1-pre it also follows the original's automatic split from
8 MB: outside the media rule `-cf`/`-cF`/`-co`/plain `-cd`/`-cD` get one worker per thread and
`-cn`/`-cO`/`-cc` and the `-cdp`/`-cdP`/`-cDp`/`-cDP` variants keep one; when 90 % or more of the bytes
are media files and no other file is over a tenth of the total, every method, the store included, gets
min(files, threads) (before, every compressing codec split and the store never did). Fixed against the
original since v0.14.0-pre:
non-ASCII names on Windows go through the active code page both ways (v0.14.1-pre, v0.15.1-pre); on
Windows, a backslash path argument is accepted and stored with `/` (v0.15.0-pre); an absolute path is stored
without its leading `/` (v0.16.0-pre); `[...]` in a name argument is a character class for `a`, `x` and
`-x` (bb7e6b1, 2026-09-21). Windows archives store attributes instead of modes, as the Windows original
does ([quirk 48](https://github.com/YadeWira/nanozip-re/blob/main/docs/ORIGINAL_QUIRKS.md)).
Fixed in v0.17.1-pre, each measured against the original: `-cd` of 132 087 808 bytes (126 MB - 32 KB)
or more in one stream, where the window reaches 128 MB and the original's match finder gets a second
table, is byte-identical, memory line included, up to 328 MB tried (8062e8d;
`tests/encode/large_window.sh` 2/2, v0.17.0-pre 1/2); `-co`/`-cO` of 1 to 7 bytes, which declined, are
byte-identical (0ffaa7e); and the `-cf`/`-cF` compressor, which read two or three bytes in front of its
window after a wrap, has a zeroed pad there as the decoder does, output unchanged (6833ae8).

**`-cf`/`-cF` windows that wrap twice** (v0.17.5-pre). The decoder zeroed the ring's tail (from the cursor to
32 KB past the capacity) on every wrap; the original zeroes them on the first wrap after the reset only (`FUN_080b6bb0`,
flag `+0x1005c`), so from the second lap a match can point into the previous lap's bytes, and the port
read zeros there. The compressor already had the rule, so the archives were right and only reading them
was wrong. It shows on small windows: a small `-m`, `-cF` (whose window is the budget minus 64 MB, 64 KB
under `-m64m`), and many worker streams, which divide the budget. Of 30 archives the original made from
127 real files (`-cf`/`-cF` × `-m1m` to `-m256m` × one stream, `-p2`, `-p8`; windows from 64 KB to the whole 13 MB input, so most of
them wrap several times), v0.17.4-pre read 15
correctly and the fix reads 30 (`tests/lzpf_ring_laps.sh`); every release measured back to v0.14.2-pre
had it. v0.17.4-pre's self-check turned it into refusals: `a -cF -r` of a folder of many files at the
default thread count where `Threads:` says 16, and `a -cf -m1m -p2`, printed `Self-check failed` over archives
that were correct.

**Multi-file `-co`/`-cO`/`-cc`** (e7c8973, v0.17.0-pre). The optimum and CM writers hold the metadata a
read produces until the next block is written. After a block that ended in the middle of a file, the
empty pending range was left at `[0,0)` instead of its sentinel, so the next table re-announced every
entry from the first: the file spanning the two blocks was listed a second time and its checksum
written twice. Neither the original nor this port can read such an archive ("Archive corrupted.
Unexpected end of file."). `a -co -t1` of two 3 MB files is enough, at every thread count, and `-co` is
the default compressor. Multi-file archives written by v0.15.2-pre, v0.15.3-pre and v0.16.0-pre with
those three methods can be affected; single-file archives and `-cn`/`-cf`/`-cF`/`-cd`/`-cD` are not.
`nz-re t archive.nz` tells whether one is. Their data blocks are intact and only the file table repeats
an entry, so a salvage is possible in principle; no release attempts it (v0.17.1-pre included).

A second defect, fixed in v0.17.1-pre (10d902c), reaches single-file archives too. Up to v0.17.0-pre,
every `-co`/`-cO` (from v0.15.1-pre) or `-cc` (from v0.15.0-pre) archive written as a parallel
container had the last worker's header one byte short (two for `-cc`). That covers an `a` of 8 MB or
more without `-t1` on a machine with more than one thread, where the work is split into worker
streams, and an `a -pN` with N of 2 or more at any size and any `-t` (measured 2026-09-23: v0.17.0-pre
`a -co -t1 -p3` of a 360 KB file, then `t`, gives code 100). The original prints
`Internal error: 99723465!` and on Windows then hangs (quirk 77); this port reports code 100, and
v0.17.1-pre cannot read these archives either. `-cn`/`-cf`/`-cF`/`-cd`/`-cD` are not affected.

**Commands.** `a`, `s`, `l`, `t`, `x`, `w32c`, `info`. `s` runs the whole encoder into a sink that counts
and discards; `w32c` writes `nz_w32c.sfx`, read from the executable's directory, followed by the archive
`a` would write, byte-identical to the original (fb4f455, 2026-09-13). With no file arguments `w32c`
archives the current directory, as `a` does (quirk 24); before 7aad106 (v0.17.1-pre) it printed
`Nothing to do (no files found)`.

**Console.** Decode is byte-identical to the original apart from the timing-dependent items listed in
[Console Parity](Console-Parity); the footer's `IO-out` clause is printed when writing took a measurable
millisecond (af626f8). The banner's `#<n>` counts physical cores (v0.15.3-pre); on the 32-bit Windows
build its memory figures saturate at 4096 as the original's do (quirk 74). The consoles of `a` and `s`
are identical to the original at four budgets in three codecs (v0.15.0-pre); the `IO-buffers:` figures
follow the original's, keyed on the codec and the command (fb4f455). In the 35-case CLI matrix only
`argv[0]` in the usage line and one progress interleaving differ (v0.15.1-pre).

## Where the encoder's output still differs

Every archive in this list reads back to the source bytes, in the original and in this port.

| input | methods | cause | measured |
|---|---|---|---|
| `i19_lighthouse_rgb48.ppm` | `-co`, `-cO` | quirk 72. The block boundaries match (623 569 / 648 348 / 772 404 / 315 084 bytes); param14's output is 114 bytes longer, first differing at record 26 of about 2930 | 2026-09-21 |
| `150_menu.tbk_` (513 KB), `-m4m` | `-co`, `-cO` | quirk 72. The scratch arena's state before the first match-finder call differs: 257 574 non-zero words in the original, 50 950 here. `-co`: 104 781 bytes in the original, 104 746 here; identical from `-m32m` up | 2026-09-17 |
| 16 MB fixture of 60 real files | `-co`, `-cO` | quirk 72, last block only: same boundaries, same BWT; param14's output differs. Before 8495a53, param14 wrote 36 740 + 765 bytes in the original and 36 738 + 764 here; the post-fix sizes were not recorded | 2026-09-22 |
| `i36_fax2d.tif` | `-cO` | match-finder candidate list. At ring position 31 817 the original's finder returns 5 candidates and ours 12: the same five plus seven whose sources point into the BWT block between two LZ blocks. Which feed puts them in our index is open | 2026-09-22 |
| `081_AWSOFTWA.PLA_`, 294-file corpus | `-co`, `-cO` | param1's front probes read zeros here and the previous block's bytes in the original (quirk 75) | 2026-09-13 |

The 2026-09-22 mixed-corpus run does not name the files behind its misses. The `-co` and `-cO` archives
of the 128 MB speed fixture (`perfenc/mixto128.bin`, 579 real corpus files, `-t1`, v0.17.0-pre,
2026-09-23) differ from the original's too; the cause has not been traced, and that run extracted only
the original's archives, so whether ours read back was not checked.

**Quirk 72.** The original carves param14's hash tables out of the tail of the block buffer and each
pass starts on what the previous pass left there. Reproducing that means reproducing the encoder's whole
allocation choreography, and partial emulation does not converge: injecting either side's arena into
the other gives 105 446 bytes on `150_menu.tbk_`, against the original's 104 781. The opt-in lend
(`NZOPT_P14_ARENA=1`) cost two corpus files, 292 -> 290, on 2026-09-15. It is left unreproduced on purpose.

Inside it, one defect was ours (8495a53, 2026-09-22): param14's private tables started zeroed, which
made every empty bucket an endless chain of phantom candidates at position 0. Their head table now
starts at `~0` (the chain stays zeroed, which is harmless once no head points into it), and the
probe-budget trajectory matches the original's for 2153 consecutive evaluations instead of 2.
Corpus-neutral: images 44/43/45 under `-co`/`-cO`/`-cc`, mixed files 125/126/126, oracle 135/135.

**The stored form of an LZ block** (`-co` family). Written since v0.17.3-pre (177b47a); up to
v0.17.2-pre `-co` declined the inputs that need it (a 12 MB folder of 21 corpus files, an 8 MB slice of
real data, `PowerPacker.pp`) with `This compressor cannot yet write this input`. When the engine's
encode gives nothing back, the block driver `FUN_0808da10` writes the LZ input raw and calls the
engine's vtable +0x1c, `FUN_08073be0` (`-cO`: `FUN_080885a0`): a cold start of the model and nothing
else. The folder (`a -co -t1 -m4m`) is now written and read back by the original. It comes out 21 bytes
shorter than the original's (5 with `-cO`, which stores no block there), the difference starting in one
later BWT block's param14 output, 191 665 bytes here against 191 678 (quirk 72, above); `PowerPacker.pp` and a two-file fixture (`tests/encode/stored_lz_block.sh`) are
byte-identical. The same work fixed the decoder: up to v0.17.2-pre it put a stored block into the ring
through the window feed, not the engine's 32 KB-chunk store, and failed (`Error decoding (code 100)`) on
an original archive where the two leave the ring in different places and an LZ block follows
(`co_stlz2` in the release package; see
[Format notes](Format-Notes-for-Encode#a-stored-lz-block-cold-starts-the--co-co-model-measured-2026-09-04)).

## Absent on purpose

- **The original's layout above one thread.** With more than one thread the original's own archives
  differ from run to run (quirk 58), so this port writes one stream the `-t1` way below 8 MB of input,
  whatever the thread count; from 8 MB it splits into worker streams by the original's rule (since
  v0.17.1-pre, 10d902c: `-cf`, `-cF`, `-co` and plain `-cd`/`-cD` get one worker per thread; `-cn`,
  `-cO`, `-cc` and `-cdp`/`-cdP`/`-cDp`/`-cDP` keep one, unless the input is mostly media files, which
  gives min(files, threads) for every method, the store included), and inside each stream it groups the
  files the `-t1` way. Byte comparisons fix the thread count and the oracle runs the original under
  `-t1`. The original's multi-threaded bucket layout was listed as not written at v0.13.0-pre, and no
  later release note announces it. Up to v0.17.4-pre the streams were also compressed one after another
  (`-t` above 1 compressed single-threaded); since v0.17.5-pre they run at the same time, one thread
  each, and the archive is still the `-t1 -pN` one byte for byte (`tests/encode/parallel_determinism.sh`,
  [Performance](Performance#several-threads-compression-128-mb-2026-09-25)).
- **The banner's MHz field.** It is a measured figure, not a clock (v0.15.3-pre), and a
  non-deterministic one in the original's 32-bit Windows binary; deliberately not reproduced
  (2026-09-22).

## Read-back checks (not in the original)

A block the `-co`/`-cO` writer cannot prove readable is declined rather than written: an LZ payload is
decoded back through a second engine in the decoder's role, a BWT payload through the bucket decoder
(v0.13.0-pre). A block that fails prints `This compressor cannot yet write this input; no archive was
created.` and leaves no partial archive. That proves only that this port reads the block back. Whether
the original does is checked separately, by extracting every written archive with the original (see
Method notes). The `-cc` writer, the lzpf/lzhd writers and the image/audio blocks are not read back
block by block. The original does no such check; it costs about 10% of a `-co` image encode.

Since v0.17.4-pre (4d91f4a) `a` and `w32c` (not `s`, which writes nothing) also decode the WHOLE archive
they have just written, in-process, once it is closed and before it is kept -- a replacement is written
beside the old archive and renamed over it only after the check passes -- and compare every entry with
what was read from disk: the same names, the same sizes, the same CRC-64 of the content. That covers the
container, which the per-block read-back of `-co`/`-cO` never saw, and for the other six methods it is
the first read-back of any kind. The reference is a CRC-64 taken while the input was read, not the
archive's own checksums, which come from the same read and are absent under `-hn`. On a failure the
file is deleted, so no archive is left (an archive being replaced stays as it was). When there is not
enough memory to read it back (a 32-bit build's address space, for example), the archive is kept
unchecked and a `Note: the archive was not checked (...)` line follows the footer. It costs a decode: on
12 MB of real files at `-t1`, `-cn` +14 %, `-cf` +59 %, `-cF` +100 %, `-cd` +34 %, `-cD` +17 %, `-co`
+17 %, `-cO` +21 %, `-cc` +92 %. `NZ_NO_SELFCHECK=1` skips it.

## Speed and memory

Single-threaded (`-t1`), on 128 MB of 579 distinct real corpus files at v0.17.0-pre (2026-09-23), before
the whole-archive self-check existed (with it on, as by default since v0.17.4-pre, add its cost above;
`NZ_NO_SELFCHECK=1` gives the like-for-like figure), the
port takes 1.29x (`-cc`) to 1.85x (`-co`) the original's time to compress and 0.99x (`-cF`) to 1.59x
(`-cd`) to decompress: slower on every method compressing; decompressing, level on `-cn` (1.02x) and
`-cF` and slower on the rest. On a 16 MB fixture of 60 files, measured 2026-09-22 before 8495a53 and
every commit after it, the ranges were 1.17x to 1.92x and 1.02x to 1.55x. Decode memory on 128 MB of distinct real files, one thread: `-cd` 359 MB and `-cD` 352 MB
against the original's 109 MB each (measured with 97220ed, 2026-09-22; the Performance table gives
them at ce56cdb); `-cf` 179 MB against 133 MB and `-cF` 239 MB against 195 MB (5be60d5, 2026-09-23).
`-cf`/`-cF` needed 433 and 492 MB before their single containers streamed to disk (5be60d5); the rest
of their gap is the flat mapping of the archive. Tables and conditions: [Performance](Performance).

## Taken on faith

Ported and consistent with everything measured, but never exercised by an archive the original
produced. When this list was written each was a candidate for the encode phase, where the compressor's
decompile would say whether it can be emitted at all. The encoder now exists, but none of the items
below has been re-examined against it except where noted.

- `0xd` and `0xe` chunk nibbles, and image-predictor modes other than 2: reachable in the decoder,
  never observed in any sweep (the 3037-file sweep is 24 272 decodes). The image blocks the encoder
  writes use mode 2 (9c21703).
- The `-cD` stored-chunk model reset is scoped by measured behaviour, not by the decompile.
- `FUN_0809bdc0`'s initial table is a rule *derived from the state its builder leaves*: it reproduces
  the binary's tables for selectors 0, 1 and 31 and for every archive tried, but it was not read out
  of the builder's code. Its encoding direction (d0f5a34, 2026-09-17) is byte-identical to the
  original on every block measured, which is consistent with the rule and is still not a reading of
  the builder.
- A mid-stream checksum record is handled in the CM path only, and only for single-entry archives.
- The four legacy lzpf dictionary-capacity candidates are dead weight as far as anything measured
  goes: the `lzpf_cap` construct reports candidate 0 -- the value derived from the codec record --
  on all 71 archives of the verification package (2026-09-04). The streaming path of 5be60d5 decodes
  candidate 0 only: 31 of 31 adoptions on intact archives were candidate 0,
  and on the 12 damaged `-cf`/`-cF` cases of the corruption suite candidate 0 completed or failed at
  the same byte as the rest. The buffered path still tries the others.

## Corners the encoder cannot reach

Settled with evidence rather than left open (details in the quirks catalogue):

- Text-transform bit `0x80` in the CM family: it means "apply param14", which that block header has
  its own flag for; over 9 255 CM blocks the bit never appeared while the flag was set 1 272 times.
- Text-transform bits `0x10` and `0x02` in `-cd`: both read an arithmetic side stream that a `-cd`
  chunk header has no field for, and the original itself declines `0x10` when that side object is
  null.
- The BWT's saturated rank prefix (31 bits) would need a single bucket above a gigabyte; on a 221 MB
  text input at `-m256m` and at `-m2g` the biggest bucket is 440 054 bytes.

## Documented departures

Decode: three, deliberate and permanent. Since 5e02d8f (v0.17.4-pre) they are the three exceptions to
the maintainer's rule (2026-09-24) that every defect of the original is reproduced, and the catalogue
says so in their rows: a hostile path is not written outside the extraction directory (quirk 29), an
archive of only empty files does not segfault (28), and a closed stdin does not spin the overwrite
prompt forever (3).

Encode: two deliberate ones. Since v0.17.2-pre (a666867) `a` over an existing archive asks the
original's `Overwrite <archive> (Yes/No/Always)?`, byte-identical through a pty
(`tests/parity/pty_prompt_add.py` 11/12: end of input counts as No, where the original asks forever);
since v0.17.1-pre (0166073) it writes the new archive beside the old one and renames it over it once
complete, so a decline leaves the old archive as it was. The BWT bucket coder's rank walk is not reproduced,
deliberately (quirk 70): the original's encoder and decoder walk to different ranks, and reproducing the encoder's walk faithfully
produces streams the original's own decoder cannot read, so this port codes the rank the decoder will
pick. And the scratch-memory reuse of quirk 72 is not reproduced (above).

Also not reproduced, as the catalogue records: the original's crashes on damaged input (27) and its
silent success when a truncation lands on a whole codec unit (50); on the encode side, param1's front
probes see zeros instead of the previous block's bytes (75). The run-to-run variation of the original's
own report is not reproduced either: on three truncated `-cd` archives it prints `Error decoding (code
4096)` on one run and `Internal error: 22563525!` on another (quirk 39 records the id). This port's output is identical run to
run in all 152 cuts of the truncation sweep (`tests/parity/truncation_sweep.sh`), and its report line
is the original's in 105 of them in the v0.17.0-pre release run and 104 in the v0.17.1-pre one (2026-09-23).

Also not reproduced (verdicts set in 317d423, 2026-09-23): a parallel container whose worker codec
record is one byte short (quirk 77; this is what this port's `a` wrote for `-co`/`-cO`/`-cc` parallel
containers, from 8 MB with threads or with any `-pN` above 1, `-cc` from v0.15.0-pre and `-co`/`-cO`
from v0.15.1-pre, to v0.17.0-pre; see
Containers above). There the original prints `Internal error: 99723465!` and, on Windows 10, then
hangs; this port reports `Archive corrupted. Error decoding (code 100)` and does not hang. Also
param14's uncleared hash table (67): here it starts empty, which is harmless either way (seeding it
from the original's dump changes nothing). Two more rows depart, besides quirk 3 (above). A truncated
`-cn` archive stops at `Data corrupted while reading headers!` where the original writes every file at
full size with garbage (26). A filename table cut mid-record keeps only the complete entries (47,
partly reproduced). Every other row follows the original, defects included, until the community
decides otherwise.

Catalogue housekeeping, as of 0728ff3 (v0.17.1-pre, 77 rows; quirk 76 added in efb84ac, quirk 77 in
317d423): the original's `[...]` filename glob, reproduced since bb7e6b1, has no row yet. One verdict
cell predates a later commit: 16 (the `IO-out` clause is printed on decode since af626f8). 317d423
rewrote the verdicts of 3, 24, 37 and 67: 24 and 37 are measured and reproduced; 67 is not reproduced,
because the port's table starts empty; 3 recorded that `a` over an existing archive did not ask; since v0.17.2-pre it asks (1cf95a1 rewrote 1, 3 and 39).

## Method notes worth keeping

- **A test harness that configures away the default path is not testing the product.** Every suite
  used to set `NZ_NO_BRIDGE=1`, which is the honest way to measure *native* decode and also not how
  anybody runs a downloaded binary. That gap hid a bug that inverted the point of the project: the CM
  path cross-checked its output against a bridge decode whenever the bridge was *enabled by
  configuration*, and when the check could not run -- no legacy binary anywhere, the normal case for
  a user -- it left the result unverified and declined. Every `-cc` archive failed by default while
  every suite reported green. Found by running the published binary under `env -i` from a directory
  with no `nz` near it.
- **A file failing in many codecs means a shared code path, not inherent difficulty.** The four
  files that failed across `-cf`, `-cF`, `-cd` and `-cD` were one defect each time.
- **An accumulating off-by-N in a stateful index looks like several bugs.** Byte-exact then
  diverging, onset content-dependent, a mixture of wrong bytes and short output: that is one
  accumulating error, not a family.
- **Shared state the original advances across blocks** bit this port four times (the CM's stored
  bytes, the audio reset rule, `FeedWindow`, the `dece` run state). Check it proactively.
- **The per-stage check bytes are a debugger.** When a block fails, they say which stage first
  disagreed; dump that stage's buffers and search the window for the bytes the original produced.
  That is how param15's ring offsets were found.
- **Our own decoder agreeing is not proof.** The encoder's proof-by-decoding runs this port's decoder,
  which shares the encoder's reading of the format. Two audio-writer defects found before v0.16.0-pre
  made archives the original decoded to wrong bytes. Extracting every written archive with the
  original is the check that catches that class.
- **Diff the whole event stream, not the result.** The half-sized finder tree (e250b2c) was found by
  diffing every relaxation of the parser: 1368 events in the original, 1378 here, identical for 452,
  then split on an 11-byte candidate this port did not have.
- **A zero in a table is a value, not an absence.** Zeroed param14 tables read as a chain of real
  candidates at position 0 (8495a53).
- **A suite that runs in a comfortable environment does not test the file layer.** No suite ran with a
  normal descriptor limit, a name collision, a damaged empty entry or a full disk, so four defects of
  the extraction sink were invisible until `tests/parity/sink_files.sh` built those cases (dc9b912).
- **A per-block check cannot see the container.** The `-co` writer proves each LZ and BWT block
  readable before committing it, and the archive around those blocks was still unreadable: its file
  table repeated an entry. A test that writes several files of real size and has the original read the
  result is what caught it (e7c8973).
- **Size the fixture for what is being timed.** On a 3 MB file `-cf` and `-cd` finish in a tenth of a
  second or less and the figure measures process start-up; a 16 MB decode takes about 0.2 s with about 10% run-to-run
  noise. Decode timings now use 128 MB of distinct files.
