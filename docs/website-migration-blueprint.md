# Website Redesign & Content Migration Blueprint: Regen MEP to Synesis CE

---

## 1. Project Overview & Objectives

We are undertaking a complete website redesign and brand transition for our engineering consultancy:
- **Current Brand**: Regen MEP
- **Current Website**: `https://www.regen-mep.com/` (Wix-built site)
- **New Brand Identity**: Synesis CE
- **New Domain**: `https://synesis-ce.com/`
- **Codebase**: Static HTML5/CSS3/JS Bootstrap v5.3.3 template (`Dewi` by BootstrapMade)

### Primary Objectives
1. Preserve all accurate business information, services, capabilities, sectors, and global presence from `regen-mep.com`.
2. Transition the entire web presence to the **Synesis CE** brand identity and `synesis-ce.com` domain.
3. Map all existing content cleanly into the new UI template without fabricating missing company data.
4. Execute the migration in structured milestones, starting with **Milestone 1 (MVP)** to deliver a content-rich, navigable, professionally branded website while tracking WIP and deferred items transparently.

---

## 2. Existing Website Analysis (`https://www.regen-mep.com/`)

### 2.1 Sitemap & Navigation Architecture
- **Platform**: Wix (`Wix.com Website Builder`)
- **Discovery Files**: `robots.txt` → `sitemap.xml` → `pages-sitemap.xml` (6 indexed URLs, `lastmod: 2026-10-06`).
- **Header Navigation** (flat, 4 items, no dropdowns): `Home` (`/`), `About` (`/technology`), `Services` (`/technology-1`), `Contact` (`/contact`).
- **Footer Navigation**: `COMPANY` menu (`Home`, `About`, `Services`, `Contact`), LinkedIn icon, `Subscriptions` email form, London & Pune office addresses, email, phone, and copyright (`© 2026 by RegenMEP.`).

### 2.2 Page-by-Page Inventory

