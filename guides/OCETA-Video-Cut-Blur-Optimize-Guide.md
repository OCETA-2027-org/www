# OCETA Video Guide: Cut, Blur Names Locally, Compress & Optimize for VRChat Streaming

A practical, step-by-step tutorial for taking a long meeting or VRChat screen recording, **cutting out a clip**, **blurring participant names 100% locally (zero AI tokens)**, **shrinking file size ~3×**, and **optimizing it for part-by-part streaming** in VRChat’s AVPro video player on Quest 2 and PCVR.

*(See also [OCETA Static Video Guide](OCETA-Static-Video-Guide.md) for slide-deck encoding and GitHub Pages setup.)*

---

## Workflow Overview

```text
Long Source MP4 (e.g., 2.5 h, 700 MB)
   │
   ▼  Step 2: Lossless Trim (-ss before -i, -c copy)
20-min Clip (e.g., 78 MB)
   │
   ▼  Step 3: Local OCR + Fixed Masks (Zero AI Tokens)
Blur Coordinates (detections.json + fixed sidebar boxes)
   │
   ▼  Step 4: Single-Pass Blur + Compress + +faststart
Quest-Ready Streaming MP4 (e.g., 26.75 MB, 1080p @ 5 fps, 48 kHz mono)
   │
   ▼  Step 5–6: Verify moov Header & Spot-Check → GitHub Pages → VRChat AVPro
```

---

## Prerequisites

### 1. Python 3.x + FFmpeg
If `ffmpeg` is already on your `PATH`, you can run `ffmpeg` / `ffprobe` directly. If not (common on Windows), install the Python packages below — `imageio-ffmpeg` bundles a ready-to-use `ffmpeg` binary automatically:

```bash
pip install imageio-ffmpeg opencv-python-headless rapidocr-onnxruntime
```

Check that everything works and print the bundled FFmpeg path:

```bash
python -c "import imageio_ffmpeg, cv2, rapidocr_onnxruntime; print(imageio_ffmpeg.get_ffmpeg_exe())"
```

