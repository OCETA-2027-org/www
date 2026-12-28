# OCETA Static Video Guide (Quest-Optimized MP4 for VRChat)

A concise guide covering only the required steps—from slide export to pasting the direct URL into VRChat's AVPro player—along with the technical rationale for each choice. *(See also [OCETA Poster Hall — Presenter Poster Guide](OCETA-Poster-Guide.md).)*

---

### Step 1: Prepare & Export the Source Presentation
* **Action:** Export the narrated presentation from PowerPoint, Google Slides, or your video editor as a `1920×1080` `.mp4` with **hard cuts** (or fades ≤ `0.2 s`) between slides, high luminance contrast for text (e.g., dark text on light background or white on dark), and a minimum readable font size (~24–28 pt equivalent). Keep total length around 15–20 minutes.
* **Rationale:** Quest 2 hardware decoding requires `yuv420p` (half-resolution color channels), which smears small colored text over saturated backgrounds. Long dissolves create multi-frame full-screen changes that spike bitrate and look choppy at low frame rates.
* **Verification:** Play the exported source file locally and confirm slide text is legible from normal viewing distance and narration is clear without clipping.

### Prerequisite: Install FFmpeg

Install FFmpeg once before running Step 2. Both `ffmpeg` and `ffprobe` are bundled together.

#### Windows (10 / 11)
1. Open **PowerShell** or **Command Prompt** (no admin rights usually required).
2. Run:
   ```powershell
   winget install Gyan.FFmpeg
   ```
   *(Accept prompts if asked. If `winget` is missing, download the `ffmpeg-release-essentials.zip` build from `gyan.dev/ffmpeg/builds/`, extract it, and add its `bin` folder to your System `PATH`.)*
3. **Close and reopen** the terminal so the updated `PATH` loads.

#### macOS (Intel & Apple Silicon)
1. Open **Terminal**.
2. If you do not have Homebrew installed, install it first:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
   *(Follow the on-screen **Next steps** message if it prompts you to add `brew` to your shell `PATH`—common on Apple Silicon Macs.)*
3. Install FFmpeg:
   ```bash
   brew install ffmpeg
   ```

#### Verification (Both OSes)
Run both commands in a fresh terminal window:
```bash
ffmpeg -version
ffprobe -version
```
Both should print a version header (e.g., `ffmpeg version ...`) rather than a `command not found` or `not recognized` error.

### Step 2: Convert the Video with FFmpeg
* **Action:** Run the following command to transcode the presentation into a Quest 2–optimized, streaming-ready MP4:
  ```bash
  ffmpeg -i presentation_input.mp4 \
    -c:v libx264 -preset slow -tune stillimage -profile:v high -level 4.0 -pix_fmt yuv420p \
    -vf "scale='min(1920,iw)':-2,fps=5" \
    -crf 22 -maxrate 800k -bufsize 1600k -g 50 \
    -c:a aac -b:a 64k -ar 48000 -ac 1 \
    -af "loudnorm=I=-16:TP=-1.5:LRA=11" \
    -movflags +faststart \
    presentation_avpro_q2.mp4
  ```
  *(If the resulting file exceeds ~95 MB, re-run with `-crf 24` or `-crf 25` to stay safely below GitHub’s 100 MB per-file push limit.)*
