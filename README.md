# Batch Cutter 0.99

**Cut videos in batches on macOS, Windows and Linux.** Mark a section in one reference video and apply the same edit to the files you select. Remove commercials, copy scenes or put clips in a new order. Cuts without rotation use stream copy and start on keyframes.

**[Download Batch Cutter 0.99](https://github.com/WaveboSF/Batch-Cutter/releases/tag/v0.99)** · [Installation](#installation) · [Changelog](CHANGELOG.md)

![Batch Cutter 0.99 on Linux with the reference file list, editing controls and output options](docs/images/batch-cutter-0.99.png)

*Batch Cutter 0.99 on Linux. Choose a folder, then double-click a video to set the reference for the batch.*

| Platform | Download | Checksum |
|---|---|---|
| macOS, Apple silicon and Intel | [Universal ZIP](https://github.com/WaveboSF/Batch-Cutter/releases/download/v0.99/Batch-Cutter-0.99-macos-universal.zip) | [SHA-256](https://github.com/WaveboSF/Batch-Cutter/releases/download/v0.99/Batch-Cutter-0.99-macos-universal.zip.sha256) |
| Windows 10/11, x64 | [ZIP](https://github.com/WaveboSF/Batch-Cutter/releases/download/v0.99/Batch-Cutter-0.99-windows-x64.zip) | [SHA-256](https://github.com/WaveboSF/Batch-Cutter/releases/download/v0.99/Batch-Cutter-0.99-windows-x64.zip.sha256) |
| Linux, x86-64, glibc 2.43+ | [Archive](https://github.com/WaveboSF/Batch-Cutter/releases/download/v0.99/Batch-Cutter-0.99-linux-x86_64.tar.gz) | [SHA-256](https://github.com/WaveboSF/Batch-Cutter/releases/download/v0.99/Batch-Cutter-0.99-linux-x86_64.tar.gz.sha256) |

Each **SHA-256** link provides the checksum for the package on the same row. The GitHub source archives contain documentation and licence files only.

## What's new in 0.99

- Rotate the preview and output 90° left or right, or 180°. At 0° the existing keyframe cut stays lossless. Rotation encodes the main video in H.264 and copies selected audio tracks. Use a container that supports H.264.
- To rotate a whole video, clear In and Out, choose the angle and select **Start batch cut**. With the default settings the original is kept with an `_org` suffix.
- To save a selection, use **Add** and **Start parts export**. Optional start, end and rotation arguments set up the edit without starting a job.
- **Open results in Converter** finds the installed companion in the default per-user installation folder on all three platforms.
- For example, open a video with `--in 10 --out 25 --rotate 90` to preview a selection from 10 to 25 seconds. Each argument is optional.

## Installation

### Windows and Linux

- **Windows x64** · Extract the ZIP and run `install-batch-cutter.cmd`. The app is unsigned, so SmartScreen may show a warning.
- **Linux x86-64** · Extract the archive and run `sh install-batch-cutter.sh` in the extracted folder. The binary requires glibc 2.43 or newer.

Both installers work for the current user. You can also run the extracted program directly. The archives do not include FFmpeg.

### macOS

1. Extract the universal ZIP and open the support folder.
2. Run `install-batch-cutter.command` to install `Batch Cutter.app` in `~/Applications`.
3. Open the app from your Applications folder.

You need `ffmpeg`, `ffprobe` and `ffplay`. Homebrew users can install FFmpeg with `brew install ffmpeg`. The app also checks `/opt/homebrew/bin` and `/usr/local/bin`.

The universal app includes builds for Apple silicon and Intel. We tested on Apple silicon with FFmpeg 9.1. The Intel build is untested. The installer signs the local copy ad hoc. Apple has not notarized it, so macOS may display a warning.

## What it does

- Pick a reference video and mark a section with **Mark In** and **Mark Out**. **Delete (D)** removes that section and closes the gap. **Add (A)** copies it to the parts row and keeps the original timeline intact.
- **Start batch cut** applies the edit to every checked file. With the default settings, the edited file takes the original name and the original is kept with the `_org` suffix.
- **Start parts export** saves the selected green parts in order, either as one video or as separate files. You can still export parts after a batch cut if you kept the original.
- Choose which audio tracks and subtitles to keep, find marks by picture or undo a batch.

## Working with parts

- Click a part to highlight it and press **Space** to play it. Double-click to include it in the export or remove it from the export selection.
- Drag parts into a new order. Right-click a part to restore it, insert a copy at the playhead or change whether it is kept.
- Click the preview to play or pause. Press **Shift+K** to preview a cut, **M** to toggle sound and **N** to add a marker.

## Requirements

`ffmpeg`, `ffprobe` and `ffplay` (8.x and 9.1 tested) in `PATH` or next to the program. Linux needs glibc 2.43 or newer (Ubuntu 26.04 or newer). The Windows file is not code-signed, so SmartScreen may warn on first start.

## Together with FFmpeg CC GUI

Use **Open results in Converter** to send one file or a folder to [FFmpeg CC GUI](https://github.com/WaveboSF/FFmpeg-CC-GUI). Its **Batch Cutter** button sends the input file or batch folder back to the cutter.

## Contributors

Batch Cutter is built and maintained by [S.F. / WaveboSF](https://github.com/WaveboSF),
with plenty of help from **Anthropic Claude** and [**OpenAI Codex**](https://github.com/codex).
These advanced coding tools are part of the daily toolbox—from turning ideas
into code to tracking down stubborn bugs, testing and writing the docs. The
maintainer sets the direction, decides what ships—and occasionally says,
“No, that’s not what I meant,” because otherwise the cutter would proudly remove the good parts and keep the commercials.

Three of us made this one: S.F. (direction and decisions), Claude from Anthropic and Codex from OpenAI.

The public repository contains downloads, documentation and notices. The application source remains private. See the [MIT licence](LICENSE) and [third-party licences](LICENSES/THIRD-PARTY-CRATES.txt).