| Page | Live URL | `<title>` / Meta Description | Key Content & Sections | Media & Interactive Elements | Observed Issues |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Home** | `/` | `Home \| My Site`<br>Meta desc: *Missing* | • **Hero**: *"We Design the Comfort you FEEL"* + innovation/detail subtitle.<br>• **Overview**: Forward-thinking engineering consultancy; precision, collaboration, integrity.<br>• **What we bring**: 3 pillars — **SUSTAINABILITY** (*Designed today / For TOMORROW*), **MEP DESIGN** (*Engineered Today / For EXCELLANCE*), **BIM / CAD** (*Smart Models / Better OUTCOMES*).<br>• **WHY RegenMEP**: Global reach across **UK, USA, Ireland, UAE, India**; local standards adaptation.<br>• **Our Experience**: `100+ Projects`, `5 Countries Serving`, `85% Repeat Business`, `20+ Associates`. | • 3 MP4 videos (`MEP Video.mp4`, experience bg video, `Regen_World Map.mp4`).<br>• 4 PNG images (overview, 3 pillars) + `5 Nations.png`.<br>• Footer `Subscriptions` form. | • All 3 "Read More" links point to `/technology` (About) instead of `/technology-1` (Services).<br>• Typo: `EXCELLANCE`.<br>• Images use `alt="Pink Poppy Flowers"`. |
| **About** | `/technology` | `About \| My Site`<br>Meta desc: *Missing* | • **Hero**: *"It's time for RegenMEP to engineer the WAY FORWARD"*.<br>• **Built in our DNA**: Multidisciplinary engineering, practical experience, digital capability.<br>• **WHY we** / **WITH you**: Mechanical, Electrical, Public Health, BIM, Sustainability.<br>• **The Way we WORK**: `how we WORK` (data security, authorized access, controlled digital platforms) & `how we ENGAGE` (single point of contact + scalable specialist support).<br>• **The Humans**: Multidisciplinary MEP team overview (no individual names/bios). | • 1 MP4 hero video (`Way forward.mp4`).<br>• 4 PNGs (`Why We.png`, `What we Do.png`, `ChatGPT Image Jul 28, 2026...png`, `SCALABLE SUPPORT.png`). | • Non-semantic URL `/technology`.<br>• Body paragraphs wrapped in `<h3>` tags.<br>• No founding year, history, leadership bios, or named certifications. |
| **Services** | `/technology-1` | `Services \| My Site`<br>Meta desc: *Missing* | • **Hero**: *"One Team, Every Discipline"*.<br>• **What We Do** (*"We Make Every System Work AS ONE"*): RIBA Stages 2–3 (concept/strategy) & 4–5 (detailed design/construction).<br>• **5 Disciplines**:<br>1. **Mechanical Services** (HVAC, heat pumps, UFH, BMS, plantrooms).<br>2. **Electrical Services** (LV, lighting, fire/security, PV, EV, standby power).<br>3. **Public Health Services** (domestic H/C water, drainage, rainwater harvesting).<br>4. **BIM & Digital Engineering** (Revit, AutoCAD, Navisworks; LOD, clash detection, risers).<br>5. **Sustainability & Building Performance** (IES VE; thermal/energy/daylight/overheating modelling).<br>• **Where We Work (4 Sectors)**: Residential, Commercial, Mixed Use, Educational. | • 1 MP4 hero video (`Team.mp4`).<br>• 5 vertical discipline PNGs (`Mech.png`, `ELEC.png`, `Public Health.png`, `BIM.png`, `SUSTAIN.png`).<br>• 4 sector PNGs (`Residential.png`, `Commercial.png`, `Mixed Use.png`, `Educational.png`). | • Non-semantic URL `/technology-1`.<br>• Typos: `ELECTRIAL SERVICES`, `PEROFRMANCE`.<br>• No downloadable PDFs or case studies. |
| **Contact** | `/contact` | `Contact \| My Site`<br>Meta desc: *Missing* | • **Hero**: *"Get in TOUCH"* + *"REACH OUT, SHARE A QUESTION OR PROVIDE FEEDBACK ON OUR PRODUCTS..."* | • 6-field form: `First name*`, `Last name*`, `Email*`, `Organization`, `Type of inquiry*`, `Message`, `SEND MESSAGE`. | • Copy says *"ON OUR PRODUCTS"* (services consultancy, not products).<br>• No embedded map or direct office details in body (only in footer). |
| **Privacy Policy** | `/privacy-policy` | `Privacy Policy \| My Site`<br>Meta desc: *Missing* | • Unmodified Wix template instructional text + link to `support.wix.com`. | • Shared header/footer only. | • Unlinked in nav/footer; placeholder legal text indexed in sitemap. |
| **Terms & Conditions** | `/terms-and-coniditions` | `Terms & Conditions \| My Site`<br>Meta desc: *Missing* | • Unmodified Wix template instructional text + link to `support.wix.com`. | • Shared header/footer only. | • Typo in slug (`coniditions`); unlinked; placeholder legal text indexed in sitemap. |

### 2.3 Global Contact & Identity Details Observed
- **UK Office**: `167-169, Great Portland St, 5th Floor, London, W1W 5PF, United Kingdom (Registered address)`
- **India Office**: `WorkHub, Baner Business Bay, Pashan-Sus Road, Pune - 411 045, India`
- **Email Displayed**: `info@regen-mep.com` *(broken `href="mailto:info@mysite.com"` on live site)*
- **Phone Displayed**: `+91 78410 07544` *(broken `href="tel:123-456-7890"` on live site)*
- **LinkedIn**: `https://www.linkedin.com/company/regen-mepconsultants/?viewAsMember=true`

---

## 3. New UI Template Analysis (`f:\development\synesis-ce`)

