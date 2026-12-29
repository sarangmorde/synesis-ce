# Legacy Website Asset Migration Proposal – Regen MEP to Synesis CE

**Prepared:** December 29, 2026  
**Source Website:** `https://www.regen-mep.com/`  
**Target Website:** Synesis CE (`feature/synesis-ce-brand-identity`)  
**Status:** Phase 5 – Awaiting Approval (No changes made to the new website)

---

## A. Executive Summary
This proposal presents a complete audit, extraction, visual verification, and integration plan for all publicly accessible assets on `https://www.regen-mep.com/`.

- **Pages Discovered & Inspected**: **6 of 6** (`100%` of `pages-sitemap.xml` — Home, About, Services, Contact, Privacy Policy, Terms & Conditions).
- **Assets Identified & Downloaded**: **32 of 32** (`100%` download success rate) archived in `legacy-website-assets/` under Asset IDs `A001`–`A032`.
- **Key Finding**: While the old Regen MEP logos (`A001`–`A002`), Wix favicon (`A003`), and generic/watermarked video assets (`A024`–`A026`, `A028`–`A032`) should be **excluded**, **18 high-resolution engineering visuals (`A005`–`A022`, up to `1774×887` and `1536×1024`) contain zero Regen MEP branding** and directly depict Synesis CE's exact MEP disciplines, sectors, global reach, and security/engagement workflows. Replacing the new website's generic `Dewi` stock photos (`about.jpg`, `about-2.jpg`, `working-1..4.jpg`, `services.jpg`, `services-1..3.jpg`) with these authentic engineering visuals will immediately eliminate generic template imagery.

---

## B. Legacy Website Audit
- **Platform**: Wix (`Wix.com Website Builder`)
- **Pages Inspected (HTTP 200)**:
  1. `https://www.regen-mep.com/` (Home)
  2. `https://www.regen-mep.com/technology` (About)
  3. `https://www.regen-mep.com/technology-1` (Services)
  4. `https://www.regen-mep.com/contact` (Contact)
  5. `https://www.regen-mep.com/privacy-policy` (Unlinked Wix placeholder)
  6. `https://www.regen-mep.com/terms-and-coniditions` (Unlinked Wix placeholder)
- **Inaccessible Pages / Crawling Limitations**: 0 inaccessible pages. No downloadable PDFs, brochures, datasheets, or blog/portfolio pages exist on the site.

---

## C. Asset Discovery Summary
- **Logos (`logos/`)**: 2 PNGs (`A001`, `A002`) — exact SHA-256 duplicates (`F844BDBC677C`).
- **Icons (`icons/`)**: 1 ICO (`A003` Wix favicon), 1 AVIF (`A004` LinkedIn icon).
- **Home Illustrations & Infographics (`illustrations/`)**: 5 PNGs (`A005`–`A009`).
- **About Visuals (`about/`)**: 4 PNGs (`A010`–`A013`).
- **Service Discipline Visuals (`services/`)**: 5 PNGs (`A014`–`A018`).
- **Sector Visuals (`sectors/`)**: 4 PNGs (`A019`–`A022`).
- **Videos & Posters (`videos/`)**: 5 MP4s (`A023`–`A027`) + 5 JPG posters (`A028`–`A032`).
- **Documents (`documents/`)**: 0 discovered.

---

