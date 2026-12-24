# Architecture

Moved here from the README (2026-09-03). Updated 2026-09-22 to the tree at commit ce56cdb: the encoder
files added since 2026-09-03 are in, the program's new name (`nz-re`, since v0.13.0-pre) is in, and the
removed `nz_lzhd` sources are out. Updated 2026-09-23 to 0728ff3 (v0.17.1-pre): no source file was added
or removed since ce56cdb; v0.17.1-pre changed the automatic split rule, the last worker's header and the
way `a` replaces an existing archive (it writes beside it and renames) in `sfx_archive.cpp`, and added
`tests/encode/parallel_readback.sh` and `tests/encode/large_window.sh`; the extraction sink (in
`sfx_archive.cpp` since fc37542, 2026-09-04), its v0.17.0-pre fixes and the four test suites added in
v0.17.0-pre are described below.

One program target, `nz-re`, built into `bin/` (`CMAKE_RUNTIME_OUTPUT_DIRECTORY`), next to the unit-test
targets built from `tests/test_*.cpp`. A second program target, `nz-re-sfx`, compiled the same sources into
a binary nothing used; it was dropped in 72318be (2026-09-21). Self-extractor support lives in the archive
writer and its stub, so dropping the target changed nothing.

```
nz-re
├── main.cpp                    — entry point: banner, CLI, exit status (0 as in the original, 255
│                                 after "Internal error" as the original; 2 for damaged content under
│                                 NZ_SAFE or NZ_STRICT_EXIT, which also gives its own codes for usage
│                                 errors)
├── sfx_cli.cpp                 — CLI parsing (a/s/l/t/x/w32c/info and the switches)
├── sfx_archive.cpp             — the archive layer, both directions: container reader and writer, the
│                                 decode dispatcher, extraction and its streaming sink (psink), the
│                                 file scan and sort, the block
│                                 analysis of the optimum/CM family (FUN_0808da10) and its -co/-cO/-cc
│                                 segment writers, `s` and `w32c`
│
│   lzpf (-cf / -cF)
├── lzpf_arith.cpp              — decoder: bit reader, Huffman, LZ77 variants A/B, LPC predictors
├── nz_lzpf_encoder.cpp         — encoder: block driver, LZ parser, block header, Huffman side stream   [new]
├── nz_lzpf_audio_enc.cpp       — encoder: audio probe (RIFF/AIFF), prefilter-vs-LZ decision,
│                                 prefilter block encoder; -cd/-cD use it too                           [new]
├── nz_lzpf_image_enc.cpp       — encoder: image detector (BMP/PGM/PPM/TGA/TIFF) and image block
│                                 encoder; lzhd and the optimum/CM family use it with their own profile [new]
│
│   lzhd / lzhds (-cd / -cD)
├── nz_cd_tokens.cpp            — decoder: token LZ, block RLE, exe and text-pipeline chunks, the ring
├── nz_lzhds.cpp                — decoder: the -cD literal model (per-context MTF ranks, order-N predictor)
├── nz_cd_texttransform_dict.cpp — decoder: the -cd word-dictionary transform (text-pipeline bit 0x8)
├── nz_lzhd_encoder.cpp         — encoder: -cd LZ object, window, match finder, chunk encoder and writer [new]
├── nz_lzhds_encoder.cpp        — encoder: -cD match finder (four rep offsets, rolling hash, adaptive
│                                 hash chains) and literal coder                                        [new]
├── nz_lzhd_parallel.cpp        — encoder: -cdp/-cdP/-cDp/-cDP, partitioned match finders, the lazy and
│                                 priced parsers, and the threads that run them                       [new]
├── nz_lzhd_text.cpp            — encoder: the -cd text detectors and transforms (CRLF, dictionary,
│                                 chess, line-RLE); the -co family calls the same transforms and
│                                 shares two of the detectors                                          [new]
│
│   optimum1 / optimum2 (-co / -cO)
├── nz_optimum_lz.cpp           — -co LZ/CM engine; one block loop that decodes or encodes
├── nz_optimum_lz_tables.cpp    — -co cold-state object and constant tables
├── nz_optimum2_lz.cpp          — -cO LZ/CM engine, same block-loop template
├── nz_optimum2_lz_tables.cpp   — -cO cold-state object (RLE-compressed) and constant tables
├── nz_optimum_lz_parser.cpp    — encoder: the -co optimal parser (FUN_0806f8e0) and bt4 finder        [new]
├── nz_optimum2_lz_parser.cpp   — encoder: the -cO optimal parser (FUN_08083e90)                       [new]
├── nz_optimum_seg.cpp          — encoder: the -co/-cO/-cc block segmenter: the 1 MB staging driver
│                                 FUN_0808d0b0 (CoBlockFeeder) and the order-1 entropy cut FUN_0808c740 [new]
├── nz_optimum_text.cpp         — encoder: text detector of -co/-cO/-cc (FUN_08054b50, eight predicates) [new]
├── nz_optimum_param1.cpp       — encoder: param1, the delta filter (FUN_0806e7a0)                     [new]
│
│   cm (-cc)
├── nz_cm.cpp                   — CM engine (context mixer, range coder, tables); NzCmEncode runs the
│                                 same model the other way
├── linux32_cm_map.cpp          — cm/optimum family vtable map (linux32 ELF addresses)
│
│   block models and post-filters, shared by several codecs
├── nz_bwt.cpp                  — BWT: inverse transform and bucket decoder; rotation sort, bucket
│                                 coder, param14 and param15 encoders
├── nz_audio.cpp                — audio model (decr_param 2) and image model (decr_param 3) decoders;
│                                 the audio encoder of the optimum/CM family; both bit-count coder
│                                 classes in both directions
├── nz_postfilter.cpp           — param2 (u32 run expansion) decoder and encoder; param1 decoder
├── nz_exefilter.cpp            — dece, the x86 CALL/JMP filter, decoder and encoder
├── nz_text_transform.cpp       — text transform decoders: CRLF (tt 0x01), insert-LF (0x02), HTML
│                                 (0x04), dictionary (0x08), escape/run-length (0x20); the insert-LF
│                                 and HTML encoders (the other encoders are in nz_lzhd_text.cpp)
├── nz_texttransform_num.cpp    — the number transform (tt 0x10), both directions
├── nz_tt_chess.cpp             — the chess/PGN transform (tt 0x40)
│
└── include/
    ├── nz_sfx/                 — sfx_archive.hpp, sfx_cli.hpp, linux32_cm_map.hpp
    ├── lzpf_arith.h, nz_audio.h, nz_bwt.h, nz_cd_tokens.h, nz_cd_texttransform_dict.h, nz_cm.h,
    │   nz_exefilter.h, nz_lzhds.h, nz_optimum_lz.h, nz_optimum2_lz.h, nz_optimum*_lz_tables.h,
    │   nz_postfilter.h, nz_text_transform.h, nz_texttransform_num.h, nz_extab.h (dictionary tables)
    ├── nz_lzpf_encoder.h, nz_lzhd_encoder.h, nz_lzhd_text.h                          [new: encoders]
    ├── nz_optimum_param1.h, nz_optimum_seg.h, nz_optimum_text.h                       [new: encoders]
    ├── nz_decode_error.h       — the original's decode error channel (6a94c9a, 2026-09-04)     [new]
    ├── nz_zeroed.h             — zero-filled buffer from calloc that does not touch its pages
    │                             (97220ed, 2026-09-22)                                          [new]
    ├── nz_env.h                — cached getenv for the trace switches
    └── nz_trace.h              — NZ_TRACE_CONSTRUCTS
```