### 3.1 Repository Structure & Tech Stack
- **Template**: `Dewi` (BootstrapMade, Bootstrap v5.3.3, static HTML/CSS/JS).
- **Root HTML Pages**:
  - `index.html` (1,053 lines) — Main landing page with anchored sections.
  - `service-details.html` (239 lines) — Service detail view with sidebar switcher (`.services-list`) and 8-column detail pane.
  - `portfolio-details.html` (267 lines) — Project detail view with Swiper image carousel, metadata card (`Category`, `Client`, `Project date`, `Project URL`), and description.
  - `starter-page.html` (209 lines) — Generic subpage shell with `.page-title` banner, breadcrumbs, and content container.
- **Styles & Scripts**:
  - `assets/css/main.css` — CSS custom properties (`--accent-color: #ff4a17`, `--heading-color: #273d4e`, `--background-color: #ffffff`, `--default-color: #444444`), Google Fonts (`Roboto`, `Raleway`, `Inter`), `.light-background` (`#f1f4fa`), `.dark-background` (`#000910`).
  - `assets/js/main.js` — Scrollspy, mobile nav toggle, preloader, scroll-to-top, AOS animations, GLightbox, PureCounter, Swiper, Isotope masonry filtering.
  - **Vendor Libraries**: `aos`, `bootstrap`, `bootstrap-icons`, `glightbox`, `imagesloaded`, `isotope-layout`, `php-email-form` (`validate.js` only), `purecounter`, `swiper`.
- **Forms**:
  - `forms/contact.php` & `forms/newsletter.php` — Both reference `../assets/vendor/php-email-form/php-email-form.php`, which is **not included** (pro-only per `forms/Readme.txt`).

### 3.2 Template Sections & Content Requirements (`index.html`)

| Section ID | Component / Layout | Expected Content | Current Placeholder State |
| :--- | :--- | :--- | :--- |
| `#header` | Fixed top navbar + CTA button | Brand logo/sitename, 5–7 nav links (supports 2-level dropdowns), primary CTA button. | `"Dewi"`, `#hero`..`#contact` + dummy Dropdowns, `"Get Started"` CTA. |
| `#hero` | Full-bleed dark banner (`hero-bg.jpg`) | H2 headline, 1-sentence value prop, primary CTA, optional GLightbox video link. | `"PLAN. LAUNCH. GROW."`, Bootstrap text, YouTube demo link. |
| `#about` | 2-column split + bullet list + 2nd image/video | H3 heading, 2 intro paragraphs, 3–4 check-bullet points, closing paragraph, 2 media slots (`about.jpg`, `about-2.jpg` + optional video). | Lorem Ipsum copy + stock office photos. |
| `#stats` | 4-column `PureCounter` bar | 4 numeric KPIs (`data-purecounter-end`) with Bootstrap Icons and short labels. | `232 Happy Clients`, `521 Projects`, `1463 Hours`, `15 Hard Workers`. |
| `#services` | 3-column image-backed cards | 3 core pillars (`services-1..3.jpg`), icon, title, short summary, link to `service-details.html`. | `Nesciunt Mete`, `Eosle Commodi`, `Ledo Markt`. |
| `#clients` | 6-column logo strip | 6 client/partner grayscale logos (`clients/client-1..6.png`). | Generic template logos. |
| `#features` | 4-tab interactive switcher | 4 tabs (icon + short title) each revealing H3, italic lead, bullet list, paragraph, and image (`working-1..4.jpg`). | 4 Latin placeholder tabs. |
| `#services-2` | 6-column (2x3) icon-box grid | 6 concise capability/discipline cards with Bootstrap Icon, H4 title, and 1–2 line description. | 6 Latin placeholder cards. |
| `#testimonials` | Dark-bg Swiper carousel | 5 client quotes with avatar, name, role, 5-star rating, quote text. | 5 fictional personas (Saul Goodman, etc.). |
| `#portfolio` | Isotope filterable masonry grid | Filter tabs + 12 project cards (`portfolio/*.jpg`) linking to `portfolio-details.html`. | 12 stock items (`App`, `Product`, `Branding`, `Books`). |
| `#team` | 3-column member cards | Photo (`team-1..3.jpg`), name, role, social links. | 3 fictional personas (Walter White, etc.). |
| `#contact` | Left info cards + Right form | Full-width Address card, 2 half-width Phone/Email cards, 4-field form (`name`, `email`, `subject`, `message`). | New York address, `+1 5589...`, `info@example.com`. |
| `#footer` | 4-col top + copyright bottom | Brand/offices/social, `Useful Links` (5), `Our Services` (5), Newsletter form, copyright + credits. | `"Dewi"`, NY address, BootstrapMade/ThemeWagon credits. |

