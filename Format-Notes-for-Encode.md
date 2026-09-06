# Format notes for the encoder

Everything the decoder had to learn about how a NanoZip 0.09a archive is laid out, in one place,
because the encode phase has to write it all back. Each statement here is either measured against
`nz 0.09 alpha/Linux32` or transcribed from its decompile; the file and line references point at the
port, where the same facts sit next to the code that uses them.

This page is a reference, not a tutorial: it says what the bytes are, not how to compress well.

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
| 10 | `u32le` output offset of the slice the preceding table entry introduced |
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
* `p2` is the **block size**, the same byte-float. The decoder only needs it for the `[N MB]` figure
  on the `Compressor` line -- which is computed from the block, not the window (quirk 46) -- but an
  encoder has to choose it, and it is what bounds every block below.
* `-cc` adds a fourth byte: high nibble + 20 and low nibble + 18 are the two CM table size exponents.

## Blocks

Every codec stream is a chain of `[stream tag][block][block]...`, where the stream tag is the record
framing itself (`(size << 4) | 0`) and each block carries its own header.

**The optimum family** (`-co`/`-cO`, and `-cc` with its own variant): a 4-byte little-endian header
(payload size), then per-block flags that select the post-filter chain -- `decr_param` (0 BWT, 1 LZ,
2 audio, 3 image), `param6`, `param2`, `param1`, the text-transform mask, `dece`, `param14`,
`param15` -- and then one **check byte per decoding stage**, consumed last-in-first-out. A stage's
check byte is `Fletcher32(stage output) % 255` (`FUN_080c0220`); the stages, in the order the bytes
appear, are payload, entropy-decoded BWT buckets, inverse BWT, param14, param15. An encoder must emit
them or the original's decoder rejects the block -- and they are also the fastest way to find out
which stage a port gets wrong.

**The text-transform mask** dispatches, in this order: 0x80 param14, 0x10 tt16-number, 0x08 word
dictionary, 0x04 html, 0x02 insert-linefeed, 0x20 line-RLE, 0x40 chess/PGN, 0x01 CR to CRLF. The
tt16 and insert-linefeed transforms read a dedicated arithmetic side stream, which the block header
carries as a varint-prefixed string; the others take none. `-cd` chunks have no field for a side
stream, so those two bits cannot appear there.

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

An input above ~8 MB becomes a parallel container (marker flag 0x0f). Each worker writes its own
record run into the same chain, tagged with its stream id through the type-15 extension:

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

## Metadata

* **Timestamps** are stored as epoch seconds **minus the writer's UTC offset**, and read back as
  stored **plus the reader's** -- so an archive moved between zones shifts (quirk 31). Zero means
  "no timestamp" and is left alone on extraction.
* **Permissions** come from the type-4 runs; absent means "not stored", which the original then
  extracts as mode 0600 and lists without a permission column. Setuid and sticky bits survive. A
  Windows encoder writes type 3 instead, and the Linux original maps those attributes to a mode
  (0400 read-only, 0600 otherwise) -- so an encoder has to pick the record its platform writes.
* **Directories** are not stored at all: they are recreated from the paths, always with mode 0700.
* **Symbolic links and unreadable files never reach an archive** -- `a -r` skips them silently
  (quirk 45), so an encoder has nothing to write for them.
* An **empty file** is a normal entry of size 0 (its checksum field is `ffffffff` for Fletcher32).

## Self-extractors

`w32c` writes a Windows PE stub (`nz_w32c.sfx`, 120 KB) followed by a normal archive. The decoder
finds the archive by scanning the PE headers for the end of the image (`LegacySfxDataOffset`), so an
encoder only has to append. `l`, `t` and `x` behave exactly as on the `.nz` inside
(`tests/sfx_exe.sh`).

## What this port writes today

`RunAddNativeLegacyStream` (`sfx_archive.cpp`) writes a legacy container with **stored** payloads
only: the codec record, one filename table, the metadata records and one type-0 data record per
file, no compression and no type-2/4/10/15 records. It is enough for the original to list and extract
the result, and it is the skeleton the encode phase grows into. The separate `NZR1` container this
port could also write is **not** a NanoZip format -- the original cannot read it -- and the encode
phase removes it.

The first step of that phase is not code but a harness: compress the same input with the original and
with this port under every codec, and compare the two archives byte for byte. Anything the original
writes that this page does not explain shows up there.

