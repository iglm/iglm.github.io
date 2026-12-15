**Language / Idioma:** [Español](README.md) · **English**

# iglm.github.io — bridge page for Lucas Mateo Tabares Franco

This repository publishes https://iglm.github.io/ , the GitHub bridge page of **Lucas Mateo Tabares Franco**, agronomist and author.

## Purpose

The official site is **https://lucasmateo.cloud** — the complete catalogue of free books with Zenodo DOIs, software projects and contact channels live there. This GitHub Pages site does not compete with it: its home page (Spanish) and `en/` version (English) declare `lucasmateo.cloud` as canonical, link prominently to it, and carry structured data (`Person` with `sameAs`) so search engines consolidate identity on the official site.

App legal pages (privacy and terms) and project pages hosted on this domain remain at their usual paths and must not be removed while apps reference them.

## Structure

- `index.html` — Spanish bridge home page.
- `en/index.html` — English bridge home page.
- `404.html` — bilingual fallback pointing to the official site.
- `robots.txt` / `sitemap.xml` — crawler guidance with `hreflang` alternates.
- Project and legal folders (`finca-cafetera/`, `privacidad/`, `terminos/`, among others) — preserved as-is.

## Maintenance

Update the headline figures with their cut-off date, keep both language versions in sync, and verify the canonical and `hreflang` tags after every change. Author name always in full: **Lucas Mateo Tabares Franco**.
