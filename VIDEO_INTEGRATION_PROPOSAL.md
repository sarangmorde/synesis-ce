# Video Integration Proposal – Synesis CE

**Prepared:** December 29, 2026  
**Source Archive:** `legacy-website-assets/videos/` (`A023`–`A027`)  
**Target Branch:** `feature/synesis-ce-brand-identity`  
**Status:** Proposal Awaiting Approval (No code or asset changes made)

---

## 1. Executive Summary

We visually inspected all **5** MP4 videos (`A023`–`A027`, 4–10 seconds each) extracted from `https://www.regen-mep.com/` frame-by-frame.

**Key Findings:**
- **2 videos (`A026` `Way-forward.mp4`, `A027` `Team.mp4`)** contain **zero Regen MEP branding** and map naturally to `about.html` and `service-details.html` hero banners.
- **1 video (`A023` `MEP-Video.mp4`)** is visually strong for the homepage `#hero` (2D CAD → 3D BIM → exposed MEP ceiling), **but** displays `"REGEN MEP"` in the bottom-right corner during `00:04`–`00:08` and requires a branding edit/trim before use.
- **2 videos (`A024` `Experience-bg.mp4`, `A025` `Regen-World-Map.mp4`)** should be **excluded**: `A024` is an unrelated delivery robot on a black background, and `A025` features a full-screen `"RegenMEP"` title card with garbled AI map labels (`"IAORHA"`, `"INCHA"`).

Following the project's lightweight principles, all approved videos will be **locally hosted** in `assets/video/` using native HTML5 `<video>` elements—with **no** external hosting services, **no** streaming infrastructure, **no** video galleries, and **no** additional JavaScript player libraries.

---

## 2. Legacy Video Audit (Frame-Verified)

| Asset ID | Filename | Duration | Size | Visual Content (Frame-Verified) | Old Branding / Issues | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `A023` | `MEP-Video.mp4` | `00:08` | 2.72 MB | Office corridor ceiling transforms from 2D CAD lines → 3D BIM ductwork/trays → realistic exposed MEP ceiling. | **`"REGEN MEP"` text** fades in at bottom-right (`00:04`–`00:08`). | **Adapt & Integrate** (edit/trim `"REGEN MEP"` out, then use on `index.html#hero`). |
| `A024` | `Experience-bg.mp4` | `00:04` | 74 KB | White autonomous delivery robot rolling across a black floor. | Unrelated leftover Wix template stock video. | **Exclude**. |
| `A025` | `Regen-World-Map.mp4` | `00:10` | 3.30 MB | Glowing map arcs ending with centered `"RegenMEP / ENGINEERING WITHOUT BOUNDARIES"` title card. | Full-screen `"RegenMEP"` branding + garbled labels (`"IAORHA"`, `"INCHA"`). | **Exclude** (already replaced by clean `global-5-nations.jpg` on `about.html`). |
| `A026` | `Way-forward.mp4` | `00:10` | 2.41 MB | Glowing floorplan lines → 3D wireframe → MEP ductwork → finished modern glass/timber office building. | Zero Regen MEP branding (subtle bottom-right AI sparkle watermark). | **Integrate** on `about.html` `.page-title` hero background. |
| `A027` | `Team.mp4` | `00:10` | 2.64 MB | Four engineers around an interactive 3D building model cycling through Mechanical, Electrical, Public Health, and BIM clash detection. | Zero Regen MEP branding (subtle bottom-right AI sparkle watermark). | **Integrate** on `service-details.html` `.page-title` hero background (or `index.html#hero` if `A023` is not edited). |

---

## 3. Contextual Placement & Playback Behaviour Matrix

