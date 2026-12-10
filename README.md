# Venneborgiaanse Spreekbeurtavond — Website

One-page site for the first Venneborgiaanse Spreekbeurtavond: seven speakers, exactly ten minutes each, far too serious a face. The evening took place on 9 December 2026; the site is now "Het dossier", a look back at all seven speakers and their topics.

**Event:** Woensdag 9 december 2026, deuren 19:00
**Locatie:** Venneborgiaans Theater
**Hosts:** Pellekes en generaal Lo

## Stack

Plain static HTML / CSS: a single `index.html` with inline CSS and one small script. No build step, no dependencies. Same approach as [koffiebar-chapel](https://github.com/PelleDeOntwikkelaar/koffiebar-chapel).

- Display: [Big Shoulders Display](https://fonts.google.com/specimen/Big+Shoulders+Display) (600, 800, 900)
- Body: [Spectral](https://fonts.google.com/specimen/Spectral) (400, 600, 400 italic)
- Editie twee: WhatsApp-link

## Palette: Schoolbord en krijtroze

| Token      | Hex       | Usage                                  |
| ---------- | --------- | -------------------------------------- |
| `--ground` | `#24453B` | Chalkboard green: hero, footer, titles |
| `--accent` | `#FFB3C1` | Chalk pink: title, stamp, edition two  |
| `--ink`    | `#1D2B26` | Text, button                           |
| `--paper`  | `#EEF2EE` | Paper tags in the dossier              |

Full tokens, copy and decisions: [`docs/brief.md`](docs/brief.md).

## Preview

```sh
open index.html
```

Or with a local server:

```sh
npx serve .
```

## Deployment

Live at **https://info.pelledeontwikkelaar.be/spreekbeurt/**. The domain comes from the user site (`pelledeontwikkelaar.github.io`, custom domain `info.pelledeontwikkelaar.be`), so this repo needs no `CNAME` of its own.

GitHub Pages: Settings → Pages → Source "Deploy from a branch", branch `main`, folder `/ (root)`. Every push to `main` redeploys. The site lives in a subfolder, so all asset paths are relative. `og:image` is the exception: it must be absolute for the WhatsApp preview.

## Structure

```
.
├── index.html          # the whole site: HTML, inline CSS and a small script
├── assets/
│   ├── favicon.png
│   ├── apple-touch-icon.png
│   ├── sprekers/       # speaker photos for the dossier polaroids
│   └── og-image.png    # 1200×630 share image for WhatsApp
├── docs/
│   └── brief.md        # tokens, copy, decisions, open items
├── README.md
└── .gitignore
```

## Before going live

- [x] Colours as CSS variables, the three red leftovers from the mock replaced
- [ ] All copy checked against the master context (see open items in `docs/brief.md`)
- [ ] RSVP link tested on iPhone and Android
- [ ] Favicon and share image visible in a WhatsApp preview
- [x] Tested at 375 px and desktop
- [ ] GitHub Pages on, link shared with the guests

## Credit

Built by [Pelle De Ontwikkelaar](https://info.pelledeontwikkelaar.be/).
