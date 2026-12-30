# Changelog

All notable changes to `qrcode` are documented in this file.

## [0.2.0] - 2026-12-30

### Performance
- **64-bit SWAR bitboard mask penalty evaluator (`canvas.blood`):** Packs the unmasked matrix once into 1/2/3-word `u64` row bitboards (covering Normal QR v1–v40 up to 177×177), patches only the 30 format-info bits per mask, and evaluates all 4 ISO/IEC 18004 penalty rules (N1 horizontal + vertical runs via shift chains and `std.u64.popcount`, N2 2×2 blocks reusing adjacent-match words, N3 finder-like `1011101` + flanking 4-light masks word-parallel, and N4 dark-module popcount) across all 8 masks with zero matrix clones, zero inner column loops, and exact monotonic early-exit pruning.
- **Compact flat `Vec<u8>` module canvas & single-pass color output (`canvas.blood`, `qrcode.blood`):** Replaced enum module storage with compact bit-packed `u8` module states enabling branchless masking `(m ^ (inv & (m >> 1))) & 1`, precomputed BCH format/version tables (`FORMAT_INFO_QR`, `VERSION_INFO_QR`), 12×6 tile mask LUTs (`MASK_LUT`, `MASK_W0..W2`), division-free 2-column zig-zag `draw_data`, unrolled row packing, and single-pass `canvas_apply_best_mask_to_colors` in `QrCode.with_bits`. Also accelerated public `Canvas.penalty_*` methods (15-bit shift register in `penalty_finder`, branchless 2×2 checks).
- **Zero-allocation LFSR Reed-Solomon encoder (`rs.blood`):** Replaced per-block `Vec` division and modular GF(256) multiplies with a 512-byte `GF_EXP_512` lookup table, all 18 precomputed ISO Annex A generator log polynomials (`RS_GEN_2`..`RS_GEN_30`), stack-buffer LFSR encoding writing directly into the interleaved EC output, and direct interleaved data placement.
- **Fast segmentation & bitstream encoding (`optimize.blood`, `bits.blood`, `types.blood`):** Added 256-byte `EXCL_CHAR_SET` and `ALPHANUMERIC_LUT` lookup tables, bulk/branchless `Bits.push_byte_data`, binary-search `find_min_version`, exact `Vec.with_capacity` pre-allocation, and `@inline` / `@overflow(wrap)` on verified hot loops.
- **SVG rendering pre-allocation & constant suffixes (`render.blood`):** Hoisted constant coordinate/element fragments and added exact capacity estimation in `render_svg` (`CompactPath`, `ModulePath`, `Rects`).
- **Verified VM BIR benchmark (`fixture.bin`, 80 payloads v1–v21 across L/M/Q/H):** Reduced total VM steps from **1,310,902,336** (previously exceeding the single-test 200M VM step budget) to **73,582,243** (`1,247 ms` in a single run, **17.82× fewer VM steps**, `-94.39%`) with bit-exact FNV-1a parity (`11100563003980988302`).

### Added
- Unit tests validating exact parity between the 64-bit SWAR bitboard mask scorer and `Canvas.penalty_score` across 1/2/3-word width and format-info boundary versions (`v1, v11, v12, v13, v27, v28, v29, v40`).

### Compatibility
- 100% backwards-compatible public API (`v0.1.0` -> `v0.2.0`), `caps: []`, `0 unsafe`, `0` external dependencies.

## [0.1.0] - 2026-12-30

- Initial release of pure Blood QR Code (ISO/IEC 18004 Versions 1–40 and Micro QR M1–M4) and 1D Barcode (Code 128, EAN-13, EAN-8, UPC-A) encoder and renderer.
