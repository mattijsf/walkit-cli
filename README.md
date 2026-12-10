# walkit-cli

Command-line tool for Winamp classic (`.wsz`) and modern (`.wal`) skins, built on the
[walkit](https://github.com/mattijsf/walkit) engine. It renders PNG previews and thumbnails
without Winamp or a browser, inspects skin metadata, compares renders, and unpacks or packs
archives.

With no parameter file, classic skins render in the [Winamp Skin Museum](https://skins.webamp.org/)
layout and state (275x348, main window, equalizer, and playlist stacked, transparent background).

![Winamp's base skin and Winamp Modern rendered by walkit-cli](https://raw.githubusercontent.com/mattijsf/walkit-cli/main/docs/preview.png)

## Install

Download a binary for Linux, macOS, or Windows from
[releases](https://github.com/mattijsf/walkit-cli/releases), or install from
[crates.io](https://crates.io/crates/walkit-cli):

```bash
cargo install walkit-cli
```

The binary is self-contained; the stand-in fonts it needs are compiled in.

## Examples

```bash
# render a local skin or a URL to PNG
walkit render Zelda_Amp_3.wsz
walkit render https://r2.webampskins.org/skins/5e4f10275dcb1fb211d4a8b4f1bda236.wsz -o base.png

# batch render a folder, filling missing bitmaps from Winamp's base skin
walkit render skins/ -d previews/ --name md5 \
  --base https://r2.webampskins.org/skins/5e4f10275dcb1fb211d4a8b4f1bda236.wsz

# render a folder recursively or pipe a list of files/URLs
find . -name '*.wsz' | walkit render --list - -d previews/ --jobs 8

# inspect a skin (or dump JSON for a folder)
walkit info Bento.wal
walkit info --json skins/ > skins.json

# unpack a skin to edit its files, then pack it back
walkit unpack "Blue Steel.wsz"
walkit pack "Blue Steel" -d packed

# compare two renders pixel by pixel
walkit compare ours.png reference.png --bands 116 --diff diff.png
```

## Commands

| Command | What it does |
| --- | --- |
| `render` | Render one or more skins (files, URLs, folders, or `--list`) to PNGs and optional thumbnails |
| `info` | Print skin metadata, files, readme, palette, windows, and color themes (`--json` for JSON) |
| `unpack` | Extract one or more skins into folders |
| `pack` | Zip skin folders back into `.wsz` or `.wal` archives |
| `compare` | Measure identical and close pixels between two images, optionally writing a diff PNG |
| `params` | Print the default parameter file (`params/museum.json`) |
| `schema` | Print the JSON Schema for `params` or `info` |

Run `walkit <command> --help` for all options.

## Parameters and schemas

Pass `--params file.json` to override any part of the default render state (scale, background,
thumbnails, window positions, player/equalizer/vis state, playlist tracks, or modern
`color_theme`):

```json
{
  "output": { "scale": 2, "thumbnails": [{ "width": 138, "suffix": "-thumb" }] },
  "modern": { "color_theme": "NightVision" }
}
```

Every field is optional; unknown fields are rejected. Run `walkit params` (or see
[`params/museum.json`](params/museum.json)) for the full defaults, and `walkit schema params` /
`walkit schema info` for the JSON Schemas in [`schemas/`](schemas/).

## Base skins and fonts

- `--base <skin>`: classic skin (file or URL) laid under classic skins to fill in missing bitmaps
  (typically Winamp's base skin).
- `--wasabi <zip>`: zip of Winamp's `wasabi` folder laid under modern skins that reference shared
  frames or scrollbars ([how to build the zip](https://mattijsf.github.io/walkit/wasabi-base/)).
- `--fonts <dir>`: folder containing Windows `arial.ttf`, `arialbd.ttf`, `tahoma.ttf`, or
  `tahomabd.ttf`. The built-in stand-ins (Liberation Sans and DejaVu Sans Condensed) match widths
  and stay sharp, but matching Winamp on Windows pixel for pixel needs real Arial.

Winamp's base skin, the wasabi folder, and Microsoft's fonts are not included in this repository.

Exit codes: `0` if every skin succeeded, `1` if one or more skins failed in a batch, `2` for
invalid arguments, parameters, or base archives.

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

GPL-3.0-or-later, see [LICENSE](LICENSE). The bundled fonts in `fonts/` carry their own licenses.