| Asset ID | Target Page & Section | Role in Layout | Playback Behaviour | Audio | Reduced Motion (`prefers-reduced-motion: reduce`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `A023` *(edited)* | `index.html` `#hero` | Ambient full-bleed background video behind hero headline & CTAs (replacing static `hero-bg.jpg`). | `autoplay muted loop playsinline` (no player controls; decorative background). | **Muted** (no audio autoplay). | Pause/hide `<video>` and display `poster` (`MEP-Video-poster.jpg` / `hero-bg.jpg`). |
| `A026` | `about.html` `.page-title` | Ambient background video behind *"Engineering the Way Forward"* banner. | `autoplay muted loop playsinline` (decorative background). | **Muted**. | Pause/hide `<video>` and display static `page-title-bg.webp` poster. |
| `A027` | `service-details.html` `.page-title` | Ambient background video behind *"One Team, Every Discipline"* banner. | `autoplay muted loop playsinline` (decorative background). | **Muted**. | Pause/hide `<video>` and display static `page-title-bg.webp` poster. |

> [!NOTE]
> Because all 3 candidate videos (`A023`, `A026`, `A027`) are 8–10 second silent architectural/engineering motion loops used as **hero/banner backgrounds** (matching their exact role on `regen-mep.com`), `autoplay muted loop playsinline` is the appropriate browser-compliant pattern—no click-to-play controls are needed over hero headlines.

---

## 4. Hosting, Format & Compression Approach

1. **Local Hosting**: Store optimised MP4s in `assets/video/` (e.g., `assets/video/hero-mep.mp4`, `assets/video/about-way-forward.mp4`, `assets/video/services-team.mp4`). GitHub Pages / static hosting serves MP4s directly with HTTP range-request support and zero third-party dependencies.
2. **Compression & Format**:
   - Keep **H.264 MP4** (universal support across Chrome, Safari, Firefox, Edge, iOS, Android).
   - Current files are `2.4–2.7 MB` for 8–10s (`~2.2 Mbps`). If `ffmpeg` is used during implementation, re-encoding at `720p` (`CRF 26–28`, `-an` strip audio track, `-movflags +faststart`) will reduce each file to **~0.8–1.4 MB** for fast initial start.
3. **Poster Images**: Pair every `<video>` with a `poster="..."` attribute pointing to an optimised JPEG (`hero-bg.jpg` / `page-title-bg.webp` or clean first-frame poster) so the hero renders immediately before the first video frame arrives.

---

## 5. Performance, Accessibility & Responsive Design

- **Zero Extra Libraries**: Use native HTML5 `<video>` with existing `.hero img` / `.page-title` `object-fit: cover` CSS rules extended to `video`.
- **Responsive Sizing**: `position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; z-index: 1;` ensures seamless desktop, tablet, and mobile framing without layout shift.
- **Reduced Motion & Mobile Data Saving**:
  - Add a tiny (~10-line) check in `assets/js/main.js` (or CSS `@media (prefers-reduced-motion: reduce)`) that skips video playback / keeps the static `poster` when the user prefers reduced motion.
  - Because all 3 videos are above-the-fold hero/banner backgrounds on their respective pages (`index.html`, `about.html`, `service-details.html`), each page only loads **1** short video (`preload="metadata"` or `auto` for the single hero video).

---

## 6. Decisions Requiring Your Input Before Implementation

1. **`A023` (`MEP-Video.mp4`) Branding**: Since `A023` displays `"REGEN MEP"` in the bottom-right corner (`00:04`–`00:08`), please choose one of:
   - **Option A**: Use `A027` (`Team.mp4`) or `A026` (`Way-forward.mp4`) on `index.html#hero` instead (zero old branding, ready immediately), and keep `A023` excluded until your designer provides a clean unbranded/Synesis-branded cut.
   - **Option B**: Trim `A023` to `00:00–00:04.2` (stopping just before `"REGEN MEP"` appears) so the CAD → 3D BIM → exposed MEP ceiling reveal still plays cleanly on `index.html#hero`.
2. **Approval**: Please confirm your preference and approve `VIDEO_INTEGRATION_PROPOSAL.md` to proceed with implementation.