---

## 4. Complete Source-to-Destination Content Mapping

| Source Page (URL) | Existing Content / Section | Destination File & Section | Migration Action | Notes & Restructuring |
| :--- | :--- | :--- | :--- | :--- |
| **Home** (`/`) | Hero (`"We Design the Comfort you FEEL"` + subtitle + `MEP Video.mp4`) | `index.html` `#hero` | **Migrate & Adapt** | Retain headline & subtitle; remove stock YouTube video link (mark video WIP if corporate reel is desired). |
| **Home** (`/`) | Company Overview + **About** (`/technology`) *"Built in our DNA"* & *"WHY we"* / *"WITH you"* | `index.html` `#about` & `about.html` | **Consolidate & Rewrite** | Summarize into `#about` 2-column layout + 3 check-bullets (MEP, BIM, Sustainability); provide full *Way We Work* & *5 Nations* detail on `about.html` (cloned from `starter-page.html`). |
| **Home** (`/`) | *Our Experience* (`100+ Projects`, `5 Countries Serving`, `85% Repeat Business`, `20+ Associates`) | `index.html` `#stats` | **Direct Migration** | Map directly to the 4 `PureCounter` items (`100`, `5`, `85`, `20`). |
| **Home** (`/`) | *What we bring* (3 pillars: `SUSTAINABILITY`, `MEP DESIGN`, `BIM / CAD`) | `index.html` `#services` | **Migrate & Fix Links** | Map to the 3 image-backed cards. Fix `EXCELLANCE` → `EXCELLENCE`. Link cards to `service-details.html`. |
| **Services** (`/technology-1`) | *Where We Work* (4 Sectors: `Residential Use`, `Commercial Use`, `Mixed Use`, `Educational Use`) | `index.html` `#features` | **Restructure into Tabs** | Map 1:1 to the 4 Bootstrap nav-tabs in `#features` with sector-specific MEP/sustainability systems. |
| **Services** (`/technology-1`) | *What We Do* (5 Disciplines: Mechanical, Electrical, Public Health, BIM & Digital Engineering, Sustainability & Building Performance) | `index.html` `#services-2` + `service-details.html` | **Restructure & Expand** | Use `#services-2` for the 5 disciplines + 1 card for *RIBA Stages 2–5 Delivery* (filling the 6-card grid authentically). Populate `service-details.html` with full technical scopes & tools (`Revit`, `AutoCAD`, `Navisworks`, `IES VE`). Fix `ELECTRIAL` and `PEROFRMANCE`. |
| **About** (`/technology`) | *The Way we WORK* (Data Security, Single Point of Contact, Scalable Support) & *The Humans* | `about.html` (from `starter-page.html`) | **Migrate & Restructure** | Preserve full *Built in our DNA*, *The Way We Work*, *Global Reach (UK, USA, Ireland, UAE, India)*, and *The Humans* collective overview. |
| **Contact** (`/contact`) + **Footer** | Contact form (6 fields) + London UK & Pune IN offices + Email & Phone | `index.html` `#contact` & `#footer` | **Migrate & Enhance** | Show both London & Pune addresses, verified phone (`+91 78410 07544`), and email (`info@regen-mep.com` flagged as WIP pending `synesis-ce.com` mailbox). Expand form to 6 fields. Fix `PRODUCTS` → `SERVICES`. |
| **Global Footer** | `Subscriptions` form + `COMPANY` links + LinkedIn + Copyright | `index.html` & subpages `#footer` | **Direct Migration** | Map `Subscriptions` to `#footer .footer-newsletter`, `Useful Links`, `Our Services` (5 disciplines), LinkedIn, and `© 2026 Synesis CE`. |
| **Privacy Policy** (`/privacy-policy`) & **Terms** (`/terms-and-coniditions`) | Wix placeholder legal text | `privacy-policy.html` & `terms-and-conditions.html` (from `starter-page.html`) | **WIP Legal Shell** | Do **not** migrate Wix placeholder text. Create clean Synesis CE legal shells marked WIP until approved legal copy is provided. |

