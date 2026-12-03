# Entity Home — site build (PREP ONLY)

**Status:** Built locally. NOT published. No sign-ins, no live changes anywhere.

**Target address (when published):** https://salehin-shahed.github.io/ (GitHub Pages, public repo `salehin-shahed.github.io` — see report §5c for the 3 publish steps).

## Files

- `index.html` — Home. JSON-LD block 5b (Person only) in `<head>`. 2-sentence bio (35 words).
- `about/index.html` — About. JSON-LD block 5a (ProfilePage + Person) in `<head>`. Canonical portrait shown. 50-word bio + 150-word About.
- `work/index.html` — What he builds + 5 selected projects (Interno, Sproot, Huzzle, Certrev, Oculas — factual lines only) + links to Behance / Fiverr / Upwork / FlowCraft Agency.
- `services/index.html` — Figma to Webflow, Webflow CMS, eCommerce, Speed Optimization, Bug Fixes. Rate: $25/hour.
- `contact/index.html` — Email: salehin7100@gmail.com (mailto link). No form (static site).
- `images/salehin-shahed.jpg` — canonical portrait, confirmed by the owner 2026-12-02 (1254×1254, 205 KB). Same photo for all 14 profiles.
- `css/style.css` — dark professional style, FlowCraft dark/bold look. No frameworks, no JS.
- `sitemap.xml` — all 5 pages, lastmod 2026-12-02.
- `robots.txt` — Allow all + Sitemap line.

## Owner decisions applied (2026-12-02)

- Canonical photo: the portrait he sent (this exact file).
- Contact email: personal salehin7100@gmail.com (already public on GitHub).
- DevsWizard role: OMITTED everywhere (no verified role/dates).
- "Certified": OMITTED from all new bios and pages (no public proof links).
- Truelancer: update text prepared, NOT deleted.
- YouTube @salehinshahed: stays in `sameAs`, old videos untouched.
- Rate: $25/hour (Services page + 150-word About only, never in short bios).

## Before publishing (owner / publish step)

1. Create the public GitHub repo `salehin-shahed.github.io` and push these files (report §5c step 1).
2. Update `dateModified` in the About-page JSON-LD to the real publish date.
3. Run the free verification checklist (report §6): Search Console URL-prefix property → HTML-file verification → submit sitemap → Rich Results Test on /about/ → URL Inspection for home + About.
4. Link the live Entity Home from the profiles (GitHub website field, About.me, LinkedIn, Behance, etc.).

## Verification

Run `python3 ~/workspace/webflow_portfolio/entity-seo/site/verify.py` (see `verify.py` in the site folder) — checks JSON-LD validity, exact word counts (50 / 150 / 35), internal links, and the forbidden-content scan.
