# OCETA Guide: Host a VRChat Static Video on GitHub Pages (Draft)

> **Status: Draft** — concise walkthrough for creating a free GitHub Pages site to serve a Quest-optimized MP4 for part-by-part streaming in VRChat’s **AVPro** video player.

*(See also [OCETA Video Guide: Cut, Blur, Compress & Optimize](OCETA-Video-Cut-Blur-Optimize-Guide.md) and [OCETA Static Video Guide](OCETA-Static-Video-Guide.md).)*

---

## Why GitHub Pages?
* **Free HTTPS + CDN** with built-in **HTTP `Range` (`206 Partial Content`)** support — VRChat’s AVPro player streams small chunks on demand instead of downloading the whole file into the world.
* **Limits to respect:** Individual files must be **under 100 MB** (keep MP4s `≤ 95 MB`). Soft bandwidth cap is ~100 GB/month per site.

---

## Step 1: Create a Public GitHub Repository
1. Sign in to [GitHub](https://github.com) and click **New repository** (`+` → **New repository**).
2. Name it using lowercase letters and hyphens (e.g., `vrchat-videos`).
3. Set visibility to **Public** *(required on free GitHub plans for GitHub Pages)*.
4. Check **Add a README file**, then click **Create repository**.

---

## Step 2: Upload the Optimized MP4 (Without Git LFS)
1. Rename your file with **lowercase letters, hyphens, and no spaces** (e.g., `presentation-q2.mp4`).
2. Confirm its size is **under 100 MB** (ideally `≤ 95 MB`).
3. Upload it via either method:
   * **Browser upload (small files ≤ 25 MB):** Open your repo → **Add file → Upload files** → drag in the MP4 → **Commit changes**.
   * **Git CLI (recommended for 25–95 MB files):**
     ```bash
     git clone https://github.com/<username>/<repo-name>.git
     cd <repo-name>
     cp /path/to/presentation-q2.mp4 .
     git add presentation-q2.mp4
     git commit -m "Add VRChat static video"
     git push
     ```
> **Do NOT enable Git LFS.** GitHub Pages only serves the tiny (~130-byte) LFS pointer text file instead of the video binary, which breaks AVPro playback.

---

## Step 3: Enable GitHub Pages
1. Open the repository on GitHub → **Settings** tab → **Pages** (left sidebar).
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Wait **1–2 minutes** for deployment to finish.

---

## Step 4: Build & Verify the Direct Video URL
Your streaming URL follows this exact format (case-sensitive):

```text
https://<username>.github.io/<repo-name>/presentation-q2.mp4
```

*Note: Always use `github.io` — **not** `github.com/.../blob/...`.*

**Quick check:** Open the URL directly in a browser tab.
* ✅ **Pass:** Video starts playing inline right away.
* ❌ **Fail (404):** Repo is private, Pages isn't enabled yet, or filename casing/spaces don't match.
* ❌ **Fail (tiny text download):** Git LFS was enabled — untrack the `.mp4` from LFS and push it as a normal file.

*(Optional check in DevTools → Network: confirm the response includes `Accept-Ranges: bytes` or status `206 Partial Content`.)*

---

## Step 5: Play in VRChat (Enable "Allow Untrusted URLs")

Because `github.io` is not always treated as a trusted domain in VRChat, **every viewer must turn on `Allow Untrusted URLs`**:

1. Open the **VRChat Menu → Settings → Comfort & Safety**.
2. Turn **ON** **`Allow Untrusted URLs`**.
3. In the world, paste the exact `https://<username>.github.io/<repo-name>/presentation-q2.mp4` link into the video player.
4. Make sure the player is set to **AVPro** mode (not Unity Video).

> **Public / Group Public instances:** The world creator must also whitelist `github.io` in **Video Player Allowed Domains** on VRChat.com.
