# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [0.0.6](https://github.com/OxideAV/oxideav-embroidery/compare/v0.0.5...v0.0.6) - 2026-12-27

### Other

- Require oxideav-core 0.3

## [0.0.5](https://github.com/OxideAV/oxideav-embroidery/compare/v0.0.4...v0.0.5) - 2026-11-16

### Other

- decode and write the trim record 80 80 07 00
- Framework demuxer: report decode warnings as container metadata
- Throughput example, README before/after table, CHANGELOG
- prefix-table symbol decode; literal streams coded from their bytes
- render every thumbnail in one walk of the design
- compile-time movement and record tables, single-buffer encode
- Decode diagnostics: control codes without file evidence are never silent movement
- README + CHANGELOG: 2026-09 fixture round (80/80), XXX palette, PEC layout bytes, HUS magic
- fixture sweep over docs/embroidery/fixtures-2026-09 (80 files)
- positional 21-slot palette block, trailer, byte-exact re-serialisation
- surface section-1 +31..+33 and +40..+45 raw; layout-chosen +31 on write
- second documented magic, end-record-less streams, VIP name from the record tail; GL decode stats
- Drop the empty impl blocks left by the non_exhaustive pass
- API hygiene: non_exhaustive model, option and file records; hide gl

### Fixed

- EXP: the trim record `80 80 07 00` is decoded as `Command::Trim { dx: 0, dy: 0 }` — a thread cut with no needle movement — and is strict-clean. Pinned by a purpose-made design contributed by the reporter of the record (`tests/fixtures/exp_trim/`: EXP and PEC renderings from two unrelated producers; 21 trim records, each at the needle position where the PEC rendering trims, payload always `07 00` and demonstrably not a displacement). `80 80` with any other payload stays unevidenced: skipped without movement and reported.
- EXP: a control record whose code byte has no file evidence is no longer decoded as a silent jump. Only `80 01` (colour change) and `80 04` (jump) occur in the staged corpus (9 files, 43 + 938 records); `80 02` and the other odd codes still follow the documented rule but are reported, and every other even code is consumed with **no command and no needle movement** and reported, so an unknown record can no longer shift the rest of the design.
- DST: a record with bit 6 but not bit 7 of byte 3, or without the two always-set low bits, is reported instead of passing as an ordinary stitch (its movement, defined by the ternary table, is unchanged).
- PEC (and PES / PHC / PHB / PHX through it): a long-form axis with the undocumented third flag bit (`0x40`) is reported.
- HUS / VIP: an attribute byte outside the five corpus-validated values is skipped and reported (it used to fail the whole decode with `Error::Invalid`).
- JEF: an undocumented escape code is now the typed `Error::UnknownControl` (was `Error::Invalid`); its record length is undocumented, so it stays an error in every mode.

### Changed

- EXP writer: `Command::Trim` is written as the trim record `80 80 07 00` followed by `80 04` jumps for its displacement (it used to be a bare `80 04` jump, which lost the cut). `exp::encode_with` with `ExpEncodeOptions::with_trim_records(false)` keeps the former output.
- Throughput (output byte-identical): DST encode 45 → 297 M records/s and decode 315 → 556 (compile-time movement / record tables derived from the single ternary bit table, one extents pass, one buffer); PEC / PES encode 54 → 165 (all thumbnails rendered in one walk of the design); HUS / VIP decode 64 → 90 (10-bit prefix-table GL symbol decode) and encode 84 → 102 (literal streams coded without a token list); EXP decode 743 → 1 690 (exact allocation). `examples/throughput.rs` measures every format on a synthetic design and on a directory of real files.
- `#[non_exhaustive]`: the model records `Design`, `Thread` and `Counts`; the encode options `DstEncodeOptions`, `HusEncodeOptions`, `JefEncodeOptions` and `PecEncodeOptions`; the parsed file records `DstHeader`, `DstFile`, `HusFile`, `HusDecoded`, `JefFile`, `PecBlock`, `PesFile`, `PhcFile`, `PhbFile`, `PhxFile`, `Vp3File` and `XxxFile`. Code outside the crate builds the model and option records with `Default` plus the `with_*` setters. `Extents` (a bounding box) and the palette entries `ThreadColor` / `PhxColor` are unchanged.
- `#[doc(hidden)]`: the `gl` stream-compressor module (still `pub` for tests and fuzz).

