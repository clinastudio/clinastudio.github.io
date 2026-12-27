# Clina Studio — Unified Store & Showroom

`https://clinastudio.github.io/` — one static landing page that gathers every Clina Studio product, the two free Korean audio players and the Behance portfolio.

- **Stack:** plain HTML + one CSS file, no JavaScript, no fonts, ads or trackers loaded from other servers.
- **Palette:** warm cream `#FAF4E9`, espresso brown, terracotta `#C46D43` / `#A8532C`, sage green `#6B8660`; automatic dark mode via `prefers-color-scheme`.
- **Layout:** mobile-first, checked at 390 px and 1280 px (plus 320 px / 768 px / 1440 px).

## Files

| Path | Contents |
|---|---|
| `index.html` | The whole page: hero, Featured New Releases, Illustrated Korean eBooks, Books & Printables, Sticker Packs, Free Korean Audio, footer, JSON-LD |
| `styles.css` | Theme tokens (light + dark), layout, cards, buttons |
| `assets/*.webp` | Product covers (identical to the live Gumroad covers) — 16:9, 20–65 KB each |
| `assets/og-cover.jpg` | 1200×630 Open Graph / social preview |
| `favicon.svg` · `favicon-32.png` · `apple-touch-icon.png` · `icon-192.png` · `icon-512.png` | Clina Studio blossom mark |
| `manifest.webmanifest` | Add-to-home-screen metadata |
| `robots.txt` · `sitemap.xml` | Search engine basics |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## Links on the page (verified 2026-12-27)

- Gumroad store: `https://khrispy38.gumroad.com` — 13 live products (2 EPUB eBooks $6.99, 5 printable PDFs $5.99, 4 sticker packs $3.99, Mochi Cat Four Seasons Mega Bundle $7.99, Mochi Cat Four Seasons Stationery & Envelope Set $5.99).
- Amazon (live only): Kindle `B0HXK4XVKP` $4.99, Kindle `B0HTXN8DMZ` $4.99, Paperback `B0HXKKS4K8` $9.99, Paperback `B0HXXJV9WG` $9.99, Paperback `B0HXKCJXP5` $11.99.
- Free audio players: `https://clinastudio.github.io/korean-travel-audio/`, `https://clinastudio.github.io/kculture-korean-audio/`.
- Behance: `https://www.behance.net/hyerinkim11`.

When a product is added or a price changes on Gumroad/Amazon, edit the matching card in `index.html` (title, price, link) and push to `main` — GitHub Pages redeploys automatically.