`[new]` marks the 19 files added since 2026-09-03 (commit 3675eea). Removed in the same period:
`nz_lzhd.cpp` and `include/nz_lzhd.h`, a port of the community reference decoder's DecLZ (nzdec_v0
`NZ_LZ.cpp`) that nothing called (5612812, 2026-09-04). The `-cd` decoder is `nz_cd_tokens.cpp`.

Most encoder halves of a shared model live in the decoder's file, next to what they must mirror: the
BWT encoders in `nz_bwt.cpp`, `NzCmEncode` in `nz_cm.cpp`, the optimum/CM family's audio encoder in
`nz_audio.cpp`, the dece encoder in `nz_exefilter.cpp`, the param2 encoder in `nz_postfilter.cpp`, the
number, insert-LF and HTML encoders in the transform files. The `-co` and `-cO` engines go further: one
block-loop template (`RunBlock`) runs over a bit source, so decode reads each bit from the range decoder
and encode codes the bit it is handed.

## The decode path

**One decode layer**: the native C++ reconstruction. A multi-threaded archive (the parallel container the
original writes under `-pN`, or on its own from 8 MB of input with more than one thread: one worker per
thread for `-cf`, `-cF`, `-co` and plain `-cd`/`-cD`, while `-cn`, `-cO`, `-cc` and the
`-cdp`/`-cdP`/`-cDp`/`-cDP` variants keep a single compressor and write no parallel container; when 90%
or more of the input is media files, min(files, threads) workers for every method, the store included)
has its worker streams decoded concurrently, one thread per
stream up to the CPU count (`-t<n>` caps it); the streams are independent by construction and each
writes its own slice of the output, which is checked to tile the file without overlap before any
thread starts. There is no bridge to the original binary of any kind — not for decoding, not for unknown
switches, not for compression.

