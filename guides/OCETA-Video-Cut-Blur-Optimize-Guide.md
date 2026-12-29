# OCETA Video Guide: Cut, Blur Names Locally, Compress & Optimize for VRChat Streaming

A concise guide for taking a long meeting or VRChat screen recording, **cutting out a clip**, **blurring participant names 100% locally (zero AI tokens)**, **shrinking file size ~3×**, and **optimizing it for part-by-part streaming** in VRChat’s AVPro video player on Quest 2 and PCVR.

*(See also [OCETA Static Video Guide](OCETA-Static-Video-Guide.md) for slide-deck encoding and GitHub Pages setup.)*

---

## Workflow Overview

```text
Long Source MP4 (e.g., 2.5 h, 700 MB)
   │  Step 2: Lossless Trim (-ss before -i, -t, -c copy)
   ▼
20-min Clip (e.g., 78 MB)
   │  Step 3: Fixed Masks (FFmpeg) and/or Local OCR (zero AI tokens)
   ▼
Blur Coordinates (fixed boxes + detections.json)
   │  Step 4: Single-Pass Blur + Compress + +faststart
   ▼
Quest-Ready MP4 (e.g., 26.75 MB, 1080p @ 5 fps, 48 kHz mono)
   │  Step 5–6: Verify moov & Visual QA → GitHub Pages → VRChat AVPro
   ▼
Streamed chunk-by-chunk (never packed into the VRChat world)
```

> **Quick path:** If names only stay in fixed spots (e.g., a Teams/Zoom sidebar), use **Option A** in Step 3 (pure FFmpeg, no Python OCR needed). Use **Option B** only when names move around on screen (e.g., VRChat nameplates or menus).

---

## Prerequisites

