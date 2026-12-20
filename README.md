# Senza Solar — Design Assets Archive (de-duplicated)

Private archive of the forensic consolidation of all **Senza Solar / Senergy / Solarmint Energies** design assets found on the production PC (copied 19 Dec 2026, final design pack added 20 Dec 2026).

Because the payload is **3.17 GB** (1,108 unique files, some far over GitHub's 100 MB file limit and larger than a practical Git repository), the files are stored as **four ZIP parts attached to a GitHub Release**, not as committed repository files. This repository holds the index, provenance manifests and checksums only.

## Download

Open **[Releases](../../releases)** → `v1.0.0` and download all four ZIP parts:

| Release asset | Files | Uncompressed | ZIP size | SHA-256 |
|---|---:|---:|---:|---|
| `senza-solar-design-assets-part01.zip` | 526 | 1,095.4 MiB | 1,081.4 MiB | `f2a59c9bf79a7adba6cad143b84f5fea6a3a5b3852e1ca62045e43c2f2524096` |
| `senza-solar-design-assets-part02.zip` | 524 | 432.0 MiB | 424.9 MiB | `1c30ff6a73be54583eb216170a9caf6e4ec4350e2de2650efbaaa3078d5d2dc8` |
| `senza-solar-design-assets-part03.zip` | 2 | 758.7 MiB | 758.7 MiB | `ab0f7b2b657297229e199c8f527182abc2f16952a5e64c7f2c36277f0d94291e` |
| `senza-solar-design-assets-part04.zip` | 56 | 881.9 MiB | 881.3 MiB | `ba3b4c92580e56526c7a2688c36bc1329bc6492481c2e2733517e391b2d3633d` |
| **Total** | **1,108** | **3,168.0 MiB** | **3,146.4 MiB** | |

Checksums are also in [`_RELEASE_SHA256SUMS.txt`](_RELEASE_SHA256SUMS.txt):

```powershell
Get-FileHash -Algorithm SHA256 .\senza-solar-design-assets-part0*.zip
```

## Restore / extract

1. Download all four ZIP parts into the same folder.
2. Extract **each** ZIP into the **same** destination folder (the parts contain different files with the original folder structure; there are no split files and no password).
3. Result: **1,108 files, 3,321,847,922 bytes (3,168.0 MiB)**, with paths relative to the original consolidated folder `C:\Users\UP\Downloads\Senza Solar`:

```
00 - FINAL DESIGN ASSETS\        (308 curated final design files + README + manifest)
01 - Loose Files\
02 - Sanket Catalogue Work\
03 - Catalogue Items\
04 - Website Redesign\
05 - Senergy Catalogue Project\
06 - Portfolio Assets\
07 - Forensic Finds\             (Master Archive, Recycle Bin website scrape,
                                  unlabeled creative files, AI workspaces,
                                  Probable Behance PSD, scan logs)
README - Contents.txt
FORENSIC REPORT.md
```

Verify the extracted payload against [`_ARCHIVE_MANIFEST.csv`](_ARCHIVE_MANIFEST.csv) (one row per unique file: relative path, byte size, SHA-256, number of duplicate copies in the original folder).

## What was de-duplicated

The original consolidated folder contained **3,043 files / 5.24 GB** because the same file often existed in several places (loose copies, working folders, the master archive and its embedded `archive\` tree). This archive keeps **exactly one copy of every distinct file (by SHA-256)**:

| Metric | Original consolidated folder | This archive |
|---|---:|---:|
| Files | 3,043 | 1,108 unique files |
| Size | 5,365.0 MiB (5.24 GiB) | 3,168.0 MiB (3.09 GiB) |
| ZIP / transport size | — | 3,146.4 MiB in 4 parts |

Rules used to pick the copy that was kept:

1. If the file exists in `00 - FINAL DESIGN ASSETS\`, that curated, cleanly named copy is kept.
2. Otherwise the copy with the shortest path is kept (ties broken alphabetically).

No file content was modified, re-encoded or renamed. Every original path maps to its kept copy in [`_SOURCE_FILE_MAP.csv`](_SOURCE_FILE_MAP.csv) (3,043 rows: `SourcePathInConsolidatedFolder, SizeBytes, SHA256, ArchivePath`).

## Coverage (asset types inside the archive)

- **Logo & brand identity** — master PNG/AI, transparent PNG, vector SVG/PDF, brand reference sheet, brand guidelines, colour palette, Senergy logos, brand line element, certificates, web fonts
- **Catalogues, brochures, editable sources** — Senza 19-page updated + 18-page official catalogues, editable HTML, native Illustrator master; Senergy product catalogue and PV inverter catalogue v2 (PDF + editable HTML)
- **Datasheets** — 10 final panel PDFs, inverter range PDF, 24 legacy website-range panel PDFs
- **Stationery, merch, campaign & event print** — Solarmint letterhead, tote bag, posters, infographics, stall QR, wall diagram, flexboard, stickers, booth graphics
- **Interactive tools** — 19-page flipbook HTML, hybrid inverter demo HTML
- **Product & project imagery** — photoshoot, panel/inverter/booth/Senergy renders, website imagery, project gallery, installations
- **3D booth** — GLB model, standalone viewer, editable source project, renders, 12×6 m design PDF
- **Website design** — full-page senzasolar.com screenshots, raw HTML/MHTML snapshots
- **Working / research material** — catalogue design kits, per-page exports, draft catalogues, logo concepts, PRD/copy, AI workspace artifacts, scan logs (all preserved for provenance)

Full index and provenance notes: `00 - FINAL DESIGN ASSETS\README - FINAL DESIGN ASSETS.txt` (inside the archive).

## Notes and caveats

- **Unverified item:** `07 - Forensic Finds\Probable - Behance Showcase PSD ...\behance-68c58e6442693.psd` (106 MB) is flagged *probable* — it contains "Senza" text layers but was never visually confirmed as Senza Solar work.
- **Non-Senza / administrative items kept for faithfulness:** `05 - Senergy Catalogue Project\uploads\output.pdf` (cosmetic-bottle line art caught by the forensic sweep), `01 - Loose Files\Quotation-Senza Solar.pdf` (freelancer logo-design quotation), and `05 - Senergy Catalogue Project\uploads\SENZA_OLD_CATALOGUE.pdf` (older catalogue). They were part of the consolidated folder, so they are included once in the archive.
- **Originals were never modified or moved** during the consolidation; this archive is a copy.
- Repository contents: this README, `_ARCHIVE_MANIFEST.csv`, `_SOURCE_FILE_MAP.csv`, `_RELEASE_SHA256SUMS.txt`.