* **Rationale:**
  * **H.264 `yuv420p` (8-bit):** Hardware-decoded on Quest 2 (Snapdragon XR2 Gen 1) with broad compatibility across Quest and PCVR.
  * **`1920×1080` at `5 fps`:** Keeps slide text sharp while cutting decode/texture updates by ~83% compared to 30 fps; `5 fps` avoids seek/sync stalls that sometimes occur at `1 fps` on Android MediaCodec.
  * **`-tune stillimage` + `-crf 22`:** Preserves crisp text edges and smooth photo gradients without wasting bits on static frames.
  * **`-maxrate 800k -bufsize 1600k`:** Prevents sudden Wi-Fi bandwidth spikes during full-screen slide changes.
  * **`-g 50` (keyframe every 10 s):** Allows late joiners and users recovering from Wi-Fi drops to resync quickly.
  * **AAC-LC `64k`, `48 kHz`, mono (`-ac 1`), `-16 LUFS`:** Matches Unity/Quest 2’s native sample rate, cuts audio bandwidth roughly in half with negligible loss for speech, and keeps volume consistent with VRChat voice chat.
  * **`-movflags +faststart`:** Moves the `moov` index header to the front of the file so AVPro streams immediately instead of downloading the entire MP4 first.
* **Verification:** Check three things:
  1. File size is under **100 MB** (typically ~28–83 MB for a 15–20 minute deck).
  2. Header placement (`moov` must appear before `mdat`):
     ```bash
     ffprobe -v trace presentation_avpro_q2.mp4 2>&1 | grep -E "type:'(moov|mdat)'"
     ```
  3. Audio and bitrate metadata (`channels=1`, `sample_rate=48000`, `bit_rate` typically ~`250000–550000` bps total):
     ```bash
     ffprobe -v error -show_entries stream=codec_name,channels,sample_rate:format=bit_rate -of compact presentation_avpro_q2.mp4
     ```

### Step 3: Publish to GitHub Pages (Without Git LFS)
* **Action:**
  1. Create a public GitHub repository (e.g., `vrchat-slides`).
  2. Upload or push `presentation_avpro_q2.mp4` directly to the repository **without enabling Git LFS**. Use lowercase letters, hyphens, and no spaces in the filename.
  3. Go to **Settings → Pages**, set **Source** to **Deploy from a branch**, select your default branch (`main`) and `/ (root)`, and click **Save**.
  4. Wait 1–2 minutes for deployment to finish, then construct the direct file URL:
     ```text
     https://<username>.github.io/<repo-name>/presentation_avpro_q2.mp4
     ```
