# Console parity and robustness

Moved here from the README (2026-09-03). The measured facts about the original's console and its
defects are catalogued in the repository's `docs/ORIGINAL_QUIRKS.md`; this page keeps the narrative.

## The console is the original's, byte for byte

Everything the decoder prints is matched against `nz` on a 36-case matrix (usage, help, info, list,
test, extract, filters, `-v`, `-sp`, `-o`, missing and foreign files, truncated and corrupted
archives, self-extracting `.exe`, the archive-name rule) with stdout, stderr and the created files
compared byte for byte; the only differences left are the program name in the usage text, the
thread-dependent order of the per-worker lines on a parallel container, and the encode commands.
Measured behaviour that was not obvious: the exit status is **always 0**, even for a corrupt archive
(reproduced; `NZ_SAFE=1` or `NZ_STRICT_EXIT=1` make damaged content return 2, see below); `.nz` is appended to the archive name unless it ends in `.nz` or `.exe`; a
self-extracting `.exe` opens by seeking past the PE image; the `[N MB]` figure on the compressor
line is the codec's memory-usage method transcribed (window and table sizes, to the byte); a
checksum mismatch prints `[stored computed]` and continues; a failed decode is `Archive corrupted.
Error decoding (code 100)`, or 25600 when the archive is cut short. On a damaged archive the original
writes whatever it decoded: it flushes its output per codec block (per 1 MB stream for `-cd`/`-cD`, per
member for `-cf`/`-cF`), so the files of the blocks completed before the failure are on disk, the file
the failing block starts with is created empty, a file whose checksum fails is written anyway with the
`Checksum mismatch` line, and the status is still 0. This decoder does the same by default -- measured
on 48 one-byte corruptions and truncations across eight codecs, 40 leave byte-identical trees; the
rest differ in the garbage the two decoders produce or in a block-level check of the original not yet
identified (see [docs/ORIGINAL_QUIRKS.md](docs/ORIGINAL_QUIRKS.md), which lists every rough edge of
the alpha and what is reproduced). Set `NZ_SAFE=1` to write only entries whose checksum verifies,
skip the rest with the mismatch line, and exit 2; the progress line shows the
cumulative megabytes and re-prints the name only when the file changes; names over 40 columns are
shown as `...` plus their last 37 characters.


## Round 3 (2026-09-03)

77 further cases on hand-built trees (empty files, links, odd names, modes, extreme mtimes, hostile
paths, `-o`/`-x`/`-sp` corners, five time zones) plus a pty harness for the overwrite prompt. Fixed to
match: directories created 0700; the mtime model (stored − writer offset, read back + the reader's
current offset, 32-bit `time_t`, empty date field for 0); `Cannot write: <path>`; `-forcemem`,
`-continue`, `-pause`; `Unknown command:` forms; the `-fo` column; the listing's 38-column name rule;
prompt = one line, lowercase `y`/`n`/`a`. The remaining differences are progress-redraw timing.

## The progress line (2026-09-03)

The status line is now the original's engine, decompiled (`FUN_0804b740`/`b8d0`/`ba70`, the name
printer `FUN_0804ab00`, the size humanizer `FUN_0804be20`) and checked with `strace` on single-container,
8-stream and 16-stream archives at several `-t` values:

* one slot per worker stream holding the bytes it has produced; the first eight are shown, joined by
  `|` up to the first empty one, each as `<N> MB` (GB past 9 GB), followed by four spaces and one
  backspace per character written;
* a worker tick happens at every completed block but redraws only when the whole second of `time()`
  changed since the previous redraw (so about once a second while blocks complete, silent otherwise);
* the writer's tick clears the line and prints the file name in 40 columns (`...` + last 37), a space
  and the fields; it has a gate of its own and fires when a file starts, which for a parallel container
  is the first block of the first stream;
* `Compressor #k` lines are printed by the original lazily, in thread-scheduling order; this port prints
  them all in the header, which is what the original shows whenever the workers start together.

What still differs is timing only: how many redraws a decode gets, which slot ticks first after the
header, and a short run of spaces the original emits after `Compressor` lines in parallel headers whose
length (21, 40, 67 in the captures) could not be explained. The banner is also emitted as the original
does it: one `write(2)` for the two lines, a separate one for the closing newline.

