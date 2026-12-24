# Format notes for the encoder

Everything the decoder had to learn about how a NanoZip 0.09a archive is laid out, and what writing it
back took, in one place. The page was written on 2026-09-05 as the plan for the encode phase; the encoder
now exists, and the sections below describe what it writes. Each statement here is either measured against
`nz 0.09 alpha/Linux32` or transcribed from its decompile; the file and line references point at the
port, where the same facts sit next to the code that uses them.

This page is a reference, not a tutorial: it says what the bytes are, not how to compress well.

## Status (2026-12-23)

`a` writes all twelve compressor settings. `RunAdd` (`sfx_archive.cpp`) sends each one to `RunAddStoreContainer`
with its `p0`. "Byte-identical" below means the archive equals the one the original's own `a` writes from
the same files with the same switches, both sides under `-t1`.

| Codec | Written since | Byte-identical to the original's archive | Known differences |
|---|---|---|---|
| `-cn` (single stream and `-pN`) | v0.10.0-pre | 45/45 images (v0.16.0-pre) | none known |
| `-cf` / `-cF` | v0.10.0-pre | 45/45 images each (v0.16.0-pre); `-cf` 45/45 again on 2026-09-22 | none known |
| `-cd` | v0.10.0-pre | 45/45 images (2026-09-22) | one of 45 four-file groups differed at v0.15.1-pre (not re-measured since); the text pipeline differed on two text-transform oracle inputs on 2026-09-09 (8582 bytes against 8579, 174 against 171; c2e10e9), not re-checked since |
| `-cD` | v0.11.0-pre | 45/45 images (v0.16.0-pre) | one of 45 four-file groups differed at v0.15.1-pre (not re-measured since) |
| `-cdp` / `-cdP` / `-cDp` / `-cDP` | v1.0.0-rc1 | 154/154 mixed files and 89/89 images and others each (2026-12-23) | none known at `-t1`; above it the original's own race (quirk 86) |
| `-co` | v0.12.0-pre; at the default budget since v0.14.0-pre | 44/45 images and 126/126 mixed files (2026-12-23); 294/294 corpus files at `-m4m` (since v0.18.2-pre) | `i19_lighthouse_rgb48.ppm` |
| `-cO` | v0.15.0-pre | 44/45 images and 126/126 mixed files (2026-12-23); 294/294 at `-m4m` (since v0.18.2-pre) | `i19_lighthouse_rgb48.ppm` |
| `-cc` | v0.15.0-pre | 45/45 images and 126/126 mixed files (2026-12-23); 294/294 at `-m4m` | none known at `-t1` |

The images are 45 BMP/TGA/TIFF/PNM files and the mixed set 127 real files of assorted formats, one BMP
among them; the 127th has `[1]` in its name, which the original does not find.

For `-co`/`-cO`/`-cc` the column above is not the whole known set. Inputs of 1.5 to 4 MB (six files × 3
codecs): 10 of 18 identical at v0.15.2-pre. Groups of four corpus files: 45/44/45 of 45 (`-co`/`-cO`/`-cc`)
at v0.15.2-pre. Neither has been re-measured since the finder-tree fix (e250b2c).

* **The encode oracle** (`tests/encode/oracle.sh`): 179 of 179 archives byte-identical, and 179 of 179
  cross-decoded both ways -- the original reads ours, we read the original's (verified 2026-12-23).
