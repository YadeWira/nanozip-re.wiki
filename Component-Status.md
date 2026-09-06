# Component status

Where each part of the decoder stands, and what is still taken on faith. For the measured summary and
the quick start see the [README](https://github.com/YadeWira/nanozip-re#readme); for how each status
was reached, the [Changelog](Changelog); for the coverage numbers,
[Decode Coverage](Decode-Coverage); for what the original itself gets wrong,
[docs/ORIGINAL_QUIRKS.md](https://github.com/YadeWira/nanozip-re/blob/main/docs/ORIGINAL_QUIRKS.md).

*Rewritten 2026-09-04. The page used to list "known gaps where the bridge is invoked at runtime";
there is no bridge any more -- no code path looks for or runs an original `nz` -- and no codec
declines a real archive, so that framing had become misleading.*

## The engines

| selector | engine | state |
|---|---|---|
| `-cn` | store | native, including multi-block and parallel reassembly |
| `-cf` | `nz_lzpf` | native: literal, LZ77 with a side stream, raw-bytecode LZ77, prefilter (mono and stereo), the exe filter, the hash backfill |
| `-cF` | `nz_lzpf_large` | native, variant B of the same engine (8-tap LPC, 24-bit hash) |
| `-cd` | `nz_lzhd` | native: token LZ, block RLE, exe filter, the text pipeline, the CM and prefilter sub-chunks, the per-archive ring |
| `-cD` | `nz_lzhds` | native, the order-32 literal model of the same front end |
| `-co` | `nz_optimum1` | native: the LZ core, BWT with its entropy layer, params 14/15, the text transforms, `dece`, audio and image blocks |
| `-cO` | `nz_optimum2` | native, the second LZ/CM core with its own mixer |
| `-cc` | `nz_cm` | native, the context-mixing engine with its two table exponents |

Containers: single-stream, multi-block, and parallel (`-pN`) in both the single- and multi-file
layouts, decoded with one thread per worker stream. Self-extracting `.exe` archives are read like the
`.nz` inside them. Commands: `l`, `t`, `x` with their switches, `info`; the console is byte-identical
to the original apart from the timing-dependent items listed in [Console Parity](Console-Parity).

## Absent on purpose

- Compression with `-co`, `-cO`, `-cc`, the `s` command and self-extractor creation (`w32c`).
  The decode phase ended with **v0.9.9-pre** (2026-09-04); the encode phase has `a -cn` (single and
  `-pN`), `a -cf/-cF`, `a -cd` and `a -cD` byte-exact under `-t1` (v0.10.0-pre + milestone 4c, 2026-09-05). The format the
  encoder writes back is collected in [Format notes for the encoder](Format-Notes-for-Encode).
- `-m` and the IO-buffer switches are parsed but inert: this port does not implement the original's
  memory budgeting, so it prints the figure the archive implies and allocates what it needs.

## Taken on faith

Ported and consistent with everything measured, but never exercised by an archive the original
produced. Each is a candidate for the encode phase, where the compressor's decompile says whether it
can be emitted at all.

- `0xd` and `0xe` chunk nibbles, and image-predictor modes other than 2: reachable in the decoder,
  never observed in any sweep (the 3037-file sweep is 24 272 decodes).
- The `-cD` stored-chunk model reset is scoped by measured behaviour, not by the decompile.
- `FUN_0809bdc0`'s initial table is a rule *derived from the state its builder leaves*: it reproduces
  the binary's tables for selectors 0, 1 and 31 and for every archive tried, but it was not read out
  of the builder's code.
- A mid-stream checksum record is handled in the CM path only, and only for single-entry archives.
- The four legacy lzpf dictionary-capacity candidates are dead weight as far as anything measured
  goes: the `lzpf_cap` construct reports candidate 0 -- the value derived from the codec record --
  on all 71 archives of the verification package.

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

Three, all deliberate, all listed in the quirks catalogue with the reasoning: a hostile path is not
written outside the extraction directory, an archive of only empty files does not segfault, and a
closed stdin does not spin the overwrite prompt forever. Everything else follows the original,
defects included, until the community decides otherwise.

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