- `xxx::parse`: `XxxFile::stitch_data` now ends at the palette escape (it used to run to end of file); the palette block and the bytes after it are parsed separately.
- `hus::parse_vip` no longer fails on VIP inserted records whose head differs from the corpus layout; the record is kept raw and the name is read from its length-prefixed tail (`vip_name` is `None` when no tail is consistent).

### Added

- `exp::ExpEncodeOptions` (`new`, `with_trim_records`) and `exp::encode_with`.
- `tests/exp_trim.rs` over the four trim fixtures: constant trim payload, strict-clean decode, identical needle penetrations across EXP A / EXP B / both PEC renderings, trim sites equal to the PEC trim sites, byte-exact decode → encode of both EXP files, PEC → EXP conversion keeping every trim.
- Decode diagnostics: `Design::diagnostics` (`Diagnostics`, `DecodeWarning`, `WarningAction::{Skipped, DecodedByRule}`; at most 64 warnings kept in detail, all counted), `DecodeOptions` (`new` / `strict` / `with_strict` / `check`), `decode_with`, `exp::decode_with`, and `Error::UnknownControl { format, code, offset }` for strict decodes.
- Framework demuxer: a `decode_warnings` container-metadata entry (the warning count) whenever a decode met such records.
- Tests: the EXP control-record tally of the corpus against its HUS siblings (zero needle drift with the HUS-only trims dropped), strict-clean decode of every corpus and fixture file, a property test that unevidenced EXP controls never move the needle; fuzz target `exp_decode`, and the strict / lenient agreement property in `decode_any`.
- `with_*` setters for every field of `Design`, `Thread`, `DstEncodeOptions`, `HusEncodeOptions`, `JefEncodeOptions` and `PecEncodeOptions`.
- HUS: the second documented magic `0x00C8FC5D` (`hus::MAGIC_FC5D`, `HUS_MAGICS`), `HusFile::magic`, `HusEncodeOptions::magic` / `with_magic`; streams without an end-of-design record decode; `HusFile::vip_record`.
- GL: `gl::decompress_stats` / `GlStats` (literal and match counts, longest match, longest coded distance, distance-0 matches, blocks, bytes consumed).
- PEC: `PecBlock::layout_bytes` (`+31..+33`) and `PecBlock::writer_mark` (`+40..+45`) surfaced raw, `PecBlock::has_pe_design_mark`, `PE_DESIGN_MARK`; `PecLayout` (`Classic` = `20 FF 00`, `V5` = `FF FF 00`, `for_pes_version`, `from_bytes`) and `PecEncodeOptions::layout` / `with_layout` choosing `+31` on write (standalone `.pec` and `#PES0001` always classic).
- XXX: the pinned 21-slot palette block — `XxxPalette`, `PaletteEscape`, `XxxFile::palette` / `trailer` / `used_slots` / `threads`, `xxx::write` (byte-exact re-serialisation) and `xxx::encode_palette_block`.
- `tests/fixtures_2026_09.rs`: sweep over the 80 redistributable fixtures of `docs/embroidery/fixtures-2026-09/` against their `notes.md` tables, with writer round-trips (80 / 80 pass).

## [0.0.4](https://github.com/OxideAV/oxideav-embroidery/compare/v0.0.3...v0.0.4) - 2026-10-23

### Other

- edition 2024, MSRV 1.95

### Changed

- edition 2024, MSRV 1.95.

## [0.0.3](https://github.com/OxideAV/oxideav-embroidery/compare/v0.0.2...v0.0.3) - 2026-08-15

### Other

