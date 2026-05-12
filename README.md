# Test site — CHAIKA homepage clone

Static replica of [chaika.org](https://chaika.org/) homepage used as a sandbox for
ticket-operator UI work.

## What's inside
- [`index.html`](./index.html) — markup mirroring the live homepage: header (logo + nav
  + search + lang switch), two hero blocks (Bi-2 and Urgant Live tours), Urgant Live
  events row, Bi-2 tour events row (with the **BI-2 Dresden** card featured), and the
  full footer.
- [`styles.css`](./styles.css) — hand-written CSS reusing chaika.org's brand tokens
  verbatim (`--color-accent: #106bff`, `--color-deep-blue: #08146b`,
  `--font-sans: "Outfit", …` etc.).

## How to view
Open `index.html` in a browser, or serve the folder, for example:

```powershell
npx serve apps/test-site
```

Fonts (Outfit) are loaded from Google Fonts; logo / hero / payment-method icons
are loaded from `chaika.org/app/uploads/...` so an internet connection is needed.

## Featured event
The card for [Bi-2 – Dresden, Alten Schlachthof](https://chaika.org/event/bi2-dresden/)
(24 Feb 2027) is rendered first in the Bi-2 tour grid with a "Featured" badge.
