# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**ebbinex** (Earthbound Binary Extractor) is a D language utility for extracting and dumping binary data from Earthbound SNES ROM files — text, sprites, enemy configs, music, and other game assets.

## Build Commands

```bash
dub build              # Standard build
dub build -b release   # Release build (used in CI)
dub run                # Build and run
dub test               # Run tests (no test suite currently exists)
```

Requires a D compiler (DMD, LDC, or GDC) with dub.

## Dependencies

- **siryul** (~0.6): YAML serialization (required)
- **compy** (~1.1): HALLZ2 decompression (optional)
- **tilecon:dumper**: Tile/image processing and PNG generation (optional)

## Architecture

Five source modules in `source/`:

- **app.d** — Entry point. Handles CLI argument parsing, ROM validation (headered vs headerless detection, checksum verification), and orchestrates calls to specialized dumpers. Usage: `ebbinex <dump doc yaml> <rom path> [options]`
- **common.d** — Shared data structures (`DumpDoc`, `CommonData`, `DumpInfo`, `Music`) and utilities for reading ROM data and managing compressed blocks. Uses siryul for YAML deserialization of config files.
- **textdump.d** — Text/dialogue extraction. Parses game text with extensive control code handling (0x00-0x1F range for window management, menus, stats, etc.). Generates `.asm` output files with labels and symbol files.
- **dumpimage.d** — Battle sprite extraction. Decompresses and converts tile-based graphics to PNG (requires tilecon). Supports multiple sprite sizes (32x32 to 128x128).
- **flyover.d** — Overworld/flyover text extraction with single-byte and multi-byte encoding support.

## CI/CD

GitHub Actions (`.github/workflows/release.yml`) builds Windows releases with LDC on tags matching `v*.*.*`.
