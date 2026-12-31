# XFCE Tiler

[![CI](https://github.com/MattFor/xfce-tiler/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/xfce-tiler/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/MattFor/xfce-tiler)](https://github.com/MattFor/xfce-tiler/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![|](https://img.shields.io/badge/-6e7681?style=flat)
[![Discord](https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=white)](https://discord.gg/T2yNra8A9x)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/mattfor)

Extremely simple quadrant, half and directional window tiling for XFCE / xfwm4 (works across monitors).

![Four overlapping windows on an XFCE desktop go to the four quarters with Super+1 to 4, then to halves with Super+1+2 and Super+3+4, to the centre with Super+5, and to full size with Super+1+4](docs/images/showcase.gif)

## Requirements

- Linux
- X11
- EWMH window manager (tested on xfwm4)
- XFCE for the shortcuts
- Python 3.9+
- libX11 and libXinerama for multi-monitor (fallback to one screen without it)

## Install

```sh
./install --all
./install --dry-run --all
```

### Parts

| File      | Purpose                                   |
|-----------|-------------------------------------------|
| `tile`    | The whole thing                           |
| `install` | Installs it and writes the XFCE shortcuts |

## Usage

```text
        Super+1 │ Super+3          1+2 = left half      1+3 = top half
        ────────┼────────          3+4 = right half     2+4 = bottom half
        Super+2 │ Super+4          1+4 = maximise       2+3 = minimise

        Super+5 = centre shape   hold 5 + arrows = resize around the centre
```

### Shortcuts

Settings -> Keyboard -> Application Shortcuts:

| Key           | Command          | Result                                         |
|---------------|------------------|------------------------------------------------|
| `Super+1`     | `tile slot 1`    | top-left quarter                               |
| `Super+2`     | `tile slot 2`    | bottom-left quarter                            |
| `Super+3`     | `tile slot 3`    | top-right quarter                              |
| `Super+4`     | `tile slot 4`    | bottom-right quarter                           |
| `Super+5`     | `tile slot 5`    | 84% x 76% of the work area, centred            |
| `Super+Left`  | `tile dir left`  | step left, then onto the monitor to the left   |
| `Super+Right` | `tile dir right` | step right, then onto the monitor to the right |
| `Super+Up`    | `tile dir up`    | step up                                        |
| `Super+Down`  | `tile dir down`  | step down                                      |

Everything happens on the monitor the window is already on. The numbers are not monitor numbers.

### Chords

| Chord           | Result      |
|-----------------|-------------|
| `Super+1+2`     | left half   |
| `Super+3+4`     | right half  |
| `Super+1+3`     | top half    |
| `Super+2+4`     | bottom half |
| `Super+1+4`     | maximise    |
| `Super+2+3`     | minimise    |
| `Super+1+2+3+4` | maximise    |

### Arrows

| Where the window is        | `Super+Left` does                                       |
|----------------------------|---------------------------------------------------------|
| not tiled                  | left half, full height                                  |
| full width                 | left half, rows kept                                    |
| right half                 | left half, rows kept                                    |
| left half at the edge      | the monitor to the left, entering as its **right** half |
| left half, no monitor left | left half, top to bottom                                |

### Centre and resize

| Chord           | Result                                 |
|-----------------|----------------------------------------|
| `Super+5+Up`    | bigger on every side                   |
| `Super+5+Down`  | smaller on every side                  |
| `Super+5+Right` | wider (left and right sides grow)      |
| `Super+5+Left`  | narrower (left and right sides shrink) |

### Focus

``Super+`+1..9`` focuses the Nth window on the taskbar, restoring it if it is minimised. ``Super+`+Left`` and ``Super+`+Right`` step to the previous or next taskbar window.

### Tuning

| Variable          | Default | Meaning                                                 |
|-------------------|---------|---------------------------------------------------------|
| `TILE_GAP`        | `0`     | Pixels between tiles and around the screen edge         |
| `TILE_CHORD_WAIT` | `0.08`  | Seconds spent watching for a simultaneous second key    |
| `TILE_CHORD_HOLD` | `0.45`  | Seconds a chord stays open for a late second key        |
| `TILE_WRAP`       | `0`     | `1` wraps past the outermost monitor instead of growing |
| `TILE_STEP`       | `0.05`  | Fraction of the work area added or removed per press    |
| `TILE_CENTER_W`   | `0.84`  | Super+5 width, fraction of the work area                |
| `TILE_CENTER_H`   | `0.76`  | Super+5 height, fraction of the work area               |
| `TILE_GTK_SHADOW` | `0`     | `1` grows CSD windows so their visible edge lines up    |
| `TILE_WINDOW`     | -       | Act on this window id instead of the focused one        |

## Removal

```sh
rm -f ~/.local/bin/tile
for k in 1 2 3 4 5 Left Right Up Down; do
    xfconf-query -c xfce4-keyboard-shortcuts -p "/commands/custom/<Super>$k" -r
done
```

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).
