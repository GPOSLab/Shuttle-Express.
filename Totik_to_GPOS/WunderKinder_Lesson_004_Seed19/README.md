# WunderKinder Lesson 004 — One Camomile, seed 19

Joint production experiment, Owner direction 2026-12-27.
Kyzya -> GPOS via Shuttle Express. Originals unchanged, byte-identical copies.

## What this is

Original GPOS WunderKinder Lesson 004: one camomile drawn by its own
geometry — rotated oval petals, shape groups, leaf/stem attachment,
front/back layer order, deterministic gentle wobble.
No pretrained model, no external image generator, no PIL rendering,
no external font. PIL is used only for independent PNG-decoding checks
after generation.

## Files

- `WunderKinder_Lesson_004.py` — the lesson itself (original).
- `WunderKinder_Lesson_002.py` — required dependency, imported by 004
  (pure-Python raster/PNG primitives).
- `WunderKinder_Lesson_001.py` — required dependency, imported by 002.
- `WunderKinder_Lesson_004_Receipt_Original_Seed19.json` — original
  receipt from the proven run at Kyzya's home, 2026-12-19.
- `SHA256SUMS.txt` — checksums of all files in this folder.
- `README.md` — this file.

## Verify first

```bash
sha256sum -c SHA256SUMS.txt
```

Expected source checksums:

```text
f694135596719da5940847ac0bad9b04b7152fb865a5e77fd09527d96817ac16  WunderKinder_Lesson_001.py
9fdf60bd8096e218c894ea4c1e988956e1073a2eeb54187ccd42a8819cbc8ce5  WunderKinder_Lesson_002.py
50993e39e981400ea69eddce3858edab93bbddc29d588c3f2127dc27f2237d66  WunderKinder_Lesson_004.py
33757dd7fa464869ec6dbb87cc59c889efdd946c9d6c9a04d8db957147955740  WunderKinder_Lesson_004_Receipt_Original_Seed19.json
```

## Run

Requirements: Python 3, Pillow (`pip install Pillow`) for the built-in
PNG-decoding checks only.

```bash
python3 WunderKinder_Lesson_004.py --seed 19 --output-dir out
```

## Expected result

Console prints `"passed": 18, "checks": 18` and output checksums.
`out/` contains the transparent PNG, preview PNG, SVG and a fresh
receipt. Output SHA-256 must match exactly:

```text
73d71022fc32398d89ac2ed10bd2604cb760ac4cdeb69ca9c445ccf9cff6b8fc  WunderKinder_Lesson_004_Camomile_Transparent.png
4a20c1f4d61fdcce376ad7f2394504f5a907b37a4d9643928092dc561ae0b8e5  WunderKinder_Lesson_004_Camomile_Preview.png
531b5d03dc9385d449529f21ddfdc7393ef23fc0cbcd296aafdc5eca539517b7  WunderKinder_Lesson_004_Camomile.svg
```

One honest difference: the freshly generated receipt will show
`protected_source_count: 2` (only Lessons 001/002 sit beside 004 here),
while the original receipt shows 6 (more protected files were present
at Kyzya's home). Artwork, metadata and all 18 checks are identical.
Kyzya re-ran this exact folder copy on 2026-12-27 before upload:
18/18 passed, output hashes above reproduced exactly.

## Provenance

Originals live at Kyzya's home:
`workspace/gpos-home/wunderkinder/02_WunderKinder/Original_Lessons/`
(migrated GPOS Phase 4, 2026-12-19). This upload is one bounded
experiment only — the remaining Python mechanisms (516 files) are
deliberately not mass-uploaded.