The `-co`/`-cO`/`-cc` single containers write each block's output as it is produced (v0.14.2-pre). So
do the worker streams of a single-file parallel container under `-cf`/`-cF`, `-cd`/`-cD` and
`-co`/`-cO`. A `-cc` worker stream, and each stream of a multi-file parallel container, is decoded whole
and written when it completes. A `-cd`/`-cD` single container still decodes its whole output into one
window, and the buffered extractor writes it afterwards (since 97220ed the window is handed over by swap,
not copied). The single-container chain of `-cf`/`-cF` did the same until 5be60d5 (v0.17.0-pre): it
decoded its whole output into memory and
wrote it afterwards, 433 MB resident for a 128 MB `-cf` file where the original needs 133 MB. It now
hands each data record to the sink as the record completes (179 MB on the same file). The data record
is the unit the single-container original writes in: with the archive damaged 88% into record 4 of a
chain of 1 MB records, the original writes exactly 4 194 304 bytes. A failed decode drops the record in
flight. The chain takes that path only where the outcome cannot differ from the buffered one: the sink
is up (not `l`, not `NZ_SAFE`), the entries tile the output, every entry that has a checksum is judged on its own
(or there are none), and the output fits `size_t`. It then decodes the dictionary capacity derived from
the codec record only. If no record is handed over, nothing was published or written, and the buffered
decode runs as before, with its fallback capacity candidates.

Every position inside an archive is 64-bit on every build, so a 32-bit build reads an archive over
4 GB (v0.14.2-pre).

A failure is reported through the original's own error channel (`include/nz_decode_error.h`): the decoder
records the status the original's codec would return, at the point of failure, and the console prints it
as `Archive corrupted. Error decoding (code N)`, plain or as `N<<8 | slot` by the original's rule.
Assertions print `Internal error: <id>!`. A decline with no status of its own falls back to code 100.

## Extraction: the streaming sink

Output reaches the disk by one of two paths in `sfx_archive.cpp`. The streaming sink, `psink`, writes
every `-co`/`-cO`/`-cc` single-container archive, every parallel container and, since 5be60d5, the
`-cf`/`-cF` single containers that meet the conditions above. The buffered extractor writes the rest,
and everything under `NZ_SAFE=1`, which writes only entries whose checksum verifies.

The sink follows the original's writer model, measured on damaged single- and multi-file parallel
containers: each worker stream writes straight into the output files at absolute offsets, so a stream
that fails leaves a hole of zeros, or a short file when it was the last slot. Output is flushed per
codec block in the CM family, per member in lzpf, and per file group in `-cd`/`-cD` (1 MB quanta inside
a group); a status failure keeps nothing of the unit in flight. A slice's checksum is judged when the
slice is out. `t` runs the same sink without touching the disk.

