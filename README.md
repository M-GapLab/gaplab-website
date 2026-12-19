# gaplab-website

Public website for GapLab — Software & Innovation Lab. *Build what you need. Share what works.*

Plain static HTML and CSS in English (`/`) and Arabic (`/ar/`, right-to-left). No build step, no framework, no tracking. Hosted on GitHub Pages from the root of `main`.

## Structure

- `index.html`, `about.html`, `contact.html`, `privacy.html` — English pages
- `ar/` — the same pages in Arabic (`lang="ar" dir="rtl"`)
- `404.html` — bilingual not-found page
- `assets/site.css` — all styles (logical properties, so one stylesheet serves both directions)
- `assets/favicon.svg`, `robots.txt`, `sitemap.xml`

Internal links are relative. When an English page changes, update its Arabic counterpart too.

## Custom domain later

Only the absolute URLs need changing: `canonical`, `hreflang` and `og:url` tags in each page, `robots.txt` and `sitemap.xml`. Replace `https://m-gaplab.github.io/gaplab-website/` with the new address, then add the domain in the repository's Pages settings.

## Run locally

```
python -m http.server 8000
```

Then open http://localhost:8000/.
