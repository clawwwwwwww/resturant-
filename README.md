# Olive & Ember — restaurant website (demo)

A single-file, mobile-first website for a fictional wood-fired restaurant.
Built as an Upwork **portfolio demo** — "Project 2" of the website-building niche.
Dark, elegant theme with a serif display font, so it reads "premium hospitality."

## Preview it (no install, no build)

```sh
open "index.html"
```

Uses Tailwind via CDN — nothing to install. Narrow the window to see the mobile
layout, hamburger menu, and the sticky "Reserve a Table" bar.

## What's inside

- Sticky header + "Reserve a Table" CTA
- Full-bleed hero with serif headline
- About / story · seasonal **menu with prices** (4 categories)
- Gallery grid · "Visit" with hours + an embedded Google map
- **Reservation form** (date, time, party size, name, phone) with a success state
- Footer with social links + sticky mobile reserve bar

## Make it yours (5-minute edits)

- **Name / phone / address:** find-and-replace `Olive & Ember`, `(800) 555-0148`, `14 Harbour Street, Springfield`.
- **Menu:** edit the items/prices in the `#menu` section.
- **Map:** change the `q=Springfield` in the map `<iframe>` to the real address.
- **Real photos:** the hero and gallery use gradient placeholders — swap in food
  photography (`<img>` or a CSS `background-image`). Free stock: Unsplash / Pexels.
- **Colors / fonts:** edit the `gold` colors and fonts in the `tailwind.config` block in `<head>`.

## Deploy it free

- **Netlify Drop:** drag this folder onto https://app.netlify.com/drop
- **Vercel:** `npx vercel` · **GitHub Pages:** push + enable Pages

## Portfolio caption (paste into Upwork)

> **Elegant one-page website for a restaurant** — full menu, hours, map, gallery,
> and an online reservation form. Dark, premium design that looks beautiful on phones.
