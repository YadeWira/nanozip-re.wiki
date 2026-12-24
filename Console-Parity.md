# Console parity and robustness

Moved here from the README (2026-09-03). The measured facts about the original's console and its
defects are catalogued in the repository's `docs/ORIGINAL_QUIRKS.md` (77 rows at v0.17.1-pre, 2026-09-23); this page
keeps the narrative. Last updated 2026-09-23.

## The console is the original's, byte for byte

Everything the program prints is matched against `nz` on a CLI matrix (usage, help, info, list,
test, extract, filters, `-v`, `-sp`, `-o`, missing and foreign files, truncated and corrupted
archives, self-extracting `.exe`, the archive-name rule) with stdout, stderr and the created files
compared byte for byte. The base matrix (`tests/parity/matrix.sh`) has 35 cases (earlier text said
36, a miscount); with the matrices added in Rounds 3 to 8 the total was 182 at v0.9.9-pre. At
v0.15.1-pre the 35-case matrix differed only in the program name (`argv[0]`) in the usage line and a progress
interleaving that depends on worker order, both known. The compression commands are checked
separately, by the encode oracle: see [The console of `a`](#the-console-of-a).
Measured behaviour that was not obvious: the exit status is **always 0**, even for a corrupt archive, except the fatal `Internal error: <id>!` path, which exits 255 (quirk 39)
(reproduced; `NZ_SAFE=1` or `NZ_STRICT_EXIT=1` make damaged content return 2, see below); `.nz` is appended to the archive name unless it ends in `.nz` or `.exe`; a
self-extracting `.exe` opens by seeking past the PE image; the `[N MB]` figure on the compressor
line of a decode is the codec's memory-usage method transcribed (window and table sizes, to the byte; on `a` too since v0.17.2-pre, where `-co`/`-cO` follow the original's FUN_0808d4d0, 76/76 against the Linux 32-bit original; until then they printed a fixed 18/34 MB, right only for a budget of 16 MB or less); a
checksum mismatch prints `[stored computed]` and continues; a failed decode is `Archive corrupted.
Error decoding (code 100)`, or 25600 when the archive is cut short. On a damaged archive the original
writes whatever it decoded: it flushes its output per codec block (per 1 MB stream for `-cd`/`-cD`, per
member, one data record, for `-cf`/`-cF`; measured for 5be60d5 on a single container, a flip 88 % of
the way into record 4 of a chain of 1 MB records leaves exactly 4 194 304 bytes), so the files of the
blocks completed before the failure are on disk, the file the failing block starts with is created empty, a file whose checksum fails is written anyway with the `Checksum mismatch` line,
and the status is still 0. This decoder does the same by default. Measured on 2026-09-23 over 48
damaged variants across eight codecs (one byte flipped at five points and one cut at 85 % per codec,
`tests/parity/corrupt_compare_all.sh`, on the harness-built fixtures of `tests/parity/make_fixtures.sh`,
built 2026-09-11): 47 leave identical file sets, and the report lines are identical in 34 on `x`, 47 on
`l` and 34 on `t`. In that run the 14 `x` differences are: 9 where ours prints the plain `code 100` and
the original the shifted `code 25600` (the `-cc`/`-co`/`-cO` flips at 80, 90 and 99 %; plain and
shifted codes are quirk 4); 2 where the original prints no report at all, because it
segfaults (`-cd` and `-cD` cut at 85 %, quirk 27); 2 where ours prints `code 1536` and the original
`code 1024` (`-cf` and `-cF` cut at 85 %); and the `-cn` cut (quirk 26), which is also the one differing
file set and the one differing `l` line. The 14 `t` differences are the same cases (see
[docs/ORIGINAL_QUIRKS.md](https://github.com/YadeWira/nanozip-re/blob/main/docs/ORIGINAL_QUIRKS.md), which lists every rough edge of
the alpha and what is reproduced). Set `NZ_SAFE=1` to write only entries whose checksum verifies,
skip the rest with the mismatch line, and exit 2; the progress line shows the
cumulative megabytes and re-prints the name only when the file changes; names over 40 columns are
shown as `...` plus their last 37 characters. The overwrite prompt uses the same elision since
v0.15.1-pre (it had printed the whole name), in both extraction paths.

Rounds 3 to 9 below are dated records of the decode console. Where they list the compression
commands as a remaining difference, those commands have since been written; their state is in
[The console of `a`](#the-console-of-a).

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
(progress-tick timing, the `Linux32`/`Linux64` banner, and the encode commands, which did not exist
yet).

## Robustness against input that is not a valid archive

The first fuzz round (2026-09-02) ran 761 cases under AddressSanitizer + UBSan — truncations,
single-bit flips weighted toward the header, corruption runs, and non-archives renamed `.nz`. That
found an out-of-bounds **write** (a transform that ignored its output capacity), a 214-second denial
of service ending in a segfault on a 191-byte mutated archive, an out-of-bounds read on a corrupt
Huffman table, and two signed-overflow sites. All fixed; **761/761 clean**. Worst corrupt case 3.7 s,
a non-archive refused in ~10 ms.

The reusable invariant from that: **bound decode work against the archive's DECLARED OUTPUT, per
entry, not per call** — a valid decode needs exactly 8 bit decodes per output byte no matter how
the chunks are cut, and a per-call bound still lets a corrupt header multiply the work by inventing
chunks.

The input set has grown since, and the suite is re-run before releases:

| when | inputs | result |
|---|---|---|
| 2026-09-02 | 761 | clean after the fixes above |
| v0.9.9-pre | 1670 | 0 sanitizer findings, 0 timeouts, 0 crashes; 38 are the reproduced `Internal error` exit |
| v0.12.1-pre | 2216 corrupt and non-archive inputs | clean; its one finding is the lzpf output size below |
| 2026-09-23, v0.17.0-pre and v0.17.1-pre | 2242 corrupt and non-archive inputs | 0 sanitizer findings, 0 timeouts, 0 signals; 31 are the reproduced `Internal error` exit |
| 2026-12-21 to 2026-12-23, v1.0.0-rc1 | about 13 000 damaged archives, x64 and x86, each run in a sandbox; 304 more under ThreadSanitizer; forged tables and windows with the peak memory measured | no invalid memory access, no data race; two signed overflows and three sizes taken at their word, fixed; the final round, 1725 cases, clean |

ThreadSanitizer over parallel containers of every codec (v0.9.9-pre): 18 runs, 0 warnings.

What the later rounds found:

* **A declared output size taken at its word** (v0.12.1-pre). The lzpf member decoder used the stream
  header's output size as-is; one flipped bit made it 0xf5593c90c96797 bytes, and the release build
  answered `Out of memory!` where the original calls the archive corrupt. It is now refused as corrupt
  above a flat 1 TB ceiling. A ratio would not do: lzpf legitimately expands a few KB into hundreds of MB.
* **Header walks sized by the input** (v0.12.1-pre). A file of zeros yields one empty record per byte,
  and the walk tables had no bound. They are capped at 8 million records: peak memory on a 4.3 GB file
  of zeros went from 4105 MB to 268 MB. The message probe copied the whole file; it now maps it, and a
  4.3 GB non-archive peaks at 10 MB instead of 4104 MB.
* **Ranges past the end of a cut archive** (v0.14.0-pre). The pre-release fuzz found null-pointer
  dereferences on truncated archives, introduced when reads became bounded range requests: a range that
  runs past the end answers null, and sites in the lzpf member decoder handed that to a decoder. The old
  code had read past the mapping silently on the same input. Such a range now declines with the status
  the original reports for a cut block, and the other ranges derived from header fields are guarded the
  same way.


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
cut block's garbage, and the store cuts of quirk 26. Re-run on 2026-09-23: 105 of 152 in the v0.17.0-pre release run and 104 (with the v0.17.0-pre and v0.17.1-pre binaries alike) in the v0.17.1-pre release
run, and our output identical from run to run in all 152 cuts. The original's is not: on three truncated
`-cd` archives its report changes between runs, `Error decoding (code 4096)` in one and `Internal error:
22563525!` in another, the id quirk 39 records for some truncated `-cd` archives. So the figure moves
by up to two between runs: four runs from 2026-09-22 20:58 to the v0.17.0-pre release battery on 2026-09-23 gave
105, 103, 104 and 105. In the sweeps whose per-cut lines were kept, the lines that move it are the cuts of `m_d.nz` at 188 632 bytes (2026-09-22) and at 200 417 bytes (both v0.17.1-pre battery runs, where the original printed `Internal error: 22563525!`), each matching ours (code 4096) only when the original prints code 4096;
at the other varying cut ours prints code 1280, which matches neither.

Three other differences closed in the same round: the usage text's `argv[0]` is not a difference
(the comparison normalises it), the order of the parallel `Compressor` lines is the scheduler's (six
runs of the original on one archive gave four orders, quirk 13, so the comparison sorts them), and
`w32c` with no archive name now says `Error: Archive name missing...` instead of jumping to the
"SFX creation is omitted" notice (`w32c` itself has been implemented since 2026-09-13, see below).
`a` with a path that matches nothing says `No files found with <path>` and `Nothing to do (no files
found).`

Of the 182 matrix cases, **90 are byte-identical, 86 differ only in status-line writes, and 6 are
real**: `a` and `s` compressing (the encode phase had not produced them yet), and the four documented
departures — the hostile paths, the all-empty archive, and the prompt with stdin closed.

## Round 7 (2026-09-04, the parallel listing order)

`tests/checksum_modes.sh` (every codec x every `-h` mode x single/parallel, 240 checks) left exactly
one class of difference: the order a parallel container lists its files. Read off the original with
GDB (see the Reverse-Engineering notes: the per-stream lists are merged in stream-id order, runs
spliced at the head, split slices summed into the entry already listed), ported, 240/240. Console
matrices: 92 identical, 84 timing-only, 6 real (the two compression commands, not yet written then, and
the four documented departures).

## Round 8 (2026-09-04, the last plain-vs-shifted case)

`pmf_o 0.30` printed `code 25600` where the original prints `code 100`: the failing block of stream 0 was
declined by the engine without a status, so no input position reached the sink and it could not tell
that five more records of that slot lay ahead. Such a decline now records its place (`derr::SetPos`),
the rule applies, and the three cases that must stay shifted (`pmf_o 0.50/0.60`, `pmf_Ou 0.60`, all
failing inside their slot's last record) still do. "Produced nothing" is NOT the criterion -- tried and
refuted the same day. Damaged parallel reports 102/112.

## Round 9 (2026-09-22 and 2026-09-23, what extraction checks and writes)

Four rules of the original's extraction, each measured on it and each missing from this port until
v0.17.0-pre:

* **A file filter decides what is written, not what is checked** (d65471b). The original judges every
  entry's checksum, selected or not. On a three-file `-cf` archive with the middle entry's stored
  checksum damaged, `x bad.nz a.txt` writes `a.txt` alone and still prints
  `Checksum mismatch [4803bf12 4803bf13]: b.txt`; so does a filter naming only the entry after it, and
  `t` behaves the same. This port skipped the entries a filter left out before judging them. `tests/parity/filter_checksum.sh` compares
  `x` and `t` under four filters: 8/8, against 4/8 before, exactly the four where the bad entry is
  filtered out.
* **An empty entry's checksum is judged in `x` and not in `t`** (dc9b912), measured on a damaged stored
  checksum of an empty file. The streaming sink never judged it, and the buffered extractor judged it in
  both commands. Both paths now follow the original.
* **`Out of disk space!`, once** (dc9b912). With two outputs symlinked to `/dev/full` the original prints
  the line once and writes every other file. This port dropped a failed write in silence; it now prints
  the line once, goes on with the other files, and counts the entry as failed. Other write errors print
  `Cannot write: <path>` as before.
* **`l` shows a multi-block archive's modes shifted by one block** (quirk 76, efb84ac). With `-t1` a file
  of about a megabyte or more gets a block of its own, and a block whose files are all 0600 omits its
  permission record. The original's extractor places each record in its own block; its lister hands the
  stored modes out in order, one per entry, and gives the entries left over 0600. So every block after an
  omitted one is listed with the next block's modes. Measured on `a -cf -t1 -r` of ten files where the
  block of `f2.txt` (0600) omits the record: `l` lists `f2.txt 0644` and `f5.txt 0600`, while `x` writes
  `f2.txt` 0600 and `f5.txt` 0644, the modes they were stored with. The same shape in `-cd` and `-cc`.
  Reproduced for `l` only. Until efb84ac this port refused or mislabelled such an archive (see
  [Decode Coverage](Decode-Coverage#extraction-fixes-2026-09-22-and-2026-09-23));
  `tests/parity/multiblock_attrs.sh` now has files and listing identical in 105/105 archives.

Two more defects fixed in dc9b912 changed which files reach the disk rather than what is printed: output
files were held open until the end, so an extraction of more than about a thousand files printed `Cannot
write` for the rest, and files were created out of entry order, so `-forceout` and `-sp` could truncate
a real file to 0 bytes. Both are on
[Decode Coverage](Decode-Coverage#extraction-fixes-2026-09-22-and-2026-09-23).
`tests/parity/sink_files.sh` covers them together with the empty checksum and the full disk: 28/28.


## The console of `a`

Measured 2026-09-05 on `a -cn` (the same engine the decoder's side uses, `FUN_0804b740` /
`FUN_0804ab00` / `FUN_0804acc0`); `tests/encode/oracle.sh` compares it after removing the timing figures.

* `Threads: T, memory: 512 MB` with `T = min(-t, host)`; `, IO-buffers: R+W MB` (20+4 for `-cn`;
  the figures depend on the codec and the command, see below; `-br`/`-bw` override them)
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

### Every compressor, and `s` and `w32c` (to 2026-09-23)

`a` refuses no compressor since v0.15.0-pre. That release checked the console of `a` and `s` at four
memory budgets in three codecs: identical to the original. The encode oracle compares the console of
every case after removing the timing figures:

| when | consoles identical |
|---|---|
| fb4f455, 2026-09-13 | 132/135 |
| 8495a53, 2026-09-22 | 135/135 |
| four runs, 2026-09-22 19:08 to 23:44 | 134/135 in each |
| 2026-09-23 release battery (v0.17.0-pre) | 133/135 (`cf_dotdir`, `cd_media`) |
| 2026-09-23 release battery (v0.17.1-pre) | 134/135 (`cd_dotdir`) |

The archives were 135/135 byte-identical, and read back both ways, in every run from 2026-09-22 on. At fb4f455 they were 133/135: the two missing were `cO_one` and `cc_one`, whose `-cO` and `-cc` encoders did not exist yet. With `cd_dotdir`, those two are that run's three console differences. The
case whose console differs changes from run to run: `cd_img_mix`, then `cf_dotdir`, then `cd_dotdir`
twice on 2026-09-22, and `cf_dotdir` with `cd_media` in the v0.17.0-pre release battery, and `cd_dotdir` again in the v0.17.1-pre one. In the three whose
consoles were examined, ours has more progress redraws than the original's, the archive being
identical: `cd_img_mix` one more (a second figure and the next file's name), `cf_dotdir` a `52%` and a
`./mix.bin 54%`, `cd_media` a `100%`. Why a run gets the extra redraws has not been traced; a
second name or figure appearing when a run straddles a whole second (the last bullet above) would fit.

* **`s` (simulate)** runs the whole encoder into a sink that counts and discards, and reports what `a`
  would have written. Nothing reaches the disk. It takes no archive name: `nz s x.nz t.txt` answers
  `No files found with x.nz` and compresses `t.txt`, as the original does.
* **`w32c`** writes the stub `nz_w32c.sfx` verbatim, read from the directory of the executable (not the
  working directory), followed by exactly the archive `a` would write, with the suffix `.exe`. The result
  is byte-identical to the original's, the original reads ours and we read the original's. With the stub
  missing it prints the same `Cannot open: <path>` and leaves no file.
* **`IO-buffers:`** is keyed on the codec and on the command, not on the budget: `s` and `a` differ for
  the same codec. At v0.14.0-pre `a -co` printed `IO-buffers: 20+4 MB` where the original prints `4+1 MB`
  (archive bytes unaffected). fb4f455 measured the figures across budgets, input sizes, worker counts and
  every selector, and implemented them. `-br` and `-bw` override the two halves independently; an explicit
  `-br0` changes the line itself to the single `IO-write-buffer:` form, which is why the options carry a
  separate "was set" flag.
* **`memory: N MB`** follows `-m` since v0.11.0-pre, as the window does.
* **A block this port cannot write** is declined with `This compressor cannot yet write this input; no
  archive was created.`, and no partial archive is left behind (v0.13.0-pre; before, the prologue stayed
  and reading it said `Data corrupted while reading headers!`). Every coded `-co`/`-cO` LZ and BWT block is
  decoded back and compared before it is committed (a stored block is copied raw); the original does no such check, so it has no such
  message. The 294-file
  corpus had 0 declines at v0.15.2-pre. Up to v0.17.2-pre `-co` declined the inputs that need the stored LZ block form
  (`PowerPacker.pp` of the 127-file mixed corpus, a 12 MB folder of 21 corpus files, an 8 MB slice of
  real data); v0.17.3-pre writes it (see
  [Component Status](Component-Status#where-the-encoders-output-still-differs)). Since v0.17.1-pre
  (0166073) a decline leaves an existing archive of the same name as it was.
* **The footer's elapsed time** is built the original's way, by hand from milliseconds (quirk 73). Until
  88dbda6 (2026-09-10) every footer printed `%.2fs`, which agrees with the original only under a minute.

### The self-check (v0.17.4-pre)

The whole-archive self-check after `a`/`w32c` adds two lines the original has no counterpart for, and
prints nothing when it passes (the footer's time is still the compression's):

* `Self-check failed: the archive does not read back (...); no archive was created.` -- in place of the
  footer, when the written archive does not decode back to its input; exit 0 (quirk 1), 1 under
  `NZ_STRICT_EXIT=1`.
* `Note: the archive was not checked (...).` -- after the footer, when it cannot be read back (not
  enough memory); the archive is kept.

### Threads (quirk 58)

With more than one thread the original's own output is not reproducible run to run: its reader and
compressor run concurrently, and per-file records are grouped by timing. The same two-file input gave
425 590 bytes on some runs and 425 599 on others; under `-t1` it is always 425 599, and nz-re matches it
byte for byte in all eight codecs. Every byte comparison against the original therefore runs both sides
at `-t1`. Below 8 MB of input (and without `-pN`) this port writes one stream grouped the `-t1` way at
every thread count. From 8 MB with more than one thread it splits into worker streams by the original's
rule (since v0.17.1-pre, 10d902c; before, it split every compressing codec and never the store) and
groups the files of each stream the `-t1` way. Up to v0.17.4-pre `-t` above 1 compressed
single-threaded (stated at v0.10.0-pre and v0.11.0-pre). Since v0.17.5-pre the streams run at the same
time; the archive is the `-t1 -pN` one byte for byte, and the permanent lines of a stream (`Cannot
open:`, `Error: cannot read`) come out in the serial order, just before that stream's bytes are written.
The status line's redraws are timing, as in the original.

### File names and paths in `a`, `x` and `-x`

* **Brackets are a character class** (bb7e6b1, 2026-09-21), as in the original: `[abc]`, ranges `[a-c]`,
  negation by a leading `!` or `^`, case-sensitive; a `]` outside a class is an ordinary character, and a
  class that is never closed matches nothing (`'f[.txt'` finds no file even when that file exists). `*`
  and `?` are unchanged. The matcher is shared, so it decides which files `a` picks up, which entries `x`
  extracts and what `-x` excludes; checked against the original in all three. With `f1.txt` and `f[1].txt`
  on disk, `a x.nz 'f[1].txt'` stores `f1.txt` in the original; the port used to store the literal
  `f[1].txt`. Found as one differing file in a corpus sweep. A consequence verified on 2026-09-22: the
  original cannot extract a file whose name contains `[1]` from its own archive. That behaviour is not
  yet written up in `docs/ORIGINAL_QUIRKS.md`.
* **Backslashes on Windows** (v0.15.0-pre). The file scan split arguments on `/` only, so
  `nz-re.exe a out.nz in\file.bin` answered `No files found with in\file.bin`, in every codec since the
  encoder first shipped. The original accepts it and stores `in/file.bin`; so does this port now.
* **Absolute paths** (v0.16.0-pre) are stored without their leading `/`: `a x.nz /etc/hostname` stores
  `etc/hostname`, as the original does. Before, the port kept the slash, so the archive differed and an
  extraction would have written outside the current directory. No test had covered an absolute argument.
* **Names in the Windows code page** (v0.14.1-pre, v0.15.1-pre). Compressing an accented name answered
  `No files found` in v0.14.0-pre; v0.14.1-pre stores the same filename bytes as the Windows original. In
  v0.15.0-pre the conversion still allowed "best fit" characters, so `árvíztűrő.txt` was stored as
  `arvizturo.txt`, where the original cannot open that file and stores nothing. Fixed in v0.15.1-pre;
  archive and extracted names are identical to the original in three codecs on both Windows binaries.

### Banner and footer

* **`#<n>` is the count of physical cores** (v0.15.3-pre). The Windows path printed logical cores, twice
  the right figure on a hyper-threaded machine (a user's 8-core/16-thread Xeon E5-2665: the original
  `#8+HT`, ours `#16+HT`). The total now comes from `GetSystemInfo` and the hyper-threading ratio from
  CPUID, and the figure is not capped at 32, unlike `Threads:`. Under wine on a 32-core/64-thread host the
  original prints `#32+HT`, the v0.15.2-pre Windows x86 build printed `#32`, v0.15.3-pre prints `#32+HT`. Banner and `Threads:`
  are identical to the original on Linux natively and for both Windows builds under wine.
* **The 32-bit Windows build saturates the banner's memory figures at 4096 MB**, as the original's 32-bit
  Windows build does (quirk 74).
* **The MHz field is not matched.** It is a measured figure, not the clock: the original reports 28688 on
  a 2.4 GHz part. Ours agrees to a few MHz on the development host and not at all on the reporter's
  machine. It is a non-deterministic measurement in the original's 32-bit Windows binary (2026-09-22),
  so it is deliberately not reproduced.
* **`IO-out` on decode** (af626f8, 2026-09-11). An extraction prints ` IO-out: T, R` after `IO-in`, on the
  same line, only when writing took a measurable millisecond; `t` writes nothing and prints none. This
  build had printed no `IO-out` on decode at all.
