# O2JOY Global — overseas-only product site

Static single-page website for **O2JOY Global** (SAEBO ENERGY Co., Ltd., Daejeon, Republic of Korea):
O2JOY CHAMELEON (1.3 ATA wellness oxygen capsule), OXYPET (animal oxygen rest chamber) and
BogleBogle O2BOT (self-service oxygen bar).

- Live (temporary GitHub Pages): https://a01041425098-droid.github.io/o2joyglobal-site/
- Planned custom domain: https://o2joyglobal.com/ (CNAME is NOT set in this repo yet)
- Languages: English (default) · 日本語 · Español — instant switcher, `?lang=ja` / `?lang=es` deep links
- Zero public prices: every product shows "Price on request" (価格は別途お問い合わせ / Precio bajo consulta)
- Inquiry-only: Inquiry List drawer + mailto quote request builder to a01041425098@gmail.com (no checkout)
- No Korean text in the visible site; no third-party product photos; no customer/supplier names
- SEO/AI-search: canonical, hreflang en/ja/es/x-default, OpenGraph, JSON-LD (Organization, WebSite,
  Product without price/offers, FAQPage), `robots.txt`, `sitemap.xml`, `llms.txt`

## Files

- `index.html` — the whole site (CSS + JS inline; fonts embedded as base64 subsets; no network fonts)
- `assets/img/` — our own product photos, retouched where a Korean decal was present; logo, favicon, `og-image.jpg`
- `assets/spec-sheets/` — English spec sheets, price-stripped (`*-noprice.pdf`):
  - `SAEBO-O2JOY-SpecSheet-EN-noprice.pdf`
  - `SAEBO-OXYPET-SpecSheet-EN-noprice.pdf`
  - `SAEBO-O2BOT-Oxygen-Bar-SpecSheet-EN-noprice.pdf`
- `robots.txt`, `sitemap.xml`, `llms.txt`, `.nojekyll`
- `404.html` — friendly fallback to the home page

The original priced spec sheets and the Korean product guide are NOT included in this repository.

## Deployment

GitHub Pages, branch `main`, folder `/ (root)`. No CNAME.

When `o2joyglobal.com` is purchased, the DNS checklist is in the handoff report and in
`docs/DNS-o2joyglobal.md` (not published in `site/`).

## Source workspace

Generated from `work/o2joyglobal-live/` (`template.html`, `i18n_*.json`, `src/prep_assets.py`,
`src/build_pdfs.py`, `build.py`). Rebuild with:

```
python3 src/prep_assets.py
LD_LIBRARY_PATH=/workspace/.libs/usr/lib/x86_64-linux-gnu:/workspace/.cache/deps/usr/lib/x86_64-linux-gnu python3 src/build_pdfs.py
python3 build.py
```
