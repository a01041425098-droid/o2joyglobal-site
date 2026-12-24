# O2JOY Global — 1.3 ATA wellness capsules (overseas site)

Static single-page site for **O2JOY Global** (SAEBO ENERGY Co., Ltd., Daejeon, Republic of Korea):
O2JOY CHAMELEON, O2JOY I-OXY / Pre-OXY, OXYPET and the O2BOT (SB-OB-03S) self-service oxygen bar.

- Live (temporary GitHub Pages): https://a01041425098-droid.github.io/o2joyglobal-site/
- Planned custom domain: https://o2joyglobal.com/ (no CNAME in this repository yet)
- Languages: English (default) · 日本語 · Español — instant switcher, `?lang=ja` / `?lang=es` deep links
- Zero public prices: every product shows "Price on request" (価格は別途お問い合わせ / Precio bajo consulta)
- Inquiry-only: Inquiry List drawer (models + quantities) → RFQ text → `mailto:a01041425098@gmail.com`. No checkout, no account.
- Price-free English spec sheets: `assets/spec-sheets/*-noprice.pdf` (3 files) linked from each product card and the footer
- SEO / AI search: canonical, hreflang en/ja/es/x-default, OpenGraph, JSON-LD (Organization, WebSite, Product ×4
  with no offers/price fields), `robots.txt`, `sitemap.xml`, `llms.txt`
- Only held approvals are stated, each against its own model: KC / RRA EMC registration R-R-S9Z-O2JOY (O2JOY series — CHAMELEON, I-OXY / Pre-OXY, OXYPET; issued 2026-12-11; test report OT-26N-RER-068) and KTL EMC test report 18-004597-01-1 (O2BOT, SB-OB-03S; PASS; issued 2018-03-12). The `#certifications` section shows both as text badges and rows; no scanned certificates are uploaded
- `/ja/` and `/es/` are static pre-rendered pages built from `index.html` + its inline `I18N` dictionaries (`work-geo-fix-2026-12-23/build_o2joy_langs2.py`); update all three dictionaries when adding text

## Files

- `index.html` — the whole site (CSS + JS inline; Pretendard subsets in `assets/fonts`, no network fonts)
- `assets/img/` — our own product photos, O2JOY/SE marks, `og-image.jpg`, favicons
- `assets/spec-sheets/` — price-stripped English spec sheets (O2JOY, OXYPET, O2BOT)
- `robots.txt`, `sitemap.xml`, `llms.txt`, `.nojekyll`, `404.html`
- `docs/DNS-o2joyglobal.md` — DNS checklist for the future custom domain

## Deployment

GitHub Pages, branch `main`, folder `/ (root)`. No CNAME.

## Source workspace

Built from `/workspace/work/o2joyglobal-luxury/`:

```
python3 src/make_i18n.py        # preview dictionaries + merged-feature keys -> i18n_{en,ja,es}.json
python3 src/make_template.py    # approved preview design -> template.html (+ drawer, spec links, SEO slots)
python3 src/make_images.py      # favicons + og-image.jpg
python3 build.py                # template + JSON-LD + i18n + app.js -> work/o2joyglobal-live/site
```
