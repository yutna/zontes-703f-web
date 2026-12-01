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
- A payment planner: down payment, flat annual rate, 12/24/36/48/60-month
  table, effective APR, and a day-one cost estimate.
- A one-page A4 print summary and a copy-to-clipboard summary.

## Notes

- This is a fan project. It is not affiliated with Zontes Thailand, its
  dealers, or any lender.
- The payment table is a planning estimate, not a quote or an offer. Its
  default **4.25%** is only a starting assumption, not a rate announced for
  this model. Change it to the rate you are actually offered.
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
