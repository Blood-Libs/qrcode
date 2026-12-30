# Third-Party Notices and Attribution

This package (`qrcode`) is an independent, clean-room implementation of an ISO/IEC 18004 QR Code
and Micro QR Code encoder (plus ISO/IEC 15417 Code 128 and ISO/IEC 15420 EAN-13 / EAN-8 / UPC-A
1D barcode encoders and renderers) written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`,
zero I/O, zero external dependencies, compatible with native targets, the Blood BIR VM, and
freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

- **Project:** `qrcode-rust` (`kennytm/qrcode-rust`)
- **Repository:** <https://github.com/kennytm/qrcode-rust>
- **Tag / Commit studied:** `v0.15.0` (`6f45f7e`)
- **Original License:** Dual-licensed under MIT OR Apache-2.0
- **Original Copyright:** Copyright (c) 2016 kennytm

The ISO/IEC 18004 version/error-correction capacity tables, Group 1 & Group 2 block interleaving
specifications, GF(256) (`0x11D`) Reed-Solomon arithmetic, mixed-mode segmentation state machine,
functional/alignment/timing/format/version matrix geometry, zig-zag placement cursor, mask penalty
scoring rules, SVG/Unicode rendering formats, and conformance test vectors were studied from
`kennytm/qrcode-rust` and re-implemented idiomatically in pure Blood.

## Standards Implemented Clean-Room

- **ISO/IEC 18004** — QR Code (Versions 1–40 × L/M/Q/H) and Micro QR Code (Versions M1–M4),
  BCH(15,5) format information, BCH(18,6) version information, and Reed-Solomon GF(256) syndrome
  verification.
- **ISO/IEC 15417** — Code 128 (Sets A, B, and C, optimal dynamic-programming auto-switching,
  `SHIFT`, and modulo-103 check character).
- **ISO/IEC 15420** — EAN-13, EAN-8, and UPC-A (GS1 check digit calculation/validation, L/G/R
  parity encoding, and guard bars).
