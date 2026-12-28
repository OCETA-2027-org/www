# OCETA Poster Hall — Presenter Poster Guide

The minimum you should prepare for the poster session is your poster PDF file. If you would also like to include a companion video, you can host it on YouTube—or better yet, on a static web host (such as GitHub Pages) to avoid YouTube's Wi-Fi streaming blocks on standalone Quest headsets—and submit the direct video URL in the VRChat video player's URL field.

See the video preparation guide: [Static-Video-Guide.md](Static-Video-Guide/Static-Video-Guide.md)

## How to prepare a poster

Examples of posters:
[https://undergraduates.utexas.edu/academics/undergraduate-research/research-poster-resources/poster-samples](https://undergraduates.utexas.edu/academics/undergraduate-research/research-poster-resources/poster-samples)


> **Draft:** Author guidelines for preparing and submitting your static poster for the VRChat **OCETA Poster Hall** (Meta Quest 2, PCVR, and PC Desktop).

---

- Please send your poster PDF (or a presentation of up to **9 slides** for us to convert into a poster) to email: czart@amu.edu.pl with email titled: `"OCETA Lounge Winter 2027 - Poster"`.
- You may also include a **YouTube URL or direct static video URL** (e.g., an `.mp4` hosted on GitHub Pages) if you would like a companion video pre-installed in your booth (you will still be able to enter or change a video URL in-world via your booth video player's URL input field).
- Posters will also be available on MS Teams before the poster sessions for participants to familiarize themselves with the covered topics and prepare for discussions with the authors.
- **How to Join:** Participants can join the **OCETA Poster Hall** in VRChat either with a **VR headset** (Meta Quest 2 or PCVR) or simply using a **computer screen** (PC Desktop mode) as a 3D game-like environment.

---

## 1. Delivery Format & Quality

- **Submit a single-page PDF** that preserves the original vector text and high-resolution figures of your presentation—**or send a presentation of up to 9 slides** (e.g., PowerPoint, Google Slides, or PDF slides) and our team will transform it into a single-page `3×3` grid poster for you.
- **Do not pre-downscale or screenshot your poster** to a low-resolution image. Our build pipeline automatically renders your PDF at optimal resolution (`2048 px` on the longest edge, native aspect ratio with zero letterbox bars) and compresses it with `ASTC 6x6` + streaming mipmaps for crisp legibility at `1–2 m` reading distance on both PCVR and Meta Quest 2.

---

## 2. Orientation & Layout

Both **Portrait** and **Landscape** orientations are supported, with **Landscape strongly preferred for VR ergonomics** (it keeps the entire poster near comfortable eye level without requiring attendees to tilt their heads upward or step far back):

- **Landscape *(Recommended — Ergonomic)*:** (e.g., `16:9` / `3:2` / `3×3` slide grid): Displayed at `2.80 × 1.70 m` (`0.50 m` above floor to `2.20 m` top) for comfortable eye-level reading.
- **Portrait:** (e.g., A0 / A1 vertical, `~3:4` aspect ratio): Displayed at `2.13 × 2.80 m` starting `0.05 m` (`5 cm`) above the floor (`0.05 m` to `2.85 m` top). *Tip:* In PC VRChat, pressing **`Z`** puts your avatar into a prone (lying-down) pose so you can clearly read the bottom section of a Portrait poster.

Please specify your intended orientation (`Portrait` or `Landscape`) and exact **Poster Title** when submitting so it is displayed on your booth's entrance doorway.

### VR Readability Tips
- **Font size:** Aim for large, clear headings and body text (equivalent to at least `24 pt` on a standard poster or `>= 24 px` at target scale) so text remains sharp inside a VR headset.
- **Contrast:** Use strong foreground/background contrast (dark text on light background or crisp light text on dark background).
- **Simplicity:** Favor clear diagrams, plots, and concise bullet points over dense paragraphs.

---

## 3. How to Create Your Poster PDF

### LaTeX (`beamerposter`, `tikzposter`, `a0poster`)
- Set your preferred page orientation (`portrait` or `landscape`) in the document class or `\usepackage[orientation=portrait|landscape,size=a0]{beamerposter}`.
- Keep plots and diagrams as vector graphics (`.pdf` / `.eps` / `.svg` compiled to PDF) rather than low-DPI bitmaps, and compile with `pdflatex` / `lualatex` / `xelatex` to produce a single-page PDF.

### PowerPoint or Google Slides (Easy 9-Slide Grid to Single-Page PDF)

If you do not use LaTeX and already have a slide deck (up to 9 slides), you can arrange your slides into a `3×3` poster grid on a single landscape PDF page—either using **Print settings** (handout-style grid) or by setting a **Custom page size** if you want a single seamless, borderless wall poster.

#### Option A: Google Slides (`3×3` Grid via Print Settings)
1. Open your presentation in [Google Slides](https://workspace.google.com/products/slides/) on a computer.
2. Go to **File > Print settings and preview**.
3. Open the slides-per-page dropdown (default is usually `"1 slide without notes"`) and select **9 slides per page**.
4. Set the page/paper orientation to **Landscape** (and pick your paper size, such as A4 or Letter).
5. Click **Print**, then choose **Save as PDF** (or **Microsoft Print to PDF**) as the destination.

> *Heads-up:* This produces a handout/contact-sheet poster with margins and gaps between slides—not a borderless, edge-to-edge wall poster (use a Custom page size if you want a seamless layout).

Fig. Printing from Google Slides <br>
![Printing from Google Slides](OCETA-Poster-Guide/print-set-up.png)

#### Option B: PowerPoint or Other Slide Decks (Print to PDF)
1. Open **Print** (`Ctrl+P`) and choose **Save as PDF** (or **Microsoft Print to PDF**).
2. Set **Pages per sheet** (e.g., `9` for a `3×3` grid) and choose **Landscape** or **Portrait** orientation.
3. Verify in the print preview that all slides fit cleanly on **1 page** with legible text, then save the PDF.

**NOTE:** If you have any trouble generating the PDF version of your presentation, please send us the PowerPoint presentation file/link or Google Slides link and we will generate the PDF version ourselves.

### Other Design Tools (Figma, Canva, Illustrator, Inkscape)
- Design on a single artboard/page in `Portrait` or `Landscape` and export as **PDF (Print / High Quality)** with embedded fonts.

---

## 4. Booth Assignment & Video Player

- **Booth Assignment & ID:** Each presenter will be assigned their own **Poster Booth** and will receive their **Booth ID** before the event.
- **Booth Teleport Door:** Your **Poster Title** will be displayed on your **Booth Teleport door** in the **OCETA Poster Hall** VRChat world so attendees can easily find and enter your booth.
- **Companion Video (Pre-installed or Live URL):** Using the booth's `16:9` video player is optional—for the Poster Session, it is provided in the booth for additional convenience. If you send us a **YouTube URL** or **direct static video URL** (e.g., an `.mp4` hosted on GitHub Pages) with your submission, we can pre-install that video in your booth's player. Regardless of whether a video is pre-installed, you will still have the option in-world to submit a video URL directly into the **URL input field** of your booth's video player.

### YouTube Problems with Quest 2/3 (Standalone Wi-Fi)

Quest Wi-Fi users (standalone Quest 2/3 VR) should be aware that YouTube frequently and aggressively blocks YouTube streaming in VRChat's AVPro player over Quest Wi-Fi. To play YouTube videos reliably, it is **highly recommended to connect your Quest to a Windows PC via PC Link (USB cable, Wi-Fi Air Link, or Virtual Desktop)** and run VRChat in **PCVR** mode. Your Windows PC handles YouTube's link extraction (`yt-dlp`), completely avoiding Android's outdated extractor and YouTube's rapid-request bot blocks.

#### Why PC Beats Quest Standalone Wi-Fi for YouTube
- **Updated Windows `yt-dlp` Extractor:** VRChat updates its Windows YouTube resolver much faster than the Android/Quest version, preventing constant `"Video Player Error"` messages when YouTube updates its security.
- **No Rapid-Request Bot Blocks:** When switching between separate video booths in the same world, Windows handles back-to-back stream requests much more reliably than Quest's Android stack, which frequently triggers YouTube's anti-bot rate limits over Wi-Fi.
- **Stronger Video Decoding:** Your PC's GPU decodes high-resolution videos and unlocks booths instantly without relying on Quest's limited mobile hardware decoders.

#### Alternative: Screen PC (Desktop Mode)
- **Play Without a VR Headset:** Alternatively, you can connect to VRChat directly on a Windows PC in **Desktop (Screen) Mode** and use VRChat as a standard 3D game-like environment. Because it runs the exact same Windows client as PC Link, you get the exact same reliable YouTube playback across multiple booths without needing a headset connected.

### Optional Fix for Quest Standalone: Hosting Static URLs

If you want videos to play reliably on Quest 2 and Quest 3 **without a PC**, bypass YouTube entirely by hosting your own static video files (such as `.mp4` or `.m3u8`) on your own website or cloud storage (for example, GitHub Pages — see [Static-Video-Guide.md](Static-Video-Guide/Static-Video-Guide.md)). To make static URLs work in VRChat, your setup must meet these requirements:

1. **Direct Link to the Video (`https://`):** The URL must point directly to the raw video file (e.g., `https://yoursite.com/video.mp4`), not an HTML webpage with an embedded player. Quest strictly requires encrypted `https://` links and standard **8-bit H.264 + AAC** encoding.
2. **Allow Untrusted URLs Enabled:** Because personal websites are not on VRChat's default global allowlist, every user watching the video must turn on **Allow Untrusted URLs** in their VRChat Comfort & Safety settings (see steps below).
3. **Domain Whitelisted on the World (For Public Instances):** In **Public** and **Group Public** instances, VRChat blocks custom domains unless the world creator manually adds the root domain (e.g., `yoursite.com` or `github.io`) to the **Video Player Allowed Domains** field on the world's page on [VRChat.com](https://vrchat.com).
   - **FQDN vs. IP Address:** Use a **domain name (FQDN)** rather than a raw IP address—Quest/AVPro requires valid `https://` TLS certificates, and VRChat's **Video Player Allowed Domains** allowlist matches domain names.

### How to Enable "Allow Untrusted URLs" in VRChat

To watch videos hosted on custom websites or personal servers (such as static `.mp4` links), you need to allow external video links in your VRChat settings:

1. **Open your Quick Menu:**
   - **Quest / VR:** Press the **Menu button** (three lines `≡` or `Y`/`B` depending on your controller) on your left controller.
   - **Screen PC (Desktop):** Press the **`Esc`** key on your keyboard.
2. **Open Settings:** Click the **Settings** tab (gear icon `⚙️`) on the bottom navigation bar of the Quick Menu.
3. **Expand the Main Menu (if needed):** If you are in the compact Quick Menu, click **Expand** (top-right corner) or scroll down to view full settings.
4. **Go to Comfort & Safety:** Select the **Comfort & Safety** (or **Safety**) category from the left-hand menu.
5. **Enable Untrusted URLs:** Scroll down to the **Video Players** (or **URLs**) section and check the box next to **Allow Untrusted URLs**.
6. **Reload the Video:** Close the menu and re-enter the URL or click **Reload / Resync** on the world's video player to start playback.

> **Note:** In **Public** and **Group Public** instances, custom URLs will still only play if the world creator has officially whitelisted the website's domain on VRChat.com.

---

## 5. Submission Checklist

- [ ] **Single-page PDF** (`1` page only) **or up to 9 presentation slides** for us to convert into a poster.
- [ ] **Poster Title** (displayed on your Booth Teleport door in the **OCETA Poster Hall** VRChat world).
- [ ] **Orientation** (`Portrait` or `Landscape`).
- [ ] **Companion Video URL** *(optional)* — a YouTube URL or direct static video URL (e.g., GitHub Pages `.mp4`) for pre-installation in your booth's `16:9` player (you can also enter a video URL in-world using the player's URL input field).