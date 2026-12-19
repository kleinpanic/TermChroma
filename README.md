# TermChroma

[![CI](https://github.com/kleinpanic/TermChroma/actions/workflows/ci.yml/badge.svg)](https://github.com/kleinpanic/TermChroma/actions/workflows/ci.yml)

**TermChroma** is a command-line utility for converting images into ASCII art,
complete with an interactive TUI, multiple color gradients, and the ability to
save the output (including ANSI color escape codes) to a file.

- **Version:** 1.1.0
- **License:** GPL-3.0

## Features

- **Multiple ASCII Sets**: Choose from built-in sets, or override the default with `--chars`.
- **Multiple Color Modes**: `none`, `grayscale`, `rainbow`, `blue2red`, or a `custom` color mapping.
- **Interactive TUI**:
  - Resize your ASCII art on the fly (Up/Down).
  - Cycle character sets with Left/Right.
  - Toggle color modes with `C`.
  - Press `Q` to quit.
  - Art is always scaled to fit the terminal window, so it never overflows.
- **Single-shot Conversion**: Use `--no-tui` to convert once and print or save the ASCII art.
- **Save to a File**: Use `-o/--save <file>` to write ASCII output (with color codes) to disk (implies `--no-tui`).
- **256-Color Table**: `--random-colors` displays a 256-color demonstration table.

## Requirements

- **Python 3.11+** (required by the pinned Pillow version)
- [**Pillow**](https://pypi.org/project/Pillow/) for image processing

```bash
pip install -r requirements.txt
```

The TUI uses the standard-library `curses` module, which is available on Linux
and macOS out of the box.

## Installation

1. Clone or download this repository.
2. Install the dependencies: `pip install -r requirements.txt`.
3. Run `python3 ascii_art.py` from the repository, or copy `ascii_art.py` into a
   directory on your `$PATH` (e.g. as `termchroma`) and `chmod +x` it (the file
   already carries a `#!/usr/bin/env python3` shebang).

## Usage

```bash
python3 ascii_art.py [OPTIONS] [IMAGE]
```

**Key Options:**

- `-o, --save <FILE>`
  Save the ASCII art to `FILE` (including ANSI color, if any). Implies `--no-tui`.
- `--scale <FLOAT>`
  Initial scale factor; must be a finite number > 0 (default `0.5`).
- `--chars <STRING>`
  Override the default ASCII characters used for brightness mapping (must be non-empty).
- `--gradient {none,grayscale,rainbow,blue2red,custom}`
  Pick a color mode (defaults to `none`).
- `--no-tui`
  Disable the interactive TUI; convert once and print/save ASCII art.
- `--random-colors`
  Display a 256-color demonstration table, then exit.
- `--resize-filter {nearest,bilinear,bicubic,lanczos}`
  Pillow resize method (default `lanczos`, case-insensitive).
- `-v, --version`
  Print version and exit.
- `-h, --help`
  Show the help message and exit.

### Interactive TUI Controls

- **Up/Down**: Increase/decrease scale.
- **Left/Right**: Cycle through the ASCII character sets.
- **C** (or `c`): Cycle color modes.
- **Q** (or `q`): Quit the TUI.

### Examples

Basic TUI:

```bash
python3 ascii_art.py myphoto.jpg
```

No TUI:

```bash
python3 ascii_art.py myphoto.jpg --no-tui --gradient rainbow
```

Saving to a file:

```bash
python3 ascii_art.py myphoto.jpg --scale 0.4 --gradient rainbow --save out.txt
```

Show the 256-color table:

```bash
python3 ascii_art.py --random-colors
```

## Development

```bash
pip install -r requirements-dev.txt
ruff check .
mypy ascii_art.py
pytest
```

CI (`.github/workflows/ci.yml`) runs the same lint, type-check, and test steps on
Python 3.11 and 3.13 for every push to `main` and every pull request.

## License

TermChroma is released under the GNU General Public License v3.0. See the
[LICENSE](LICENSE) file for the full text.

## Contributing

1. Fork the repo and create your branch from `main`.
2. Make changes or add new features.
3. Submit a pull request.

## Author

Kleinpanic

Enjoy TermChroma for your ASCII art needs!