## A stored LZ block cold-starts the -co/-cO model (measured 2026-09-04)

In a `-co`/`-cO` stream the LZ engine's adaptive model persists from one LZ block to the next,
including across intervening BWT blocks (`decr_param=0`) -- streams with `LZ BWT BWT BWT LZ` decode
with the model carried over. A **stored LZ block** (`decr_param=1, param6=0`: the payload is the
output, no size18) is the exception: after it the model starts cold, so the next LZ block of the
stream is decoded from the initial tables, not from what the previous LZ block adapted. A stored
BWT-kind block (`decr_param=0, param6=0`) does not reset anything. The window (ring) is fed by every
block kind and never reset. Measured on a 130 MB `.cab` as `-co -p16` where exactly one worker
stream had `ST LZ ST BWT BWT BWT LZ LZ`; fixture `co_stlz.nz` (`LZ ST LZ`) in the verification
package. An encoder that stores a block must therefore reset its own model at that point, or its
next LZ block will not decode.

## Writing a store container (measured 2026-09-05, milestone 1 of the encode phase, 8b0af78)

What `a -cn` does, byte for byte (`tests/encode/oracle.sh`, 28/28 identical):

* **The header is two records.** `ae 01 "NanoZip 0.09 alpha"` is a type-14 record (varint `(18 << 4) | 14`)
  holding the signature; `1f 0f 09` is a type-30 record (15 + extension byte 0x0f) with payload 0x09.
* **The file scan.** Per argument: readdir of the directory part, fnmatch of the pattern against every
  name, regular files appended in readdir order; a directory that matches is recursed with `*` under
  `-r` (`.` and `..` skipped; `a -r x.nz .` stores names without `./`); "No files found with <arg>"
  when an argument matched nothing; no argument at all means `*`.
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
  omitted altogether when every mode in the run is 0600; uid then gid (types 8/9, u16) under `-fo`;
  then the checksums (type 5/6/7; 2 bytes for crc16, 4 otherwise) of the files that END inside the
  block, a 0-byte file's Fletcher being ffffffff. Every one of these emitters buffers 32768 bytes
  and splits its record there (the source of quirk 43).
* **The codec record** is `[p0][enc(window) - 1]` for store, lzpf and lzhd; `-co`/`-cO` add
  `enc(block) - 1`; `-cc` a fourth byte `(a << 4) - 0x52 + b` from its two table exponents.
* The store never splits the work into worker streams on its own (the driver forces one worker for
  p0 == 0; the 8 MB threshold applies to the compressing codecs): a parallel store exists only with `-pN`.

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
* **Window and memory.** `window = per < 0x8000 ? 0x10000 : bytefloat(enc(per))`, the codec record's
  second byte `enc(window) - 1`; the `Compressor #k` figure is `0x210000 + window + finder (bmask*4 + 0x10)
  + 0xe0080 * threads + 0x30000`, threads = min(-t, host).

## The `-m` budget and the window (FUN_0804cec0, measured 2026-09-05 night)

`window = bytefloat(min(input, reduced(budget)))`, both operands capped at 0xf0000000, and 64 KB when
the result is below it; `bytefloat` rounds to the NEAREST representable value ((v + 0x8000) >> 16 units,
then the 4-bit mantissa rounded half up). `reduced`: the budget for the store and `-cf`; `budget -
64 MB` for `-cF` (0 below); `budget - budget/4 - budget/16` for `-cd`; `budget - budget/4 - budget/8 -
budget/16 - budget/32` for `-cD`. The console's `memory: N MB` is the budget itself, half-up MB
(`-m256k` prints 0). 100 archives (5 codecs x 20 budgets) identical.

## Writing lzhds (-cD): what differs from -cd (milestone 4c, 2026-09-05)

`src/nz_lzhds_encoder.cpp` -- the "big object" FUN_08061760, mode 0 (its modes 1 and 2 are the
optimum LZ codecs). Container, pieces, chunk kinds, filters, text pipeline, image path and the token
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
  256-entry ring; committed runs write three Exp-Golomb values (raw count since the last run, length
  - 200, distance - 1) into the side field, and the chunk ends with the trailing raw count. The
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
* **Not yet:** thread counts other than -t1 (a reader/compressor race in the original).
