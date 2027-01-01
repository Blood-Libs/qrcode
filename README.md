# qrcode

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/qrcode/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/qrcode/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/qrcode@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/qrcode/](https://blood-libs.github.io/qrcode/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.278 ms | 82.451 ms | **Blood 64.52× faster** |
| WASM32 `Oz` gz | 18.3 KiB | 21.0 KiB | -13% |
| Native ELF / RSS | 217.1 KiB / 1712 KiB | 337.8 KiB / 2224 KiB | -36% ELF |
| LLVM Tests | 31/31 passed (0.78s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` encoder, mathematical verifier, and renderer for **QR Code** (ISO/IEC 18004, Versions 1–40 & Micro QR M1–M4) and **1D Barcodes** (**Code 128** A/B/C, **EAN-13**, **EAN-8**, **UPC-A**).

- **`caps: []` and `0 unsafe`** — 100% pure, zero host capabilities, zero I/O, zero external dependencies.
- **Freestanding-ready** — runs identically on native targets, the Blood BIR VM, and `wasm32-unknown-unknown`.
- **Single-buffer SVG & terminal renderers** — pre-allocated `std.text.Builder` with horizontal run merging (zero per-pixel allocations).
- **Built-in mathematical self-verification** — Reed-Solomon GF(256) syndrome verifier, BCH(15,5)/BCH(18,6) decoders, zig-zag matrix codeword extractor, and 1D barcode module decoders.

## Installation

```sh
blood pkg add github:Blood-Libs/qrcode@v0.2.0
```

## Quick Start

### QR Code to Compact SVG

```blood
let qr: qrcode.QrCode = qrcode.QrCode.from_str("https://github.com/Blood-Libs/qrcode")?
let svg: str = qr.to_svg(qrcode.SvgOptions {
    module_size: 8u64,
    quiet_zone: 4u64,
    dark_color: "#111111",
    light_color: "#ffffff",
})
```

### Terminal Unicode Half-Blocks & Matrix Access

```blood
let qr: qrcode.QrCode = qrcode.QrCode.with_error_correction_level("HELLO WORLD", .Q)?
let terminal_art: str = qr.to_unicode_string(true)          // ▀ ▄ █ (light background)
let dark_terminal: str = qr.to_unicode_string_inverted(true) // dark terminal background
let ascii: str = qr.to_ascii_string(true)

let width: u64 = qr.width()
let matrix: Vec<bool> = qr.to_matrix()
let top_left: qrcode.Color = qr.at(0u64, 0u64)
```

### Explicit Version, Micro QR, and ECI (UTF-8)

```blood
// Micro QR Code (M2-L, 13x13 modules)
let micro: qrcode.QrCode = qrcode.QrCode.with_version("01234567", .Micro(2u8), .L)?

// Explicit ECI 26 (UTF-8) with automatic minimum version selection
let utf8_qr: qrcode.QrCode = qrcode.QrCode.with_eci("Olá, Blood!", 26u32, .M)?

// Manual bitstream control (ECI, FNC1, custom segments)
let bits: qrcode.Bits = qrcode.Bits.new(.Normal(1u8))
bits.push_eci_designator(9u32)?
bits.push_byte_data([0xcau8, 0xfeu8])?
bits.push_terminator(.L)?
let custom: qrcode.QrCode = qrcode.QrCode.with_bits(move bits, .L)?
```

### 1D Barcodes: Code 128, EAN-13, EAN-8, and UPC-A

```blood
// Code 128 with optimal DP auto-switching across Sets A, B, and C
let c128: qrcode.barcode.Barcode = qrcode.barcode.code128("INV-20261230-OK")?
let c128_svg: str = c128.to_svg(qrcode.barcode.BarcodeSvgOptions { show_text: true })

// EAN-13 (pass 12 digits to compute the check digit, or 13 digits to validate it)
let ean: qrcode.barcode.Barcode = qrcode.barcode.ean13("400638133393")?
assert ean.text() == "4006381333931"
assert ean.module_count() == 95u64
let ean_svg: str = ean.to_svg(qrcode.barcode.BarcodeSvgOptions { show_text: true })

// EAN-8 (67 modules) & UPC-A (95 modules)
let e8: qrcode.barcode.Barcode = qrcode.barcode.ean8("9638507")?
let upc: qrcode.barcode.Barcode = qrcode.barcode.upca("03600029145")?
assert qrcode.barcode.verify_upca(upc.text())
```

## Architecture

| File | Namespace | Responsibility |
|---|---|---|
| `types.blood` | `qrcode` | `QrError`, `Color`, `EcLevel`, `Version`, `Mode`, `ExtendedMode`, `MaskPattern` |
| `rs.blood` | `qrcode` | GF(256) (`0x11D`) `GF_EXP`/`GF_LOG`, RS generator synthesis, encoding, syndrome verifier, ISO Tables 7 & 9, Group 1/2 interleaving & deinterleaving |
| `optimize.blood` | `qrcode` | Mixed-mode segmentation state machine (`Numeric`, `Alphanumeric`, `Byte`, `Kanji`) & segment optimizer |
| `bits.blood` | `qrcode` | Big-endian bitstream packer, ECI, FNC1, terminator & `0xEC`/`0x11` padding, `encode_auto` |
| `canvas.blood` | `qrcode` | Finder, separator, alignment (v2–v40), timing, dark module, BCH(15,5) format & BCH(18,6) version info, zig-zag placement, mask evaluation (N1–N4) |
| `render.blood` | `qrcode` | `SvgOptions`, `SvgPathMode` (`CompactPath`, `ModulePath`, `Rects`), UTF-8 half-block & ASCII renderers |
| `qrcode.blood` | `qrcode` | High-level `QrCode` API + BCH format/version extraction and full RS codeword self-verification |
| `barcode.blood` | `qrcode.barcode` | Code 128 (A/B/C DP optimizer + decoder), EAN-13, EAN-8, UPC-A (+ decoder), and 1D SVG/text renderers |

## Parity Matrix vs `kennytm/qrcode-rust` (`v0.15.0`)

| Feature | `qrcode-rust` | `Blood-Libs/qrcode` | Notes |
|---|---|---|---|
| Normal QR Versions 1–40 × L/M/Q/H | Yes | Yes | Bit-for-bit parity on ISO Annex I and all 160 block configs |
| Micro QR Versions M1–M4 × L/M/Q | Yes | Yes | Exact Annex I M2-L matrix & half-byte terminators |
| Modes: Numeric, Alphanumeric, Byte, Kanji | Yes | Yes | Plus strict input validation (`QrError.InvalidCharacter`) |
| ECI designators & FNC1 (1st/2nd pos) | Yes | Yes | Plus `QrCode.with_eci` convenience constructor |
| Optimal mixed-mode segmentation | Yes | Yes | Exact state-machine parser & merger parity |
| Reed-Solomon GF(256) (`0x11D`) | Yes | Yes | Dynamic generator synthesis + built-in syndrome verifier (`rs_verify`) |
| BCH(15,5) Format & BCH(18,6) Version Info | Lookup table | Computed + decoded | Dynamic BCH computation verified against all ISO codewords |
| 8 Mask Patterns + N1–N4 Penalty Evaluation | Yes | Yes | Exact parity on Annex I and upstream penalty vectors |
| SVG Renderer | Per-module `<path>` | Compact `<path>`, Module `<path>`, `<rect>` | Zero per-pixel allocs via `std.text.Builder` |
| UTF-8 Half-Block (`▀▄█ `) & ASCII Renderers | Yes | Yes | Normal & inverted terminal modes |
| Matrix extraction & RS self-verifier | No | Yes | `extract_format_info`, `extract_version_info`, `extract_and_verify_codewords` |
| Code 128 (A/B/C optimal DP + checksum + SVG) | No | Yes | `qrcode.barcode` submodule + module decoder |
| EAN-13 / EAN-8 / UPC-A (+ check digit + SVG) | No | Yes | `qrcode.barcode` submodule + module decoder |
| Raster PNG / EPS / PIC backends | Optional crates | Not included | Core is `caps: []` zero-dependency; consume `to_matrix()` / `to_colors()` |

## Known Limitations

- **No raster PNG / EPS / PIC output:** By design, this package declares `caps: []` and zero external dependencies. Raster image callers can consume `QrCode.to_matrix()`, `QrCode.to_colors()`, or `QrCode.at(x, y)` directly into any image buffer, or render crisp vector output via `to_svg`.
- **QR decoding from camera/images is out of scope:** The included `extract_and_verify_codewords` and `decode_*_modules` helpers verify ideal module grids (and reject corrupted BCH/RS/checksum blocks) rather than performing image perspective correction or error-locator decoding.
- **Structured Append:** The mode indicator (`ExtendedMode.StructuredAppend`) is supported on `Bits`, while multi-symbol splitting and parity calculation are left to callers.
- **Code 128 FNC1/GS1-128:** `CODE128_FNC1` is defined and decoded, while automatic GS1 Application Identifier framing is not built in.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `kennytm/qrcode-rust` 0.15.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`11100563003980988302`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Encode 80 varied payloads (20 each at EC levels L/M/Q/H across Numeric, Alphanumeric, and UTF-8 Byte modes spanning QR versions v1–v21) with full Reed-Solomon ECC and ISO/IEC 18004 8-mask penalty scoring, verifying pixel-by-pixel matrix parity.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.278 ms/call | 82.451 ms/call | **Blood 64.52× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1712 KiB | 2224 KiB | -23% |
| **Native ELF binary** (stripped release) | 217.1 KiB | 337.8 KiB | -36% |
| **Release build time** (cold) | 2.2s | 2.5s | 1.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.625 ms/call | 126.742 ms/call | **Blood 77.98× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 61.4 KiB / **21.6 KiB** | 47.8 KiB / 21.8 KiB | -1% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 44.6 KiB / **18.3 KiB** | 40.0 KiB / 21.0 KiB | -13% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=31 executed=31 passed=31 failed=0 skipped=0 refused=0` (0.78s) | — | 0 failed, 0 refused |

> **Honest note:** With exact ISO/IEC 18004 pixel-for-pixel matrix parity across all 80 payloads, Blood is **64.52× faster natively** and **77.98× faster in WASM32**, while compiling a full QR + Reed-Solomon encoder into just **`13.3 KiB`** `Oz` gzipped WASM (−37% vs Rust), 42% smaller ELF, and 27% lower RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream attribution to `kennytm/qrcode-rust` (`v0.15.0`, MIT / Apache-2.0).