- real-corpus match re-compression + zeroed-ring pin
- README + CHANGELOG for the GL match-layer + fuzz arc
- libFuzzer harness — GL bitstream, GL round-trip property, whole-crate decode, structured HUS container
- match-bearing encoder (compress_lz) exercising the documented match/offset layer

### Added

- GL match-bearing encoder `gl::compress_lz`: greedy hash-chain LZSS
  over a caller-chosen window (1024…16384) emitting the documented
  match layer in full — length codes 256…509, offset symbols 0…14
  with their extra bits, distance-0 self-extending copies. The
  literal-only `gl::compress` stays the producer-shaped HUS/VIP
  encoder and its output is unchanged. The decoder's match, offset
  and ring-buffer rules — previously implemented from the staged
  documentation but unexercised by any real stream — are now locked
  in by round-trips over every offset symbol at both range edges,
  the extreme match lengths, ring wraparound, all five window
  levels, and multi-block match-bearing streams; a match-compressed
  stream triple also decodes through the real HUS container path.
- libFuzzer harness (`fuzz/`, its own workspace): hostile raw GL
  bitstreams, a structure-aware GL round-trip property over both
  encoders and every window level, all public decode entry points
  plus the framework demuxer, and a structured HUS/VIP container
  target that always reaches the GL layer. All four targets ran
  bounded locally before landing with zero findings (0.2M–16M execs
  each); a match-bearing GL stream also joined the deterministic
  robustness suite's mutation/truncation seeds.

## [0.0.2](https://github.com/OxideAV/oxideav-embroidery/compare/v0.0.1...v0.0.2) - 2026-08-11

### Other

- table-driven symbol emission in the encoder
- sweep gl/edr/hus-decode/hus-encode through the robustness harness
- README + CHANGELOG for the round-440 arc
- oxideav-core integration — registry, demuxer, vector decoder
- the container family — PTN as plain JEF, JEF+/JPX stitch decode
- decode + encode the RGB colour companion; accept both .inf record-area conventions
- pin the round-1 open encoder choices to the corpus findings
- full HUS/VIP stitch decode + encode over the GL bitstream
- ArchiveLib GL bitstream — decoder + literal-only encoder
- describe the widened format family
- expose decode_header for the shared tape-family header
- align crate docs with the widened format coverage
- sweep the new surfaces through robustness + dispatch
- extension-family recognition to the staged depth
- decode + encode the plain-text colour companion
- parse the documented 256-byte header
- parse the HUS-layout header behind its own magic
- decode PHC's multi-design sibling
- vendor-neutral name for the stray-byte tolerance test
- signature probe + producer-string skim
- reject impossible .inf colour counts before allocating
- crate-level roundtrip doctest
- saturating extents/positions, encode-side range guards, robustness suite
- README format-support matrix + CHANGELOG for the round-1 surface
- cross-format agreement oracle over self-synthesized designs
- phx, hus: PHX best-effort decode (unvalidated) + HUS header/metadata; format probe/dispatch
- exp, jef: Melco EXP (+ .inf companion) and Janome JEF, decode + encode
- Brother PHC decode via its embedded PEC stream
- Brother PES container decode + container-minimal encode
- Brother PEC block + standalone .pec, decode + encode
- Tajima DST decode + encode
- typed stitch-design model (commands, threads, extents, counts)

### Added

- ArchiveLib GL bitstream module (`gl`): full decoder for the
  block-structured static-Huffman LZSS scheme HUS/VIP compress with
  (matches, offsets, degenerate code sets, multi-block streams) plus
  a literal-only encoder matching the shape every real producer
  emits. General-purpose, not embroidery-specific.
- Husqvarna HUS/VIP **full stitch decode + encode** over the GL
  bitstream — previously header-only. Corpus-validated: all 33 real
  compressed streams decode to exactly the declared record count and
  the stitch stream matches the sibling EXP record-for-record.
- Corrected HUS header reading per the staged corpus findings: the
  inline 8-byte ASCII label at 0x20, and VIP's inserted name record
  (signature, three u32 fields, UTF-16LE design name) parsed rather
  than surfaced as opaque bytes.
