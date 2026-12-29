# SoloToolkit FreeHub — 3-Minute GitHub Pages Deployment Guide

A zero-dependency static HTML hub offering two free offline utilities (`pdf2md/`, `taxquote/`).
*(Note: This package contains deployment files only — no external deployment has been executed.)*

## Included Files
- `index.html`: Integrated landing hub (tool cards + single/bundle pricing overview)
- `pdf2md/index.html`: Free local text-PDF / TXT / MD → Markdown converter
- `taxquote/index.html`: Simple VAT 10% (exclusive/inclusive) & 3.3% withholding calculator
- `robots.txt` & `sitemap.xml`: SEO crawl files (replace `YOUR-GITHUB-USER` placeholder)
- `README.md`: This deployment guide

## 3-Minute Setup on GitHub Pages
1. Create a new **Public** GitHub repository named `solotoolkit`.
2. Upload the contents of this ZIP keeping the folder structure (`index.html`, `pdf2md/`, `taxquote/`, `robots.txt`, `sitemap.xml`, `README.md`).
3. Replace `YOUR-GITHUB-USER` in `robots.txt` and `sitemap.xml` with your GitHub username.
4. Replace `https://YOUR-GUMROAD-URL` in `index.html`, `pdf2md/index.html`, and `taxquote/index.html` with your real checkout URL once approved.
5. Open **Settings → Pages**, set Source to **Deploy from a branch** → **`main` / `/ (root)`**, and click **Save**.
6. Wait 1–2 minutes and verify `https://YOUR-GITHUB-USER.github.io/solotoolkit/` opens with 0 console/network errors.

## Honest Scope Notes
- `pdf2md/`: Local **text-based PDF + TXT / MD only** (no OCR for scanned PDFs, no encrypted PDFs, 20 MB cap).
- `taxquote/`: Quick calculation helper only (**not tax or legal advice; no contract features**).
