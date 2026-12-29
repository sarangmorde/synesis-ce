# Brand Identity Integration Proposal – Synesis CE

**Prepared:** December 29, 2026  
**Branch:** `feature/synesis-ce-milestone-1-mvp`  
**Status:** Phase 1 – Proposal Awaiting Approval (No code or asset changes made)

---

## 1. Executive Summary

This proposal defines the visual identity integration of the newly supplied **Synesis Consulting Engineers (Synesis CE)** brand logo and a cohesive **Blue-and-Green colour system** across the Synesis CE website.

Currently, the codebase uses the `Dewi` Bootstrap 5 template's default colour tokens—most notably a bright orange accent (`#ff4a17`), generic slate headings (`#273d4e`), and text-only `"Synesis CE"` placeholders in the header and footer—alongside template placeholder `logo.png`, `favicon.png`, and `apple-touch-icon.png` files.

By centralising the update in [assets/css/main.css](file:///f:/development/synesis-ce/assets/css/main.css) CSS custom properties and updating shared header, footer, and favicon references across all HTML pages, the website will transition cleanly to a unified, accessible **Blue (Primary) + Green (Secondary)** engineering identity without altering existing layouts, content, or functionality.

---

## 2. Supplied Brand Logo Analysis

### 2.1 Visual & Structural Characteristics
- **Lockup Format**: Horizontal combination mark (~3:1 aspect ratio) consisting of:
  1. **Icon / Symbol (Left)**: A dynamic, folded 3D-ribbon **"S"** formed by three flowing segments separated by crisp white diagonal cuts.
     - *Top segment*: Cyan-to-royal-blue gradient.
     - *Middle fold*: Teal-to-deep-ocean-blue transition.
     - *Bottom segment*: Fresh lime/mint-green to rich emerald-green gradient.
  2. **Wordmark (Right)**:
     - **`SYNESIS`**: Bold, rounded geometric sans-serif in deep navy blue, with the middle horizontal bar of the letter **`E`** highlighted in bright accent green.
     - **`CONSULTING ENGINEERS`**: Tracked-out uppercase sans-serif in neutral charcoal grey.
- **Source File Format**: Supplied as a `.jpg` on a solid white (`#FFFFFF`) background.

### 2.2 Logo Variations Needed
Because the website contains both light surfaces and dark surfaces (the fixed `#header` over dark hero banners, `.scrolled .header`, and `.dark-background` `#footer`), a single `.jpg` on a white background cannot be used everywhere without creating a white box on dark backgrounds or losing contrast on the dark navy `"SYNESIS"` text.

Recommended asset derivatives from the supplied logo:
1. **Primary Horizontal Logo (Transparent PNG / SVG)**: Full-colour `"S"` mark + deep navy `"SYNESIS"` + charcoal `"CONSULTING ENGINEERS"` for light backgrounds.
2. **Reversed / Dark-Background Horizontal Logo (Transparent PNG / SVG)**: Full-colour `"S"` mark + **white (`#FFFFFF`)** `"SYNESIS"` (retaining the green `"E"` bar) + light cool-grey (`#CBD5E1`) `"CONSULTING ENGINEERS"` for dark headers and footers.
3. **Standalone `"S"` Icon Mark (Square PNG / Favicon)**: Cropped `"S"` ribbon mark on transparent background for `favicon.png` (32×32 / 48×48) and `apple-touch-icon.png` (180×180).

---

## 3. Brand Colour System & Mapping

All colours below are derived directly from the supplied logo, following the required **Blue (Primary) + Green (Secondary)** hierarchy and WCAG 2.1 AA contrast standards.

### 3.1 Primary Colour – Blue (Derived from Top "S" Ribbon & `"SYNESIS"` Wordmark)

| Token / Role | HEX | RGB | Contrast vs White (`#FFFFFF`) | Intended Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Brand Blue** (`--accent-color`) | `#0077B6` | `rgb(0, 119, 182)` | **4.94 : 1** (AA Pass) | Primary CTA buttons (`.btn-get-started`, form submit), active nav/tab states, primary links, section underlines, scroll-top button. |
| **Primary Hover / Dark Blue** (`--accent-hover-color`) | `#005A8D` | `rgb(0, 90, 141)` | **7.10 : 1** (AAA Pass) | Button hover/active states, link hover states, focus borders. |
| **Primary Deep Navy** (`--heading-color`) | `#0B324A` | `rgb(11, 50, 74)` | **13.7 : 1** (AAA Pass) | All headings (`h1`–`h6`), section titles, stats numbers, service titles, wordmark alignment. |
| **Primary Bright Cyan-Blue** (`--accent-light-color`) | `#00B4D8` | `rgb(0, 180, 216)` | *Use on dark `#071E2E` bg* (**7.6 : 1**) | Hover/active highlights on dark backgrounds (header nav links over dark hero, footer links, dark-bg icons). |
| **Primary Soft Tint** (`--accent-soft-bg`) | `#E6F4FA` | `rgb(230, 244, 250)` | N/A (Surface) | Subtle hover backgrounds, active sidebar items, input focus rings. |

### 3.2 Secondary Colour – Green (Derived from Bottom "S" Ribbon & `"E"` Bar)

| Token / Role | HEX | RGB | Contrast | Intended Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Secondary Brand Green** (`--secondary-color`) | `#167D46` | `rgb(22, 125, 70)` | **5.14 : 1** on white (AA Pass) | Secondary highlights, checkmarks (`bi-check-circle-fill`, `bi-check2-all`), sustainability/environment badges, secondary icon accents. |
| **Secondary Vibrant Green** (`--secondary-accent-color`) | `#2EAD5B` | `rgb(46, 173, 91)` | *Large icons / dark bg* | Icon accents in `#stats` / `#services-2`, subtle accent borders, decorative dividers. |
| **Secondary Lime Highlight** (`--secondary-highlight-color`) | `#7ED957` | `rgb(126, 217, 87)` | *Use on dark `#071E2E` bg* (**9.8 : 1**) | Matches the logo's `"E"` bar; ideal for dark-background highlights, active indicators, or subtle top/bottom accent lines. |
| **Secondary Soft Tint** (`--secondary-soft-bg`) | `#EAF7EE` | `rgb(234, 247, 238)` | N/A (Surface) | Success states, sustainability callouts, subtle badge backgrounds. |

### 3.3 Neutral & Surface Palette

| Token / Role | HEX | Current Template Value | Intended Usage |
| :--- | :--- | :--- | :--- |
| `--background-color` | `#FFFFFF` | `#FFFFFF` | Main page background. |
| `--surface-color` | `#FFFFFF` | `#FFFFFF` | Cards, info boxes, service items. |
| `--default-color` | `#3D464D` | `#444444` | Body copy (aligned with `"CONSULTING ENGINEERS"` charcoal). |
| `.light-background` (`--background-color`) | `#F2F7FA` | `#F1F4FA` | Alternating light sections (`#stats`, `#features`, `#contact`, `#way-we-work`). |
| `.dark-background` (`--background-color`) | `#071E2E` | `#000910` | `#hero`, `.page-title`, `#footer` (deep brand navy-black). |
| `.dark-background` (`--surface-color`) | `#0F2D42` | `#28323A` | Cards/inputs inside dark sections. |
| `.scrolled .header` (`--background-color`) | `rgba(11, 50, 74, 0.94)` | `rgba(21, 34, 43, 0.85)` | Sticky header background when scrolled. |
| Subtle Border / Divider | `#D6E2EA` | `#444444` / opacity | Card borders, form inputs, dividers. |

---

## 4. Website-Wide Audit of Branding Update Locations

Inspection of the repository confirmed the following actual files and components. *(Note: Login/authentication pages, dashboards, and HTML email templates do not exist in this static website repository.)*

### 4.1 Pages Audited
1. [index.html](file:///f:/development/synesis-ce/index.html) — Homepage (`#header`, `#hero`, `#about`, `#stats`, `#services`, `#features`, `#services-2`, `#contact`, `#footer`, `#preloader`, `#scroll-top`).
2. [about.html](file:///f:/development/synesis-ce/about.html) — About Us (`#header`, `.page-title`, `#dna`, `#way-we-work`, `#global-team`, `#footer`).
3. [service-details.html](file:///f:/development/synesis-ce/service-details.html) — Engineering Disciplines (`#header`, `.page-title`, `#service-details` + `#discipline-nav` sidebar, `#footer`).
4. [portfolio-details.html](file:///f:/development/synesis-ce/portfolio-details.html) — WIP Case Studies shell (`#header`, `.page-title`, `#portfolio-details`, `#footer`).
5. [privacy-policy.html](file:///f:/development/synesis-ce/privacy-policy.html) — WIP Legal shell (`#header`, `.page-title`, `#privacy-content`, `#footer`).
6. [terms-and-conditions.html](file:///f:/development/synesis-ce/terms-and-conditions.html) — WIP Legal shell (`#header`, `.page-title`, `#terms-content`, `#footer`).
7. [starter-page.html](file:///f:/development/synesis-ce/starter-page.html) — Unused template starter still containing `Dewi` placeholders (recommend updating or removing).

### 4.2 Component & Element Audit

| Area | Current Implementation | Required Branding Update |
| :--- | :--- | :--- |
| **Header Logo** (`.header .logo`) | Text-only `<h1 class="sitename">Synesis CE</h1>`; `<img>` is commented out in `index.html` and absent in subpages. | Replace with `<img src="assets/img/logo-white.png" alt="Synesis Consulting Engineers">` (or primary `logo.png` if light header is chosen) with `max-height: 44px` on desktop, `36px` on mobile, preserving aspect ratio. |
| **Header Navigation & CTA** | `--nav-hover-color: #ff4a17`; `.cta-btn` hover is `#ff4a17`. | Update to Brand Blue/Cyan (`#00B4D8` on dark header, `#0077B6` on light) and `.cta-btn` to `#0077B6` / `#005A8D`. |
| **Footer Logo & Links** (`.footer`) | Text-only `<span class="sitename">Synesis CE</span>`; links/icons use `#ff4a17` hover. | Add reversed/dark-bg logo image (`logo-white.png`, `max-height: 44px`); update footer background to `#071E2E` and link hovers to `#00B4D8` / `#7ED957`. |
| **Favicon & Touch Icon** | `assets/img/favicon.png` & `assets/img/apple-touch-icon.png` are still `Dewi` template icons. | Replace both with cropped `"S"` symbol icons from the Synesis logo. |
| **Hero & Page Title Banners** | `.btn-get-started` uses `#ff4a17`; dark overlay uses `#000910`. | Update to `#0077B6` (hover `#005A8D`); dark overlay to `#071E2E` for cohesive navy tone. |
| **About & Sector Checklists** | `.about ul i` and `.features ul i` inherit `--accent-color` (`#ff4a17`). | Style checkmarks (`bi-check-circle-fill`, `bi-check2-all`) with Secondary Green (`#167D46`) to pair naturally with Primary Blue headings (`#0B324A`). |
| **Stats Cards** (`#stats`) | `.stats-item i` uses `--accent-color` (`#ff4a17`) overriding Bootstrap `color-blue`/`color-green` classes. | Alternate/pair Primary Blue (`#0077B6`) and Secondary Green (`#167D46`) on stat icons, with `#0B324A` numbers. |
| **Services Cards & Tabs** | `#services` icons, `#features` active nav-tab, `#services-2` icons/hover titles, and `service-details.html` `.services-list a.active` all use `#ff4a17`. | Update `--accent-color` to `#0077B6`; use Secondary Green (`#167D46`) for Sustainability card/tab accents. |
| **Forms & Focus States** | `.php-email-form input:focus`, `textarea:focus`, and `button[type="submit"]` use `#ff4a17`. | Update focus borders and submit buttons to `#0077B6` (hover `#005A8D`), with `#E6F4FA` subtle focus ring. |
| **Preloader & Scroll-Top** | `#preloader:before` uses `#ff4a17` top/bottom border; `.scroll-top` uses `#ff4a17` background. | Update to `#0077B6` (with `#167D46` optional secondary ring on preloader). |
| **Hardcoded Colours in `main.css`** | `#ff4a17` (3 tokens), `#273d4e`, `#000910`, `#f1f4fa`, `#28323a`, `rgba(21, 34, 43, 0.85)`, `rgba(198, 16, 0, 0)` (play button), `#ffc107` (stars). | Replace all template brand colours with the Synesis CE Blue/Green tokens in `:root`. |

---

## 5. Logo Placement & Usage Guidelines

1. **Aspect Ratio & Sizing**: Always set `width: auto` with `max-height: 44px` (desktop header/footer) and `max-height: 36px` (mobile `< 768px`) so the ~3:1 horizontal lockup never distorts or wraps awkwardly.
2. **Clear Space**: Maintain at least `12px`–`16px` vertical padding around the header logo and `20px` bottom margin in the footer.
3. **Background Contrast**:
   - Never place the white-background `.jpg` directly onto a dark header or footer.
   - Use the **Primary Logo (dark navy text, transparent PNG)** on light/white backgrounds.
   - Use the **Reversed Logo (white text, transparent PNG)** on dark navy backgrounds (`#071E2E`, `rgba(11, 50, 74, 0.94)`).
4. **Alt Text**: Use `alt="Synesis Consulting Engineers"` on all logo `<img>` tags.

---

## 6. Technical Implementation Approach

1. **Centralised Token Update ([assets/css/main.css](file:///f:/development/synesis-ce/assets/css/main.css))**:
   - Update `:root` variables (`--heading-color`, `--accent-color`, `--default-color`, `--nav-hover-color`, `--nav-dropdown-hover-color`) and add `--secondary-color: #167D46` and `--secondary-highlight-color: #7ED957`.
   - Update `.light-background`, `.dark-background`, and `.scrolled .header` surface tokens.
   - Apply `--secondary-color` selectively to checklist icons (`.about ul i`, `.features ul i`, `.service-details ul i`) and secondary highlights so **Blue remains dominant** and **Green acts as the cohesive secondary accent**.
2. **Asset Generation / Placement (`assets/img/`)**:
   - Create/save `logo.png` (transparent light-bg version), `logo-white.png` (transparent dark-bg version), `favicon.png`, and `apple-touch-icon.png`.
3. **HTML Header, Footer & Favicon Updates**:
   - Update `.header .logo` and `.footer .footer-about .logo` across all 6 active pages (`index.html`, `about.html`, `service-details.html`, `portfolio-details.html`, `privacy-policy.html`, `terms-and-conditions.html`) + `starter-page.html`.
4. **Files Expected to Be Modified**:
   - `assets/css/main.css`
   - `assets/img/logo.png`, `assets/img/logo-white.png`, `assets/img/favicon.png`, `assets/img/apple-touch-icon.png`
   - `index.html`, `about.html`, `service-details.html`, `portfolio-details.html`, `privacy-policy.html`, `terms-and-conditions.html`, `starter-page.html`

---

## 7. Risks, Accessibility & Responsive Considerations

- **JPG Background Removal**: The supplied file is a `.jpg` on white. Converting it cleanly to transparent PNGs (light and dark-bg variants) requires careful edge handling so no white halo appears on dark backgrounds. If vector SVG files are available from your designer, they will provide even sharper Retina/4K rendering.
- **WCAG Contrast**: Bright cyan (`#00B4D8`) and lime green (`#7ED957`) from the logo gradients fail contrast on white backgrounds for small text; therefore, this proposal strictly restricts them to **dark backgrounds** and uses `#0077B6` (4.94:1) and `#167D46` (5.14:1) on light/white surfaces.
- **Mobile Header Fit**: At `320px–375px` viewport widths, a 3:1 logo at `36px` height is ~`108px` wide, leaving ample room for the `"Get in Touch"` CTA button and hamburger toggle.
