# o2joyglobal.com — Cafe24 DNS checklist (after the domain is purchased)

Status as of 2026-12-22: **domain not purchased yet; no CNAME in this repository.**
Temporary live URL: https://a01041425098-droid.github.io/o2joyglobal-site/ (HTTP 200, HTTPS)

## 1. DNS records — Cafe24 hosting center

Path: `hosting.cafe24.com` 로그인 → **나의 서비스 관리 > 도메인 관리 > DNS 관리 > o2joyglobal.com**
(Leave the domain's nameservers on Cafe24. Do **not** press the shopping-mall "연결" button — this site is not a Cafe24 shop.)

| Type | Host | Value |
|---|---|---|
| A | `@` (root / blank) | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `a01041425098-droid.github.io` |

- Delete or replace any existing Cafe24 parking A/CNAME records for the domain.
- Propagation: 30 minutes – 1 hour (up to 48 hours).
- Optional (Google Search Console): after GSC gives a verification token, add
  `TXT @ google-site-verification=<token>` (or use the HTML meta tag route).

## 2. GitHub Pages — custom domain & HTTPS

1. GitHub → `a01041425098-droid/o2joyglobal-site` → Settings → Pages → Custom domain:
   enter `o2joyglobal.com` → **Save** (this also creates the `CNAME` file in the repo;
   alternatively commit a `CNAME` file containing `o2joyglobal.com` on `main`).
2. Wait for the DNS check to turn green ("DNS check successful").
3. Tick **Enforce HTTPS** → Save. GitHub issues a Let's Encrypt certificate for
   `o2joyglobal.com` and `www.o2joyglobal.com` (usually within minutes to an hour).
4. Verify:
   - `https://o2joyglobal.com/` → HTTP 200
   - `https://www.o2joyglobal.com/` → 301 to `https://o2joyglobal.com/`
   - `http://o2joyglobal.com/` → 301 to `https://`
   - `/robots.txt`, `/sitemap.xml`, `/llms.txt`, `/assets/img/og-image.jpg`, spec PDFs → 200

## 3. Google Search Console (a01041425098@gmail.com)

- Add property `o2joyglobal.com` (domain property, DNS TXT) or `https://o2joyglobal.com/`
  (URL prefix; add the HTML meta tag token to `index.html` in the repo).
- Verify ownership → Sitemaps → submit `https://o2joyglobal.com/sitemap.xml`
  (contains `/`, `/?lang=ja`, `/?lang=es`).
- Optional: URL Inspection → Request indexing for `https://o2joyglobal.com/`.

## 4. Notes

- `canonical`, `hreflang` (en / ja / es / x-default), `sitemap.xml`, `robots.txt`, `llms.txt`
  and OpenGraph URLs already point to `https://o2joyglobal.com/`.
- No prices are published anywhere on the site; all products read "Price on request".
- Do not connect this domain to `o2joy.co.kr`, `sbenergy.co.kr`, `gasking.com`, `atmovex.co.kr`
  or `scopvex.com` — this is a separate overseas-only site.
