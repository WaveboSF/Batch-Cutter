# Batch Cutter changelog

[Download Batch Cutter](https://github.com/WaveboSF/Batch-Cutter/releases/latest) · [Installation](README.md#installation)

## [0.99](https://github.com/WaveboSF/Batch-Cutter/releases/tag/v0.99) · 12 December 2026

- Rotate the preview and output 90° left or right, or 180°. To rotate a whole video, clear **In** and **Out** before starting the batch.
- At 0°, cuts still copy the streams and start on keyframes. With rotation, Batch Cutter encodes the video in H.264 and copies the selected audio tracks. Choose an output container that supports H.264.
- Open a video with optional start, end and rotation settings. For example, `--in 10 --out 25 --rotate 90` prepares a 15-second selection for review. You decide when to export.
- **Open results in Converter** now finds [FFmpeg CC GUI](https://github.com/WaveboSF/FFmpeg-CC-GUI) in its default per-user installation folder on all three platforms.
- The first universal macOS download joins the Windows x64 and Linux x86-64 packages. The Mac build has been tested on Apple silicon. The Intel build is untested.

## [0.98](https://github.com/WaveboSF/Batch-Cutter/releases/tag/v0.98) · 25 November 2026

- **Delete** removes the marked section and closes the gap. **Add** copies the selection into the parts row while keeping the timeline intact.
- Preview a cut, put a removed part back or insert a copy at the playhead.
- Drag parts into order and export the selected green parts as one video or as separate files.
- Right-click the timeline to see actions for the current selection, cut or marker. **Del** and **Ins** are shortcuts for **Delete** and **Add**.
- Presets saved with versions 0.95 through 0.97 still load.