- `.edr` colour-companion decode + encode (4-byte RGB records with
  the `FF FF FF 00` sentinel), cross-checked against `.col`/`.inf`
  siblings.
- JEF container family: `.ptn` decodes as plain JEF; the flag-1
  members (`.jef+`, `.jpx`) decode their stitch stream with an empty
  colour table (layout unpinned); date-stamp accessor; undocumented
  format flags now reject.
- oxideav-core framework integration behind a default-on `registry`
  feature: `register(ctx)` installs a container demuxer with content
  probe + extension map and a codec decoding designs to
  `Frame::Vector` (one stroked polyline per colour block);
  `make_demuxer`/`make_decoder` direct factories; public
  `design_to_vector`. The no-default-features build stays
  dependency-free.
- Corpus-gated integration tests (`tests/corpus.rs`) that re-run the
  staged-corpus validation against real purchased designs when
  present and skip cleanly otherwise.

### Changed

- Encoder choices pinned to the staged corpus findings: DST signed
  header fields are sign-first with space-padded magnitudes and
  `PD:******`; PEC writes the invariant section-1 `FF 00 06 26` and
  section-2 `0x31`/`0xF0FF` bytes and surfaces the 11-byte label
  continuation on decode; EXP jumps use the `80 04` escape; JEF's
  second per-colour array writes the corpus-uniform value 13.
- `.inf` decode accepts both record-area conventions observed in the
  corpus (counted from offset 16 or from offset 8).
- DST numeric parsing accepts the deviating writer's forms
  (zero-padded magnitudes, negative-signed zero, dashes).

- Typed stitch-design model (`Design`): relative needle moves in
  0.1 mm units, jump/trim/colour-change/stop/end commands, thread
  palette, extents/counts/position helpers.
- Tajima DST decode + encode: ternary stitch records, ASCII header,
  trim-by-jump-run convention, stray-trailing-byte tolerance.
- `dst::decode_header` as a standalone entry point for the
  corpus-documented tape-family siblings (Barudan DSB, ZSK DSZ) that
  carry DST's 512-byte header verbatim over differently-encoded,
  undocumented records.
- Brother PEC decode + encode (standalone `.pec` and the embedded
  block): short/long-form axis codec, jump/trim flags, colour
  changes, per-colour 1-bit thumbnails, and the Brother 64-entry
  thread table as data.
- Brother PES decode (via the embedded PEC block, 30 version codes
  mapped) and container-minimal `#PES0001` encode.
- Brother PHC decode: validated container layout, palette,
  thumbnails, raw design record, PEC stream at the structural offset.
- Brother PHB decode: PHC's multi-design sibling (second copyright
  string, +36 body shift, `259 + 230n + 45` stitch offset, design
  count surfaced as a documented-but-unproven hint).
- Brother PHX best-effort decode (unvalidated — no real sample
  exists): header walk, RGB colour list, bitmap section, chunked
  body, PEC stream via `#VAR`.
- Melco EXP decode + encode plus the `.inf` colour companion.
- `.col` plain-text colour-companion decode + encode (count line +
  `index,R,G,B` records; corpus-validated against `.inf` values).
- Janome JEF decode + encode: validated header, colour table,
  `80 01/02/10` escapes.
- Husqvarna HUS header/metadata parsing.
- Husqvarna VIP header/metadata parsing: HUS's validated layout with
  its own magic.
- Husqvarna/Pfaff VP3 signature probe + producer-string skim (stitch
  section undocumented).
- Compucon/Singer XXX header parsing: 256-byte header with the
  corpus-validated colour count at `0x27`, raw sections surfaced;
  extension-gated (no signature exists) and stitch decode blocked on
  the unestablished record vocabulary.
- Bernina ART extension-family recognition with
  version-from-extension hints (`.art42` … `.art90`); everything
  structural is a documented total gap upstream, so no content probe
  or parser exists yet.
- Format `probe()`/`decode()` dispatch and a cross-format agreement
  test suite over self-synthesized designs.
- Bootstrap scaffold: crate layout, CI shims, license, error stub.
