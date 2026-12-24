# Reverse engineering approach

## Tools

| Tool | Purpose |
|------|---------|
| **Ghidra 12 headless** (12.0.4 / 12.1.3) | Decompile stripped ELF; batch-export C pseudo-code per function |
| **GDB 16** (linux32 ELF, x86 host) | Dynamic tracing: register dumps at breakpoints, memory captures, bytecode extraction; Python scripts that print one line per decision |
| **objdump / readelf** | Quick disassembly, section layout |
| **Custom C++ unit tests** | Validate each ported function against GDB-captured ground-truth vectors |
| **Python scripts** | Parse binary stream dumps, compute expected outputs for test vectors, align and diff two trace streams |
| **The port's own traces** | Env-gated switches (`NZOPT_*`, `NZO2_*`, `NZCC_*`) print the same quantities the GDB scripts read out of the original, in the same shape, so the two outputs diff line by line |
| **perf** | Profiles of both binaries: `--sort srcline` on a `RelWithDebInfo` build, `-e page-faults` for memory-shaped costs (see [Profiling against the original](#profiling-against-the-original)) |
| **LD_PRELOAD malloc tracer** | A backtrace for every allocation over 64 MB (`/mnt/IA_LAB/agentes/NZ-RE/hprof/`) |
| **ASan + UBSan, TSan builds** | Memory safety of every new corpus kind, fuzzing on corrupt input, races in the parallel paths |
| **`ghidra_array_audit.py`** | Flags pointers whose store width disagrees with Ghidra's guessed pointee (`/mnt/IA_LAB/agentes/NZ-RE/nanozip-re/tools/`; review of its hits in `tools/ARRAY_AUDIT_REVIEW.md`) |

## Workflow

1. Identify the target function address in the 32-bit ELF (`linux32/nz`).
2. Export Ghidra decompile.
3. Set GDB breakpoints, run the original binary on a known fixture, capture register/memory state.
4. Port the function to C++ in the matching `src/nz_*.cpp` (container code in `sfx_archive.cpp`).
5. Write a unit test under `tests/` with the GDB-captured vector.
6. Run the full coverage matrix to confirm no regressions.

The 32-bit binary is the primary reference because Ghidra's 32-bit decompile is more readable (fewer
pointer-width artefacts) and GDB gives exact struct offsets.

A GDB-ground-truth-vs-port-comparison technique recurs throughout this project's history (see
[Changelog](Changelog) for many concrete instances): when a ported function looks structurally correct but
produces wrong output on some real inputs, capture the real binary's actual internal state at a specific point
via GDB, then replay/compare against the port in isolation (a small standalone harness) rather than guessing from
the decompile alone. This has found subtle one-line bugs (wrong shift direction, wrong loop bound, wrong table)
that pure code review missed. The encode phase turned it into a standing method: see
[Capture decisions, not output](#capture-decisions-not-output).

Reference source, when available, is also compared line-for-line: `encode_su/nzdec_v0.7z` is a community reference
decoder (Shelwien et al.) covering some but not all codecs — where it exists, diffing the port against it directly
is cheaper and more reliable than a GDB session (this found the `AddBytesFilter`/`BitReader` word-boundary bug, for
example). Where no reference exists for a given codec path (most of `-co`/`-cO`'s real LZ/CM engines, `-cd`'s real
coroutine token-LZ), GDB against the real `linux32/nz` binary is the only source of ground truth — the *community*
reference decoder's own addresses/architecture assumptions do not correspond to the real linux32 binary's internal
structure and have led this project astray more than once (see the `-co`/`-cO` "`DecLZ` is not called at all"
finding in the changelog).

## Real-world corpus testing

`tests/native_only_v2.sh`'s small synthetic corpus (12 fixtures: random bytes at four sizes, lorem ipsum, repeats, zeros, two text files, one WAV and two mixes) is
useful as a regression tripwire but is too narrow to catch bugs that only manifest under real-world content
variation (bit depth, channel count, text shape, side-stream byte alignment, ...). `tests/real_corpus_sweep.sh`
sweeps an arbitrary directory of real files (each compressed with the original, extracted by both binaries and compared byte for byte; there has been no bridge since adbbb18, 2026-09-02, and `NZ_NO_BRIDGE` is ignored), grouping failures by the
native binary's own decline reason so gaps are triageable by root cause. Sweeping a real
file-format sample collection against this project over two days (2026-07-29/30) found five genuine, previously-hidden bugs in code that had
been believed "done" (see the 2026-07-29/2026-07-30 changelog entries) — this is now considered one of the
highest-leverage activities available on this project, and worth returning to periodically as more codec paths
get closed.

What a sweep cannot show, each learned from a defect it missed:

* **Paths the corpus never takes.** A byte-exact corpus says nothing about a branch no file in it reaches.
  Two audio-writer defects of the `-co`/`-cO`/`-cc` encoder produced archives that the ORIGINAL decoded to
  wrong bytes, and only appeared once the image-block work sent ordinary files through the audio decision.
  The check that found them: encode with the port, extract with the original, compare to the source
  (`/mnt/IA_LAB/agentes/NZ-RE/imgsweep/rt.sh`). Run it on every new corpus kind.
* **Cross-block state, when each file exercises a feature once.** A decoder that resets state the original
  carries (or the reverse) passes every one-image, one-audio-run file. The encode oracle's multi-file
  cross-decodes (`gray.tif a.txt pic.tga`) found that the image model's reset rule differs per codec family,
  which a 3000-file sweep of one image per file never could.
* **Scale.** 24 272 byte-exact decodes over 3037 files contained no entry over 4 GB and no run over a
  minute; one user's report of a 4.6 GB archive then exposed four reader defects in an evening
  (v0.12.1-pre, reproduced on a 4.4 GB stand-in), and the archive itself, once it arrived, more
  (v0.14.0-pre to v0.14.2-pre). A "large file" claim needs a
  single record of 256 MB or more, an entry over 4 GB, and a 32-bit build (see
  [Size narrowings](#size-narrowings-above-4-gb)).
* **Memory safety.** A byte-exact result over undefined behaviour is still undefined behaviour. Run each new
  corpus KIND (not merely more files) under ASan + UBSan before recording a pass rate: adding executables
  to the `-co` corpus found a one-byte read before the block in param1 on every one of 47 files that had
  been byte-identical, and a heap overflow in the exe filter's output buffer.
* **Shapes a user makes and no suite does.** Four defects fixed in v0.17.0-pre (2026-09-23) had passed
  every suite, because no suite built the shape: more output files than the process may keep open (a
  `-co` archive of 2000 files wrote 253 of them under a 256-descriptor limit); a name collision under
  `-forceout` or `-sp` (an empty entry created last truncated a real file to 0 bytes); a `-t1` archive of
  several blocks, one of them holding only 0600 files (that block has no permission record, and the port
  refused the whole attribute set); and several files where one spans two `-co`/`-cO`/`-cc` blocks and
  another follows (neither binary could read the archive). The encode oracle's multi-file inputs are small
  and every corpus sweep writes one file per archive. Each shape now has a suite that builds it with the
  original (`tests/parity/sink_files.sh`, `tests/parity/multiblock_attrs.sh`,
  `tests/encode/multifile_sizes.sh`), and each suite fails on the previous release.

And two bookkeeping rules: re-test a sweep's failures with the CURRENT binary before investigating (three of
the four failures one frozen-binary sweep reported were already fixed), and re-measure a named failure list
before spending a day on it (a backlog entry of "2 of 289 files" named one file that had been closed for days
and missed one that differed).

## Measure first, and read old layouts the old way (2026-09-23)

Three rules from the v0.17.0-pre fixes:

* **Measure the original's unit before designing around it.** Streaming `-cf`/`-cF` single containers to
  disk needed the unit in which the original commits output. A review measured it on the original before
  the design was settled: flipped 88 % into record 4 of a chain of 1 MB data records, the original writes
  exactly 4 194 304 bytes, the completed records, and not the further ~0.9 MB of blocks before the flip
  that a per-block flush would have left. Where the outcome cannot differ from the buffered path (the
  sink is up, so not `l` and not NZ_SAFE; the entries tile the output; each entry with a checksum is
  judged on its own; the output fits `size_t`), the port now hands over one completed data record at a
  time; otherwise it decodes into memory as before (5be60d5). The parallel writer's units
  ([below](#the-parallel-writer-2026-09-04)) differ by codec and were measured on the original too.
* **Measure a platform limit; do not assume it.** The working assumption was a lower descriptor limit on
  Windows. Measured on Windows 10, its C runtime stops at about 2048 open files, not 512: v0.16.0-pre
  extracted 2000 files there and wrote 2045 of 3000. 512 is the limit on stdio `FILE*` streams. The usual soft
  limit on Linux, 1024, is the lower one.
* **Add a second reading; do not replace the first.** A block of all-0600 files omits its permission
  record (see [Format notes](Format-Notes-for-Encode#attribute-records-of-a-multi-block-archive-measured-2026-09-23)),
  so the records had to be placed block by block. Doing that for every archive broke parallel containers,
  where one permission record covers all of a stream's tables: 200/240 in `tests/checksum_modes.sh` on the
  first attempt. The port now reads the records as one run per stream first, exactly as before, and places
  them block by block only when that reading is not consistent; a failed attempt writes nothing, so the
  second starts clean (efb84ac). Every layout that parsed before parses the same way: checksum modes
  240/240, 144 multi-file trees and 72 listings, and the single-container damaged-archive suite gave
  identical output before and after all of the day's changes.

## Key findings

- **LZPF block format**: three-mode varint header dispatching literal / LZ77 bytecode / prefilter+arith. LZ77 opcodes `0xf5–0xf8`. Arith-coded side stream when `uVar9 & 1 == 1`.
- **lzpf variant A vs B**: variant A = 13-bit hash, opcode threshold `< 0xf6`; variant B = 24-bit hash + 8 KiB byte-context buffer, opcode threshold `< 0xf5`, adds opcode `0xf5`.
- **Sliding-window dict**: size = `bytefloat(p1 + 1) × 64 KiB`, the same mantissa/exponent byte as the `-cd` ring and the `-cc` window (see [Format notes](Format-Notes-for-Encode#the-container)); it equals `(p1 + 1) × 64 KiB` up to `p1 = 31` and grows faster above (`p1 = 33` is 36 units, not 34). 4-byte left-pad; cursor initialises to 4; wraps to 0 when `capacity < cursor + 32768` (`FUN_080b6bb0`, shared by the compressor and the decoder). The tail, from the cursor to 32 KB past the capacity (`[cursor, cap + 0x8000)`), is zeroed on the FIRST wrap only: the zeroing is gated by a flag at `+0x1005c` that only the reset `FUN_080b6c60` sets (the one store of 1 in the binary, `0x80b6cc1`) and the first wrap clears. From the second lap on, the bytes past the cursor are the previous lap's, and a stale hash entry can match into them. The port's compressor had this (`State::Wrap`); its decoder zeroed on every lap until v0.17.5-pre and decoded such a match as zeros (`tests/lzpf_ring_laps.sh`: 15/30 original archives read correctly before, 30/30 after).
- **Hash table init = 3**: variant-A 8192-entry table initialises to `3` in the legacy binary, not `0`. Using `0` causes wrong `local_50` values for f6/f8 opcodes in early blocks.
- **last_lz_dest reset**: resets to `−1` per block (stack local in `FUN_08097570`), not persisted across blocks.
- **Multi-stream chain**: large `-cf` archives embed multiple `[tag][data]` segments; dict + hash table state persists across all segments.
- **Arith decoder** (`FUN_080a4ea0`): two-pass Huffman code-length reader (`FUN_080a41d0`, 480+ lines ported), canonical Huffman build, MSB-first 32-bit-cache bit reader. Two non-obvious bugs fixed: `RangeCoderFinalize` must call `ReadBits(remaining_bits)` after rewinding cursor; `BuildHuffman` length_table must escape to 9 once length > 8.
- **CM text-transform `tt_flags=0x10`** is the NUMBER transform (`src/nz_texttransform_num.cpp`), not a word list; the word dictionary is `0x08`. The blocker recorded here on 2026-06-01 was, as suspected, in the CM decoder, and it was one line: `CM_Input_Bit` computed `factors[0] / 16` (truncating division) where the reference has `factors[0] >> 4` (arithmetic shift). The two differ for negative values; the one-unit drift flipped a later zeroing condition, and the prediction went wrong from byte 26. Fixed 2026-06-08. The ground truth that pinned it on the decoder: GDB at the transform entry `0x080a3340`, whose input buffer is the CM decoder's real output (99.95 % printable text where the port produced garbage).
- **The `-cc` decode routine did not need to be located.** The documented CM engine addresses (`0x0809e600`, `0x080a5c70`) and the dispatcher (`0x080aa850`) do not execute during `-cc` decompression in this build (`0x080aa850` is hit once with `method byte = 0` and returns). The bug above was found without them: a differential trace against the reference CM compiled standalone (`encode_su` `NZ_CM.cpp`) as a byte-exact oracle gave the first divergence at bit 211. When a compilable reference exists for a component, a harness around it is faster than hunting its address in the stripped binary.
- **lzpf stereo-split inter-channel predictor `FUN_08096e20` (2026-06-02 / 2026-06-03)** — part of the stereo `-cf` path, but not the cause of its audio gap: the one stereo fixture keeps the gate bit G at 0, so the LMS never runs on it. The gap closed 2026-06-20 in 574b2b2. Its root cause was one arithmetic call where the original makes two per-channel calls, each with its own Huffman header. The other fixes were the predictor-init bit layout, per-channel LPC state and the mid/side reconstruction. `-cF` also needed an 8-tap LPC (0ad7546, 2026-06-21). Mono is fully native byte-exact. Stereo was decoding (header OK, `decode_ok=1`) but produced wrong samples from offset 44, which was first put down to the native path skipping inter-channel decorrelation. The function is a 2-stage cascaded sign-sign LMS 4-tap adaptive predictor (MMX path + scalar fallback at `0x8097199`); primitives: predict `0x80beaa0`, update `0x80beae0`, base-predict `0x80be8e0`, base-update `0x80be820`. Driver: ch1 predicts from 0; ch2 predicts using ch1's **reconstructed** sample (inter-channel). An approximate port landed 2026-06-03 (073bf2b). Its "byte-exact on a synthetic stereo WAV" result was not native, because the stereo fixture had decoded through the extract bridge. The "100 %" prefilter estimate recorded with it was cut the same day to "100 % single-file, bridge on multi-stream" (968395e), and on 2026-06-08 to "mono native; stereo bridges" (1492da8). The exact scalar port of `FUN_08096e20` and its four helpers is `ApplyLmsInterChannel` in `lzpf_arith.cpp` (1492da8, 2026-06-08). `LmsObject` was rewritten to the real 0x2070-byte two-stage layout (2 objects per block) and verified byte-exact by calling the original's function under GDB on 5 residual sets. End-to-end stereo became native later: `-cf` on 2026-06-20 (574b2b2), `-cF` on 2026-06-21 (0ad7546), and four more real-audio defects were fixed on 2026-07-29 (2100b85).

### The parallel writer (2026-09-04)

Measured on 112 damaged `-p4` containers (8 codecs, 7 corruptions, single- and multi-file) with
strace, GDB and per-slice diffs of the output. A `-pN` archive is written by its **workers**: each
opens the output file itself (one `open O_CREAT|O_TRUNC`, then one `open O_WRONLY` per other worker)
and writes its stream at absolute offsets. Hence a failed stream leaves a **hole of zeros** the size
of its slice, or a short file when it was the last slot. Flush units: the CM family per codec block,
lzpf per member segment, `-cd`/`-cD` per file group (a filename table's files); a status error keeps
nothing of the unit in flight, a stream that merely ends short flushes what it produced. A group's
first file is created, empty, when the worker starts the group, the group's later files when bytes
reach them; groups after a failure never appear; the other workers carry on. Slice checksums (one
per table entry, the values listed in table order and possibly split over several type-5/6/7
records) are verified as each slice completes and a mismatch prints `Checksum mismatch [stored
computed]: <file>` with the slice's values under the file's name, then the normal footer. A status
error prints `code status·256 + slot`; plain `status` only when a later record step of the same
slot noticed it first (`FUN_08092470` returns `slot+0xe8` at entry). A data record cut by the end
of the archive is never dispatched (a `-cn` worker copies its bytes and zero-pads the slice, its
checksum computed over the padded slice, `ffffffff` when nothing arrived); the cut worker reports a
codec-specific short-end status: `-cc`/`-co` `Unexpected end of file`, `-cO` 100, lzpf 2 (4 when a
whole group had no data left), `-cd`/`-cD` 4 (1). Inside a parallel stream the lzpf worker does not
stop at an overrun; it clamps and reports at the next header (4 or 2). A multi-file container's
type-1 record is a **table** of (size, name) pairs, one per file the block starts — reading only the
first pair made every compressed codec decline multi-file `-pN` archives with several files per
stream. Reproduced in `sfx_archive.cpp` (`namespace psink`); tooling in
`tests/parity/corrupt_compare_parallel.sh` (in the repository since 4873bcc, 2026-09-04; since 317d423, 2026-09-23, it defaults to the fixtures `make_fixtures.sh` writes and stops on a missing one) and `~/.cache/nzre_tools/cli_parity/ERROR_CODES.md`.

## Reading the original's entry list (2026-09-04)

The `l` command walks a singly-linked list: at `0x8049618` (inside the listing loop of the big
`FUN_080483b0`) `%ebx` is the current node and `*(unsigned int*)$ebx` the next one. A node is

| offset | field |
|---|---|
| 0x00 | next node |
| 0x04 | size (64-bit, low then high at 0x08) |
| 0x0c | mtime |
| 0x10 | checksum |
| 0x14 | pointer to the name |
| 0x18 | name length |
| 0x20 | permissions (`0xffff01b4` = 0664) |

The list head is the `next` word of a sentinel that lives on the listing function's **stack**, so its
address is stable for a given command line. Read it once:

```
break *0x8049618
commands
  silent
  printf "SENTINEL=%p\n", $ebx
  continue
end
run l <archive>
```

then watch it from the start of the program to see every insertion **in creation order**, with the
name of each node:

```
break *0x80483b0
run l <archive>
watch *(unsigned int*)<sentinel>
commands
  silent
  set $h = *(unsigned int*)<sentinel>
  if $h != 0
    printf "CREATE %p %s\n", $h, *(char**)($h + 0x14)
  end
  continue
end
continue
```

Entries are **prepended**, so the listing is the reverse of creation order, and the first entry of
all never writes the head (the list was empty). A `bt` at the head write named the writer:
`FUN_080922a0(dst, src)`, the **merge** of one worker stream's entry list into the global one. Breaking
at its entry and walking both lists (header at `obj+0x60`: `[0]` = sentinel node = header+8, `[1]` =
tail node, `[3]` = count; a node's first word is the next node, and the "current" entry of an iterator
`p` is `*p`, so walk `p = hdr[0]; while (p != hdr[1]) { e = *p; ...; p = e; }`) gave the whole rule:

* streams are merged in **stream-id order** into an initially empty global list;
* the merge walks the stream's list (table order) collecting a run; an entry with flag `0x21 & 0x10`
  -- a slice of a file split across streams, i.e. a table followed by a type-10 offset record, set on
  the offset-0 slice too -- ends the run: the run is spliced at the **head** of the global list in its
  own order, then the slice is looked up by name in the global list and, if found, its size is added
  to that entry and its checksum word zeroed (the listing's `n/a`) and the slice freed; if not found it
  starts the next run. The remainder of the stream is spliced at the head as well.

`-p3` of five files: s0 `[c.dat* b.bin]`, s1 `[e.md* c.dat* d.log]`, s2 `[e.md* a.txt]` (`*` = split)
-> after s0 `[c.dat b.bin]`, after s1 `[d.log e.md c.dat b.bin]`, after s2 `[a.txt d.log e.md c.dat
b.bin]` = the original's listing. Ported 8a3fd75; quirk 52 reproduced (240/240 in
`tests/checksum_modes.sh`). Script: `~/.cache/nzre_tools/cli_parity/parallel_list_merge.gdb`.

Two GDB traps met on the way: a user-defined command splits its arguments on whitespace, so
`walk *(unsigned int*)($esp+4)` arrives as two arguments -- put the value in a convenience variable
first; and `$ss` is the SS segment register, so `set $ss = ...` fails with "Couldn't write registers".

## The encoder's oracle is the original's `a` (2026-09-05 onward)

`tests/encode/oracle.sh` builds one deterministic source tree, runs both binaries' `a` with the same
switches in the same directory, compares the archives byte for byte, then has each binary decode the
other's archive. The cross-decode is a decoder test for free: the per-family image-model reset rule
above was found by it. 135 of 135 archives are byte-identical and cross-decode both ways (verified
2026-09-23).

Rules for any comparison against the original, each paid for once (the harness itself applies the first
and the third):

* **`-t1` on both sides.** Above one thread the original's own archives are not reproducible run to run
  (quirk 58): the same two-file input gave 425 590 bytes on some runs and 425 599 on others. Run the
  original twice on an input before calling a difference ours. Extraction has a case of its own:
  `x -forceout` over a parallel container keeps whichever worker finished last, so the original's result
  changes from run to run.
* **Read `docs/ORIGINAL_QUIRKS.md` before investigating a difference.** Quirks 58 and 72 were each
  re-derived from scratch by someone who had not, and one of them was written into a draft release note as
  a defect of the port before the catalogue was checked.
* **Regenerate the original's archive in the same run.** A stale fixture made with other switches cost an
  hour. A new oracle fixture goes into the generator's utime list, or its mtime differs between the two
  trees and the archives differ by one record.
* **`nz a` takes the archive first.** A helper that appended the archive after the files archived the wrong
  thing without an error.
* **Build both sides of a byte comparison the same way.** An archive made with an absolute path against one
  made with a relative path differs by exactly the path's length, and made every injection experiment on
  one file look like it failed by 41 bytes.

## The decoder is the encoder's spec

The optimum-family and CM coders were written backwards from decoders this project had already made
byte-exact, in two steps:

1. **Make the decoder's block loop bidirectional.** `RunBlock<IO>` is templated over the bit source:
   decoding reads each bit from the range decoder, encoding codes the bit it is handed. Then a recode
   harness decodes a real archive of the original, records each block's decisions, re-encodes the block
   from its starting state and compares the payload: `NZOPT_RECODE=1` (`-co`: 21 of 21 package blocks and
   118 of 118 mixed-corpus blocks at the first build), `NZO2_RECODE=1` (`-cO`: 451 blocks of 294
   archives), `NZCC_RECODE=1` (`-cc`: 513 blocks of 294 archives). The CM is the simplest case:
   `CM_Input_Bit` never reads the coder, so the encoder is the decoder with the range decoder replaced by
   a range coder. Its flush is ONE byte; four made every payload exactly three bytes too long.
2. **Only then port the decisions** (the parser, the filters' choices), with the coder already proven.

Forward passes live next to their decoders (`NzTextTransformHtmlEncode` in `nz_text_transform.cpp`,
`NzExeFilterEnc` in `nz_exefilter.cpp`, param2 in `nz_postfilter.cpp`) so they reuse the decoder's
private tables and models. The exe filter's encoder was byte-exact on its first run for this reason;
its only failures were the harness resetting the run state per block.

## Capture decisions, not output

The technique behind most byte-exact pieces of the encoder: break where the original MAKES a
decision, print the operands and the outcome, print the same from the port under an env switch, and
diff the two streams. The first differing line names the rule. An output diff says only that something
went wrong somewhere before the first differing byte.

| What | Original (GDB) | Port |
|---|---|---|
| param1's decisions | `break *0x0806ec54`: position `$ebx`, run length `0x6c(%esp)`, mode `0x7f(%esp)`, the three counts at `0x4eec4/8/c(%esp)` | `NZOPT_TRACE_P1DEC=1` |
| param1's regions | `break *0x080bca40`, arguments at `esp+8/12/16` | |
| param14's per-position choices | `break *0x080b9f8d`: length `0x100(%esp)`, slot `0xf8(%esp)` | |
| the segmenter's cut | `break *0x0808da10`: `*(unsigned*)($esp+12)` is the block length the original chose | `NZOPT_TRACE_SPLIT`, `NZOPT_SPLIT_AT=<pos>` |
| the number transform's trial | `est_in` / `est_out` / aux at `0x080595a4`; the histogram it prices at `0x0805d03c` | `NZOPT_TRACE_HIST=1`, `NZOPT_TRACE_TDO=1` |
| the `-cO` parser, per flush | flush end `0x08085b76`: `front` at `esp+0x94`, the node array at `esp+0xf0` (32 bytes a node: price@2, back@4, len@6, ctx@8, hist@10, distance@0xc, rep[4]@0x10), the length cache at `ebx + 0x103b380` | `NZO2_NODES=1`, `NZO2_CELLDBG`, `NZO2_DECAYDBG` |
| the `-cO` parser, per relaxation | the two inlined node writes of `FUN_08083e90`, `0x08084ee6` (via `ebx`) and `0x080875b9` (via `eax`) | the `[W2]` trace |
| each encoder's decision list (`-cO`) | no GDB needed: `NZO2_DUMP_DECISIONS=v` on our decoder, run over the original's archive | the same switch, run over ours |

What the stream diffs found, as examples of the kind of answer they give:

* param1: 68 of 68 and 70 of 70 decisions matched before any archive was compared.
* param14: one missing hash insert (the reference feeds the chain for offsets 1..len-1 inclusive).
* The `-co` parser: nine defects, each by dumping the same array (price caches, node array, finder
  arrays) from both sides at every flush. Two were about WHEN a price is computed, not what it is: the
  original parses one flush, codes it, and parses the next against the model the coding just advanced; and
  the coder writes the real cost of each symbol back into the cache it was priced from. When a cost
  formula checks out and the numbers still disagree, ask when they were computed.
* The `-cO` parser's residual (e250b2c): 1368 relaxations in the original against 1378 in the port, item
  for item equal for 452 events, then split on an 11-byte candidate the port did not have. Everything chased
  before it (a cache cell one unit low, ten extra relaxations, a missing decay) was downstream of a
  match-finder tree built at half size.
* `-cD`: five differences, all by diffing state traces at Ghidra `LAB_` addresses (`local_XX` is
  `*(entry_esp - XX)`, checked against one known field first).

Working rules for the traces:

* **When the decision is a comparison, capture both operands, not the verdict.** The `-co` number
  transform's trial was decided by 133 parts in 156 000 on one block, and that was enough to expose an
  estimator that sorted the wrong way and measured four bytes late (quirk 71). An estimator wrong by half a
  percent is invisible until a decision comes down to half a percent.
* **Find every copy of an inlined write.** Breaking on one node-price write gave one event for a flush that
  performs about 560 relaxations. Grepping the disassembly of the function for 16-bit stores to `0x2(%reg)`
  found both.
* **`ignore N` does not align two runs.** The original ran a couple of flushes fewer than the port and the
  count shifted between runs. Dump a window of events and align the two sequences by distinctive values.
* **Aggregate, then diff.** A single flush logs hundreds of decay events; count per cell and diff the
  ordered sequences in Python rather than reading the dump.
* **Confirm a harness finding against the real encoder.** `NZO2_PARSECHK` parses from a decoder snapshot,
  and the decoder never fills the length-price cache, so the snapshot starts empty where the real encoder
  carries the previous block's cache. It reported a divergence at decision 625 of a block whose real
  divergence was at decision 84 422.
* **Dump the buffer the callee can reach, not the part the caller says is live.** A capture that took the
  ring's fill instead of its capacity made a correct param15 port diverge at byte 1624.
* **A Ghidra local `xStack_N` sits at `esp + (frame − N)`.** For `FUN_0806f8e0` the frame is `0x2317c`, so
  the finder threshold `pcStack_23108` is `esp+0x74`. Reading it directly is what proved a gate open.
* **`gdb.FinishBreakpoint` fails on this stripped binary** ("not meaningful in the outermost frame"). Break
  at the instruction after the call and read `$eax` there.

## Reading the original's state live

Some answers are a handful of fields in an object the original builds once. Read them at the point it
finishes, and stop the process there.

* **The codec's sizing** (`FUN_0804cec0`): break at `0x0804f820`, the instruction after its only call;
  `obj = *(esp)`; window at `obj+0x24`, block at `obj+0x2c`, the `-cc` table exponents at `obj+0x13` and
  `obj+0x14`. Kill the process there and each point of a grid costs under a second: the `-cc` sizing rule
  was read on a 7 × 13 grid of input sizes and budgets, 91 of 91. The function itself was found with a
  watchpoint on `cfg+0x24`, whose writer's PC was then decompiled.
* **The match finder's configuration, in one step**: break at the `-cO` parser entry `0x08083e90`, take
  `obj = [esp+4]`, dump `obj + 0x1082c00` as 24 words: shift, window size, address mask, head-mask bits,
  head mask, tree mask, tree size, then the pointers. The port prints the same set under
  `NZO2_FINDDBG=<ring position>`. Every constant except the two tree fields matched (`treemask` 0xfffff
  against 0x1fffff, `treesize` 0xc0000 against 0x1c8000, both derived from the block size), which is why a
  half-size tree survived until e250b2c: the finder looked configured.
* **A probe budget** (param14's match finder, 8495a53): break at `*0x080b9c72`, where the budget is read
  before its own increment; position at `0x108(%esp)`, budget at `0x20(%ebx)`, object in `%ebx`. Gate it:
  first `break *0x080b9990 if *(unsigned int*)($esp+12) == <n>` to stop at the right block, then arm the
  inner breakpoint. A bare conditional breakpoint evaluated over every block is far too slow. Dumping the
  whole budget trajectory, not one value, is what showed the two sides parting at the SECOND evaluation.
* **Who writes a word**: a write watchpoint on one word of the buffer, then `bt`. This is how quirk 72's
  writer was found, and how the five code sites that fill param14's arena were counted.

## Uninitialised memory: "clean room" is not neutral

The original reads memory it never initialised, in several places that matter for output: the image
gate's hash table is uninitialised stack reused as the residual planes (quirk 55), param14 starts on a
hash table nobody cleared (quirk 67), the parser's tree and param14's tables live in scratch other passes
write (quirk 72), and param1, param14 and param15 read outside their block, into the codec's buffer
(param1 before its start, param14 and param15 past its end; quirk 75).
A port that gives each pass a fresh zeroed buffer of its own is not neutral about any of these.

* **Zero is a value.** 8495a53: our private param14 tables started zeroed. A zero head entry reads as
  "position 0, tag 0" and `chain[0]` is zero as well, so an empty bucket was an endless chain of phantom
  candidates at position 0; it burned probes and inflated the budget that sets how deep later walks go.
  The reference's garbage almost always fails the tag test, i.e. reads as empty. Filling `head` with `~0`
  (the offset lands on `off_mask`, never below the current position) made the budget trajectories agree for
  2153 consecutive evaluations instead of 2. Rule: when replacing uninitialised memory with a buffer of your
  own, pick the fill the reading code treats as ABSENT, and check what the reference's garbage does when read.
* **Pad both ends, with the right bytes.** A reference pass that reads outside its buffer needs padding on
  both sides; ASan found the missing front pad (param1's `data[-offsetA]`) after 47 byte-identical files.
  Where the bytes read past the end change a decision, pad with what the original has there: the text
  pipeline's entropy estimate reads four bytes past the block, the original sees the next input bytes, and
  one corpus block flipped until both optimum writers copied the real following bytes instead of zeros.
* **Some of it cannot be emulated in part.** Quirk 72, measured on `150_menu.tbk_` (`a -co -m4m -t1`: the
  original writes 104 781 bytes, the port 104 746): param14's arena holds 257 574 non-zero words in the
  original against 50 950 in the port before the first match-finder call, written from five code sites.
  Injecting either side's arena into the other gives 105 446, exactly as bad as zeroing it; lending the
  parser's tree to param14 (`NZOPT_P14_ARENA=1`) cost two corpus files on 2026-09-15. The two live states are
  structurally incompatible, and reproducing them means reproducing the encoder's whole allocation
  choreography. (History: v0.18.2-pre did that with an image of the whole pool, and the file is byte-identical
  since.) `NZOPT_ARENA_DUMP=<prefix>` and `NZOPT_ARENA_LOAD=<file>`
  stay in the tree for the next attempt (repro and scripts in `/mnt/IA_LAB/agentes/NZ-RE/q72/`).
* **Some of it must not be reproduced.** The BWT bucket coder's encoder and decoder walk to different ranks
  (quirk 70); a faithful port of the encoder's walk writes streams the original's own decoder cannot read.
  The port solves for the rank the DECODER will pick. It was found by a bisection that gave a
  data-dependent boundary with the same code path on both sides (a value, not a branch), one print that
  showed an underflow, and removing our decoder's bounds check, which did not fix it and so proved the
  encoder at fault.
* **It reaches the original's error reports.** In the truncation sweep (`tests/parity/truncation_sweep.sh`:
  8 codecs x 19 cut points, 152 cuts, verified 2026-09-23) the original's report on three truncated `-cd`
  archives (the cuts of `m_d.nz` at 188 632, 200 417 and 212 203 bytes) changes between runs:
  `Error decoding (code 4096)` on some runs and `Internal error: 22563525!` on others (quirk 39 attributes
  that id to a thread-teardown race). The port's output is identical run to run in all 152 cuts. 105 of the
  152 report lines matched the original's in the v0.17.0-pre release run and 104 in the v0.17.1-pre one;
  the four verification runs from 2026-09-22 20:58 to the v0.17.0-pre release battery gave 105, 103, 104
  and 105. Two of the three varying cuts match only when the original prints code 4096, and the third in
  none of them. Run the original more than once on a damaged archive before calling a report difference
  ours.

## Ghidra traps

* **Pointer arithmetic is printed in ELEMENTS of a guessed pointee.** A ring wrapped with
  `p + 1 + (p + 1 == &end) * -0x100` on a `byte******` is 1024 bytes, not 256. Sized at 256 in param1's
  port, it changed a recency count, which changed which offsets were adopted, which put every region two
  bytes off. The check that catches it compares the width of the STORES through a pointer with its declared
  pointee (a one-byte store behind a four-byte pointee); the declared array and its clear loop agree in
  bytes and catch nothing. `ghidra_array_audit.py` automates it and refuses to run unless `--selftest` finds a
  planted defect of each class. Its 2026-09-21 review over the four decompile sets the port was written from
  (`tools/ARRAY_AUDIT_REVIEW.md`, 17 hits) found none of the class that understates a buffer.
* **One variable name, two uses.** `pcStack_23108` in `FUN_0806f8e0` is a length tracker in the rep block
  and a previous-candidate position in the finder block. Conflating the two cost a reverted change.
* **A `.bss` table has no file bytes.** Read its initialiser: find the code that references the packed
  little-endian address and disassemble around it (`DAT_081b4380` is built by the loop at `0x080c0320`).
  Faster than GDB, and it gives the rule rather than one dump. Generate such tables in the port instead of
  embedding them.
* **Headless decompiles** of single addresses:
  `analyzeHeadless <project> <name> -process nz -noanalysis -postScript DecompAt.java 0x...` (about two
  minutes; run in the background). Strip the script's log prefix only from the lines that carry it. A cached
  list of the stripped binary's 2265 function bounds is `~/.cache/nzre_tools/funcs.txt`.

## GDB output hygiene

The original draws a progress display that rewinds with BACKSPACE (0x08), and its output shares GDB's
stdout. Consequences, all measured: `grep '^DEC'` dropped the first line of a trace (it shared a line with
the progress bar), which made a state machine's first decision look absent; and a script printing one line
per call lost 51 of 318 699 lines, so the diff reported a first divergence 200 000 calls before the real one.

* Send GDB's own output to a file: `set logging file X`, `set logging redirect on`, `set logging enabled on`,
  and redirect the inferior's stdout to `/dev/null`.
* Put `tr '\r\b' '\n\n'` first in any pipe that reads the program's output. `tr '\r' '\n'` alone recovers
  nothing: the character is a backspace.
* Never read a count through `head` (SIGPIPE truncated a list of param1 calls to 4 of 5).
* The original's `t` prints no "Everything is Ok"; success is the `Decompressed N bytes` line.
* `pgrep -f <text>` matches the shell that runs it when the text is in its command line; use `pgrep -x` or
  a marker file.

## Profiling against the original

* **By source line, not by function.** A function profile of a `-co` encode said only
  `NzBwtTransform` 34 % and `NzBwtEncodeInput` 33 %: the helpers inline into those symbols. A
  `-DCMAKE_BUILD_TYPE=RelWithDebInfo` build in a separate directory plus `perf report --sort srcline`
  named the lines.
* **The original's profile by Ghidra function**: its samples aggregate as `0x08048000 + offset` against
  `~/.cache/nzre_tools/funcs.txt`. It is flat (top function 16 %).
* **Memory-shaped costs**: `perf record -e page-faults -c 1 --call-graph=dwarf` names the allocation sites in
  one run. A time profile only shows the kernel's `clear_page_erms` (11 % of a `-cd` decode), not who
  reserved the pages. That led to 97220ed (the `-cd` ring and text buffers from `calloc`, untouched) and
  ce56cdb (the image model built on its first block).
* **Large allocations**: the `LD_PRELOAD` malloc wrapper in `/mnt/IA_LAB/agentes/NZ-RE/hprof/` (about 30
  lines) prints a backtrace for every allocation over 64 MB; build with `-O1 -fno-inline -rdynamic` so
  `addr2line` resolves it. Sample `/proc/<pid>/maps` for large `rw-p` regions first, to tell real allocation
  from glibc arenas (`MALLOC_ARENA_MAX=2` changed nothing there). The tracer found in one run what an hour
  of reading had not, and later named the line a single-shot text replace had missed: the same buffer code
  existed in the CM and the optimum paths, and the patch had landed on the earlier one.
* **A per-position `getenv`** for a trace switch was 20 % of a `-co` encode, and perf charged it about 5 %
  (the cost spreads over the caller's samples and `atoi`). After finding one, grep the hot files for raw
  `getenv`: `NZ_ENV` caches, `std::getenv` does not.
* A speedup that changes the output is a bug: every archive is compared byte for byte after each change.
* `sudo perf record` leaves its output file owned by root; a later encode to the same path fails and the
  profile then shows only process start-up.
* `/usr/bin/time` is absent on the development host; peak memory is read by polling `VmHWM`.

## Fixture size

Size the fixture for the thing being measured. Each rule below replaced a wrong conclusion.

* **Timing.** A 3 MB input measures process start-up, not the codec: `-cf`/`-cd` finish on it in a tenth
  of a second or less, and the port looked faster than the original there. That reading was noise and was recorded as
  fact for a day. A 16 MB decode takes about 0.2 s, where run-to-run noise is about 10 %. Decode timings
  now use 128 MB of DISTINCT real files (`perfenc/mixto128.bin`), never one file repeated, which `-cd` would
  find as one long match. A/B against the previous commit built from the push clone, not against numbers
  remembered from earlier, and never while a sweep runs (a `-co` ratio read 1.31x under load and 1.36x
  clean, more than the fix being measured).
* **Small repros.** `-m4m` shrinks `-co` blocks to about 1 MB, so a shape that the default budget hides
  inside one big BWT block appears in a few MB, single-stream (`co_stlz.nz`, 3.3 MB, came out of a 130 MB
  `.cab`). `150_menu.tbk_` at `-m4m` reproduces quirk 72 in about a second and is identical from `-m32m` up.
* **Smallest reproducing prefix.** Bisect the input for the shortest prefix that still differs; for the
  dictionary transform, the shortest prefix whose output reaches the first differing coded byte gives the
  exact text position in one step. Where the difference depends on block cuts, record that it does
  (the 16 MB mixed fixture: 3700 KB and 4096 KB prefixes differ, 3800 to 4000 KB do not).
* **Store first.** A size bug reproduced with `a -cn` costs seconds: `-cn -t1` on 268 435 456 bytes of
  incompressible input failed and 268 435 455 passed, which placed the bug in the record tag and not in the
  codec the error code pointed at.
* Hostile large inputs run under `systemd-run --user --scope -p MemoryMax=8G -p MemorySwapMax=0`; a 4.3 GB
  zero file took the machine down twice before the header walk had a record cap. 4 GB cases use sparse
  fixtures (`truncate -s`).

## Size narrowings above 4 GB

Most of the defects behind the >4 GB user reports (v0.12.1-pre to v0.14.2-pre) were `size_t` and `uint32`
narrowings of archive positions and output totals. What found them:

* **`-Wconversion` on the 32-bit build, filtered to `long long unsigned int -> unsigned int`**, names every
  file offset held in `size_t`. It found five more after a manual sweep had "finished". What it still reports
  afterwards are lengths of buffers that must fit in memory, which is what `size_t` is for. The rule since:
  anything that holds a position in the archive is `ArcPos`.
* **Decode the garbage.** A decline printed the varint it had just read. Decoding that tag back into bytes
  and searching the file for them found it at `true offset - 2^32`, to the byte.
* **A mismatch line reads `[stored computed]`.** On the reporter's archive the computed checksum was right and
  the stored one had been read from the wrong place, so the bug was in the metadata walk, and a one-second
  `l` replaced a 50-minute `t` as the reproduction. When a checksum disagrees, establish which side is wrong
  first.
* **A stage check byte names the stage.** When `NZOPT_TRACE_STG` shows one stage BAD, dump that stage's
  buffers and search the window for the bytes the original's extracted file has there; the offset delta
  names the bug (for param15 it was exactly the ring capacity, then exactly `EnsureHeadroom`'s slack).
* **A 32-bit trace lies unless its formats are widened**: `%zu` on a 64-bit `ArcPos` misaligns every argument
  after it on i386. Print `(unsigned long long)` with `%llu` in anything read on a 32-bit build.
