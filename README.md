# L Edition — brand portfolio page

A single-page portfolio for **L Edition**, a Malaysian plain-tee brand. It presents the
brand, the storefront as a desktop-and-mobile build, the twelve-style range, how ordering
works, and the contact address.

Live: https://akiburrahman524-cyber.github.io/l-edition-portfolio/ (see Pages settings below)

## What is on the page

1. Capability strip — retail from 1 piece, wholesale from 10, print & embroidery, barcode order tracking.
2. Hero — logo, tagline "Minimal. Premium. Timeless.", one paragraph naming the offer.
3. Showcase — a desktop browser frame and a phone frame showing the storefront design.
4. Range — all twelve styles with fabric, weight, size range and colour count.
5. Ordering — retail, wholesale and customisation, plus delivery and payment facts.
6. Contact — `info@l-edition.com`.

## Files

```
index.html                    the published page, fully self-contained (fonts, logo and photos inlined)
source.html                   the readable markup
styles.css                    all page styles
build.py                      inlines the CSS, fonts and photos into index.html
p01.jpg … p12.jpg             the twelve product photos, from the L Edition catalogue
logo-mark.png, logo-lockup.png   the brand mark and the full lockup
cormorant.woff2, inter.woff2  the two typefaces
```

## Build

No dependencies beyond Python 3.

```bash
python3 build.py
```

That reads `source.html`, inlines `styles.css`, the two woff2 fonts and every photo, and writes
`index.html`. Edit `source.html` or `styles.css` and re-run it. Do not edit `index.html` by hand,
it is generated.

To preview without building, open `source.html` in a browser — it links the stylesheet and the
photos directly.

## Publishing

The page is plain static HTML, so any static host works. For GitHub Pages:

Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
The site is then served at `https://<account>.github.io/l-edition-portfolio/`.

## Design notes

- White ground, black type, hairline rules, one serif (Cormorant Garamond) for display and
  Inter for interface text. No colour is used except the product photography.
- The device frames are CSS-drawn browser and phone shells. The storefront inside them is a
  design preview, not a screenshot of a live shop — the page says so in small type.
- Responsive: the desktop frame scales with the viewport, the phone frame moves below the
  captions under 820px, and the range grid drops from three columns to two under 620px.

## Facts

Product facts — twelve styles, fabric, GSM, size ranges, colour counts and the 60/40 Ash blend —
come from the L Edition product catalogue. Ordering terms — retail from one piece, wholesale
minimum ten at one flat rate from ten to a thousand, print and embroidery, accounts and barcode
tracking — are the brand's own. No prices appear on the page.
