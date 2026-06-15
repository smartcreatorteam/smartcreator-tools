# CHANGELOG — SmartCreator Tools audit & implementation

A full marketing / SEO / technical / trust / GDPR / deployment pass. All changes were
**applied directly** to the source. Visual style and existing functionality were preserved
(no JavaScript logic was modified — only copy, metadata, markup and new files were added).

## Marketing & conversion
- **Hero rewritten** (benefit-led): new headline "The creator toolkit that never uploads your
  files", audience-aware sub-copy (YouTubers, podcasters, social media managers), two CTAs
  ("Browse the tools", "Why browser-based?") and a guarantee row (No uploads · No account ·
  Runs locally · Private by design · Free).
- **New homepage sections** added in the existing visual style:
  - **Why browser-based?** — privacy-first, no-upload/no-wait, no-account value cards.
  - **What you get** — benefits band ($0, 0 uploads, 8 tools, no ads).
  - **A creator's workflow, end to end** — 5-step flow that internally links every tool.
  - **Built so you don't have to trust us** — trust section (open in browser, no tracking, no lock-in).
  - **FAQ** — 6 expandable questions (also emitted as FAQ structured data).
- **Persuasive microcopy** ("No uploads · No account · Runs locally · Private by design") added
  under the intro on every tool page.
- **Tool intro copy** kept benefit-first; "SOLVES →" framing retained on the homepage cards.

## SEO
- **Unique title + meta description** for every page, optimized around the target keywords
  (background remover, teleprompter, qr code generator, video splitter, audio tools, creator
  tools, browser-based tools).
- **Canonical URLs** on every page (deduplicated where older canonicals existed).
- **Open Graph + Twitter card** on every page, with a generated **1200×630 og-image.png**.
- **Structured data (schema.org / JSON-LD):**
  - Home: `WebSite`, `Organization`, `ItemList` (all 8 tools), `FAQPage`.
  - Each tool: `WebApplication` (free `Offer`, `isAccessibleForFree`) + `BreadcrumbList`.
- **Heading hierarchy** tightened (single `h1` per page; section `h2`/`h3`).
- **Internal linking**: homepage workflow + FAQ link out to tools and legal pages; footer nav
  on every page links Privacy / Terms / All tools.
- **Semantic markup**: `<article>` for legal pages, `<nav>` for footer links, `<details>` FAQ.
- Generated **sitemap.xml** and **robots.txt** (robots references the sitemap).

## Technical
- **Favicon** (`favicon.svg` + `favicon-32.png`), **apple-touch-icon**, and **PWA icons**
  (192/512) added.
- **Web app manifest** (`site.webmanifest`) with name, icons, theme/background colour.
- **`theme-color` + `color-scheme: dark`** meta on every page.
- **`preconnect`** to `fonts.googleapis.com` / `fonts.gstatic.com` to speed up the web-font load.
- **Accessibility**: a "Skip to content" link and `id="main"` landmark on every page; ARIA
  labels on nav and the guarantee row; OG image dimensions declared.
- Icons/manifest referenced with **root-absolute paths** (`/favicon.svg`, …) which resolve
  correctly on the apex custom domain.
- No JS changed → **functionality preserved**; tools still run single-thread ffmpeg.wasm,
  WORKERFS, MediaPipe, Canvas, etc.

## Trust & privacy messaging
- Privacy-first positioning made explicit across hero, "Why", trust section and FAQ.
- Footer reworded toward "all processing on your own device, locally".

## Legal / GDPR / EU-UK-US compliance
- **Privacy Policy** (`privacy.html`) and **Terms of Service** (`terms.html`) created in the
  site's visual style, written for GDPR, UK GDPR and US readers. Assumptions baked in: no
  accounts, no server-side storage, browser-only processing, no uploads.
- **Cookie banner documented as unnecessary**: the site sets no first-party cookies and uses
  no analytics/trackers, so there is nothing requiring ePrivacy/GDPR consent. The policy
  honestly discloses the third-party resources the browser loads (Google Fonts, jsDelivr/cdnjs
  CDNs, and the optional Buy Me a Coffee widget) and that they may receive your IP.
- Footer links to Privacy and Terms added site-wide; both pages added to the sitemap.

> **Contact placeholders**: `privacy@smartcreator.tools` and `hello@smartcreator.tools` are
> placeholders — set real addresses before publishing.

## GitHub Pages readiness
- `.nojekyll`, `CNAME` (smartcreator.tools), `robots.txt`, `sitemap.xml`, `site.webmanifest`
  and icons all live at the repo root.
- All internal links verified; relative tool links and root-absolute asset links both work on
  the apex domain.

## Recommended next steps (optional, for stricter "zero-consent")
1. **Self-host the web fonts** (replace the `@import` in `shared.css` with local `@font-face`
   files) to remove the per-request connection to Google Fonts.
2. **Load the Buy Me a Coffee widget on click** instead of on page load, so no third-party
   code (or cookies) loads until the visitor opts in. The plain footer "Buy me a coffee" link
   already provides the same function without third-party JavaScript.
3. Optionally self-host the ffmpeg core and MediaPipe model in `/vendor/` for fully
   dependency-free, offline operation (the `CORE_BASE` switch is already documented in source).

## Update — detailed Background Remover restored (HQ as primary)
- The Smart Background Remover's **detailed engine was restored**: the high-quality
  **RMBG-1.4** model (via Transformers.js) is now the **primary** action, alongside automatic
  guided-filter edge refinement, decontamination (despill), and a **manual restore/erase brush**.
  The fast MediaPipe (people-only) mode is kept as a secondary one-click option.
- Reason: the MediaPipe-only build worked well only on selfies/people; RMBG-1.4 handles any
  subject (people, products, pets, objects) with much cleaner edges.
- The restored tool was fully translated to English and re-fitted with the new SEO head,
  skip-link, guarantee microcopy, footer legal nav, and the Buy Me a Coffee button + widget.
- Privacy Policy updated: HQ mode downloads the RMBG-1.4 weights from the Hugging Face Hub
  (huggingface.co) on first use (cached afterwards); disclosed as a third-party resource.