## D. Asset-to-Page Usage Mapping
See [LEGACY_ASSET_INVENTORY.md](file:///f:/development/synesis-ce/LEGACY_ASSET_INVENTORY.md) Section 2 for the complete mapping of all 32 assets (`A001`–`A032`) to their source pages, sections, and reusability.

---

## E. Asset Verification & Traceability
- Every asset has a persistent ID (`A001`–`A032`), recorded source URL, local path in `legacy-website-assets/`, byte size, dimensions, and SHA-256 prefix.
- **Visual Verification**:
  - **27 image/poster assets** (`A001`–`A002`, `A005`–`A022`, `A028`–`A032`) were visually inspected via `read_file`.
  - **5 MP4 videos** (`A023`–`A027`) have verified poster frames (`A028`–`A032`), but full video playback frames are marked **Poster Verified / Video Frames Not Inspected**.
  - **2 non-standard icons** (`A003` `.ico`, `A004` `.avif`) are marked **Not Visually Verified**.
- **Duplicate Group (`Dup-01`)**: `A001` and `A002` are identical (`11494×3755`, `486,235 B`, `sha256:F844BDBC677C`). Both are excluded.

---

## F. New Website Audit
Inspected the Synesis CE website on branch `feature/synesis-ce-brand-identity`:
- **Pages**: `index.html`, `about.html`, `service-details.html`, `portfolio-details.html` (WIP), `privacy-policy.html` (WIP), `terms-and-conditions.html` (WIP).
- **Current Stock Placeholders Still in Production `assets/img/`**:
  - `assets/img/about.jpg` & `assets/img/about-2.jpg` (generic Dewi office stock photos used on `index.html#about` and `about.html#dna`).
  - `assets/img/services-1.jpg`, `services-2.jpg`, `services-3.jpg` (generic Dewi stock photos used on `index.html#services`).
  - `assets/img/working-1.jpg`..`working-4.jpg` (generic Dewi stock photos used on `index.html#features` 4-sector tabs).
  - `assets/img/services.jpg` (single generic Dewi stock photo shared across all 5 disciplines on `service-details.html`).
  - `assets/img/hero-bg.jpg` & `assets/img/page-title-bg.webp` (generic Dewi dark backgrounds).
- **Integration Opportunity**: Legacy assets `A005`–`A022` directly replace these generic stock photos with authentic MEP/BIM/Sustainability renders that match our new Blue & Green colour system.

---

## G. Asset Migration Recommendations

| Category | Asset IDs | Count | Justification |
| :--- | :--- | :--- | :--- |
| **Replace** | `A005`, `A011`, `A014`–`A022` | 11 | High-res `1536×1024` / `1402×1122` MEP/BIM/sector visuals with zero old branding; directly replace Dewi stock photos (`about.jpg`, `about-2.jpg`, `working-1..4.jpg`, `services.jpg`). |
| **Adapt** | `A006`, `A007`, `A008`, `A009`, `A010`, `A012`, `A013` | 7 | High-res PNGs (~2–2.5 MB each) requiring WebP/JPEG compression; `A006`–`A008` are `1254×1254` square infographics (best cropped/framed for `#services` cards or embedded in `service-details.html`). |
| **Migrate** | *(None unmodified)* | 0 | All PNGs are 1.2–2.8 MB and should be compressed/converted to WebP/optimized JPG before production use. |
| **Review** | `A023`, `A027` | 2 | `MEP-Video.mp4` and `Team.mp4` — require business review if animated hero backgrounds or GLightbox video are desired. |
| **Exclude** | `A001`, `A002`, `A003`, `A004`, `A024`–`A026`, `A028`–`A032` | 12 | Old Regen MEP logos (`A001`–`A002`), Wix favicon (`A003`), Bootstrap Icons-superseded LinkedIn icon (`A004`), ambient/watermarked videos & posters (`A024`–`A026`, `A028`–`A032`). |

---

## H. Asset-to-New-Website Integration Mapping

| Asset ID | Asset Name | Legacy Source Page | Proposed Destination Page | Proposed Section / Component | Recommended Usage | Required Modifications | Priority | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `A005` | `home-overview.png` | Home (`/`) | `index.html` | `#about` (`about.jpg` slot) | **Replace** | Compress to WebP/JPG (`~1200×800`) | **High** | Depicts MEP blueprints + 3D BIM building; replaces generic stock `about.jpg`. |
| `A011` | `What-we-Do.png` | About | `index.html` | `#about` (`about-2.jpg` slot) | **Replace** | Compress to WebP/JPG (`~1200×960`) | **High** | Shows 3D BIM coordination on laptop + hard hat; replaces generic stock `about-2.jpg`. |
| `A019` | `Residential.png` | Services | `index.html` | `#features` Tab 1 (`Residential Use`) | **Replace** | Compress to WebP/JPG (`~1200×800`) | **High** | Cutaway house with heat pumps, PV, MVHR, UFH, EV; 1:1 match for Residential tab. |
| `A020` | `Commercial.png` | Services | `index.html` | `#features` Tab 2 (`Commercial Use`) | **Replace** | Compress to WebP/JPG (`~1200×800`) | **High** | Cutaway office with VRF/HVAC & plantroom; 1:1 match for Commercial tab. |
| `A021` | `Mixed-Use.png` | Services | `index.html` | `#features` Tab 3 (`Mixed Use`) | **Replace** | Compress to WebP/JPG (`~1200×800`) | **High** | Cutaway mixed-use building; 1:1 match for Mixed Use tab. |
| `A022` | `Educational.png` | Services | `index.html` | `#features` Tab 4 (`Educational Use`) | **Replace** | Compress to WebP/JPG (`~1200×800`) | **High** | Cutaway school/campus with solar & plant; 1:1 match for Educational tab. |
| `A014` | `Mech.png` | Services | `service-details.html` | `#mechanical` panel image | **Replace / Add** | Compress to WebP/JPG (`~1200×800`) | **High** | Replaces shared `services.jpg` with dynamic per-discipline Mechanical plantroom visual. |
| `A015` | `ELEC.png` | Services | `service-details.html` | `#electrical` panel image | **Replace / Add** | Compress to WebP/JPG (`~1200×800`) | **High** | Dynamic per-discipline Electrical switchgear/schematic visual. |
| `A016` | `Public-Health.png` | Services | `service-details.html` | `#public-health` panel image | **Replace / Add** | Compress to WebP/JPG (`~1200×800`) | **High** | Dynamic per-discipline Public Health riser visual. |
| `A017` | `BIM.png` | Services | `service-details.html` | `#bim` panel image | **Replace / Add** | Compress to WebP/JPG (`~1200×800`) | **High** | Dynamic per-discipline BIM coordination visual. |
| `A018` | `SUSTAIN.png` | Services | `service-details.html` | `#sustainability` panel image | **Replace / Add** | Compress to WebP/JPG (`~1200×800`) | **High** | Dynamic per-discipline Sustainability/thermal heatmap visual. |
| `A006` | `home-sustainability.png` | Home (`/`) | `index.html` (or `service-details.html`) | `#services` Card 1 (`Sustainability`) | **Adapt** | Compress & crop/pad to 4:3 card aspect ratio (or use `A018` for `#services` Card 1) | **Medium** | Rich infographic, though `A018` may look cleaner in landscape card crops. |
| `A007` | `home-mep-design.png` | Home (`/`) | `index.html` (or `service-details.html`) | `#services` Card 2 (`MEP Design`) | **Adapt** | Compress & crop/pad to 4:3 card aspect ratio (or use `A014` for `#services` Card 2) | **Medium** | Rich infographic; square aspect ratio needs framing review. |
| `A008` | `home-bim-cad.png` | Home (`/`) | `index.html` (or `service-details.html`) | `#services` Card 3 (`BIM / CAD`) | **Adapt** | Compress & crop/pad to 4:3 card aspect ratio (or use `A017` for `#services` Card 3) | **Medium** | Rich infographic; square aspect ratio needs framing review. |
| `A010` | `Why-We.png` | About | `about.html` | `#dna` section image | **Adapt** | Compress to WebP/JPG (`~1200×800`) | **High** | Replaces duplicate `about.jpg` on `about.html#dna`. |
| `A012` | `how-we-work-security.png` | About | `about.html` | `#way-we-work` Card 1 (`Secure Digital Practices`) | **Adapt** | Compress & add thumbnail above/beside card text | **Medium** | Visually reinforces data security commitment. |
| `A013` | `SCALABLE-SUPPORT.png` | About | `about.html` | `#way-we-work` Card 2 (`Single Point of Contact`) | **Adapt** | Compress & add thumbnail above/beside card text | **Medium** | Visually illustrates single point of contact + specialist team model. |
| `A009` | `5-Nations.png` | Home (`/`) | `about.html` | `#global-team` (`Global Reach`) | **Adapt** | Compress to WebP/JPG (`~1400×700`) | **High** | Visualizes UK, USA, Ireland, UAE, and India presence cleanly. |

---

## I. Proposed Implementation Plan (Sequential Work Packages)

1. **WP-1: Asset Preparation & Optimisation**
   - *Scope*: Convert & compress `A005`–`A022` from ~2.5 MB PNGs into web-optimised WebP/JPG assets (< 250 KB each) inside `assets/img/mep/` (preserving `legacy-website-assets/` untouched).
   - *Acceptance Criteria*: >85% file size reduction with zero visible compression artifacts.
2. **WP-2: Homepage Asset Integration (`index.html`)**
   - *Scope*: Replace `about.jpg`/`about-2.jpg` (`A005`, `A011`), `#features` sector tab images `working-1..4.jpg` (`A019`–`A022`), and `#services` card images (`A018`/`A014`/`A017` or adapted `A006`–`A008`).
   - *Acceptance Criteria*: Zero Dewi stock photos remain in `#about`, `#services`, or `#features`.
3. **WP-3: Service Details Page Integration (`service-details.html`)**
   - *Scope*: Update the discipline switcher script so selecting Mechanical, Electrical, Public Health, BIM, or Sustainability dynamically swaps the main visual (`A014`–`A018`).
   - *Acceptance Criteria*: All 5 discipline tabs/hashes show their matching engineering visual and descriptive `alt` text.
4. **WP-4: About Page Integration (`about.html`)**
   - *Scope*: Replace `about.jpg` in `#dna` with `A010` (`Why-We.png`), add `A009` (`5-Nations.png`) to `#global-team`, and integrate `A012` & `A013` into `#way-we-work`.
   - *Acceptance Criteria*: Responsive grid preserved across desktop, tablet, and mobile.
5. **WP-5: Final Quality Assurance**
   - *Scope*: Verify all image paths, responsive aspect ratios, `alt` attributes, page load weight, and zero regressions.

---

## J. Risks & Considerations
- **Large File Sizes**: Original legacy PNGs are **1.2 MB – 2.8 MB** each (total ~40 MB). Serving them uncompressed would severely degrade LCP/Lighthouse scores; WebP/JPG optimisation in WP-1 is mandatory.
- **Aspect Ratio Mismatch (`A006`–`A008`)**: `A006`–`A008` are `1254×1254` square infographics with text, whereas `#services` cards crop images to landscape. Using `A018`, `A014`, `A017` (`1536×1024`) on `#services` cards avoids text clipping.
- **AI Watermarks on Video Posters**: `A030`, `A031`, `A032` contain a bottom-right sparkle watermark; all three are marked **Exclude**.

---

## K. Final Recommendations & Decisions Requiring Input
1. **Card Visuals for `index.html#services` (3 Pillars)**: Do you prefer using the clean landscape renders (`A018` Sustainability, `A014` Mechanical/MEP, `A017` BIM) on the 3 homepage `#services` cards, or adapting the square text-infographics (`A006`–`A008`)?
2. **Hero / Team Videos (`A023`, `A027`)**: Confirm whether `MEP-Video.mp4` (`A023`) or `Team.mp4` (`A027`) should be excluded (keeping static hero image) or reviewed for future use.
3. **Approval**: Please confirm if you approve `LEGACY_ASSET_MIGRATION_PROPOSAL.md` to proceed into **Phase 6 (Implementation)**.
