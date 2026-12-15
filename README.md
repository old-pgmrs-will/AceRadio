# ACE Radio

[English](README.md) | [日本語](README.ja.md)

A terminal radio-style player that generates tracks with ACE Music and plays them continuously.
It puts a WinAmp-style spectrum display and playlist controls on one screen.

The main program is the `ace-radio` executable. Python dependencies are resolved by `uv` at launch.
Music generation uses [ACE Music](https://acemusic.ai).

![ACE Radio screenshot](assets/images/ace-radio-screenshot.png)

## Requirements

You need [uv](https://docs.astral.sh/uv/), the [ACE Music CLI](https://github.com/ACE-Music/ACE-Music-V1-Flash) (`acemusic`), and ffmpeg.
ffmpeg is used for playback and the spectrum display.

If ACE Music CLI or ffmpeg is missing, ace-radio shows what is missing and the install commands before starting.
Installers run only after you approve them, and only when an automatic install path is available.
The first ACE Music setup may need several GB of disk space and time to download models.

## Getting started

```bash
chmod +x ace-radio
./ace-radio ~/Music/ace-radio
```

The output directory is required. It is created if missing.
Only one ace-radio process may use the same output directory at a time.

## Options

| Option | Description | Default |
| --- | --- | --- |
| `outdir` | Folder for generated tracks (positional) | none (required) |
| `-p`, `--prompt` | Generation prompt | a lo-fi English prompt |
| `-d`, `--duration` | Target length in seconds | ACE Music default |
| `-f`, `--format` | `mp3` / `wav` / `flac` | `mp3` |
| `--ace-bin` | Path to the ACE Music CLI | macOS app-bundled CLI, or env var |

The same settings can be passed with environment variables:

`ACE_RADIO_PROMPT` / `ACE_RADIO_DURATION` / `ACE_RADIO_FORMAT` / `ACE_MUSIC_BIN`

```bash
./ace-radio ~/Music/ace-radio \
  -p "late night jazz radio, soft piano, brush drums" \
  -d 180 \
  -f mp3
```

## Keys

| Key | Action |
| --- | --- |
| Enter / Space | Play / pause. While idle, plays the selected track |
| `n` | Next track |
| `g` | Start / stop infinite generation |
| `s` | Toggle spectrum display |
| `t` | Focus spectrum color themes |
| ↑↓ | Move in the theme list (selection applies immediately) |
| `p` / Esc | Return focus to the playlist |
| `i` | Show / hide the path list inside STATION |
| `q` | Quit |

On quit, ace-radio shows `SHUTDOWN`, stops playback and generation, runs the power-off screen effect, then returns to the terminal.

## Screen layout

The top area shows generation status and the spectrum.
The left panel is the playlist, with index, seed, and audio format aligned in columns.
The center STATION panel shows the prompt and paths such as the output folder and settings file.
The right panel is the spectrum color theme list, with 10 themes.

On a first launch with no playable tracks in the output folder, the spectrum area shows a waiting ASCII animation while the first track is generated.

## File locations

| Purpose | Location |
| --- | --- |
| Generated tracks | the `outdir` given at launch |
| App settings | `~/.config/ace-radio/settings.json` |
| Last played track | `outdir/.ace-radio-last-track` |
| Single-instance lock | `outdir/.ace-radio-lock/` |
| Generation logs | `outdir/.ace-radio-gen-{n}.err` |

Generated filenames look like `0001-s1234567890.mp3`: index, seed, then extension.
The settings file stores spectrum visibility and the selected color theme.

## Notes

Python 3.11 or newer is required. Dependencies follow the declarations at the top of the script and are provided by `uv`.
ACE Music CLI is looked up in this order: `--ace-bin`, `acemusic` on `PATH`, then `~/.local/bin/acemusic`.
On macOS, `/Applications/ACE Music.app/Contents/MacOS/acemusic` is also checked.

## License

AceRadio is released under the MIT License. See [LICENSE](LICENSE).

Generated audio and the ACE Music models are separate. Running generation is subject to the [ACE Music v1 Flash Community License](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/main/LICENSE), not only this repository's MIT terms.
ACE Music's source code repository is under Apache-2.0.

## Troubleshooting

Verified only on macOS.
If you hit errors on Windows, Linux, or elsewhere during launch, playback, or generation, paste the full error text (especially the terminal output) into an AI assistant and ask it to diagnose and patch the issue.
`ace-radio` is a single file, so suggested edits are usually easy to apply in place.