### Unmapped Template Sections
- **`#clients` (6 logo slots)**, **`#testimonials` (5 quotes)**, **`#portfolio` (12 projects) + `portfolio-details.html`**, and **`#team` (3 individual profiles)**: No equivalent data exists on `regen-mep.com`. In Milestone 1, these sections are hidden/marked WIP rather than left with fake personas/Lorem Ipsum.

---

## 5. Brand Migration Requirements

1. **Brand Name**: Replace all `"Dewi"`, `"My Site"`, `"RegenMEP"`, and `"Regen MEP"` references with **Synesis CE**.
2. **Domain & Metadata**: Set canonical URLs, Open Graph tags, `sitemap.xml`, and `robots.txt` for `https://synesis-ce.com/`. Add unique `<title>` and `<meta name="description">` to every page.
3. **Logos & Icons**: Replace template `logo.png`, `favicon.png`, and `apple-touch-icon.png` with Synesis CE brand assets when supplied (Milestone 1 uses clean `.sitename` text branding + WIP tracking for custom SVG/PNG logo).
4. **Contact & Social**: Do not invent new emails/phones. Retain verified phone (`+91 78410 07544`) and office addresses (London & Pune); flag `info@regen-mep.com` → `info@synesis-ce.com` and LinkedIn URL update as WIP pending business confirmation.
5. **Codebase Hygiene**: Remove all `BootstrapMade` / `example.com` / `Adam Street` / `Lorem Ipsum` placeholders.

---

## 6. Content & Asset Gap Analysis

| Category | Missing / Needed Item | Milestone 1 Handling | Owner |
| :--- | :--- | :--- | :--- |
| **Brand Assets** | Synesis CE vector/PNG logo, custom favicon, Apple touch icon, brand color palette confirmation | **WIP**: Text logo (`Synesis CE`) active in header/footer; template palette retained pending brand guide | Business / Design |
| **Contact & Social** | Confirmed `synesis-ce.com` email, updated UK/India phone (if changed), updated LinkedIn URL | **WIP**: Verified `+91 78410 07544` & London/Pune addresses live; email/LinkedIn flagged for confirmation | Business |
| **Portfolio / Case Studies** | 3–12 real engineering projects (images, client, sector, scope) | **WIP**: `#portfolio` hidden on homepage; `portfolio-details.html` retained as WIP template | Business |
| **Clients & Testimonials** | Client logos and verified client quotes | **WIP**: `#clients` and `#testimonials` hidden on homepage to avoid fake data | Business |
| **Team Profiles** | Leadership/engineer names, titles, photos, bios | **WIP**: `#team` hidden on homepage; collective *"The Humans"* copy placed on `about.html` | Business |
| **Legal Copy** | Approved Synesis CE Privacy Policy & Terms and Conditions | **WIP**: `privacy-policy.html` & `terms-and-conditions.html` created with WIP notices | Business / Legal |
| **Media Assets** | Engineering photography/renders replacing Dewi stock photos & Wix assets | **WIP**: Template stock images retained as visual placeholders with updated MEP `alt` text | Business / Design |
| **Form Backend** | SMTP/PHPMailer or serverless form endpoint (since `php-email-form.php` is absent) | **WIP**: Form UI & client-side validation active; backend delivery flagged WIP | Engineering |

---

## 7. Updated Milestone Structure & Roadmap

