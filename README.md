# Zarkaari

A luxury Indian wedding wear e-commerce website concept: lehengas, sarees, sherwanis, anarkalis and jewellery.

## Highlights
- Rotatable circular wheel on the home page, with the background colour changing to match each piece
- 84 products (12 in each of the 7 segments) with filters, product pages, bag, checkout, boutiques and a journal
- Wedding planner with a wedding-date countdown and dated checklist, made-to-measure sizing and a wedding-date check
- Currency switcher (INR, USD, GBP, AED), size guide, buy or rent for 3 days, fabric swatch request, and reviews with photos
- Family shortlist with votes, trousseau builder with 8% set saving, gift cards, order tracking and video consultations
- WhatsApp stylist button (add your business number to the link in `index.html`)
- Real product photos for 22 pieces; the rest use hand-drawn SVG garments

## Live demo
Open `index.html` in any browser, or publish with GitHub Pages (Settings, Pages, deploy from branch `main`, folder `/ (root)`). The site then lives at `https://het2026.github.io/zarkaari-clothing-website-project/`.

## Files
- `index.html`: the standalone website, a single file that runs in any browser with no build step
- `Main.dc.html`: the original Claude Design source (markup, styles and logic)
- `Garment.dc.html`: SVG garment and jewellery drawings
- `canvas.json`: Design canvas layout
- `img/`: product photos (loaded by `index.html`, and embedded in `Main.dc.html`)

Designed as a Claude Design artifact (`.dc.html` format) and exported to a standalone `index.html` with a small template runtime.
