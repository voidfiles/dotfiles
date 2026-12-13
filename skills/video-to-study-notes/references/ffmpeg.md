# Frame extraction with FFmpeg

Prefer direct inspection of the video file when the model and host support native video input. Use FFmpeg to export illustrations, check fine visual details and exact frame times, or inspect short sequences when native video input is unavailable or insufficient. Pre-existing screenshots are optional, and extraction is not a prerequisite for native viewing. Use FFprobe to inspect the source stream, dimensions, timing, and frame rate.

- Extract from the highest-quality available source at its native resolution. Prefer PNG for retained evidence, especially text and diagrams, to avoid additional lossy image compression. Extraction cannot recover detail missing from the recording.
- Use reduced-size contact sheets for navigation, then inspect selected frames at full resolution.
- Combine overview sampling with transcript-guided extraction. Scene changes alone can miss a decision or movement inside one continuous shot.
- For a critical movement, extract a short sequence, increasing sampling density up to every original frame as needed. Do not interpolate frames or apply generative enhancement to evidence.
- Record the source file, image filename, actual source-frame time, and extraction method. Requested seek times and sequential filenames are not proof of the selected frame's exact time. Account for source start-time offsets and any timestamp changes introduced by seeking or filtering.
- Keep original frames separate from annotated or cropped teaching copies. Reference retained images with paths relative to the notes.

Examples below assume the video timeline starts at zero. Create the output directories first and replace the source path and times. These commands decode from the beginning to retain straightforward source-relative timing; for long recordings, an existing extractor or accurate seeking may be used if its timestamp mapping is verified.

Extract the first decoded frame at or after 90 seconds:

```bash
mkdir -p frames
ffmpeg -hide_banner -nostdin -n -i "video.mp4" -map 0:v:0 \
  -vf "select='gte(t,90)',showinfo" -frames:v 1 \
  -fps_mode passthrough -c:v png "frames/request-90s.png" \
  2> "frames/request-90s.log"
```

Extract every original frame from 88 seconds up to, but excluding, 92 seconds:

```bash
mkdir -p frames/interval-88-92
ffmpeg -hide_banner -nostdin -n -i "video.mp4" -map 0:v:0 \
  -vf "trim=start=88:end=92,showinfo" \
  -fps_mode passthrough -c:v png "frames/interval-88-92/frame-%06d.png" \
  2> "frames/interval-88-92/extraction.log"
```

Use the `showinfo` frame records (`pts_time`) to associate each emitted image with its source time, in output order. For the single-image command, use the first selected frame record; filter buffering can log subsequent frames that are not emitted. Check output counts and inspect the images before using them. Preserve any required timeline offset in the evidence map. If extraction fails or the image remains unreadable, report the gap.

References: [FFmpeg options](https://ffmpeg.org/ffmpeg.html), [frame selection](https://ffmpeg.org/ffmpeg-filters.html#select_002c-aselect), [frame information](https://ffmpeg.org/ffmpeg-filters.html#showinfo).
