# FrameScope v0.1.0
Read-only measured histogram, luma waveform and chroma vectorscope, with numeric data and optional analytical PNGs. This is not a grading engine or visual QC approval.

## Quick start
Python 3.10+, Pillow 10+, NumPy 1.24+ and FFmpeg/ffprobe on PATH (tested with FFmpeg 7.1.6, requires `-fps_mode`).
```sh
python -m pip install Pillow numpy
python -m framescope still image.png --output still.json --plots still_plots
python -m framescope clip footage.mov --frame 0 --frame 50 --output scopes.json --plots scope_plots
```
Clip sampling is explicit zero-based **decoded frame index**, not timestamp or packet order. Repeat `--frame` for multiple distinct samples. `--stream` selects relative video stream index, default 0. `--columns` sets waveform horizontal bins (up to 1024; default 256). Stills are single-frame only; animations/multipage images rejected. Output and optional plot directory must be new, with existing parents. Exit 0 = measurement succeeded (not visual pass); exit 2 = error. No source files altered, no preexisting output overwritten. Failed writes may leave a partial new file or folder.

## Numerical model
Each sample contains decoded RGBA8 histograms (256 bins each), histogram and statistics for derived Y', luma waveform density indexed by Y' code and horizontal image position, and a 256×256 chroma density matrix indexed by Cr row and Cb column. Pixel counts are independently reconciled to width × height. Cb/Cr are Rec.709-derived values computed from **nonlinear RGB8** samples:
- Y' = 0.2126 R' + 0.7152 G' + 0.0722 B'
- Cb = 128 + (B' − Y') / [2 × (1 − 0.0722)]
- Cr = 128 + (R' − Y') / [2 × (1 − 0.2126)]
Rounded to the nearest integer (half up) and clamped 0–255. RGB values under transparency are included; alpha histogram is separate. No transfer-function or ICC profile application. Values 0 or 255 are counts, not clipping diagnosis.

JSON includes actual integer densities. Optional PNG histogram shows linear counts; waveform and chroma density images use a per-sample `log1p(count)/log1p(max_count)` intensity plus code-value labels, no fabricated samples. Intensity brightness is not comparable between samples without checking counts. PNG is an analytical visualization, not a calibrated hardware instrument.

## Domain limits
8-bit RGB/RGBA stills measured on Pillow-decoded code values (palette/grayscale expanded; JPEG decoder may convert colors); known high-bit-depth PNG/TIFF and unsupported still modes refused. FFmpeg decodes video frame into RGBA8. Original stream/frame pixel-format, range, primaries, transfer and matrix metadata are recorded where available; unknown remains unknown. It does **not** read native encoded YUV signal levels or guarantee legal/broadcast ranges, HDR luminance in nits, exposure accuracy or fidelity above 8-bit. Video bit-depth/range/transfer conversion can alter values; decoded samples are useful for comparison of similarly decoded sources, not an absolute calibration. EXIF orientation/ICC and video display rotation not applied.

ffprobe scans decoded video metadata and each requested frame is decoded separately from the start; late frames and long clips can take time. Computation uses several full-frame arrays; reports hold matrices per sample and can grow. Use explicit sparse sampling on large media. Source stat fingerprint rejects typical concurrent changes but isn't an immutable snapshot or cryptographic integrity guarantee. Keep source files stable.

## Tests
```sh
python -m unittest discover -s tests -v
```
Analytic color vectors, synthetic stills, actual FFmpeg SMPTE bars and frame-varying test clip, plots and no-overwrite CLI safety. Windows/Linux CI is included but hosted or device testing must be independently verified. No license or public distribution selected.