## Round 4 (2026-09-04)

* **Damaged archives report like the original.** GDB on its report method, its fatal handler and a
  hardware watchpoint on the worker slot's status word, plus the decompiles of the four codec objects'
  status methods, gave the model: every codec returns a status per stream step; the driver prints it plain
  when a later record made it notice, or as `status·256 + slot` when the failing record was the last (so
  a truncated archive says 25600, 4096, 1536, 512). The per-codec tables are in the catalogue (item 4).
  `Internal error: <id>!` is a fatal assertion with constant ids and exit 255 (item 39). Of the 48 damaged
  cases, 39 print the identical report line, `l` agrees on 47; the rest are the original's crashes and
  uninitialised memory (items 26, 27) and four `-cf`/`-cF` cases where the original decodes a corrupt
  block's garbage differently.
* `-fo` restores ownership the way the original does: `fchown` on the open descriptor, result ignored.
* `info` and the banner's CPU field come from CPUID, like the original, which prints the same lines with
  `/proc/cpuinfo` unreadable.
* The header carries the `Compressor #k` lines of the workers already running when it goes out; later
  workers get theirs at their first block, as the original prints them lazily.
* The run of spaces the original emits after `Compressor` lines in parallel headers (21, 40, 67 wide) is
  its clear-line sequence sized to the previous status line; it reaches stdout in a different write
  boundary than ours and is timing-dependent, so it is left alone.

## Round 5 (2026-09-04, parallel containers)

`x` and `t` on `-pN` containers now go through the worker sink: file names appear when a worker's
cursor enters the file, `Checksum mismatch` lines carry the slice's values under the file's name,
`Cannot write` names the path as the original does (relative unless `-o` gave a root), and the
corruption line is the original's `status·256 + slot`. Matrices unchanged except the inherent items
(progress-tick timing, the `Linux32`/`Linux64` banner, the encode commands).

## Robustness against input that is not a valid archive

Fuzzed with 761 cases under AddressSanitizer + UBSan — truncations, single-bit flips weighted
toward the header, corruption runs, and non-archives renamed `.nz`. That found an out-of-bounds
**write** (a transform that ignored its output capacity), a 214-second denial of service ending in
a segfault on a 191-byte mutated archive, an out-of-bounds read on a corrupt Huffman table, and two
signed-overflow sites. All fixed; **761/761 clean**. Worst corrupt case 3.7 s, a non-archive
refused in ~10 ms.

The reusable invariant from that: **bound decode work against the archive's DECLARED OUTPUT, per
entry, not per call** — a valid decode needs exactly 8 bit decodes per output byte no matter how
the chunks are cut, and a per-call bound still lets a corrupt header multiply the work by inventing
chunks.


## Round 6 (2026-09-04, the reader/decoder boundary)

Truncating `m_<codec>.nz` one byte at a time around its first data record shows exactly where the
original stops being a reader and starts being a decoder:

* While the **record framing** is incomplete — the cut lands in a metadata record, in the filename
  table, or in the record header itself — every codec reports `Archive corrupted. Unexpected end of
  file.` and prints **no `Compressor #k` line at all**, because the decompressor object is created
  only when a data record is dispatched.
* Once that header is whole, the codec's own status appears: `-cn` silent, `-cd`/`-cD` 1024,
  `-cf`/`-cF` 512 — except `-cc`/`-co`/`-cO`, which keep saying `Unexpected end of file` until five
  payload bytes exist, the width of their block header.

All of it is ported (quirk 51): the constant holds for ANY cut inside the first data record, and is the
same short-end table the parallel sink uses. `tests/parity/truncation_sweep.sh` (8 codecs x 19 cuts): 105 of
152 identical; the rest are cuts beyond the first record of the LZ families, where the original decodes the
cut block's garbage, and the store cuts of quirk 26.

