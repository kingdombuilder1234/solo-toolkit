# SoloToolkit FreeHub — Static Site on GitHub Pages

A zero-dependency static HTML hub offering two free offline utilities (`pdf2md/`, `taxquote/`), plus two one-time Gumroad editions.

- Live site: https://kingdombuilder1234.github.io/solo-toolkit/
- Repository: https://github.com/kingdombuilder1234/solo-toolkit (`main` branch, GitHub Pages from `/` root)

## Included Files
- `index.html`: Landing hub (tool cards, pricing overview, visible FAQ + `FAQPage` JSON-LD, `Zero Uploads` trust badge)
- `pdf2md/index.html`: Free local text-PDF / TXT / MD → Markdown converter
- `taxquote/index.html`: Free VAT 10% (exclusive/inclusive) & 3.3% withholding calculator
- `assets/privacy-badge.png`: "Zero Uploads · 100% Local Browser" trust badge shown on the hub (800×400)
- `assets/og-banner.png`: Open Graph / Twitter share image for all pages (1200×675)
- `robots.txt` & `sitemap.xml`: SEO crawl files (already point to `kingdombuilder1234.github.io/solo-toolkit/`)
- `README.md`: This guide

## Deployment Status (Done)
1. Public GitHub repository `kingdombuilder1234/solo-toolkit` created.
2. Site files uploaded with folder structure (`index.html`, `pdf2md/`, `taxquote/`, `assets/`, `robots.txt`, `sitemap.xml`).
3. `robots.txt` and `sitemap.xml` point to `https://kingdombuilder1234.github.io/solo-toolkit/`.
4. Live Gumroad checkout URLs connected in `index.html`, `pdf2md/index.html`, and `taxquote/index.html`:
   - https://ssenlc.gumroad.com/l/localprompt-pdf-md-vault
   - https://ssenlc.gumroad.com/l/quote-margin-calculator
   - https://ssenlc.gumroad.com/l/solo-builder-bundle
5. **Settings → Pages** set to **Deploy from a branch** → **`main` / `/ (root)`**.
6. Verify https://kingdombuilder1234.github.io/solo-toolkit/ opens with 0 console/network errors.

## SEO & Sharing Notes
- Each page has its own `<title>`, meta description, canonical URL, Open Graph tags (`og:image` → `assets/og-banner.png`), Twitter `summary_large_image` card, and `FAQPage` JSON-LD.
- After changing the share banner, update the `og:image` URL version if a platform shows a cached preview.

## Honest Scope Notes
- `pdf2md/`: Local **text-based PDF + TXT / MD only** (no OCR for scanned PDFs, no encrypted PDFs, 20 MB cap).
- `taxquote/`: Quick calculation helper only (**not tax or legal advice; no contract features**).
