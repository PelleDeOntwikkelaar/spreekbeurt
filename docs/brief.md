# Venneborgiaanse Spreekbeurtavond — Brief

Referentie voor tokens, teksten en beslissingen achter de site.

- **Status:** gespeeld op 9 december 2026. De site is nu "Het dossier": een terugblik met alle sprekers en hun onderwerpen.
- **Ontwerp:** oorspronkelijk de mock "Schoolbord en krijtroze"; na het evenement variant B "Het dossier" (ontwerp in de projectmap: `spreekbeurtavond/na-het-evenement/ontwerp.html`).
- **Inhoud:** `venneborgiaanse_spreekbeurtavond_master_context.md` (niet in deze repo)
- **Sjabloon:** [koffiebar-chapel](https://github.com/PelleDeOntwikkelaar/koffiebar-chapel)

## Event

| | |
| --- | --- |
| Datum | Woensdag 9 december 2026, deuren 19:00, einde 22:15 |
| Locatie | Venneborgiaans Theater (appartement) |
| Hosts | Pellekes en generaal Lo |
| Sprekers | 7, elk één onderwerp |
| Format | Absurd onderwerp, exact 10 minuten, veel te serieuze blik, vlijmscherpe PowerPoint |

## Publiek: wat wel en niet in deze repo mag

> **Deze repo en de paginabron zijn publiek.**
> - **Onderwerpen** mogen sinds 10 december in de HTML: het embargo is opgeheven.
> - **Echte namen nooit**: niet in de HTML, de commitberichten, `docs/` of afbeeldingen. Alleen artiestennamen.
> - Geen titelslides uit de decks gebruiken: daar staan echte namen op.
> - De geheime opgenomen aankondigingen komen nergens op de site.

## Structuur van de pagina

1. **Hero** (`.hero`): menu (Het dossier, Editie twee), kicker "Dossier 9 december 2026. Gedeclassificeerd.", de titel met de ronde stempel "Embargo opgeheven" (`.played`) en de feiten "~~Onder embargo~~ · 7 sprekers · 7 onderwerpen".
2. **Het dossier** (`#dossier`, `.wall`): zeven polaroids op bordgroen in de volgorde van de avond, elk met een papieren kaartje (`.tag`) met "Spreker N" en het onderwerp.
3. **Nieuw dossier openen?** (`#editie2`, `.rsvp`): roze band met één WhatsApp-link om je aan te melden voor editie twee.
4. **Footer**: "Dossier gesloten", Pellekes en generaal Lo.

Weg sinds het dossier: de affiche-line-up, "Wat er op het spel staat", het programma, de huisregels, de food line-up en het RSVP-formulier met zijn script. Ze staan nog in de git-geschiedenis.

## Het dossier

| # | Artiestennaam | Foto | Onderwerp | Ondertitel |
| --- | --- | --- | --- | --- |
| 1 | Jebbametdepet | `jebbametdepet.jpg` (220 × 330) | Petje af voor elke sorteerheld | |
| 2 | de KRONKel | `dekronkel.jpg` | Verborgen rivieren | De vergeten stromen |
| 3 | Sibi Bonaparte | `sibi-bonaparte.jpg` | De Franse monarchie, *Un jeu pour le trône* | |
| 4 | Alternatieve Reporter | `alternatieve-reporter.jpg` (memoji) | Scientology Speedrun naar de Waarheid | |
| 5 | Pollokrates | `pollokrates.jpg` | Filosofie der Grieken | |
| 6 | Zus Van | `zusvan.jpg` | 50 tinten wit | Oftewel: een collega-analyse … tinten witte verf |
| 7 | Ministerie van romantische tegenslag | `ministerie.jpg` (zwart-wit) | Waarom je subsidies zou moeten krijgen als je op mannen valt | |

- "Alternative Researcher" uit de aankondiging heet nu **Alternatieve Reporter**.
- Elke kaart is statische HTML: `article.file` met `--r` (schuinte van de polaroid), een `figure.shot` met de foto en de artiestennaam als `figcaption`, en een `.tag` met `.slotlabel` en het onderwerp. De lange Ministerie-naam krijgt `figcaption class="long"` (18 px), "de KRONKel" `class="as-given"`.
- Foto's staan in `assets/sprekers/`, ~640 × 853, zonder metadata, met een alt-tekst die beschrijft wat je ziet.

### De onthulling

Elk onderwerp zit in een `.lift`. Een roze balk (`.lift::after`) ligt erover en schuift weg zodra het kaartje voor de helft in beeld is (`IntersectionObserver`, klasse `open`). Zonder JS (`<html class="no-js">`), zonder `IntersectionObserver` of met `prefers-reduced-motion` is het onderwerp meteen leesbaar. De tekst staat altijd in de HTML, dus schermlezers lezen hem gewoon voor.

## Design tokens

| Token | Hex | Gebruik |
| --- | --- | --- |
| `--ground` | `#24453B` | Bordgroen: hero, de wand, footer, body-achtergrond, "Spreker N" |
| `--accent` | `#FFB3C1` | Krijtroze: titel, stempel, sectietitel van het dossier, embargo-balk, band "Editie twee" |
| `--ink` | `#1D2B26` | Tekst, knop in de roze band, "Vrijgegeven"-label |
| `--paper` | `#EEF2EE` | Papieren kaartjes |
| `--light` | `#F4F7F2` | Tekst op bordgroen |
| `--muted` | `#4C5F57` | Ondertitels op de kaartjes |
| `--card` | `#FFFFFF` | (polaroidrand is `#fff`) |

Focusrand: `--focus` is `--ink` op lichte vlakken en `--accent` binnen `.dark` (hero, dossier, footer).

### Contrast (WCAG)

| Combinatie | Ratio |
| --- | --- |
| roze op bordgroen | 6.27 |
| licht op bordgroen | 9.77 |
| ink op roze | 8.75 |
| bordgroen op roze | 6.27 |
| bordgroen op paper | 9.33 |
| muted op paper | 6.03 |
| roze op paper | **1.49: niet gebruiken** |

## Typografie

- **Display:** Big Shoulders Display 600/800/900, hoofdletters.
- **Tekst:** Spectral 400/600 en 400 italic; onderwerpen cursief, 21 px.
- **Artiestennamen** zoals de spreker ze opgeeft: "de KRONKel" krijgt `.as-given` (`text-transform:none!important`, zodat het ook in de hoofdletter-`figcaption` wint).

## Beslissingen

- **Hoofdtitel:** schaalt mee met de containerbreedte, `clamp(40px, (100vw - 80px) / 7, 160px)`, op mobiel `(100vw - 40px) / 7`, zodat "VENNEBORGIAANSE" nooit breekt.
- **Stempel:** rechtsonder naast de titel, 170 px; op mobiel 84 px en 22 px lager, naast "AVOND", zodat hij "SPREEKBEURT" niet raakt. Onder 360 px nog iets kleiner (`scale(.85)`).
- **Naam op de polaroid:** het kaartje valt 18 px over de onderrand van de polaroid. De rand is daarom 70 px hoog en de naam staat 26 px van de onderkant, zodat het kaartje hem niet afdekt (ook de Ministerie-naam op twee regels).
- **Wand:** `repeat(auto-fill, minmax(250px, 1fr))`: 1 kolom op 375 px, 2 op 768 px, 3–4 op desktop.
- **Editie twee:** een gewone `wa.me`-link met vooraf ingevulde tekst; het RSVP-script is weg. Nummer: `32498655565` (uit koffiebar-chapel).
- **og:image** is een absolute URL (`https://info.pelledeontwikkelaar.be/spreekbeurt/…`): WhatsApp-previews lossen geen relatieve paden op. De afbeelding is nog de affiche van vóór het evenement.

## Openstaande punten

- [ ] Optioneel: nieuwe OG-afbeelding met de stempel "Embargo opgeheven".
- [ ] Grotere foto van Jebbametdepet: de bron is 220 px breed en wordt op mobiel ~330 px getoond.
- [x] Repo `spreekbeurt`, live op https://info.pelledeontwikkelaar.be/spreekbeurt/