Since v0.17.0-pre (dc9b912, d65471b) extraction handles files the way the original does, on the sink
and, where noted, on the buffered path:

- **A file is closed the moment its last byte is written**, and its timestamp and attributes are
  applied then. If a rewound stream writes it again, it is reopened without truncating. Every file
  used to stay open until the end: a `-co` archive of 2000 files extracted under a 256-descriptor
  limit wrote 253 of them and printed `Cannot write` for the other 1747.
- **Files are created in entry order.** Each slice is created and written before the next is created,
  and an empty entry is created as the stream passes it. An empty entry used to be created last, so
  its truncation could wipe a same-named file written meanwhile: `x -forceout` of a `-co` archive left
  a 0-byte file where the original leaves the last entry's 2 000 000 bytes.
- **An empty entry's checksum is judged in `x` and not in `t`**, as in the original. The buffered
  extractor, which judged it in both, now follows the same rule.
- **A full disk prints `Out of disk space!` once** and extraction goes on with the other files; the
  entry counts as failed. It used to be silent. Other write errors print `Cannot write: <path>` as
  before. Both paths do this.
- **A file filter decides what is written, not what is checked.** Every entry's checksum is judged,
  selected or not. The sink already did; the buffered extractor skipped the entries the filter left
  out, so the two paths disagreed on filtered extractions of damaged archives.

`-forceout` over a parallel container still differs from the original, whose own result changes from
run to run there: the last worker to finish wins.

## The encode path

`a`, `s` and `w32c` share one path, driven from `sfx_archive.cpp` and transcribed from the original's `a`:

1. **File scan and sort.** Per argument, the directory part is read and its names matched against the
   pattern (`[...]` is a character class, as in the original, since bb7e6b1); `-r` recurses; the list is
   sorted the `-se`/`-sa`/`-ss` way or not at all under `-sn`. `-x` matches and unreadable files stay in
   the list as the original keeps them (quirk 53).
2. **Window and budget.** The window follows `-m` per codec (since v0.11.0-pre), as a byte-float size.
3. **Block drivers.** lzpf runs its block driver (FUN_0805a790). lzhd and lzhds code 32 KB chunks through
   the piece compressor (FUN_08064bb0). The optimum and CM family stages the stream in a 1 MB buffer and
   lets the segmenter choose where each block ends (FUN_0808d0b0, v0.15.2-pre).
4. **Block analysis** of the optimum/CM family (FUN_0808da10): the exe filter first; the text detector
   only when the filter is not kept; the image and audio block kinds only when neither claimed the block;
   then, in `-co`/`-cO`, the LZ-or-BWT choice with param1, param2, param14 and param15. In `-cc` the
   block goes through the CM after param1/param2, with no BWT, and a block the CM cannot shrink is
   stored.
5. **Proof and commit.** In `-co` and `-cO`, every LZ block is decoded back through a second engine in
   the decoder's role, and every BWT payload through the bucket decoder, before it is committed; a block
   that fails is declined with one line and no partial archive is left (v0.13.0-pre). The `-cc` writer,
   the lzpf/lzhd writers and the image/audio blocks are not read back block by block. The check is per
   block and cannot see the container around it. Since v0.17.4-pre (4d91f4a), `a` and `w32c` (not `s`)
   then decode the whole archive in-process for every codec, once the file is closed -- before it is
   renamed over the archive it replaces or, for a new archive, before `a` returns, with the file deleted
   if the check fails -- and compare every entry's name, size and CRC-64 with what was read
   (`SelfCheckWrittenArchive`; the reader's items come from psink per slice and the extractor's final
   loop per entry).