* **Several files of real size** (`tests/encode/multifile_sizes.sh`, 2026-12-23): five shapes (two 3 MB
  files, a large file then small ones, small-large-small, five files around 1 MB, an 18-file tree) with all
  twelve codecs, 60/60: the `-t1` archive byte-identical to the original's and read by it, and the archive
  written at the default thread count read by it too. On v0.16.0-pre 4/40 were unreadable. The
  `-co`/`-cO`/`-cc` archives of such inputs written by v0.15.2-pre, v0.15.3-pre and v0.16.0-pre can be
  unreadable by either binary (`Archive corrupted. Unexpected end of file.`); see
  [the metadata flush](#writing-the-optimum-family--co-co-and-the-cm--cc-2026-09-06-to-2026-09-23).
* **Parallel containers** (`tests/encode/parallel_readback.sh`, 20/20 at v1.0.0-rc1; 6 of its 16 cases at
  v0.17.0-pre): `a -t4` of 20 MB is read and extracted by the original with the original's compressor
  count, for all twelve codecs, and `a -t1 -p3` and `-p16` are byte-identical to the original's for `-co`,
  `-cO` and `-cc`. The parallel `-co`/`-cO`/`-cc` archives that `a` wrote from an input of 8 MB or more
  with more than one thread, or with any explicit `-pN` above 1 at any size and any `-t` (`-cc` from
  v0.15.0-pre, `-co`/`-cO` from v0.15.1-pre, to v0.17.0-pre), can be unreadable by either binary: their
  last worker header carried the two-byte codec record of the store era (10d902c, quirk 77).
* **Every difference round-trips.** Every archive the port writes in the image and mixed corpora is extracted
  by the ORIGINAL binary and matches the source. The one exception is a file whose name contains `[1]`, which
  the original cannot extract from its own archive either: it reads the brackets as a glob character class.
* **`s` and `w32c`** are implemented (fb4f455, 2026-09-13): see [Self-extractors](#self-extractors).
* **Every coded `-co`/`-cO` LZ and BWT block is proved readable before it is committed** (see
  [What this port writes today](#what-this-port-writes-today)); a stored block is copied raw.
* **The whole archive is read back before `a` keeps it** (v0.17.4-pre, 4d91f4a): names, sizes and a
  CRC-64 of every entry against what was read from disk; a new archive that fails is removed, a
  replacement is renamed over the old one only after it passes; see
  [What this port writes today](#what-this-port-writes-today).
* **The stored LZ block form** (`-co`/`-cO`) is written since v0.17.3-pre (177b47a); see
  [A stored LZ block cold-starts the -co/-cO model](#a-stored-lz-block-cold-starts-the--co-co-model-measured-2026-09-04).

Not reproduced, and why:

* **More than one thread.** Above `-t1` the original's own archives of several files, or of large inputs under
  `-co`, can change from run to run (quirk 58); for a single small input they are stable and, since v0.18.0, followed
  (quirk 82).
  Below 8 MB of input, and without `-pN`, the port writes one stream the `-t1` way at every thread count.
  From 8 MB with more than one thread it splits into worker streams by the original's rule (since
  v0.17.1-pre, 10d902c; before, it split every compressing codec and never the store), groups the files
  of each stream the `-t1` way. Up to v0.17.4-pre it compressed the streams one after another; since
  v0.17.5-pre it compresses them at the same time, and the bytes are those of `-t1 -pN`.
* **Quirk 72.** The original carves param14's hash tables out of the block buffer's tail and starts each pass
  on what the previous pass left there. Since v0.18.2-pre the port keeps an image of that memory pool, which made
  `150_menu.tbk_` at `-m4m`, `i36_fax2d.tif` under `-cO` and the 16 MB mixed fixture byte-identical.
  `i19_lighthouse_rgb48.ppm` (`-co`, `-cO`) still differs. See
  [Reverse engineering notes](Reverse-Engineering-Notes#uninitialised-memory-clean-room-is-not-neutral).
* **Quirk 70** is deliberately not reproduced: the original's BWT bucket-coder ENCODER walks to a different
  rank than its DECODER does, and a faithful copy of the encoder writes streams the original cannot read.

## The container

```
ae 01 "NanoZip 0.09 alpha"        magic + signature (the version is parsed out of the text)
1f 0f 09 <flag>                   stream marker; flag 0x05..0x0f, and 0x0f means "parallel"
<record> <record> ...             a chain of records, each (size << 4) | type as a varint
```

**Varint** (`ReadLegacyVarint`, `sfx_archive.cpp`): little-endian 7 bits per byte, and every
continuation byte adds `((byte & 0x7f) + 1) << shift` -- the `+1` is what makes it *not* LEB128, so a
naive writer produces values one short per continuation byte. `WriteLegacyVarint` is the inverse.

**Record types** (main stream unless noted):

| type | payload |
|---|---|
| 0 | data: a codec stream, or a slice of one |
| 1 | filename table: `(size varint, name, 0x00)` repeated, one entry per file the block starts |
| 2 | mtimes: one `u32le` absolute, then a zigzag varint delta per following file |
| 3 | Windows file attributes: one nibble per entry, `8 \| READONLY \| HIDDEN<<1 \| SYSTEM<<2`, high nibble first, zero-padded; omitted when every file is plain. What the Windows encoder writes instead of type 4 |
| 4 | permission runs: `u16le`, either `(mode << 4) \| (run - 1)` or, for values ≥ 0x1000, `run = (v >> 9) - 6` with `mode = v & 0x1ff` |
| 5 / 6 / 7 | checksums: Fletcher32 / CRC16 / CRC32, one per file; **payload of size 0** instead declares the archive's checksum kind |
| 8 / 9 | `-fo` owner runs: `u16le` `(id << 4) \| (run - 1)`, uid then gid |
| 10 | the offset of the slice the preceding table entry introduced, inside the file that entry names: 8 bytes, a `u64le` as the writer emits it (the decoder reads the low four) |
| 11 | codec record: `[p0] [p1] [p2] ...` -- see below |
| 15 | extension: one more byte carries `(stream << 4) \| type`, and `stream == 0` means `type + 15` |

A record longer than ~32 KB of payload is **split into several records of the same type**, and the
split falls wherever the boundary lands: it does not restart the encoding. The one exception is the
one to be careful about -- the original's own mtime reader restarts at each record, which is why an
archive of more than ~32 765 files has bogus timestamps from that entry on (quirk 43). An encoder
that writes one run per block avoids the whole question.

**The codec record** (type 11) is where the method lives: `method = (payload size << 4) | 11`, so
0x2b is the lzpf/lzhd family, 0x3b the optimum family and 0x4b the CM. Then

* `p0` selects the engine: 0 store, 1 `-cf`, 2 `-cF`, 3 `-cd`, 4 `-cD`, 5 `-co`, 6 `-cO`, 7 `-cc`.
* `p1` is the LZ window / dictionary as a **byte-float**: `x = p1 + 1`, mantissa `m = x & 0xf`,
  exponent `s = x >> 4`, and `if (s) m = (m + 16) << (s - 1)`; the size is `m << 16`. The same
  encoding gives the `-cc` window, the lzpf dictionary capacity and the `-cd` ring size.
* `p2` is the **block size**, the same byte-float, in the optimum and CM records only (the store, lzpf
  and lzhd records are two bytes). The decoder only needs it for the `[N MB]` figure on the `Compressor`
  line -- which is computed from the block, not the window (quirk 46) -- but an encoder has to choose it,
  and it is what bounds every block below.
* `-cc` adds a fourth byte: high nibble + 20 and low nibble + 18 are the two CM table size exponents.

## Blocks

Every codec stream is a chain of `[stream tag][block][block]...`, where the stream tag is the record
framing itself (`(size << 4) | 0`) and each block carries its own header.

**The optimum family** (`-co`/`-cO`, and `-cc` with its own variant): a block is `[u32le payload
size][payload][descriptor]`, the descriptor coming AFTER its payload. The descriptor, in order:
`decr_param` (0 BWT, 1 LZ, 2 audio, 3 image), `param6` (0 = stored: the payload is the output),
`size18` (u32, only when `param6` is set), the staged check bytes (a count, then one byte per stage);
for a BWT block then `param7` (only when `param6` is set), a u32 `bwt_start_pos`, and the param14 and
param15 flags with their data; then for every kind the param2 flag (+ u32 length + data), the param1
flag (+ u32 length + data), `param16`, the text-transform byte (+ its mask + the varint-prefixed side
streams), and the dece flag (+ u32 length + data). **Audio and image blocks carry a truncated
descriptor**: `decr_param`, a `mode2_type` byte for audio only, a u32 output size, and nothing else -- no
check bytes, no filter fields (`sfx_archive.cpp`, the "truncated header" branches of both block loops).

A stage's check byte is `Fletcher32(stage output) % 255` (`FUN_080c0220`). The decoder checks the stages in
the order payload, entropy-decoded BWT buckets (when `param6` is set), inverse BWT or LZ/CM output,
param14, param15, param2, param1, the text-transform chain as one stage, dece, and it pops the bytes from
the END: the byte that checks the payload is the last one stored. An encoder therefore writes them
outermost stage first; a plain LZ block's two go out as `{ check(LZ output), check(payload) }`. (This page's
first version gave the decoder's order as the order the bytes appear, which is backwards;
`sfx_archive.cpp` around the LZ block writer has the rule.) An encoder must emit them or the original's
decoder rejects the block -- and they are also the fastest way to find out which stage a port gets wrong.

**The text-transform mask** dispatches, in this order: 0x80 param14, 0x10 tt16-number, 0x08 word
dictionary, 0x04 html, 0x02 insert-linefeed, 0x20 line-RLE, 0x40 chess/PGN, 0x01 CR to CRLF. The
tt16 and insert-linefeed transforms read a dedicated arithmetic side stream, which the block header
carries as a varint-prefixed string; the others take none. `-cd` chunks have no field for a side
stream, so those two bits cannot appear there. An encoder applies the transforms in the reverse order.
Which transforms a block gets is the original's policy, transcribed from its encoder into
`docs/CO_TEXT_TRANSFORM.md`.

**lzpf** (`-cf`/`-cF`): a per-block header whose low bits select literal, LZ77-with-side-stream,
raw-bytecode LZ77 or prefilter, with the block's output size in the upper bits (0 meaning 0x8000).
The window is a ring of the dictionary capacity, cleared from the cursor to the end plus 32 KB of
slack whenever fewer than 32 KB remain. Literal and prefilter blocks must also backfill the hash
table, sparsely or densely depending on the variant, or later matches read stale entries.

**`-cd`/`-cD`**: 32 KB chunks, each with a low nibble that is a *dispatch value*, not a bitmask --
0xf is the CM sub-chunk, `(flags & 0xc) == 0xc` the prefilter sub-chunk, anything else the token LZ;
bits 2 and 3 then add the exe filter and the text pipeline. A `0xc` chunk has no second varint: its
output size is `size_field ? size_field - 1 : 0x8000`.

## Parallel containers

An input of 8 MB or more becomes a parallel container (marker flag 0x0f) when the automatic split gives
more than one worker (see below; since v0.17.1-pre this includes the store under the media rule), and any
input does under `-pN` with N of 2 or more. Each worker writes its own record run into the same chain,
tagged with its stream id through the type-15 extension:

```
per stream:  [type 5/6/7 size 0]  [type 11 codec]  [type 1 table]  [type 10 offset]
             [type 2 mtimes] [type 4 perms] [type 5 checksums]  [type 0 data] [type 0 data] ...
```

The type-10 offset is **relative to the file the table entry named**, not to the whole output, so in a
multi-file container two different files both have a slice at offset 0 -- and if the same file is
archived twice, both copies get the same offsets and simply overwrite each other (quirk 44). A
stream's slices, in table order, are the concatenation of its output; a stream is a worker, not a
file, so it can carry the tail of one file and the whole of the next.

Every slice carries its own checksum, and the checksums of a table's entries are listed in table
order (possibly split across records). The original's workers verify a slice as it completes and
report a mismatch under the *file's* name with the *slice's* values.

Which inputs are split is the writer's decision, not the size's alone. From 8 MB of input and without
`-pN`, the original's split (`FUN_0804f360`) first applies a media test by file extension (`FUN_0804de80`:
aif, bmp, pgm, pnm, ppm, tga, tif, wav). A media-heavy input (90 % or more of its bytes by those
extensions, no other file over a tenth of the total) gets min(files, T) workers, T = min(`-t`, host),
whatever the method, the store included (three 3 MB `.bmp` files under `a -cn` give 3 workers). Otherwise
the split depends on the method (the tables `FUN_080ad340` fills, 0x8132f40/0x8132f80). `-cf`, `-cF`,
`-co` and plain `-cd`/`-cD` get T workers, while `-cn`, `-cO`, `-cc` and `-cdp`/`-cdP`/`-cDp`/`-cDP` keep
one (measured at 20 MB and 16 threads: one `nz_optimum2 [160 MB]`, one `nz_cm [441 MB]`). Until
v0.17.1-pre (10d902c) the port split every compressing codec and never the store. With a codec that
splits, the same single file at `-t4` gets one worker under a `.wav` name and four under a non-media one
(measured 2026-09-11). The sizing
function `FUN_0804cec0` then runs once per worker with the budget AND the input both divided by the worker
count; a port that divided only the input wrote an 8 MB window for `-cf -t2 -m8m` where the original writes
4 MB.

## Metadata

* **Timestamps** are stored as epoch seconds **minus the writer's UTC offset**, and read back as
  stored **plus the reader's** -- so an archive moved between zones shifts (quirk 31). Zero means
  "no timestamp" and is left alone on extraction.
* **Permissions** come from the type-4 runs; absent from the whole archive means "not stored", which the
  original then extracts as mode 0600 and lists without a permission column. Absent from one block of
  several, it means that block's files are 0600 (see
  [Attribute records of a multi-block archive](#attribute-records-of-a-multi-block-archive-measured-2026-09-23)).
  Setuid and sticky bits survive. A Windows encoder writes type 3 instead, and the Linux original maps
  those attributes to a mode (0400 read-only, 0600 otherwise) -- so an encoder has to pick the record its
  platform writes.
* **Directories** are not stored at all: they are recreated from the paths, always with mode 0700.
* **Symbolic links and unreadable files never reach an archive** -- `a -r` skips them silently
  (quirk 45), so an encoder has nothing to write for them.
* An **empty file** is a normal entry of size 0 (its checksum field is `ffffffff` for Fletcher32).
* **Names.** An absolute path is stored without its leading `/`: `a x.nz /etc/hostname` stores
  `etc/hostname` (the port kept the slash until v0.16.0-pre). On Windows the scan splits an argument on
  `\` as well as `/` and stores `/` (v0.15.0-pre), and a name is stored as bytes in the active code page:
  paths convert through it both ways, with no best-fit substitution, so a name the code page cannot
  represent is not opened and nothing is stored for it, as in the original (v0.14.1-pre, v0.15.1-pre).

## Attribute records of a multi-block archive (measured 2026-09-23)

With `-t1` a file of about a megabyte or more gets a block of its own, and every block carries its own
table and attribute records, written before its data record (the order is under
[Writing a store container](#writing-a-store-container-measured-2026-09-05-milestone-1-of-the-encode-phase-8b0af78)).
A reader of a multi-block archive must allow for two things:

* **A block whose files are all 0600 has no type-4 record.** The rule that omits the record when every
  file is 0600 is applied block by block, so a permission record covers the files of its own block only,
  and a block without one is 0600.
  The original's extractor places each record in its block. Its lister does not: it hands the stored modes
  out in order and gives the entries left over 0600, so every block after an omitted record is listed with
  the next block's modes. Measured on `a -cf -t1 -r` of ten files where the block of `f2.txt` (0600) omits
  the record: `l` lists `f2.txt 0644` and `f5.txt 0600`, while `x` writes `f2.txt` 0600 and `f5.txt` 0644.
  The same shape in `-cd` and `-cc`. This is quirk 76; the port reproduces it in `l`, and `x` writes the
  stored modes.
* **A file's checksum record can sit between two of its data records.** The checksum goes out with the
  block the file ends in, so a file that spans blocks has data records on both sides of it. The records
  are collected wherever they sit in the chain, so the one-run reading already handles this.

A parallel stream is laid out differently: its single permission record covers all of the stream's tables
at once. The port therefore reads the records as one run per stream first, and places each permission
record in the block of the last table before it, filling the blocks without one with 0600, only when that
reading is not consistent (efb84ac). Before that commit it refused the whole attribute set of such an
archive: `-cf` called an intact archive corrupt (`a -cf -t1` of a 300 KB file and a 1.5 MB one), and
`-cd`/`-cc` gave every file mode 0664 and a date in 1997. `tests/parity/multiblock_attrs.sh` covers 7
shapes (the omitted record first, in the middle, last, twice, everywhere; small and large files mixed) x
`-cn`/`-cf`/`-cd`/`-co`/`-cc` x plain/`-np`/`-nt`, comparing the files written and the listing: 105/105
identical to the original, against 69/105 before.

## Self-extractors

`w32c` writes a Windows PE stub (`nz_w32c.sfx`, 120 KB, read from the executable's directory) verbatim,
followed by the archive `a` would write; the result is byte-identical to the original's (fb4f455,
2026-09-13). The decoder finds the archive by scanning the PE headers for the end of the image
(`LegacySfxDataOffset`), so an encoder only has to append. `l`, `t` and `x` behave exactly as on the `.nz`
inside (`tests/sfx_exe.sh`). `s` runs the whole encoder into a counting sink and writes nothing.

## What this port writes today

What the sections of this page describe, except where [Status](#status-2026-12-23) says otherwise.
`RunAdd` (`sfx_archive.cpp`) sends every compressor to `RunAddStoreContainer` with its `p0`. The decode phase's writer this section used to describe -- `RunAddNativeLegacyStream`,
stored payloads only, no type-2/4/10/15 records -- is no longer reached, and the separate `NZR1`
container, which the original could not read, is gone (no reference to it is left in `src/` or `include/`
at v0.17.0-pre, 5be60d5).

The harness this section named as the first step exists: `tests/encode/oracle.sh` compresses the same
tree with the original and with this port under the same switches, compares the two archives byte for
byte, then has each binary decode the other's (135/135 and 135/135, verified 2026-09-23). As described
at v0.10.0-pre it covers file order in the four `-s` modes, `-r`, `-sp`, `-x`, unreadable files,
`-nt`/`-np`/`-nm`/`-fo`, every checksum kind, block and piece boundaries, 1 MB multi-block inputs,
`-pN -t1` worker splits with slices, one-byte and empty inputs, text, random data, an ELF, text + random
mixes, PCM audio as WAV and raw, TIFF/TGA/PGM/BMP images alone and mixed, block-RLE data, CRLF text, a
PGN game, and a directory tree with an unreadable file.

**Every `-co`/`-cO` LZ and BWT block is proved readable before it is committed** (since v0.13.0-pre): the
LZ payload is decoded by a second engine in the decoder's role, the BWT payload by the bucket decoder. A
block that fails the check is never written: the compressor prints `This compressor cannot yet write this
input; no archive was created.` and removes the partial archive. Image and audio blocks, and the `-cc`,
lzpf and lzhd writers, are not read back block by block; since v0.17.4-pre (4d91f4a) the whole archive
is, in every codec (below). The original does no such check; it costs about 10 % of a `-co`
image encode. It proves a block, not the container around it: the unreadable multi-file `-co`/`-cO`
archives of v0.15.2-pre to v0.16.0-pre passed it, because their fault was in the tables and checksum
records (see [the metadata flush](#writing-the-optimum-family--co-co-and-the-cm--cc-2026-09-06-to-2026-09-23)),
and so did the parallel `-co`/`-cO` archives that v0.15.1-pre to v0.17.0-pre wrote from an input of
8 MB or more with more than one thread, or with any explicit `-pN` above 1, whose last worker header
carried the two-byte codec record of the store era (fixed in v0.17.1-pre, 10d902c; quirk 77).

**The whole archive is read back too** (v0.17.4-pre, 4d91f4a). After the last byte, `a` and `w32c`
decode the finished file in-process and compare every entry's name, size and CRC-64 (taken while the
input was read) with what was read from disk; a new archive that fails is removed, and a replacement is
renamed over the old archive only after it passes. Both defects above would have been caught by it.
Cost and conditions: [Component Status](Component-Status#read-back-checks-not-in-the-original).

## A stored LZ block cold-starts the -co/-cO model (measured 2026-09-04)

In a `-co`/`-cO` stream the LZ engine's adaptive model persists from one LZ block to the next,
including across intervening BWT blocks (`decr_param=0`) -- streams with `LZ BWT BWT BWT LZ` decode
with the model carried over. A **stored LZ block** (`decr_param=1, param6=0`: the payload is the
output, no size18) is the exception: after it the model starts cold, so the next LZ block of the
stream is decoded from the initial tables, not from what the previous LZ block adapted. A stored
BWT-kind block (`decr_param=0, param6=0`) does not reset anything. Measured on a 130 MB `.cab` as
`-co -p16` where exactly one worker stream had `ST LZ ST BWT BWT BWT LZ LZ`; fixture `co_stlz.nz`
(`LZ ST LZ`) in the verification package. An encoder that stores a block must therefore reset its own
model at that point, or its next LZ block will not decode.

**The window** takes every block kind and is never reset, but a stored LZ block does not go in through
the window feed (`FUN_080bcc10`, which the BWT blocks use). The engine's own store, `FUN_0809e4e0`
(`-cO`: `FUN_080a5c70`, which also clears the LZP table on a wrap), copies it the way DecodeBlock
writes: 32 KB pieces behind the headroom check, where a piece that does not fit before the ring's end
wraps the cursor to 0 and abandons the tail, and the first wrap raises the scroll flag, which stays up.
The feed has four cases of its own; given a block longer than the ring it keeps only the last
`capacity` bytes, leaves the cursor at `capacity` and lowers the flag. The two agree when the block is
written in place, or when the pieces happen to end where the feed leaves the cursor -- as they do for
`co_stlz.nz`, whose stored block is 1 114 112 bytes (17 x 64 KB, the `-m4m` block) entered at the
ring's end. Up to v0.17.2-pre the port used the feed and failed on the original's archives where they
do not agree: a 12 MB folder of 21 corpus files (a 578 206-byte stored block entered at 65 536 in a
64 KB ring, left by the store at 53 918) and `co_stlz2.nz` in the package (two of those files, one
578 205-byte stored block). Evidence: the ring descriptor is `{cap, base, pos, +0xc, flags}`, and +0xc
is written only by the feed's helper `FUN_080bd480`; GDB on the original shows +0xc unchanged across
the stored block while +8 walks 0, 32768, 65536, 0, ...

**The writer** (v0.17.3-pre, 177b47a). The block driver `FUN_0808da10` calls the engine's encode
(vtable +0x24); when that gives nothing back it writes the LZ input raw -- `put32(m)`, the bytes,
`decr_param 1`, `param6 0`, no size18, and one stage check fewer than a coded block, since the payload is
the LZ input -- and calls vtable +0x1c. That slot is `FUN_08073be0`, a jump to the ring-side model reset
`FUN_080bcd10` (`-cO`: `FUN_080885a0`, a jump to its own model reset `FUN_080b9290`): the model starts cold, and the match finder, the long-range
index and the reset flag at codec+0x3f738 stay as the failed attempt left them. The full reset,
`FUN_0806f4d0` at +0x18 (which also zeroes the finder's hash head and 1 MB cache and the long-range index,
and raises the flag), runs once per engine, at set-up: read the vtable live before trusting a slot number,
because treating +0x1c as the full reset made the next LZ block differ from the original's. The flag,
which makes a BWT block skip param15, therefore starts raised and is cleared by the first feed or encode
(`FUN_080737e0` clears it after every parse). Stored LZ blocks are rare: 44 single corpus files at `-m4m`, all
of them archives (30 from `archive/`, 14 `.cab`/`.zip`), produced none under `-co` or `-cO`. The known cases
are all `-co`: a multi-file folder, `PowerPacker.pp` and slices of a `.cab`. No `-cO` stored LZ block has
turned up, so the `-cO` side (`FUN_080a5c70`, `FUN_080885a0`) is transcribed but not yet checked against the
original. Random data gets a stored BWT-kind block instead (quirk 69).

## Writing a store container (measured 2026-09-05, milestone 1 of the encode phase, 8b0af78)

What `a -cn` does, byte for byte (`tests/encode/oracle.sh`, 28/28 identical):

* **The header is two records.** `ae 01 "NanoZip 0.09 alpha"` is a type-14 record (varint `(18 << 4) | 14`)
  holding the signature; `1f 0f 09` is a type-30 record (15 + extension byte 0x0f) with payload 0x09.
* **The file scan.** Per argument: readdir of the directory part, fnmatch of the pattern against every
  name, regular files appended in readdir order; a directory that matches is recursed with `*` under
  `-r` (`.` and `..` skipped; `a -r x.nz .` stores names without `./`); "No files found with <arg>"
  when an argument matched nothing; no argument at all means `*`. The pattern's `[...]` is a character
  class, as in the original (bb7e6b1, 2026-09-21): `[abc]`, ranges, a leading `!` or `^` negates, case
  counts, and an unclosed class matches nothing. With `f1.txt` and `f[1].txt` on disk, `a x.nz 'f[1].txt'`
  stores `f1.txt`. The same matcher selects `x` entries and applies `-x`.
* **The order** is a merge sort of that list (`-s<mode>`, default `e`): split at n/2, take the LEFT
  element when it compares less, the RIGHT on ties. `-se`: extension (after the last `.` following the
  last `/`, the empty string when none, `.hidden` -> `hidden`) compared with `tolower()`, then the
  64-bit size ascending, then the whole name with strcmp; `-sa`: name; `-ss`: size; `-sn`: no sort.
* **The window** (`p1`) is the byte-float NEAREST to the total input: `u = (size + 0x8000) >> 16`,
  `u < 16` as is, else the top bit and the four below it rounded half up; minimum 65536. For store
  the DATA blocks are `window` bytes each (98303 bytes -> p1 0, 98304 -> p1 1; 200000 -> 196608 + 3392).
* **Per block, before its DATA record**: the type-1 table of the files whose first byte lies inside
  the block (a file starting exactly at the block end waits for the next block; a 0-byte file at the
  boundary belongs to this one); their mtimes (type 2: u32le `mtime - UTC offset` of the first, then
  zigzag deltas as legacy varints) unless `-nt`; their permission runs (type 4: u16le mode, or
  `((run + 6) << 9) | mode` for a run of equal modes below 0x200, capped at 0xfdff) unless `-np`, and
  omitted altogether when every mode in the run is 0600 (so a block of 0600 files has none; see
  [Attribute records of a multi-block archive](#attribute-records-of-a-multi-block-archive-measured-2026-09-23));
  uid then gid (types 8/9, u16) under `-fo`; then the checksums (type 5/6/7; 2 bytes for crc16, 4
  otherwise) of the files that END inside the block, a 0-byte file's Fletcher being ffffffff. Every one of these emitters buffers 32768 bytes
  and splits its record there (the source of quirk 43).
* **The codec record** is `[p0][enc(window) - 1]` for store, lzpf and lzhd; `-co`/`-cO` add
  `enc(block) - 1`; `-cc` a fourth byte `(a << 4) - 0x52 + b` from its two table exponents.
* Outside the media rule the store keeps one worker whatever the input size, so a parallel store needs
  `-pN`. From 8 MB, with 90 % or more of the bytes in media files by extension, it splits into
  min(files, T) workers like every other method (three 3 MB `.bmp` files, `a -cn` -> 3 workers; see
  [Parallel containers](#parallel-containers)). Until v0.17.1-pre (10d902c) this port never split the
  store on its own.

## Writing a parallel store container, `-pN` (measured 2026-09-05, milestone 2, 1ebbca2)

* **The split.** `per = total / N` over the sizes of every file in the list (ghosts included, see below);
  worker k owns the global byte range `[k*per, (k+1)*per)`, the last one takes the rest; `-pN` is
  honoured even when the input has fewer than N bytes (per = 0): the workers with an empty range write
  their kind and codec records and nothing else. Each worker's window is `dec(enc(per))`, minimum
  65536, and its `Compressor #k` figure comes from it.
* **A worker's list** is what its range touches, in the global (sorted) order, with one twist: a piece
  that is a SLICE of a file (the range cuts it) is PREPENDED to the list, a whole file is appended; every
  slice gets a type-10 record (u64 offset inside the file) right after the table that names it, the head
  slice included (offset 0). The stream's bytes come out in LIST order -- worker 1 of a `-p3` over 7/5/8 MB
  files starts with the head of the third file, then the tail of the first, then the whole second one.
* **Per block** the same metadata as the single stream, over the worker's pieces in list order: tables of
  the pieces starting in the block, their stamps and modes, the checksums of the pieces ending in it
  (a slice's checksum covers the slice). A 0-byte file at offset == total belongs to the LAST worker
  (announced in its last block, Fletcher ffffffff); one at an inner boundary belongs to the worker whose
  range starts there.
* **Emission order** under `-t1` (the only reproducible one -- other thread counts interleave the
  workers as the scheduler runs them): the LAST worker's kind+codec records first, then workers 1..N-1 in
  order (each its header if not yet written, then its body), then worker 0. With nothing to store at all
  (only 0-byte files) every header goes out first and the last worker's block follows them all.
* **The console** (`Threads:`, `Compressor`, progress, footer) is described under
  [Console parity](Console-Parity#the-console-of-a); the archive itself does not depend on it.

## Ghosts: `-x` matches and unreadable files (measured 2026-09-05)

A file that matches an `-x` pattern, or that cannot be opened (chmod 000), is NOT dropped by the scan.
It stays in the list, its size counts for the worker split and for the window, and when the reader
reaches it the original prints `Cannot open: <path as scanned>` and stores nothing -- no table entry,
no checksum, no bytes. `-x` is matched (fnmatch, `*` crossing `/`) against the path as scanned:
`-xb.bin` does not exclude `./b.bin` under `-r .`, `-x*.dat` does exclude `sub/c.dat`, and `-xc.dat`
does not exclude `sub/c.dat`. A stream that holds only ghosts writes its kind and codec records and no
block at all (`a -cn -xa.txt x.nz a.txt` is a 27-byte archive). See quirk 53.

The COMPRESSING codecs' reader (the stream object's slot-8 call, shared by lzpf and lzhd) does more: it
keeps the ghost's size as the current entry's byte budget and fills it from the files that follow, so
`unread(5000) b.bin(30000)` stores b.bin as DATA records of 5000 and 25 000 bytes (its table entry with
the first); a second ghost met while filling adds nothing; when the budget is spent the boundary rule
below runs with the file then open as "the file just read". The progress total drops the ghost when
the open fails. Quirk 57, measured on 33 shapes.

## Writing lzhd (-cd): what the port reproduces (milestone 4, 2026-09-05)

`src/nz_lzhd_encoder.cpp` and `src/nz_lzhd_text.cpp`, with the original's function names. What took measuring:

* **Pieces.** The reader hands the compressor at most 1 MB; at an entry boundary it stops when the file
  just read is 16 KB (0x4000) or more, or the next non-empty entry is larger than 16 KB (42 combinations);
  zero-length entries after a stop open the next piece, even alone (TABLE + metadata + an empty DATA
  record); otherwise they join. Table entries = the entries the piece consumed, a file cut by the
  boundary announced where it starts. Ghosts: the budget rule above.
* **Chunks** of 32 KB, each `[hdr = (lit+1)*16 + flags][varint n-lit][N tokens as three columns lit/len/off,
  each column [b0 = rlebytes*2 | arith][rle bits][count varint][arith or raw], then the bitstream]
  [literals, arith or raw][text parameter byte if flags&8][block-RLE side data, varint 0x1001 + bytes,
  if flags&2]`; a chunk is LZ when `lit + 0x10 + lit/128 < n`, else a literal chunk. Below 0x100 bytes a
  chunk is always literal; an in-span chunk under 0x200 goes straight to LZ (no audio/image).
* **Flags.** 4 = exe filter (MZ/ELF at the chunk start -> position 4, else the E8/E9 target metric);
  2 = block-RLE (five windows of 0x7ff words from the next 16-byte boundary, threshold 10, then the
  single-byte pass with threshold 1 into a 4 KB side buffer, taken when bits + out + max(0x80, n/2) < n);
  8 = text (histogram detectors on n>>3, halves, n>>5 and n>>7 samples -> 0x88/0x40/0x20/1, then the
  pipeline in the order CRLF, chess, line-RLE, dictionary, param14 -- the last only when the dictionary
  applied -- accepted when the result is under 0x8040). Kind `0xf | (n+1)*16` = image (n > 0x1ff, model
  profile 2/0x10/0x10 with LMS planes per channel and a shared fifth, rows reset per row); kind
  `0xc | (n+1)*16` = audio (probe, then `estimate*4 > n*3` against the LZ estimate of FUN_0805f030;
  profile 8/0x10/3: three LPC stages, the later ones on trial over min(per, 0x1000) samples, the LMS
  inter-channel gate when neither channel's bit cost is under 3/7 of the other's, shifts 12/11; an
  audio failure on a chunk over 0x1000 bytes zeroes the probe).
* **The dictionary** is stored REVERSED: a word's bucket is its last two letters, its key the earlier
  letters as 5-bit codes back to front, six per key, hashed `((key + 6 + (key >> 18)) ^ (key >> 7) + bucket)
  & 0x3ff`; the tables are exactly the decoder's arrays (kCharDictBig/Mid/Ultrasmall and the bucket
  ends). The detector's word-continuation table is filled by the transform's first run in the
  process -- quirk 56. All-caps words lower with 0x20202000 on the first word; digit runs keep their
  own separator.
* **Window and memory.** `window = bytefloat(min(per, reduced(budget / workers)))`, 64 KB when that is
  below it (see
  [the `-m` budget and the window](#the--m-budget-and-the-window-fun_0804cec0-measured-2026-09-05-night));
  at the default `-m512m` with one worker this is `per < 0x8000 ? 0x10000 : bytefloat(enc(per))` up to
  `per` = 352 MB (with W workers the cap is 352/W MB per worker). The codec record's second byte is
  `enc(window) - 1`; the `Compressor #k` figure is
  `0x210000 + window + finder + 0xe0080 * threads + 0x30000`, threads = min(-t, host), where finder is
  `bmask*4 + 0x10` below a 128 MB window and `bmask*4 + 0x14 + mask2*4` from 128 MB up, the second table
  of `FUN_0805c260`/`FUN_0805c530` (8062e8d, v0.17.1-pre; before it the line read [163 MB] against the
  original's [167 MB]).

## The `-m` budget and the window (FUN_0804cec0, measured 2026-09-05 night)

`window = bytefloat(min(input, reduced(budget)))`, both operands capped at 0xf0000000, and 64 KB when
the result is below it; `bytefloat` rounds to the NEAREST representable value ((v + 0x8000) >> 16 units,
then the 4-bit mantissa rounded half up). `reduced`: the budget for the store and `-cf`; `budget -
64 MB` for `-cF` (0 below); `budget - budget/4 - budget/16` for `-cd`; `budget - budget/4 - budget/8 -
budget/16 - budget/32` for `-cD`. The console's `memory: N MB` is the budget itself, half-up MB
(`-m256k` prints 0). 100 archives (5 codecs x 20 budgets) identical. So every `-cF` run under `-m64m`
gets a 64 KB window.

**`-co` and `-cO`** have their own branch of the same function (solved 2026-09-11, validated on 552
points: 12 inputs from 0.75 MB to 48 MB, five of them sizes a byte-float cannot represent, x 46 budgets
from 4 MB to 512 MB, zero mismatches):

```
w_raw  = bf_round(min(input, (budget - 16 MB) / 2, 0xf0000000))   # 0 at or below 16 MB
window = max(64 KB, w_raw)                                         # the floor is applied LAST
H1 = 4 << max(0, bsr(w_raw - 1) - 3)                               # w_raw 0 -> 0xffffffff -> 1 GB
H2 = 4 << (bsr(u2) + 1),  u2 = (w_raw >> 5) > 0x7ffff ? (w_raw >> 5) - 1 : 0x7ffff
A  = max(0, budget - 16 MB - 1 MB - H1 - H2)
b  = min(input, (A - w_raw) / 5)                                   # 64-bit unsigned: A < w_raw wraps
b  = bf_round(max(1 MB, b))
if (b < input && b <= 0xffffff) b = bf_dec(bf_enc(b) + 1)          # one step up, below 16 MB only
```

The block rule consumes the UNFLOORED window, which is zero for any budget at or below 16 MB; that zero
is the whole of what looked like a separate low-budget rule. `bf_round` rounds to the nearest
representable size (ties up), so the step is nearest-then-one-up, not "the next size above". `u2` is not
clamped back above a 16 MB window, so `H2` grows past 2 MB there. `-cO` uses the same rule byte for byte
(measured at budgets of 4 MB to 96 MB); letting it fall to `reduced = budget` gave a 128 KB window where
the original writes 64 KB. Not ported, and not reached by anything measured: a separate path for one file
of 8 MB or more that is nearly the whole input, gated by `FUN_0804cd10`, whose trigger is still unknown.
Code: `RunAddStoreContainer`.

**`-cc`** has a third branch, at `0x0804cf96` (read live from the original's codec object on a 7 x 13 grid
of input sizes N and budgets, 91 of 91):

```
avail = max(budget - 26 MB, 5 MB);  w = avail >> 2
input_bound = (w > N);  if (input_bound) w = max(N, 1 MB)
w = min(w, avail, 2 GB);  rem = avail - w
a = clamp(bsr(rem), 20, 35);  sa = min(1 << a, rem)
b = clamp(bsr((rem - sa) >> 2), 18, 33);  sb = 4 << b
window = bytefloat(input_bound ? w : avail - sa - sb);  block = always 1 MB
```

`a` and `b` go into the codec record's fourth byte as `(a - 20) << 4 | (b - 18)`.

In a parallel container all three rules see the budget and the input divided by the worker count (see
[Parallel containers](#parallel-containers)).

## Writing -cdp, -cdP, -cDp and -cDP (2026-12-23)

`src/nz_lzhd_parallel.cpp` -- modes 1 (`p`) and 2 (`P`) of the -cd/-cD objects. The stream is an ordinary
`-cd`/`-cD` one (codec byte 3 or 4) and nothing in it records the variant; only how matches are found and
chosen changes.

* **Partitions.** P = the largest power of two not above `-t`, at most 16. Each partition has its own
  tables, sized for window/P. A position belongs to partition `hash & (P-1)` and is looked up at
  `(hash + (v & (P-1))) & mask`, with `hash = (v >> 19) ^ (v * 0x923249)` for `-cd` and `(v >> 19) ^ v` for
  `-cD`. In `-cD` the last partition also owns the 256-byte rolling hash. So the bytes depend on `-t`.
* **Two rounds.** The finders run over the chunk up to a limit and then over the rest: `n*4/5 & ~3` for `p`,
  `(n >> 2) * 3` for `P` (`-cd` does so only above 0x7ff and 0x3ff bytes). The replacement counter (`-cd`) or
  the chain budget (`-cD`) starts again in each round.
* **`p`** is a lazy parser that also looks at the next two positions' matches. In the original it can read the
  second round's first positions before they are written: a race of its own (quirk 86).
* **`P`** is a priced shortest path, over `min(T-1, (len + 0x200) >> 10) + 1` segments for T threads.
* **One worker.** From 8 MB these variants keep a single compressor, unless the input is mostly media files.

## Writing lzhds (-cD): what differs from -cd (milestone 4c, 2026-09-05)

`src/nz_lzhds_encoder.cpp` -- the "big object" FUN_08061760, mode 0 (modes 1 and 2 are the `p` and `P`
variants, below). Container, pieces, chunk kinds, filters, text pipeline, image path and the token
columns are exactly -cd's; the differences:

* **Match finder** (FUN_08061d00). Four rep offsets tried first (a 16-bit compare, then the word-wise
  extension; the rep wins unless a new offset is longer by two); a 256-byte rolling hash (K =
  0x104070b, table entries `(pos >> 8) | (hash & 0xffc00000)` stored at 256-multiples) for long
  matches; below 8 bytes a hash chain keyed by `((v >> 19) ^ v) & hmask`, walked with an adaptive
  budget (`depth`, kept across chunks: +1 per search below 64, +(gain/4) capped at 1024 on an
  improvement, -1/4 on a tag mismatch, halved when a candidate's first word differs). The hash
  RESTARTS at zero every chunk (`local_38 = 0` before the 256-byte sum); the object's slot is copied
  in and back but never read. Minimum length 4 (+1 while the last predictor run was over 399 bytes,
  +1 per distance class over 0x3ff/0x3fff/0x7fffff and over 0x40000/0x100000). After a match the
  chain gets the matched positions sparsely (one every 24 bytes over 63, every 525 over 1023).
  Candidates inside `[pos, end)` -- stale entries from a previous lap -- are refused. A candidate
  ending at the window's last bytes still compares byte 4 (a do-while), reading the zero slack.
* **Literals**: per-context (previous byte) MTF rank codes over 32 slots with a presence bitmap; a
  symbol not in the window walks `code = rank[code]` until a code >= 0x20 comes out and is inserted
  at slot 16 (the decoder mirrors the walk). A distance-selection model (16 candidate distances,
  128-row history of per-distance residual costs, re-picked every 7 literals) switches to
  **predictor runs**: the byte is coded as `residual_code[byte - byte[pos - d]]` (order < 5 adds a
  4-tap sign-LMS correction); runs under 200 bytes are abandoned and their raw codes restored from a
  256-entry ring; committed runs write three Exp-Golomb values (raw count since the last run,
  length - 200, distance - 1) into the side field, and the chunk ends with the trailing raw count. The
  cost tables (DAT_081b4020/4120) fold the magnitude and DOUBLE the folded value past 0x70.
* **The side field**: `[len byte][bytes]` right after the token bitstream, from an MSB-first writer
  of big-endian 32-bit words with 255 bytes of room.
* A chunk stored as raw bytes (over 255 bytes) re-initialises the 256 MTF contexts (vtable slot 4),
  matching the decoder's pure-literal reset.
* **Audio**: profile 0x20/0x10/3 -- planes 0 and 1 are order 32, run through the decoder's
  LpcBigPredictor core forward (residual first, then the same adaptation).
* **Routing**: outside an audio span the audio decision is only taken for chunks over 0x1ff bytes
  (it sits inside the image block's else); smaller chunks go to the LZ path. Same in -cd.
* **Memory line**: `0x210000 + window + 0x140040 + (hmask + cmask + 2)*4 + 0xe0080*threads +
  lrtable*4 + 0x30000` -- "nz_lzhds [4 MB]" for a 64 KB window.

## Writing lzpf (-cf/-cF): what the port reproduces (milestones 3a/3b, 2026-09-05)

The rules are in the code (`src/nz_lzpf_encoder.cpp`, `src/nz_lzpf_audio_enc.cpp`) with the original's
function names; the ones that took measuring:

* **Blocks and chunks.** The reader hands the compressor chunks of at most 1 MB; a chunk ends at a file
  boundary once 64 KB are in hand, and a file larger than 64 KB never joins a started chunk. Each chunk is
  one DATA record made of 32 KB blocks (the last one shorter). The block header varint carries
  `flags + size*8` (size 0x8000 written as 0), or `size*16 + 4 + image*8` for a prefilter block.
* **Block kinds.** Literal with flags 0 (the randomness score of 15-bit pair hashes is above 0xe8 and the
  first 256 bytes would not shrink under the parse) -- sparse hash backfill; literal with flags 1 (the
  parse ran but the side stream did not pay) -- dense backfill; flags 3 = bytecode + Huffman side stream
  with its u16 count, flags 2 = raw bytecode (the side stream failed for a bytecode shorter than the
  block); bit 2 = the exe filter was applied to the window copy (the metric: repeated E8/E9 targets in the
  first 8 KB, counted against the last four).
* **The parse** (FUN_0805a190) is greedy over the same hash table the decoder rebuilds (init 3, the window
  cursor starts at 4 with four zero bytes before the data); the escape 0xf7 tries a 16-byte-keyed long
  match only when the OUTPUT position is 4-byte aligned (an address quirk of the original, reproduced by
  tracking the block's output offset); a match of 136 bytes or more, or a long match, becomes the "last
  long match" the next block may resume at its head.
* **The side stream** (FUN_080757d0): Huffman lengths from the in-place tree with frequency scaling
  until the longest is 12; the code-length stream simulates four transmission modes at once and keeps
  the best score; the symbols are written MSB-first in 32-bit words; the mask table's entry 0 is 1.
* **Audio.** Per block the analysis job runs the probe (a RIFF/AIFF header, else the statistical detector),
  the decision and the exe metric; the probe has two copies -- the job's and the codec's -- and the codec's
  is replaced before every block, so the encoder's alignment carry survives only into a chunk's first
  block and a WAV's header bytes repeat as the prefix of every later block (quirk 54). A prefilter block
  is `[hdr byte][prefix bytes][misaligned tail][side stream per channel][side bits]`; the encoder declines
  (literal, flags 0) when that is not smaller than the aligned sample bytes. The models persist across
  prefilter blocks and reset after any other block.
* **Image.** A block whose first bytes are a BMP (BITMAPINFOHEADER, 24-bit, or 8-bit with the grayscale
  palette 0,0x10101,0x20202,...), PGM/PPM (P5/P6, height >= 64), TGA (type 2, 24-bit, descriptor & 0xdf == 0)
  or TIFF (II/MM, uncompressed, 8 bits, 1 or 3 samples) header with width in 128..0x3fff and height >= 128
  goes to the image model when the block's randomness score is above 0x32 -- and so does every later block
  while the image has rows left, whatever it contains. The block encoder first runs a gate over the first
  1016 bytes (vertical-delta sum vs 50 per byte for 1- and 3-byte groups; an LZ match count through a
  65536-entry table that is UNINITIALISED STACK, reused as the residual planes of the same call, so the
  previous image block's residuals are its initial content -- quirk 55; when 62.5 % or more matched, Huffman
  costs of context-novelty symbols vs vertical deltas). The block is `[hdr][prefix code byte(s)][width-1 u16
  unless the object's width already matches][prefix bytes verbatim][misaligned tail bytes verbatim][one
  Huffman stream per plane][side bits]` with the side bits opened by mode 2 and two zero flags; residual =
  sample - ((left + 1 + above) >> 1) over a 32768-sample ring, planar; declined (literal, flags 0) when the
  total is not below the aligned sample bytes. The image object (rings, row/column counters, format) persists
  across chunk boundaries and is reset after every non-prefilter block -- audio blocks do not reset it.
  The DECODER mirrors this per family: lzpf resets it on LZ/literal blocks only, -cd/-cD on every non-image
  chunk, -co/-cO/-cc on every non-image block (audio included), and the reset also re-initialises the four
  bit-count models when the profile's flag bit 0 is set.
* **Not reproduced:** thread counts other than -t1 (a reader/compressor race in the original, quirk 58).
  Below 8 MB, and without `-pN`, the port groups files the -t1 way at every thread count. From 8 MB with
  more than one thread, `-cf`/`-cF` split into one worker stream per thread, as the original does
  (min(files, threads) under the media rule), and each stream is grouped the -t1 way.

## Writing the optimum family (-co/-cO) and the CM (-cc) (2026-09-06 to 2026-09-23)

`OptimumEncodeSegment` (one template over the engine, for `-co` and `-cO`) and `CmEncodeSegment` (`-cc`)
write the blocks (`sfx_archive.cpp`), following the block analysis of the original's driver
`FUN_0808da10`.

**Records.** The codec record is three bytes, `{p0, enc(window) - 1, enc(block) - 1}`; `-cc` adds the
table-exponent byte. Inside a data record the blocks form a chain of segments tagged `(bytes << 4) | 0`,
and that tag IS the data record's own header: one record is one segment is one block. Writing a second tag
of our own made an archive two bytes longer and unreadable by both decoders.

**The block driver** (`FUN_0808d0b0`, `src/nz_optimum_seg.cpp`). It keeps a 1 MB staging buffer, reads until
it holds 0xff000 bytes or the stream ends, asks the segmenter where to cut and pushes the leftover back;
when the tail is too large to give back, the block stays whole. Cutting each 1 MB piece on its own, as the
port first did, put a block boundary every megabyte: a 1.1 MB file came out as six blocks where the
original writes four. Two consequences for the metadata: the reader asks for `0x100000 - held` bytes, and
two files that end before the same block share ONE 8-byte type-5 record. A detected audio span is forced
into a block of its own, so the segmenter is never called for a `.wav`. The `-cc` block is a flat 1 MB
(`0x0804d173`).

**The metadata flush.** The driver reads several times per block, and what a read produces -- the table,
mtime, permission and checksum runs -- waits for the next block: it is merged into one pending range and
written just before that block's data record, which is where the shared type-5 record above comes from. A
read that does not fill the staging buffer writes nothing, its metadata included. A block that ends in the
middle of a file has nothing pending, and the empty range must then keep its sentinel (start = the entry
count, end = 0), so that the next merge's `min()` takes the real first entry. Until e7c8973 the port
normalised the range in place to `[0,0)`, the next merge took `min(0, k)`, and the run re-announced every
entry from the first: a file that spans two blocks was listed in the next table a second time and its
checksum written twice, and neither binary could read the archive. `a -co -t1` of two 3 MB files is
enough; `-cO` and `-cc` too, at every thread count; archives written by v0.15.2-pre, v0.15.3-pre and
v0.16.0-pre are affected. A single file and small multi-file inputs were not affected by this defect. A
single file could still be written unreadable as a parallel container (`-cc` from v0.15.0-pre,
`-co`/`-cO` from v0.15.1-pre, to v0.17.0-pre); see [Status](#status-2026-12-23).

**The segmenter** (`FUN_0808c740`): an order-1 model over an 8-bit rolling context (`ctx = ctx * 32 +
byte`) walks the split positions from the end down, one byte moved per step, and takes the argmin of
left + right cost only if it beats the unsplit cost by more than `cost / 32 + 0x2000000` (1 KB at 4096 units per
bit). It refuses outright when `n <= lower + 0x1000`. The original builds its tables at run time
(`FUN_0808c410`) from the same fixed-point log2 as the CM's, and the port generates them the same way.

**The block analysis**, in the order the original runs it (and the port, `OptimumEncodeSegment`):

1. The exe metric (`ExeMetric / ((n >> 12) + 1)`). When the exe filter (dece, `FUN_08090360`) keeps the
   block, the text detector does not run and the block goes to LZ.
2. Otherwise the text detector (`FUN_08054b50` and eight predicates), the trial gate (`FUN_0808f8e0`: a
   sample of `min(n >> 3, 0x20000)`, bucket-coded after a BWT with and without the pipeline, the side
   streams counted with the candidate, refused when `baseline <= candidate + (candidate >> 10)`), then the
   pipeline.
3. When neither applied: the image block, then the audio block. The original skips audio once the image
   path took the block.
4. param1 (`FUN_0806e7a0`), then param2 (`FUN_0808ff20`), only when no text transform applied. The decoder
   undoes param2 first, which is why the two are easy to mislabel.
5. LZ or BWT (`FUN_0808d7f0`), not for an exe-filtered block: a sample of `min(n >> 3, 512 KB)` is coded by
   a fresh LZ engine with a 1 MB window (the compact `-co` engine even under `-cO`) and by the bucket coder;
   LZ only when strictly smaller; a sample the bucket coder cannot shrink goes LZ if LZ shrank it.
6. A BWT block with no text transform first runs param15 (`FUN_08083570`) and then param14 (`FUN_080bb3a0`)
   over the post-param1/param2 bytes. One rarity table, built over the block's bytes, serves both passes.

`-cc` runs the same chain without step 5 and without the BWT: every ordinary block is CM-coded, carries
`decr_param` 0 (a 1 would reset the CM model in the decoder), and a block the CM cannot shrink is STORED
(`param6` 0, no `size18`) rather than declined. Coding it and storing it anyway leaves the model where the
decoder's `NzCmFeedByte` leaves it.

**The filters**, each written next to its decoder:

* **dece** (the exe filter): four repeat-target caches and the run state persist across a run of dece blocks;
  the run base is masked to 23 bits (quirk 65, also a decoder fix); a new-target CALL is a net +1 byte, so
  the filtered block can be LONGER than its input and the driver takes it anyway (quirk 64). Side budget: a
  constant 0x108001.
* **param1**, the delta filter. Its format, read off the decoder (`NzAddBytesFilter`): 255 bytes verbatim,
  then triples (copy offset; if non-zero, a delta count and a start, the decoder adding 8 to the count); a
  zero copy offset ends the list. The decisions are taken every 100 qualifying bytes over three
  distinct-count models; quirks 61 to 63 and 75.
* **param2**, the u32 run collapse: the u32 twin of the bucket coder's byte-wise RLE, threshold six words,
  kept when `side + out < n - min(n >> 7, 0x800)`.
* **param14**, the LZ77 over a BWT block: hash bits `hb + max(0, 0x14 - (hb + 1))` with `hb =
  floor(log2(n >> 1))`, a side buffer capped at 0x80000, the chain fed for offsets 1..len-1 INCLUSIVE after
  a match. Its head and chain live at `in + 2n` in the original and are never initialised (quirks 67, 72);
  the port's own tables start with `head` filled with `~0`, which reads as empty, not zeroed (8495a53).
  The two thresholds are one table read six entries apart (quirk 68).
* **param15**, long matches whose sources are positions in the LZ engine's ring (the window of
  pre-post-filter bytes, which can reach into earlier blocks), not in a flat copy of the stream: the pass only READS the
  long-range index the window feed writes (`tag | (pos >> 8)` at every 256-aligned position of each fed
  span) and codes `fe f0`, the one's complement of the source as 4 big-endian bytes, and `len - 8` through
  param14's length coder. It is skipped while a flag at `codec+0x3f738` is up: the engine's set-up reset
  (`FUN_0806f4d0`) raises it once, and the first feed or LZ encode clears it, so only a BWT block that opens
  the stream skips it (the reset after a stored block leaves it alone), and it reads 256 bytes past the block (quirk 75).

**BWT blocks.** The forward BWT is a rotation sort whose output and primary index equal the original's.
Where two rotations are EQUAL (a block that is a whole number of copies of a shorter one) suffix order and
rotation order differ, and the original's order is the prefix-doubling one; the port keeps doubling for
those blocks and uses SA-IS elsewhere (b731ff7, output unchanged). Under `-t1` the bucket coder writes ONE
bucket, the whole block; the per-symbol split happens only multi-threaded. Its capacity argument is
`block_size * 5 + 0x100487`; the port passed the constant 0x600487 (the formula at a 1 MB block) until
v0.16.0-pre, so larger blocks hit the coder's guard and were stored raw. A stored BWT-kind block (`param6` 0) has no `size18` and no `param7` (quirk 69). A compressed
BWT block's `param7` is 0 under `-co` and 1 under `-cO` (18 of 18 blocks each); the decoder ignores it.

**The parsers.** `-co`'s `FUN_0806f8e0` and `-cO`'s `FUN_08083e90` (`src/nz_optimum_lz_parser.cpp`,
`src/nz_optimum2_lz_parser.cpp`) are forward dynamic programs over a node graph, rep offsets tried first,
the bt4 finder `FUN_08073ca0` second:

| | `-co` | `-cO` |
|---|---|---|
| node horizon | 0x120 | 0x1040 |
| match taken whole at | 0x20 bytes | 0x200 bytes |
| finder chain steps | 0x10 | 0x100 |
| literal price | lazily cached | from the eight-input mixer, no cache |
| price caches | literal, rep-select, length, distance class | length only |

* The original parses one flush, codes it, and parses the next against the model the coding advanced; the
  coder writes each symbol's real cost back into the cache it was priced from. Under `-cO`, coding a match
  writes 0xffff over that length's cached price (cells at `obj + 0x103b380 + len * 4`, + 2 for rep0, for
  `len - 2 < 0x100`).
* The finder's binary tree is sized from the BLOCK, not the window (`blocksize * 3`: 3 MB at `-m4m`). The
  encoder must set the block before the tree is built; until e250b2c it was left at the 1 MB default, and a
  2 490 368-byte block got half the original's tree.
* The finder is fed only by the window feed (`FUN_0806f530` -> `FUN_08082fa0`), never with the bytes a match
  swallowed, and a BWT block's bytes go into the LZ engine's window too. Beside the tree a long-range matcher
  keeps one slot per 256-byte position (rolling hash of the next 256 bytes, tag = its top 10 bits, stored
  only at `cur % 256 == 0`); its candidate is appended after the tree's, only if longer.
* An engine splits a block into chunks of at most 0x8000 bytes, and the parser runs once per chunk.
* Two catalogued defects of the original's cost model are reproduced: a match of 0x101 bytes or more
  prices as free (quirk 59), and two of the price caches are keyed more coarsely than the prices they hold
  (quirk 60).

**The CM coder** (`NzCmEncode`, `src/nz_cm.cpp`) is the decoder with the range decoder replaced by a range
coder fed each byte's bits MSB first; `CM_Input_Bit` never reads the coder, so nothing else changes. The
flush is ONE byte.

**Audio blocks** (`decr_param` 2). The decision is shared by the three codecs and the coder is per codec.
A block is tried as audio when the probe says an audio span is in progress, after a re-probe, or when the
headerless test (`FUN_08081760`, the lzpf `AudioDecide`) says yes; the payload is accepted when
`payload * 0x11 < estimate << 4`, the estimate being `FUN_08052ec0` over the first 64 KB scaled to the
block, recomputed exactly over the rest only when the payload already beats the scaled figure; inside a
span in progress the raw size is the bar. `mode2_type` is 1 when no audio span was in progress (and when a
new RIFF starts more than 1 MB before the current span's end): the decoder resets its model on it, so the
encoder resets before coding in that case, and after any block not written as audio. The reference encoder
`FUN_08081c40` refuses a chunk whose payload is not strictly below the aligned sample bytes, and one refused
chunk refuses the block. Getting either rule wrong produced archives the original decoded to wrong bytes.
Its decisions are not a cost search: candidates are compared with a 3 % threshold (`best * 0x21 < first *
0x20`); the shift is searched, not computed (`FUN_080535e0`, then `FUN_08053780` over the candidates 12..14
with the winner incremented by one, which is why the side bits are always 5..7); and every cost is a sum
of `BSR(|v| + 1)`.

**Image blocks** (`decr_param` 3), tried before audio and only when neither the exe filter nor a text
transform applied. The payload is chunks of 0x10000 output bytes, the detector re-run at the head of each
chunk on the bytes that are left; one declining chunk kills the block, and the first chunk must also beat
the entropy estimate of itself when the profile's `flags & 1` is set. The gate window is 64 KB in the
optimum family (`flags & 4`) and 1 KB otherwise. A chunk below 0x180 bytes is stored verbatim, the rings
advancing as if that many zeros had been coded; when a block ends inside a pixel both rings advance. The
image profile is `0x07` under `-co` and `0x0f` under `-cO`/`-cc` (bit 3 is unread by the decoder).

**The `[N MB]` figure**: `-cO` prints exactly 16 MB more than `-co` (measured at three budgets); `-cc`
prints `LegacyCmFamilyWorkingSet(window) + 0x280000`, a constant fitted to 13 measured points, which pin it
to `[2 582 974, 2 714 046)`.
