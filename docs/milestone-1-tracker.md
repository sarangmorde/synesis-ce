# Milestone 1 Tracker – Synesis CE Website MVP

**Branch:** `feature/synesis-ce-milestone-1-mvp`  
**Reference Blueprint:** [docs/website-migration-blueprint.md](website-migration-blueprint.md)  
**Target Domain:** `https://synesis-ce.com/`

---

## Status Legend
- **Completed**: Implemented and verified in Milestone 1.
- **WIP**: Partially implemented or awaiting business input / external dependency.
- **Deferred**: Intentionally excluded from Milestone 1 and scheduled for a future milestone.
- **Blocked**: Cannot proceed due to an external blocker.

---

## 1. Milestone 1 Implementation Checklist

| ID | Task / Component | Status | Notes | Target Milestone |
| :--- | :--- | :--- | :--- | :--- |
| M1-01 | Create Git branch `feature/synesis-ce-milestone-1-mvp` | Completed | Created and active (`git branch --show-current` verified) | Milestone 1 |
| M1-02 | Update & preserve blueprint (`docs/website-migration-blueprint.md`) | Completed | Preserves full audit + Milestone 1–3 roadmap | Milestone 1 |
| M1-03 | Brand migration (`Dewi` / `Regen MEP` → `Synesis CE`) across global header, footer, `<title>`, meta, and OG tags | Completed | Text logo active; custom SVG/PNG logo tracked in WIP | Milestone 1 |
| M1-04 | Populate `index.html` (`#hero`, `#about`, `#stats`, `#services`, `#features` sectors, `#services-2` disciplines, `#contact`, `#footer`) | Completed | Populated with verified content from `regen-mep.com` | Milestone 1 |
| M1-05 | Populate `service-details.html` with all 5 MEP/BIM/Sustainability disciplines & RIBA Stages 2–5 scopes | Completed | Interactive discipline switcher via JS/hash | Milestone 1 |
| M1-06 | Create `about.html` from `starter-page.html` (*Built in our DNA*, *Way We Work*, *Global Reach*, *The Humans*) | Completed | Preserves full About content from `/technology` | Milestone 1 |
| M1-07 | Create `privacy-policy.html` & `terms-and-conditions.html` WIP shells from `starter-page.html` | Completed | Replaces Wix placeholder instructions with WIP notices | Milestone 1 |
| M1-08 | Hide unpopulated template sections (`#clients`, `#testimonials`, `#portfolio`, `#team`) | Completed | Hidden on homepage; `portfolio-details.html` marked WIP | Milestone 1 |
| M1-09 | Create `robots.txt` and `sitemap.xml` for `https://synesis-ce.com/` | Completed | SEO foundation ready | Milestone 1 |
| M1-10 | QA validation (brand grep, broken links, responsive layout, console errors) | Completed | 0 broken local links/assets; 0 `Dewi`/Lorem leftovers; only intentional interim `info@regen-mep.com` & LinkedIn remain | Milestone 1 |

---

## 2. WIP Items (Awaiting Business Input or Milestone 2 Integration)

| Item | Status | Reason / Missing Information | Required Action / Dependency | Recommended Milestone |
| :--- | :--- | :--- | :--- | :--- |
| **Custom Synesis CE Logo & Favicon** | WIP | Final SVG/PNG logo, `favicon.png`, and `apple-touch-icon.png` not yet in repo | Supply Synesis CE brand logo & favicon files; replace `assets/img/logo.png` & `favicon.png` | Milestone 2 |
| **Brand Color Palette** | WIP | Template uses `#ff4a17` accent & `#273d4e` heading; Synesis CE brand colors unconfirmed | Confirm or update CSS custom properties in `assets/css/main.css` | Milestone 2 |
| **Confirmed Synesis CE Email & LinkedIn** | WIP | `regen-mep.com` uses `info@regen-mep.com` and `regen-mepconsultants` LinkedIn | Confirm `info@synesis-ce.com` mailbox readiness and new LinkedIn URL | Milestone 2 |
| **Contact & Newsletter Form Backend** | WIP | `assets/vendor/php-email-form/php-email-form.php` is missing (pro-only template file) | Implement SMTP (PHPMailer) or serverless form endpoint (e.g., Formspree/Web3Forms) | Milestone 2 |
| **Corporate / Engineering Photography** | WIP | Template stock images (`hero-bg.jpg`, `about.jpg`, `services-*.jpg`, `working-*.jpg`) are generic | Supply real Synesis CE / MEP engineering visuals and compressed WebP assets | Milestone 2 |
| **Portfolio / Case Studies (`#portfolio` & `portfolio-details.html`)** | WIP | No project case studies exist on `regen-mep.com` | Collect 3–12 project summaries, sectors, and photos; unhide `#portfolio` | Milestone 2 |
| **Clients & Testimonials (`#clients`, `#testimonials`)** | WIP | No client logos or testimonials exist on `regen-mep.com` | Collect approved client logos & quotes; unhide sections | Milestone 2 |
| **Individual Team Profiles (`#team`)** | WIP | `regen-mep.com` only has a collective *"The Humans"* paragraph | Collect leadership/team names, roles, and headshots; unhide `#team` | Milestone 2 |
| **Final Legal Copy (`privacy-policy.html`, `terms-and-conditions.html`)** | WIP | `regen-mep.com` had unmodified Wix placeholder instructions | Draft and approve Synesis CE Privacy Policy & Terms and Conditions | Milestone 2 |
| **Certifications & Accreditations** | WIP | No named accreditations (e.g., CIBSE, ASHRAE, ISO) on `regen-mep.com` | Confirm applicable certifications to feature on `about.html` / `#about` | Milestone 2 |

---

## 3. Deferred & Blocked Items

| Item | Status | Reason | Recommended Milestone |
| :--- | :--- | :--- | :--- |
| **301 Cross-Domain Redirects (`regen-mep.com` → `synesis-ce.com`)** | Deferred | Requires production DNS & hosting access for both domains | Milestone 3 (Launch) |
| **Production DNS, SSL & Hosting Setup** | Deferred | Outside Milestone 1 MVP scope | Milestone 3 (Launch) |
| **Corporate Hero Video Integration** | Deferred | Requires approved Synesis CE brand video (replacing Wix `MEP Video.mp4`) | Milestone 2 |
| **CMS / Dynamic Content Backend** | Deferred | Static HTML/CSS/JS template is sufficient for MVP | Future Milestone |
