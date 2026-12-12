# Batch Cutter

**Cut videos in batches on macOS, Windows and Linux.** Mark a section in one reference video and apply the same edit to the files you select. Remove commercials, copy scenes or put clips in a new order. Cuts without rotation use stream copy and start on keyframes.

**[Download Batch Cutter 0.99 for macOS, Windows and Linux](https://github.com/WaveboSF/Batch-Cutter/releases/tag/v0.99)**

![Batch Cutter 0.98 on Linux: the empty window at the start](docs/images/batch-cutter-0.98.png)

*Batch Cutter 0.98 on Linux - the empty window at the start.*

| Platform | Download | Checksum |
|---|---|---|
| macOS, Apple silicon and Intel | [Universal ZIP](https://github.com/WaveboSF/Batch-Cutter/releases/download/v0.99/Batch-Cutter-0.99-macos-universal.zip) | [SHA-256](https://github.com/WaveboSF/Batch-Cutter/releases/download/v0.99/Batch-Cutter-0.99-macos-universal.zip.sha256) |
| Windows 10/11, x64 | [Zip](https://github.com/WaveboSF/Batch-Cutter/releases/download/v0.99/Batch-Cutter-0.99-windows-x64.zip) | [SHA-256](https://github.com/WaveboSF/Batch-Cutter/releases/download/v0.99/Batch-Cutter-0.99-windows-x64.zip.sha256) |
| Linux, x86-64, glibc 2.43+ | [Archive](https://github.com/WaveboSF/Batch-Cutter/releases/download/v0.99/Batch-Cutter-0.99-linux-x86_64.tar.gz) | [SHA-256](https://github.com/WaveboSF/Batch-Cutter/releases/download/v0.99/Batch-Cutter-0.99-linux-x86_64.tar.gz.sha256) |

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

- Choose one file as the reference and mark a stretch on it. **Delete (D)** cuts it out - the gap closes, the timeline always shows the result - and **Add (A)** copies it into the row of the parts. **Start batch cut** writes every checked file the same way; the result takes the original's name and the original is kept as `A_org.mkv`.
- **Start parts export** writes the green parts of the row in the order you put them in - as one video (`A_parts.mkv`) or each as a file of its own.
- A part can be put into the video again at another place, also several times; marks can be found by picture; sound tracks and subtitles can be left out; a run can be taken back.
- A cut without rotation copies the selected streams without re-encoding.

## Editing features introduced in 0.98

- **Delete (D) really cuts out, Add (A) copies.** What is cut out leaves the timeline and the gap closes; a red line marks the cut, and the stretch stands in the row of the parts in red. Add puts a green copy there and leaves the video as it is.
- **The row of the parts:** a click chooses a part and Space plays it, a double click selects it for the export, a drag puts it at another place of the row. The right button puts a part into the video again (at the playhead, at a cut, several times), puts it back where it was, or turns red into green and green into red.
- **Start parts export** writes the selected green parts in the order of the row - one video or one file each. Beside each input the row stays after Start batch cut, and the parts are read from the kept original.
- **Playing over a cut** shows what the result will have there; Shift+K plays around a cut; a click on the picture plays and stops.
- **The right button on the timeline** opens a menu of what it hit - what is marked, a cut, a marker or the ground.
- **M switches the sound** (the marker key is N now); Del and Ins do what D and A do.
- A cleaner window: Mark In and Mark Out side by side, no line of text between the buttons and the parts; what is rounded to keyframes stands behind ".ext" in Output options, what is to be said over the picture for a few seconds.
- Presets saved with 0.95 to 0.97 are read.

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

The public repository contains downloads, documentation and notices; the application source remains private. MIT licence (`LICENSE`); the licences of the built-in libraries are listed in `LICENSES/THIRD-PARTY-CRATES.txt`.