* **FFmpeg on `PATH`** (recommended): `winget install Gyan.FFmpeg` (Windows) or `brew install ffmpeg` (macOS) — see [OCETA Static Video Guide](OCETA-Static-Video-Guide.md#prerequisite-install-ffmpeg).
* **Python fallback / OCR stack** (required for Option B, or if `ffmpeg` isn't on `PATH`):
  ```bash
  pip install imageio-ffmpeg opencv-python-headless rapidocr-onnxruntime
  ```
  If `ffmpeg` is not on your `PATH`, print the bundled binary path and substitute it for `ffmpeg` below:
  ```bash
  python -c "import imageio_ffmpeg; print(imageio_ffmpeg.get_ffmpeg_exe())"
  ```

---

## Step 1: Inspect the Source Video

* **Action:** Check duration, resolution, frame rate, codec, and audio sample rate:
  ```bash
  ffmpeg -hide_banner -i "source_recording.mp4"
  ```
* **Rationale:** Confirms your cut timestamps are valid and reveals low sample-rate audio (e.g., `16000 Hz` from Teams), which must be upsampled to `48000 Hz` in Step 4 for Quest 2 / Unity compatibility.
* **Verification:** Note the `Duration`, video `WxH` + `fps`, and audio sample rate.

---

## Step 2: Cut a Portion Losslessly

* **Action:** Extract a segment (example: 20 minutes starting at `01:30:00`):
  ```bash
  ffmpeg -y -hide_banner \
    -ss 01:30:00 -i "source_recording.mp4" \
    -t 00:20:00 \
    -c copy -movflags +faststart \
    cut_20m.mp4
  ```
* **Rationale:**
  * Placing `-ss` **before `-i`** jumps directly to the timestamp without decoding the entire source file.
  * Prefer **`-t` (duration)** over `-to` (end time) when `-ss` is before `-i` — `-t` is unambiguous across all FFmpeg versions.
  * **`-c copy`** is near-instant and preserves exact quality, snapping to the nearest keyframe (usually within a couple of seconds). For frame-accurate cuts, trim during the re-encode in Step 4 instead.
* **Verification:** Play `cut_20m.mp4` briefly and confirm start/end points and duration match expectations.

---

## Step 3: Blur Names Locally (Zero AI Tokens)

> **Why local instead of AI vision APIs?** Sending thousands of video frames to a cloud LLM wastes tokens/rate limits, risks exposing participant names externally, and yields inconsistent bounding boxes. Local masking is **free, offline, and privacy-safe**.

### Option A: Fixed Screen Regions Only (Pure FFmpeg)

Use this when names sit in fixed positions (e.g., a meeting participant sidebar or webcam label):

```bash
ffmpeg -i cut_20m.mp4 -filter_complex "\
  [0:v]crop=210:192:1698:58,boxblur=20:3[b1]; \
  [0:v]crop=210:190:1698:452,boxblur=20:3[b2]; \
  [0:v][b1]overlay=1698:58[v1]; \
  [v1][b2]overlay=1698:452[outv]" \
  -map "[outv]" -map 0:a -c:a copy fixed_blurred.mp4
```

`crop=width:height:x:y` must match `overlay=x:y`.

### Option B: Dynamic Names + Fixed Sidebar (Local OCR)

Use this when names move around (e.g., VRChat nameplates, join/leave popups, Friends menus). Create a plain-text `names_to_blur.txt` with one name or handle per line (case-insensitive):

```text
Alice-Example
Bob Smith
Handle01
『TAG』
```

Follow these **five rules** (implemented in the `vrchat-video-prep` skill scripts `scan` and `encode`, or your own Python script):

| Rule | Why It Matters |
| :--- | :--- |
| **1. Probe ~40 frames first (1 every 30 s)** | Identifies fixed sidebar tiles (mask those with static boxes instead of OCR) and surfaces OCR spelling quirks (`s`/`z`, `0`/`O`, `1`/`l`) before committing to a full scan. |
| **2. Skip near-identical frames (`1 fps`, `diff < 0.7`)** | Static screens don't need repeated OCR — typically cuts work by 20–90%. |
| **3. Force `intra_op_num_threads = 1` per worker** | ONNX Runtime spawns threads for every core inside each worker by default, causing severe thread thrashing. Setting single-threaded `ORT_SEQUENTIAL` + `use_cls=False` keeps 6–8 parallel workers fast. |
| **4. Use `\b...\b` word-boundary regexes** | Prevents substring false positives (e.g., normalizing `0` → `o` in `Handle01` won't accidentally blur matching letters inside longer English words). |
| **5. Pad boxes in space (`+20/+14 px`) and time (`±1 s`)** | Stops letter edges from peeking out and prevents nameplates from flashing unblurred between `1 fps` samples. Use **pixelate + Gaussian blur** — it hides text completely and compresses cleaner in H.264 than raw noise. |

> **Critical QA rule — decorative brackets:** OCR can miss small handles wrapped in symbols (e.g., `『TAG』`). Always inspect preview frames of menus/popups after encoding. If a handle slips through, crop one reference patch and add a `cv2.matchTemplate(..., cv2.TM_CCOEFF_NORMED)` check (`> 0.65` threshold) or an explicit time-span box, then re-run Step 4.

---

## Step 4: Lower File Size & Optimize for VRChat Streaming

* **Action:** Apply blur masks and encode for Quest 2 / AVPro in **one single pass** (avoids double-encoding quality loss):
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
  *(If encoding directly from a file instead of piping from Python, replace `-f rawvideo ... -i -` with `-i input.mp4 -vf "scale='min(1920,iw)':-2,fps=5"`.)*

### Size Budget Math
$$\text{Size (MB)} \approx \frac{\text{Total Bitrate (kb/s)} \times \text{Duration (s)}}{8192}$$

Example for **20 min (`1,200 s`) at ~26–27 MB** (~3× smaller than a `78 MB` cut): `~180 kb/s` total (`~135 kb/s` video + `~48 kb/s` audio).

### Why Each Flag Matters

| Flag | Rationale |
| :--- | :--- |
| `-c:v libx264 -profile:v high -level 4.0 -pix_fmt yuv420p` | Hardware-decoded on Quest 2 (Snapdragon XR2 Gen 1) and PCVR. |
| `1920x1080` at `5 fps` | Keeps text crisp while cutting decode/upload load ~83% vs 30 fps. Avoid `1 fps`, which can stall Android MediaCodec on seek. |
| `-tune stillimage` | Preserves sharp text edges and flat UI regions without wasting bits on static frames. |
| `-crf 27 -maxrate 350k -bufsize 700k` | Targets **~25–28 MB** for 20 min and caps Wi-Fi bitrate spikes during scene changes. |
| `-g 50` | Keyframe every **10 s** (`50 / 5 fps`) so scrubbing and late joiners jump straight to the nearest chunk. |
| `-c:a aac -b:a 48k -ar 48000 -ac 1` | Matches Unity/Quest 2’s native `48 kHz` rate and halves audio size with clear speech. |
| `-af "loudnorm=I=-16:TP=-1.5:LRA=11"` | Matches narration loudness to typical VRChat voice chat levels. |
| `-movflags +faststart` | Moves the `moov` index atom to the **front of the file** so AVPro streams part-by-part instead of downloading the whole MP4 first. |

### Sizing Guide (20-Minute Recording)

| Target | Video Flags | Audio | Approx. Size |
| :--- | :--- | :--- | :--- |
| **Ultra-compact (~3× smaller)** | `1920×1080`, `5 fps`, `-crf 27 -maxrate 350k` | `48k` | **~25–28 MB** |
| **Balanced (slides + motion)** | `1920×1080`, `5 fps`, `-crf 24 -maxrate 600k` | `64k` | **~35–55 MB** |
| **High clarity (< GitHub 100 MB)** | `1920×1080`, `5 fps`, `-crf 22 -maxrate 800k` | `64k` | **~50–85 MB** |

*(If a file exceeds `95 MB`, raise `-crf` by `+2` to stay safely under GitHub’s `100 MB` per-file push limit.)*

---

## Step 5: Verify Before Uploading

All four checks must pass:

1. **File size:** `< 100 MB` (ideally `≤ 95 MB` for GitHub Pages) and near your target size.
2. **Streams:** `ffmpeg -hide_banner -i final_blurred_q2.mp4` shows `h264`, `yuv420p`, `5 fps`, and `aac`, `48000 Hz`, `mono`.
3. **Header placement (`+faststart`):** `moov` must appear before `mdat` (small offset, e.g., `36`):
   ```python
   with open("final_blurred_q2.mp4", "rb") as f:
       head = f.read(200_000)
   print("moov offset:", head.find(b"moov"))
   print("mdat offset:", head.find(b"mdat"))
   ```
4. **Visual QA:** Scrub through menus, popups, and transitions to confirm every target name is unreadable (including bracketed handles) and non-target names remain clear.

---

## Step 6: Host & Stream in VRChat (AVPro)

1. Host `final_blurred_q2.mp4` on GitHub Pages (**without Git LFS**) following the draft walkthrough: [OCETA GitHub Pages Video Hosting Guide (Draft)](OCETA-GitHub-Pages-Video-Hosting-Guide.md).
2. Paste the direct Pages URL (`https://<username>.github.io/<repo-name>/final_blurred_q2.mp4` — supports HTTP `Range` / `206 Partial Content`) into the VRChat world player set to **AVPro** mode (not Unity Video).
3. **Required VRChat setting:** Every viewer **must turn ON `Allow Untrusted URLs`** in **VRChat Settings → Comfort & Safety** to load external `github.io` video URLs. *(In Public/Group Public instances, the world creator must also whitelist `github.io` on VRChat.com.)*

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| **`ffmpeg` not recognized** | Not on system `PATH` | Use `imageio_ffmpeg.get_ffmpeg_exe()` or install via `winget` / `brew`. |
| **Parallel OCR is very slow** | ONNX Runtime thread thrashing | Force `intra_op_num_threads = 1`, `inter_op_num_threads = 1`, `ORT_SEQUENTIAL`, `use_cls=False`. |
| **Unrelated words get blurred** | Naive substring matching | Wrap short tokens in `\b...\b` regex boundaries. |
| **Bracketed handle missed (e.g., `『TAG』`)** | Decorative symbols confuse OCR | Crop one reference patch and add `cv2.matchTemplate` fallback + explicit box. |
| **Name flashes briefly** | No temporal padding on `1 fps` scan | Expand detections across `[s - 1, s + 1]` seconds. |
| **Output MP4 exceeds target size** | High motion or low `-crf` | Raise `-crf` (`27`–`29`), lower `-maxrate`, or scale to `1280×720`. |
| **Slow start or seek stalls in AVPro** | Missing `+faststart` or sparse keyframes | Re-mux with `-c copy -movflags +faststart`; encode with `-g 50` at `5 fps`. |
| **Fails in VRChat despite playing in browser** | Git LFS enabled, Unity Video mode, or `blob` URL | Push raw MP4 without LFS, switch player to **AVPro**, use `github.io` direct URL. |