### Milestone 1: Synesis CE Website MVP (Current)
- **Goal**: Deliver a content-rich, navigable, Synesis CE-branded MVP using the existing UI template and all verified content from `regen-mep.com`, while isolating and tracking all gaps as WIP/Deferred.
- **Scope**:
  - Save updated blueprint (`docs/website-migration-blueprint.md`) and centralized tracker (`docs/milestone-1-tracker.md`) on dedicated branch `feature/synesis-ce-milestone-1-mvp`.
  - Complete brand migration (`Dewi` / `Regen MEP` → `Synesis CE`) across header, footer, metadata, and copy.
  - Populate `index.html` (`#hero`, `#about`, `#stats`, `#services`, `#features` 4 sectors, `#services-2` 5 disciplines + RIBA delivery, `#contact` 2 offices + 6-field form, `#footer`).
  - Populate `service-details.html` with full RIBA 2–5 technical scopes for all 5 disciplines (`Mechanical`, `Electrical`, `Public Health`, `BIM & Digital Engineering`, `Sustainability & Building Performance`) with interactive tab/hash switching.
  - Create `about.html` (Company DNA, *Way We Work*, *Global Reach*, *The Humans*), `privacy-policy.html` (WIP legal shell), and `terms-and-conditions.html` (WIP legal shell) from `starter-page.html`.
  - Hide unpopulated placeholder sections (`#clients`, `#testimonials`, `#portfolio`, `#team`) so zero fake personas or Lorem Ipsum appear.
  - Add `robots.txt` and `sitemap.xml` for `https://synesis-ce.com/`.
  - Perform full QA (HTML/link validation, responsive layout check, brand audit).

### Milestone 2: Brand Assets, Case Studies & Form Integration
- **Goal**: Integrate custom Synesis CE visual assets, real project case studies, team profiles, and live form delivery.
- **Scope**:
  - Integrate final Synesis CE logo, favicon, and brand color palette.
  - Replace stock photography with real engineering/MEP project imagery.
  - Populate `#portfolio` and `portfolio-details.html` with verified case studies.
  - Populate `#clients`, `#testimonials`, and `#team` if approved assets are provided.
  - Publish final Privacy Policy & Terms and Conditions copy.
  - Implement and test live Contact & Newsletter form backend (SMTP/serverless).

### Milestone 3: SEO, Redirects & Production Launch
- **Goal**: Deploy `https://synesis-ce.com/` and execute seamless domain migration from `https://www.regen-mep.com/`.
- **Scope**:
  - Configure DNS, SSL, and hosting for `synesis-ce.com`.
  - Implement 301 redirects from `regen-mep.com` (`/`, `/technology`, `/technology-1`, `/contact`, `/privacy-policy`, `/terms-and-coniditions`) to their new `synesis-ce.com` destinations.
  - Run Lighthouse performance, accessibility, and SEO audits; verify Google Search Console indexing.

---

## 8. Dependencies, Risks & Assumptions

- **Missing `php-email-form.php`**: The free `Dewi` template omits `assets/vendor/php-email-form/php-email-form.php`. Forms in Milestone 1 present the UI and client-side validation, while backend email delivery is tracked as WIP for Milestone 2.
- **No Fabricated Data**: Where `regen-mep.com` lacks content (case studies, client logos, testimonials, individual team bios, legal copy), Milestone 1 hides or marks those areas WIP rather than inventing data.
- **Static Hosting Assumption**: The template is pure static HTML/CSS/JS; Milestone 1 maintains this architecture without introducing unnecessary build tools or frameworks.

---

## 9. Milestone 1 Acceptance Criteria

- Updated blueprint saved at `docs/website-migration-blueprint.md` and tracker at `docs/milestone-1-tracker.md`.
- All work isolated on Git branch `feature/synesis-ce-milestone-1-mvp`.
- Synesis CE brand identity applied across all pages, titles, metadata, headers, and footers.
- Zero Lorem Ipsum, zero fictional template personas, and zero unintended `Dewi` or `Regen MEP` references in user-facing content.
- All navigation links, internal anchors, and sector/service views work without broken routes.
- All missing content and unfinished integrations are explicitly documented as WIP or Deferred.
