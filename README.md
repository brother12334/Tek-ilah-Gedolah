# Brand assets — Teki'ah Gedolah

## Logo

`logo-wordmark.svg` is the wordmark, vectorised straight from
`tequila-robbon (1).pdf` (the neck-ribbon artwork) — outlined paths, no
embedded raster, ~29KB. Every fill is `currentColor`.

It is applied via CSS mask (`.logo` in `styles.css`), which is what lets one
file be bone in the header, gold on the hero ribbon, and ink anywhere on a
light background. Aspect ratio is locked by `--logo-ratio: 229 / 17.8`; set a
width on the container and the height follows.

Where it appears: header, footer, age gate, and rotated 90° down the left edge
of the hero as a nod to the printed neck ribbon (`.hero__ribbon`).

The site's display face is **Cinzel**, chosen to sit close to the logo's flared
small-caps. If you know the actual typeface used in the artwork, swap
`--f-display` in `styles.css` and the whole site follows.

`favicon.svg` is a placeholder TG monogram — replace when you have a real mark.

## Image slots

Drop your photos in this folder using these exact filenames and the site picks
them up with no code changes. Every `<img>` in `index.html` also carries a
`data-slot="…"` attribute matching the name below, so they're easy to find.

| Filename | Where it appears | Best format |
|---|---|---|
| `gedolah-hero.png` | Hero slide 1 — bottle straight on | Bottle cut out, transparent PNG, ~1200px tall |
| `gedolah-hero-honey.png` | Hero slide 2 — bottle with honey/pomegranate styling | transparent PNG |
| `gedolah-hero-gift.png` | Hero slide 3 — gift box / holiday styling | transparent PNG |
| `still-bottle.png` | Big tilted bottle, Our Story section | transparent PNG |
| `still-pomegranate.png` | Pomegranate, lower left of Our Story | transparent PNG |
| `still-honey.png` | Honey jar / dipper, lower right of Our Story | transparent PNG |
| `table-wide.jpg` | Full-width band — the Rosh Hashanah table | wide photo, 2400×1200 |
| `gedolah-front.png` | The Bottle panel 1 — The Nose | transparent PNG |
| `gedolah-label.png` | The Bottle panel 2 — The Palate (label detail) | transparent PNG |
| `gedolah-pour.png` | The Bottle panel 3 — The Finish (pour/glass) | transparent PNG |
| `gedolah-box.png` | The Bottle panel 4 — The Gift Box | transparent PNG |
| `map.jpg` | Where to Buy | map screenshot, 1400×1000 |

Transparent PNGs matter most for the bottle shots — the layout puts a gold glow
behind them, which a white rectangle would ruin. Until a file exists, that slot
renders as a dashed placeholder block rather than a broken-image icon.

To use a live map instead of `map.jpg`, replace the `<img>` inside
`.locator__map` with a Google Maps `<iframe>` and delete `.locator__pin`.

## Before this goes live

- **Kosher badge** (`.badges`, in `index.html`) currently says "Certification
  mark to be added" — replace with the real hechsher/agency mark only once the
  product actually holds it.
- Batch number, bottle count (5,787), ABV, price and phone numbers are
  placeholders. Search `5787` and `$118` to find them.
- Hebrew text used: `שנה טובה ומתוקה` (a good and sweet year) in the marquee and
  footer, and the letter `ג` as the brand divider. Have a native reader confirm
  before printing any of it on packaging.