* **Rationale:**
  * **Direct HTTPS + Fastly CDN:** Handles 10 simultaneous viewers easily while staying within GitHub Pages’ ~100 GB/month soft bandwidth cap (~0.4–0.8 GB total per 10-user playthrough of a 20-minute deck).
  * **Allow Untrusted URLs:** Because `github.io` may not be treated as a trusted domain for all users/instances, viewers should enable **Allow Untrusted URLs** in VRChat **Settings → Comfort & Safety** (see steps in [OCETA Poster Guide](OCETA-Poster-Guide.md#how-to-enable-allow-untrusted-urls-in-vrchat)). *(In Public/Group Public instances, the world creator must also add `github.io` to **Video Player Allowed Domains** on VRChat.com.)*
  * **No Git LFS:** GitHub Pages serves only the small LFS pointer text file rather than the video binary, which breaks AVPro playback.
* **Verification:** Open the `https://<username>.github.io/.../presentation_avpro_q2.mp4` URL directly in a web browser. It must start playing inline immediately rather than downloading a file or showing a 404. (Optionally confirm `Accept-Ranges: bytes` is present in browser DevTools → Network tab.)

### Step 4: Submit & Test the URL in VRChat AVPro
* **Action:**
  1. Paste the exact `https://<username>.github.io/.../presentation_avpro_q2.mp4` URL into the world’s **AVPro** video player input (e.g., ProTV / USharpVideo).
  2. Ensure the player is set to **AVPro** mode (not Unity Video) and that network sync is enabled so all 10 viewers track the same timestamp.
* **Rationale:** With `faststart` and HTTP `Range` requests, the video is never uploaded to VRChat’s servers; each Quest 2 fetches only the current small buffer chunk ahead of playback, keeping world download size unchanged and minimizing RAM/Wi-Fi overhead.
* **Verification:** Load the world on a Quest 2 over Wi-Fi, start playback, verify text sharpness and audio clarity, and scrub forward to the middle of the deck—playback should resume within a couple of seconds without stalling.


---

### Troubleshooting Common Student Mistakes

| Symptom / Error | Likely Cause | Fix | Quick Verification |
| :--- | :--- | :--- | :--- |
| **Browser downloads a tiny (~130-byte) text file; AVPro fails to load** | **Git LFS** was enabled, so GitHub Pages is serving an LFS pointer file instead of the MP4 binary. | Remove the file from LFS (`git lfs untrack "*.mp4"`), re-add it as a normal Git file, commit, and push again. | Open the `github.io` URL in a browser; it plays video inline instead of showing `version https://git-lfs.github.com/...`. |
| **HTTP `404 Not Found` on the `github.io` URL** | Pages isn't enabled, repo is private, branch/folder is wrong, or URL has mismatched casing/spaces. | Set **Settings → Pages → Deploy from a branch** (`main` / `/root`), make the repo public, and use exact lowercase filenames with hyphens (no spaces). Wait 1–2 min after pushing. | `https://<user>.github.io/<repo>/<file>.mp4` loads directly in an incognito browser tab. |
| **Git push rejected (`exceeds GitHub's file size limit of 100.00 MB`)** | Encoded MP4 is larger than 100 MB (common with frequent full-screen photos or `-crf 22`). | Re-run FFmpeg with **`-crf 24`** (or **`-crf 25`**) and keep **`-maxrate 800k`** (or split the deck into Part 1 / Part 2). | File size is under 100 MB (ideally ≤ 95 MB) before committing. |
| **Video plays in browser, but fails in VRChat (Quest 2)** | Player is set to **Unity Video** instead of **AVPro**, URL is misspelled, or video used an unsupported profile (e.g., `yuv444p` / 10-bit H.264 / AV1). | Switch the world player to **AVPro** mode, paste the exact `https://` `github.io` URL (not `github.com/.../blob/...`), and re-encode with `-c:v libx264 -pix_fmt yuv420p`. | `ffprobe` shows `codec_name=h264` and `pix_fmt=yuv420p`; Quest 2 starts playback within a few seconds. |
| **Video prompts "Untrusted URL" error in VRChat** | *Allow Untrusted URLs* is disabled (or the domain is not whitelisted for a Public instance). | Enable **Allow Untrusted URLs** in VRChat **Settings → Comfort & Safety** (and paste the direct `https://<user>.github.io/.../*.mp4` link). For Public/Group Public instances, the world creator must also whitelist the domain on VRChat.com. | Playback starts on Quest 2 with *Allow Untrusted URLs* turned **on**. |
| **Long wait before playback starts, or scrubbing freezes** | Missing **`-movflags +faststart`** (the `moov` index atom is at the end of the file). | Re-mux without re-encoding: `ffmpeg -i in.mp4 -c copy -movflags +faststart out.mp4`, then re-upload. | `ffprobe -v trace out.mp4 2>&1 \| grep -E "type:'(moov\|mdat)'"` lists `moov` **before** `mdat`. |
| **Audio cuts out, drifts, or stalls on seek** | Frame rate set too low (e.g., `1 fps`) or audio sample rate/codec mismatch. | Re-encode video at **`fps=5`** with **`-g 50`** and audio as **AAC-LC, `48 kHz`, mono (`-ac 1`), `64k`**. | Scrubbing to the middle of the deck on Quest 2 resumes both audio and slides cleanly within ~2 s. |
| **HTTP `429 Too Many Requests` during class/testing** | Repo/account hit GitHub Pages' ~100 GB/month soft bandwidth cap from high traffic or repeated large downloads. | Lower `-crf` to shrink file size, avoid looping unnecessarily, or move the static MP4 to **Cloudflare R2** (note: custom domains typically require *Allow Untrusted URLs* in VRChat). | Opening the direct URL returns HTTP `200`/`206` instead of `429` in browser DevTools → Network tab. |






