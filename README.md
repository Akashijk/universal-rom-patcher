# Universal ROM Patcher v1.0.0

By **Opposite of Serious**. Cross-platform batch ROM & disc-image patcher for **macOS** and **Linux (Fedora KDE Plasma 6 / Wayland & X11)**. Built with Python 3.10+ and PySide6.

## Features

- **Built-in pure-Python engines** (no external binaries required): **IPS, IPS32, BPS, UPS, PPF1, PPF2, PPF3**
- **XDelta / VCDIFF support** via system `xdelta3` (not bundled; guided setup wizard walks new users through installing it)
- **Non-destructive by default**: Originals are never overwritten. Outputs are saved to `_Patched/Game Name/`
- **Mixed-mode BIN/CUE support** (v4.0.1+) and **Repair Existing CUE…**
- **CHD-Drop integration**: Automatically shows a **Send to CHD-Drop** button when [CHD-Drop](https://github.com/Akashijk/chd-drop) is installed (prefers companion `.cue` files for patched `.bin` images)
- **Guided Onboarding Wizard**: First-run setup assistant checks your environment and helps install `xdelta3` via Homebrew (macOS) or Fedora DNF (Linux)

## Patch Support

| Family | Extensions | Engine | Validation |
| ------ | ---------- | ------ | ---------- |
| XDelta/VCDIFF | xdelta, xdelta3, xdt, vcdiff, vcd, delta | System `xdelta3` | Optional `-J` preflight, decode exit status |
| IPS and IPS32 | ips, ips32 | Pure Python | Structure checks; no source checksum in IPS format |
| BPS | bps | Pure Python | Source, target, and patch CRC32 |
| UPS | ups | Pure Python | Source, target, and patch CRC32 |
| PPF1, PPF2, PPF3 | ppf | Pure Python | PPF2 source size and 1024-byte block; optional PPF3 block; PPF1 has no source identity check |

## Installation

### macOS (`.app` Bundle)

1. Download `Universal ROM Patcher.app` from Releases (or build it yourself with `./build_macos_app.sh`).
2. Drag `Universal ROM Patcher.app` to `/Applications`.
3. On first launch, the **Setup & Dependencies** wizard will check your system and guide you through installing `xdelta3` via Homebrew if you plan to use XDelta patches (IPS, BPS, UPS, and PPF work immediately).

> **macOS Gatekeeper Note:** Ad-hoc signed open-source builds downloaded from GitHub Releases may trigger a Gatekeeper warning on first open. Right-click → **Open** (or remove the quarantine attribute with `xattr -cr "/Applications/Universal ROM Patcher.app"`).

#### Building the macOS `.app` from source

```bash
./build_macos_app.sh
```

The pinned macOS build uses Python 3.10–3.13 (defaults to `python3.13`) and a separate `.venv-macos-release` environment. Choose an interpreter compatible with your oldest target macOS. See [Release](docs/RELEASE.md) for deployment checks.

### Linux (Fedora KDE)

Extract the archive, open a terminal in the extracted folder, and run:

```bash
bash install_universal_rom_patcher.sh
```

The installer detects missing Fedora RPMs (`python3-pyside6` and `xdelta`) and asks permission before running `sudo dnf install -y ...`. Launch from the KDE application menu as **Universal ROM Patcher**, or run `~/.local/bin/universal-rom-patcher`.

## Organized Output Folders

The default destination is a sibling **`_Patched/Game Name/`** directory, keeping the source ROM and its original CUE untouched:

```text
PS1/
├── Choro Q Wonderful! (Japan)/
│   ├── Choro Q Wonderful! (Japan).bin
│   └── Choro Q Wonderful! (Japan).cue
└── _Patched/
    └── Choro Q Wonderful! (Japan)/
        ├── Choro Q Wonderful! (Japan) [T-En].bin
        └── Choro Q Wonderful! (Japan) [T-En].cue
```

Uncheck **Save to _Patched / Game Name** to restore writing next to source ROMs. On filesystems without atomic no-replace publication, the fallback exclusively creates and copies the destination. Cancellation and handled failures attempt cleanup; abrupt termination may leave an incomplete output that must be inspected before a retry.

## Workflow

- Drag ROMs and patches separately or together (including onto the macOS Dock icon).
- Purple rows **NEEDS ROM**, amber rows **NEEDS PATCH**, teal rows **READY**.
- Auto-pairing checks title, disc numbering (`Disc 1` ↔ `patch1`), and embedded source names when VCDIFF provides them.
- Ctrl/Cmd-click an unpaired ROM and patch, then **Pair Selected** for manual pairing.
- Queue concurrency: 1–4 jobs; default 2.
- If **CHD-Drop** is installed, click **Send to CHD-Drop** after patching to launch it with completed disc images and verified companion references.

### Repair an existing patched BIN without repatching

Click **Repair Existing CUE…** or run from the CLI:

```bash
python3 rom_patcher_universal.py --repair-cue "SOURCE.bin" "PATCHED.bin"
```

## Running Tests

```bash
# Preferred (with pytest installed)
pytest -v

# Zero-dependency fallback (Python stdlib unittest)
python3 -m unittest discover -s tests -v
```

## Documentation & Licensing

- [Architecture](docs/ARCHITECTURE.md) • [Development](docs/DEVELOPMENT.md) • [Testing](docs/TESTING.md) • [Release](docs/RELEASE.md) • [Decisions](docs/DECISIONS.md) • [Changelog](CHANGELOG.md)
- Licensed under the [MIT License](LICENSE). See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) for PySide6 (LGPLv3) and optional external tool notices.