6. **Container.** The record chain (version, codec record, per block the file table, mtimes, permission
   runs, checksums and the DATA record) goes to the archive. `s` swaps that sink for one that counts and
   discards. `w32c` writes `nz_w32c.sfx`, read from the executable's own directory, followed by exactly
   the archive `a` would write. The optimum and CM writers hold the metadata a read produces until the
   next block is written. A block that ends in the middle of a file has nothing pending, and before
   e7c8973 its empty range was left at `[0,0)` instead of its sentinel: the next table re-announced
   every entry from the first, and neither binary could read the archive. Can be affected: `-co`, `-cO`
   and `-cc` archives written by v0.15.2-pre, v0.15.3-pre and v0.16.0-pre in which a file spans two
   blocks and another file follows (4/40 of `tests/encode/multifile_sizes.sh` were unreadable on
   v0.16.0-pre); `nz-re t` tells.

From 8 MB of input with more than one thread, `a` splits the work into worker streams by the original's
rule (since v0.17.1-pre: `-cn`, `-cO`, `-cc` and `-cdp`/`-cdP`/`-cDp`/`-cDP` keep one unless the input is
mostly media files); inside each, files are grouped the `-t1` way (quirk 58). Since v0.17.5-pre the
streams are compressed at the same time (`RunWorkersConcurrently` in `sfx_archive.cpp`), one thread each,
up to the `Threads:` count (`NZ_THREADS` replaces it for the pool without touching the stream count or
the archive; the store, `-cn`, stays serial); before, one after another. The
main thread writes each stream's bytes in the original's processing order (1, 2, ..., N-1, 0) as soon as
the ones before it are written, and replays that stream's console lines with them. The streams share several
things that had to be made thread-safe (lazily built tables, the CM's tables, the status line), but the
one piece of shared state that can change the output is quirk 56's dictionary table: a stream that reads it waits until a stream
before it in that order has filled it or all of them have finished without doing so.

## Tests of the file layer

The four suites added with v0.17.0-pre each build their archives with the original and compare against
it, and each fails on the binary before its fix. Two groups of the defects they guard were out of reach
of the older suites by construction: those run with a large descriptor limit, no name collision, no
damaged empty entry and a disk that never fills, which hid the sink's four; and the encode oracle's
multi-file inputs are small while every corpus sweep writes one file per archive, which hid the
multi-file writer's. Results verified 2026-09-23.

| script | what it compares | result | before the fix |
|---|---|---|---|
| `tests/encode/multifile_sizes.sh` | five multi-file shapes of real size (two 3 MB files, a large file then small ones, small-large-small, five files around 1 MB, an 18-file tree) x all twelve codecs: our `-t1` archive byte for byte against the original's, the original reading ours, and the original reading ours written at the default thread count | 60/60 (2026-12-23) | 4/40 unreadable (v0.16.0-pre) |
| `tests/parity/sink_files.sh` | 28 cases over `-cf`/`-co`/`-cc`/`-cd`, single and `-p4`: 2000 files under `ulimit -n 256`, `-forceout` (single containers only), `-sp` collisions, a damaged empty-entry checksum in `x` and `t`, two outputs on `/dev/full`; the files written (name, size, mode, mtime, content) and the checksum, disk and `Cannot write` lines | 28/28 | 6/28 |
| `tests/parity/multiblock_attrs.sh` | 7 multi-block shapes (the omitted permission record first, in the middle, last, twice, everywhere; mixed small and large files) x `-cn`/`-cf`/`-cd`/`-co`/`-cc` x plain/`-np`/`-nt`: the files written and the listing | 105/105 | 69/105 |
| `tests/parity/filter_checksum.sh` | a three-file `-cf` archive with the middle entry's stored checksum damaged: `x` and `t` under four filters | 8/8 | 4/8 |

The damaged-archive suite (`tests/parity/corrupt_compare_all.sh`, 48 variants) gives identical output
before and after these commits: the same files as the original in 47/48. The parallel-container suite
(`tests/parity/corrupt_compare_parallel.sh`, five `-p4` fixtures x seven damages), run correctly on
2026-09-23 after 317d423 made its default tags name the fixtures `make_fixtures.sh` writes, gives
identical reports on v0.16.0-pre, v0.17.0-pre and v0.17.1-pre: the original's files in 34/35 (the one
left, `-cf` flipped at 50%, writes 2 432 056 bytes where the original writes 1 875 000).