> **Tip (Windows/macOS system install):** You can also install FFmpeg system-wide via `winget install Gyan.FFmpeg` (Windows) or `brew install ffmpeg` (macOS). See [OCETA Static Video Guide](OCETA-Static-Video-Guide.md#prerequisite-install-ffmpeg).

---

## Step 1: Inspect the Source Video

Before cutting or compressing, check duration, resolution, frame rate, codec, and audio sample rate:

```bash
ffmpeg -hide_banner -i "source_recording.mp4"
```

Key things to note:
* **Duration** (e.g., `02:34:58.82`) — confirms your desired start/end timestamps are in range.
* **Video stream** (e.g., `h264`, `yuv420p`, `1920x1080`, `16 fps`).
* **Audio stream** (e.g., `aac`, `16000 Hz`, `mono`) — note if sample rate is below `48000 Hz`; we will upsample to `48 kHz` in Step 4 for Quest 2 / Unity compatibility.

---

## Step 2: Cut a Portion Losslessly

Use `-ss` (start time) and `-t` (duration, or `-to` for end timestamp) **before `-i`** so FFmpeg seeks directly without decoding the whole file. Use `-c copy` for a near-instant, zero-quality-loss cut:

```bash
ffmpeg -y -hide_banner \
  -ss 01:30:00 -i "source_recording.mp4" \
  -t 00:20:00 \
  -c copy -movflags +faststart \
  cut_20m.mp4
```

* **Example result:** A 20-minute slice (`01:30:00` → `01:50:00`) from a 703 MB recording exports in a few seconds at **~78 MB**.
* **`-c copy` snaps to the nearest keyframe** (usually within a couple of seconds). If you need frame-accurate trimming, perform the cut during the re-encode in Step 4 instead.

---

## Step 3: Blur Names Locally (Zero AI Tokens)

Sending thousands of video frames to a cloud LLM/vision API wastes tokens and rate limits. Doing it locally is **free, private, and offline**.

### Option A: Fixed Screen Regions Only (Fastest — Pure FFmpeg)

If names only appear in fixed spots (e.g., a Teams/Zoom participant sidebar or webcam label), skip OCR completely and blur those exact rectangles in FFmpeg:

```bash
ffmpeg -i cut_20m.mp4 -filter_complex "\
  [0:v]crop=210:192:1698:58,boxblur=20:3[b1]; \
  [0:v]crop=210:190:1698:452,boxblur=20:3[b2]; \
  [0:v][b1]overlay=1698:58[v1]; \
  [v1][b2]overlay=1698:452[outv]" \
  -map "[outv]" -map 0:a -c:a copy fixed_blurred.mp4
```

Format for `crop` is `width:height:x:y`, matching `overlay=x:y`.

---

### Option B: Dynamic Names + Fixed Sidebar (Local OCR)

When names move around on screen (e.g., VRChat nameplates, join/leave popups, Friends menus), use a local **blocklist + `RapidOCR`** pipeline:

#### 3.1 Prepare `names_to_blur.txt`
List one name or handle per line (case-insensitive):

```text
Hyemin-Youn
Delfin
Yong Yue Xu
Ricardo Alvares Diaz
Maksym Derhun
Tosha
N0NN
Isida
RAZOR
```

#### 3.2 Run a Quick Probe First
Before scanning every second of a 20-minute clip, run OCR on ~40 sample frames (1 every 30 s) to:
1. Identify **fixed sidebar tiles** (so you can mask them reliably on every frame instead of relying on OCR there).
2. Spot **OCR spelling quirks** (e.g., `Alvarez` vs `Alvares`, `0` vs `O`, `l` vs `1`).
3. Catch **false positives** early.

#### 3.3 Scan Unique `1 fps` Frames with Parallel Single-Threaded OCR
For a 20-minute video (`1,200 s`), two optimizations make CPU OCR dramatically faster:
* **Skip near-identical frames:** Compare a tiny `160×90` thumbnail against the previous frame (`mean abs diff < 0.7`) and reuse its detections.
* **Force `intra_op_num_threads = 1` per worker:** By default, ONNX Runtime spawns threads for *every* core inside *each* worker process, causing severe thread thrashing. Monkey-patching `onnxruntime.SessionOptions` to single-threaded mode with 6–8 worker processes eliminates contention.

```python
import onnxruntime as ort
from rapidocr_onnxruntime import RapidOCR

_orig_so = ort.SessionOptions
def _single_thread_so():
    so = _orig_so()
    so.intra_op_num_threads = 1
    so.inter_op_num_threads = 1
    so.execution_mode = ort.ExecutionMode.ORT_SEQUENTIAL
    return so

ort.SessionOptions = _single_thread_so
ocr = RapidOCR()  # call ocr(frame, use_cls=False) for horizontal text
```

#### 3.4 Use Strict Word-Boundary Regexes
Avoid naive substring matching. For example, normalizing `0` → `o` turns `N0NN` into `nonn`, which accidentally matches inside `"informatio[nonn]ameplates"`. Always wrap short tokens with `\b...\b` word boundaries:

```python
import re

TARGETS = [
    ("Hyemin-Youn", [r"\bhyemin\s*youn\b", r"\bhyemin\b", r"\byoun\b"]),
    ("N0NN",        [r"\bnonn\b", r"\bn0nn\b"]),
    ("RAZOR",       [r"\brazor\b"]),
    # ...add other names similarly
]
```

#### 3.5 Pad Boxes in Both Space and Time
* **Spatial padding:** Expand each detected box by roughly `+20 px` horizontally and `+14 px` vertically so edges of letters never peek out.
* **Temporal padding:** Apply every detection at second `s` across `[s - 1, s + 1]` so moving nameplates don't flash unblurred between `1 fps` samples.
* **Pixelate + Gaussian blur:** Downscaling the region heavily (`rw // 18`), upscaling with `INTER_NEAREST`, and adding a light Gaussian blur makes text 100% unreadable **and** compresses much more cleanly in H.264 than raw noise.

#### 3.6 Visual QA + Stylized-Text Fallback (`matchTemplate`)
OCR occasionally misses tiny names wrapped in decorative brackets (e.g., `『RAZOR』`). **Always inspect sample frames of menus/popups** after blurring. If you spot a missed handle:
1. Crop that small patch from one reference frame to get exact coordinates.
2. Add a fast `cv2.matchTemplate(..., cv2.TM_CCOEFF_NORMED)` check on each output frame (`> 0.65` threshold) — takes `< 0.1 ms/frame` and catches every appearance across the whole video.

---

## Step 4: Lower File Size & Optimize for VRChat Streaming

Apply the blur masks and encode for Quest 2 / AVPro in **one single pass** (no double-encoding quality loss).

### Bitrate & File Size Math
$$\text{Size (MB)} \approx \frac{\text{Total Bitrate (kb/s)} \times \text{Duration (s)}}{8192}$$

For a **20-minute (`1,200 s`)** video targeting **~26 MB** (~3× smaller than `78 MB`):
* **Total bitrate budget:** `~180 kb/s`
* **Audio:** `48 kHz` mono AAC-LC at `34–48 kb/s` (~`5–7 MB`)
* **Video:** `~130–150 kb/s` (~`19–22 MB`)

### Recommended FFmpeg Encode Flags

```bash
ffmpeg -y -hide_banner \
  -f rawvideo -pix_fmt bgr24 -s 1920x1080 -r 5 -i - \
  -i cut_20m.mp4 \
  -map 0:v:0 -map 1:a:0 \
  -c:v libx264 -preset slow -tune stillimage -profile:v high -level 4.0 -pix_fmt yuv420p \
  -crf 27 -maxrate 350k -bufsize 700k -g 50 \
  -c:a aac -b:a 48k -ar 48000 -ac 1 \
  -af "loudnorm=I=-16:TP=-1.5:LRA=11" \
  -shortest -movflags +faststart \
  final_blurred_q2.mp4
```

*(If not piping from Python, replace `-f rawvideo ... -i -` with `-i input.mp4 -vf "scale='min(1920,iw)':-2,fps=5"`.)*

### Why Every Flag Matters for VRChat Streaming

| Flag | Purpose |
| :--- | :--- |
| `-c:v libx264 -profile:v high -level 4.0 -pix_fmt yuv420p` | Hardware-decoded on Quest 2 (Snapdragon XR2 Gen 1) and PCVR with broad compatibility. |
| `1920x1080` at `5 fps` (`-r 5`) | Keeps UI/slide text crisp while cutting decode & upload work by ~83% vs 30 fps. Avoid `1 fps`, which can stall Android MediaCodec on seek. |
| `-tune stillimage` | Keeps sharp text edges and smooth flat regions without wasting bits on static frames. |
| `-crf 27 -maxrate 350k -bufsize 700k` | Shrinks a 20-min meeting clip to **~26.75 MB** (~3× smaller) and prevents Wi-Fi bitrate spikes during scene changes. *(Lower to `-crf 22–24` for higher quality up to ~95 MB.)* |
| `-g 50` | Forces a keyframe every **10 seconds** (`50 / 5 fps`), allowing fast scrubbing and instant resync for late joiners. |
| `-c:a aac -b:a 48k -ar 48000 -ac 1` | Matches Unity/Quest 2’s native `48 kHz` rate and halves audio bandwidth with clear speech. |
| `-af "loudnorm=I=-16:TP=-1.5:LRA=11"` | Balances narration volume to match typical VRChat voice chat levels. |
| `-movflags +faststart` | Moves the `moov` index atom to the **beginning of the file**, letting AVPro stream chunk by chunk instead of downloading the entire MP4 first. |

### Sizing Guide (20-Minute Recording)

| Target Goal | Suggested Settings | Approx. Size |
| :--- | :--- | :--- |
| **Ultra-compact (~3× smaller)** | `1920×1080`, `5 fps`, `-crf 27 -maxrate 350k`, audio `48k` | **~25–28 MB** |
| **Balanced (slides + motion)** | `1920×1080`, `5 fps`, `-crf 24 -maxrate 600k`, audio `64k` | **~35–55 MB** |
| **Maximum clarity (still under GitHub 100 MB)** | `1920×1080`, `5 fps`, `-crf 22 -maxrate 800k`, audio `64k` | **~50–85 MB** |

*(If a file exceeds `95 MB`, raise `-crf` by `+2` to stay safely under GitHub’s `100 MB` per-file push limit.)*

---

## Step 5: Verify Before Uploading

### 5.1 Check Streams, Duration, and Size
```bash
ffmpeg -hide_banner -i final_blurred_q2.mp4
```
Confirm:
* `h264`, `yuv420p`, `1920x1080`, `5 fps`
* `aac`, `48000 Hz`, `mono`
* File size matches your target (and is **< 100 MB** for GitHub Pages)

### 5.2 Confirm `moov` Atom Is at the Front (`+faststart`)
```python
with open("final_blurred_q2.mp4", "rb") as f:
    head = f.read(200_000)
print("moov offset:", head.find(b"moov"))  # should be small, e.g. 36
print("mdat offset:", head.find(b"mdat"))  # -1 or greater than moov offset
```

### 5.3 Visually Verify Blurred Frames
Scrub through the output (especially menus, join/leave toast popups, and transitions) to confirm every target name is unreadable and non-target names remain clear.

---

## Step 6: Host & Stream in VRChat

1. Push `final_blurred_q2.mp4` to a public GitHub repository **without Git LFS** (Git LFS breaks streaming by serving a ~130-byte text pointer instead of the MP4).
2. Enable **Settings → Pages → Deploy from a branch** (`main`, `/ (root)`).
3. Use the **direct Pages URL** (supports HTTP `Range` / `206 Partial Content` for part-by-part streaming):
   ```text
   https://<username>.github.io/<repo-name>/final_blurred_q2.mp4
   ```
4. Paste it into the VRChat world’s video player set to **AVPro** mode (not Unity Video). Enable **Allow Untrusted URLs** if prompted (see [OCETA Static Video Guide](OCETA-Static-Video-Guide.md#step-3-publish-to-github-pages-without-git-lfs)).

---

## Troubleshooting

| Issue | Cause | Fix |
| :--- | :--- | :--- |
| **`ffmpeg` not recognized** | System `PATH` doesn't include FFmpeg | Use `imageio_ffmpeg.get_ffmpeg_exe()` from Python, or install FFmpeg via `winget` / `brew`. |
| **Parallel OCR is unexpectedly slow** | ONNX Runtime thread thrashing across workers | Set `intra_op_num_threads = 1`, `inter_op_num_threads = 1`, `ORT_SEQUENTIAL`, and `use_cls=False`. |
| **Random words get blurred (false positives)** | Substring match without word boundaries (e.g., `N0NN` → `nonn` in `informationon`) | Wrap short tokens in `\b...\b` regex boundaries. |
| **Stylized handle missed (e.g., `『RAZOR』`)** | Decorative brackets or low-contrast font confuse OCR | Crop one reference patch and use `cv2.matchTemplate` fallback + explicit box. |
| **Name flashes briefly between frames** | Detection sampled at `1 fps` without temporal padding | Expand each detected box across `[s - 1, s + 1]` seconds. |
| **Video is too large after encoding** | Source has lots of motion or `-crf` is too low | Raise `-crf` (e.g., `27`–`29`), lower `-maxrate`, or drop resolution to `1280×720`. |
| **AVPro downloads slowly or stalls on seek** | Missing `-movflags +faststart` or low `-g` frequency | Re-mux with `-c copy -movflags +faststart` (and encode with `-g 50` at `5 fps`). |
| **GitHub Pages fails in VRChat** | Git LFS enabled, or using `github.com/.../blob/...` URL | Push raw MP4 without LFS and use `https://<user>.github.io/<repo>/<file>.mp4`. |
