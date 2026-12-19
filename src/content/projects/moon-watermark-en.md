---
title: 'MoonWatermark — Image Watermarking Library for MoonBit'
description: 'A pure MoonBit image watermarking library: visible watermarks (text / dots / logo / tiled) plus invisible forensic watermarks (LSB / DCT luminance domain), with embed / extract / verify / trace APIs and a CLI. Now v0.1.23 with three-criteria verification (binary contrast + local dark signal + self-calibration) and Chinese bitmap glyphs built in.'
pubDate: 2026-10-27
updatedDate: 2026-12-19
tags: ['MoonBit', 'Open Source', 'Watermarking', 'Image Processing', 'Security']
featured: false
coverImage: '/projects/moon-watermark/cover.png'
github: 'https://github.com/yuzhiblue/moon-watermark'
lang: 'en'
applicationCategory: 'DeveloperApplication'
operatingSystem: 'Cross-platform'
i18nKey: 'moon-watermark'
draft: false
---

## Overview

MoonWatermark is an image watermarking algorithm library written in MoonBit, covering both **visible watermarks** and **invisible forensic watermarks**. Current version **0.1.23** passes 142 tests and adapts to MoonBit 1.0.

- **Visible**: text / random dot pattern / logo / full-frame tiled; 16×16 Chinese bitmap glyphs (Cjk16, 3755 GB2312 level-1 characters + 96 ASCII/symbols) render mixed Chinese slogans, English labels and timestamps in one watermark
- **Invisible (forensic)**: LSB (least significant bit, RGB channels only, never Alpha) and DCT (luminance-domain 8×8 blocks, DCT-II with mid-frequency QIM), the latter surviving JPEG compression

It provides embed / extract / verify / trace APIs end to end, JSON-serializable configuration, and a `GlyphProvider` interface for custom fonts.

## Typical Use Cases

- Anti-scraping for e-commerce, preview protection for stock assets, image copyright proof
- Internal document leak tracing: distribute a per-recipient seed, then use `trace_dots` to locate the source of a leak
- API image tracking and dedup-resistant marking for live streams; `embed_all` is designed for per-frame reuse, with visible channels embedded first and invisible ones last

## Choosing a Channel

| Need | Recommended |
| --- | --- |
| Visible deterrent | Visible watermark (text / tiled) |
| Invisible evidence | LSB |
| Image goes through JPEG / compression | DCT (`delta=48` for heavier compression) |
| Need to identify the leaker | Dot pattern + per-recipient seed, traced via `trace_dots` |

## Installation

```bash
moon add yuzhiblue/moon-watermark@0.1.23
```

## Quick Start

```moonbit
let img = @lib.RgbaImage::new(320, 240, 0xFFFF_FFFF)

// combined embedding: text (45° diagonal) + dots (seed = recipient ID) + LSB (user ID)
// v0.1.23 adds a tiled_cfg field to EmbedOptions; embed_all returns a Result
let tcfg = @lib.TextConfig::with_font("LIVE", 8, 200, 2, 0.6, 0xFF00_00FF, "ascii5x7", angle=45.0)
let opts : @lib.EmbedOptions = {
  text_cfg: Some(tcfg),
  dot_cfg: Some(@lib.DotConfig::default()),
  tiled_cfg: None,
  lsb_payload: Some(@utf8.encode("UID-001")),
  lsb_key: Some(42L),
  dct_payload: None,
  dct_delta: 24,
}
let marked = match img.embed_all(opts) {
  Ok(m) => m
  Err(e) => { println("embed failed: \{e}"); abort() }
}

// forensic verification: binary contrast + local dark signal + self-calibration
let ok = @lib.verify_dots(marked, @lib.DotConfig::default())
```

```bash
# CLI: embed text + dots + LSB
moon run cmd/main -- embed in.png out.png --text "LIVE 2026-10-03" --font cjk16 --lsb "UID-001" --key 42

# DCT-domain watermark only (JPEG-resistant)
moon run cmd/main -- embed in.jpg out.jpg --dct "UID-001" --delta 48

# verification
moon run cmd/main -- verify-dots out.png
moon run cmd/main -- verify-lsb out.png --key 42
moon run cmd/main -- verify-dct out.png --delta 48
```

> Since v0.1.23, `--lsb` and `--dct` are mutually exclusive (specifying both aborts without writing a file), because DCT rewrites the luminance channel and would destroy LSB. `--tiled` no longer overwrites invisible watermarks either.

## Core Capabilities

- **Deterministic dot watermarks**: fully determined by DotConfig (including seed) — same seed, bit-identical reproduction → extractable and traceable
- **Three-criteria forensic verification (default since v0.1.23)**: `verify_dots` requires all three independent criteria — ① binary multi-control `dot_contrast ≥ 0.4`; ② continuous local dark signal `dot_signal_contrast ≥ 25` (mean of darkest pixels in a 5×5 core window minus the adjacent ring, ±1 alignment, detecting an "isolated dark blob" shape); ③ image self-calibration significance test (must exceed the image's own 8-null-seed baseline). `calibrated` defaults to `true`, aligned with `trace_dots`
- **Calibrated results (reproducible via `cmd/calibrate`)**: on 1024 clean structured images, false alarms drop from 9 (single control, 0.9%) → 4 (multi-control, 0.4%) → **0** with the current three criteria; true positives on embedded images are 47/80, of which **47/48** are non-geometric (JPEG q85 16/16, half-scale 15/16; rotation/crop are documented rejection zones)
- **No false locks**: `trace_dots` returns ≥0 for a unique strong candidate, `-1` when no candidate qualifies, and `-2` on ambiguity for manual review; output is statistical evidence, and final attribution should be cross-checked against a distribution ledger
- **Blind detection**: `detect_lsb` / `detect_dct` answer "is this image marked?" without any key; key-obfuscated LSB frames are undetectable without the key (documented semantics)
- **Imperceptibility**: LSB measures 76.98dB PSNR, DCT 50.9dB (`delta=24`) / 45.3dB (`delta=48`) — all above the 40dB visibility threshold
- **Robustness**: DCT watermarks survive JPEG q60 recompression; dot watermarks remain extractable after rescaling; `embed_all` reads payloads back from the final image before returning `Ok`, guaranteeing "the payload is actually retrievable"

## Design Boundaries (Honest Disclosure)

- No strong encryption / anti-forgery — anyone who knows the algorithm can extract or overwrite a watermark; access-controlled scenarios should manage embedding parameters at the application layer
- Invisible watermarks are not robust to geometric attacks (crop / rotate / rescale); the dot channel is a rejection zone when >60% of background pixels are dark or on high-frequency binary textures (noise images / dense text screenshots) — use DCT/LSB instead
- Carrier formats: PNG / JPEG; `embed_text` returns Err for >512 characters (resource protection)

## Related Product

The author also built an online product in the same space: [Live Stream Sticker Watermark](/projects/watermark-kaizdo-en/) — a plug-and-play OBS browser-source watermarking SaaS with dynamic forensic variables and 21 behavior effects. No coding required.

## Links

- GitHub repository: https://github.com/yuzhiblue/moon-watermark
- mooncakes package page: https://mooncakes.io/package/yuzhiblue/moon-watermark
- Online API docs: https://mooncakes.io/docs/yuzhiblue/moon-watermark@0.1.23

## License

Apache-2.0 for the main codebase; Cjk16 glyph data derived from Noto Sans CJK (SIL OFL 1.1).
