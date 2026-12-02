# ZONTES 703F 2026 — fan page

[![ci](https://github.com/yutna/zontes-703f-web/actions/workflows/ci.yml/badge.svg)](https://github.com/yutna/zontes-703f-web/actions/workflows/ci.yml)
[![release](https://img.shields.io/github/v/release/yutna/zontes-703f-web?sort=semver)](https://github.com/yutna/zontes-703f-web/releases/latest)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

An unofficial, fan-made single-page site for the Zontes 703F 2026 launch in
Thailand. Not affiliated with Zontes Thailand or its dealers.

**Live:** <https://yutna.github.io/zontes-703f-web/> — intentionally
noindexed; share by link.

## What's here

- A single `index.html` with inline CSS and JavaScript. No build step, no
  package manager.
- `assets/images/piano-black/` and `assets/images/bright-silver/` — PNG
  originals plus WebP versions under `web/`.
- Light and dark themes. The first visit follows the OS preference; the
  top-bar toggle persists the choice.
- A colour switcher for Piano Black (the launch colour in Thailand) and
  Bright Silver (not launched in Thailand — the UI keeps a warning visible).
- A payment planner based on the allRIDE Zontes leaflet for Motor Expo 2026:
  six down-payment tiers (0–25%), 18/24/30/36/42/48/60-month terms, a full
  promo matrix, effective APR, and a day-one cost estimate. The rate stays
  editable for offers outside the leaflet.
- A one-page A4 print summary and a copy-to-clipboard summary.

## Notes

- This is a fan project. It is not affiliated with Zontes Thailand, its
  dealers, or any lender.
- The payment table defaults to the 25% down / 3.75% / 60-month row of the
  allRIDE Zontes leaflet for Motor Expo 2026 (2–13 December 2026). The
  promotion may end or change after the expo; change the rate to the one you
  are actually offered. This is a planning estimate, not a quote or an offer.
- The leaflet quotes a flat annual rate and rounds each instalment up to the
  next baht. The page reproduces that method; the totals are the rounded
  instalment multiplied by the number of months.
- Bright Silver is not launched in Thailand. The image set is a preview from
  the international version and the page says so when selected.
- The site is intentionally noindexed (`meta robots` and `robots.txt`).
  GitHub Pages cannot make a public URL private: anyone with the link can
  open it, and the public repository page itself can still be indexed by
  GitHub or search engines.
- Images are used for illustrative fan purposes. ZONTES, the motorcycle
  design, and the photographs belong to their respective owners.

## Local preview

Open `index.html` directly, or serve the folder:

```sh
python3 -m http.server 8000
# http://localhost:8000
```

## Deploy

GitHub Pages, via [`.github/workflows/pages.yml`](.github/workflows/pages.yml)
on every push to `main`. The workflow stages `index.html`, `robots.txt`, and
`assets/` into `_site` and deploys that artifact.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md)
first.

## License

The code is [MIT](LICENSE). The Zontes name, motorcycle design, and images
are not covered by that licence.