Three other differences closed in the same round: the usage text's `argv[0]` is not a difference
(the comparison normalises it), the order of the parallel `Compressor` lines is the scheduler's (six
runs of the original on one archive gave four orders, quirk 43, so the comparison sorts them), and
`w32c` with no archive name now says `Error: Archive name missing...` instead of jumping to the
"SFX creation is omitted" notice. `a` with a path that matches nothing says `No files found with
<path>` and `Nothing to do (no files found).`

Of the 182 matrix cases, **90 are byte-identical, 86 differ only in status-line writes, and 6 are
real**: `a` and `s` compressing (the encode phase), and the four documented departures — the hostile
paths, the all-empty archive, and the prompt with stdin closed.

## Round 7 (2026-09-04, the parallel listing order)

`tests/checksum_modes.sh` (every codec x every `-h` mode x single/parallel, 240 checks) left exactly
one class of difference: the order a parallel container lists its files. Read off the original with
GDB (see the Reverse-Engineering notes: the per-stream lists are merged in stream-id order, runs
spliced at the head, split slices summed into the entry already listed), ported, 240/240. Console
matrices: 92 identical, 84 timing-only, 6 real (the two compression commands and the four documented
departures).

## Round 8 (2026-09-04, the last plain-vs-shifted case)

`pmf_o 0.30` printed `code 25600` where the original prints `code 100`: the failing block of stream 0 was
declined by the engine without a status, so no input position reached the sink and it could not tell
that five more records of that slot lay ahead. Such a decline now records its place (`derr::SetPos`),
the rule applies, and the three cases that must stay shifted (`pmf_o 0.50/0.60`, `pmf_Ou 0.60`, all
failing inside their slot's last record) still do. "Produced nothing" is NOT the criterion -- tried and
refuted the same day. Damaged parallel reports 102/112.


## The console of `a`

Measured 2026-09-05 on `a -cn` (the same engine the decoder's side uses, `FUN_0804b740` /
`FUN_0804ab00` / `FUN_0804acc0`); `tests/encode/oracle.sh` compares it after removing the timing figures.

* `Threads: T, memory: 512 MB` with `T = min(-t, host)`; `, IO-buffers: R+W MB` (default 20+4, `-br`/`-bw`)
  only when T > 1 -- a `-t1` run has no IO buffers, so `-v` prints `Setting up IO write buffer: 0 MB` and
  the `Compressor` lines carry no `IO-buffer:` clause. `Warning: number of compressors set is higher
  than the number of threads!` precedes `Archive:` when `-pN` exceeds T.
* One `Compressor #k: none [M MB]` per worker, in order, `M = ((window>>19)+1)>>1` of that worker's
  window; `-v` appends ` IO-buffer: R/N MB.` (half-up).
* The progress line: a file-start tick clears the line, prints the name (40 columns, "..." plus the last
  37 when longer) as SCANNED (`./x` under `.`, `sub/x` for `sub`, the full path under `-sp`), a space,
  then the fields; a block tick redraws the fields. The fields are the slots 0.. up to the first slot
  still at zero, joined by `|`, each `pct%` with `pct = ((done>>10)|1)*100 / ((total>>10)|1)` -- KB units
  OR'd with 1 -- where done = the bytes of the worker's completed blocks (a ghost's bytes join at the next
  block end) and total = the worker's range; then four spaces and one backspace per character. Each tick
  is gated by the whole second of `time()` (its own variable for the file tick and the block tick), so a
  run under a second prints the name, an empty field, and ONE figure after the first block: `100%` for a
  one-block store, the block-1 figure for two (75501 bytes -> `89%`), and an EMPTY field for `-pN -t1`
  (worker N-1 runs first, slot 0 is still zero). Empty files get a name tick too.
* `Cannot open: <path>` (after a clear) when the reader reaches a ghost (quirk 53).
* `Compressed X into Y in T, R` then `IO-in: T, R.` -- times in whole milliseconds, so one byte prints
  `1000 B/s`; the IO-in time is the time spent reading; ` IO-out: T, R` (no period) is appended only when
  writing took a measurable millisecond, which is why it comes and goes between runs.
* Not reproducible: which worker's name shows and what the fields hold when the original runs its
  workers on several threads (the archive itself is not reproducible then either), and a second name or
  figure when a run straddles a whole second.
