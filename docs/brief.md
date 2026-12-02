# Venneborgiaanse Spreekbeurtavond — Brief

Referentie voor tokens, teksten en beslissingen achter de site.

- **Ontwerp:** Spreekbeurtavond website mock, artboard "Schoolbord en krijtroze"
- **Inhoud:** `venneborgiaanse_spreekbeurtavond_master_context.md` (niet in deze repo)
- **Sjabloon:** [koffiebar-chapel](https://github.com/PelleDeOntwikkelaar/koffiebar-chapel)

## Event

| | |
| --- | --- |
| Datum | Woensdag 9 december 2026, deuren 19:00, einde 22:15 |
| Locatie | Venneborgiaans Theater (appartement) |
| Hosts | Pellekes en generaal Lo |
| Capaciteit | 16 zitjes: 2 hosts, 7 sprekers, max. één +1 per spreker |
| Format | Absurd onderwerp, exact 10 minuten, veel te serieuze blik, vlijmscherpe PowerPoint |

## Design tokens

| Token | Hex | Gebruik |
| --- | --- | --- |
| `--ground` | `#24453B` | Bordgroen: hero, footer, sectietitels, stempel, body-achtergrond |
| `--accent` | `#FFB3C1` | Krijtroze: grote titel, tweede rij line-up, knoppen, RSVP-achtergrond |
| `--ink` | `#1D2B26` | Tekst, huisregels-achtergrond, knop in RSVP, geheime-sprekerbalk |
| `--paper` | `#EEF2EE` | Paginabackground, tekst op de huisregels |
| `--light` | `#F4F7F2` | Tekst op bordgroen |
| `--muted` | `#4C5F57` | Bijschriften |
| `--card` | `#FFFFFF` | Kaarten, invoervelden |
| `--rule` | `rgba(29,43,38,.2)` | Lijnen in het programma |

Focusrand: `--focus` is `--ink` op lichte vlakken en `--accent` binnen `.dark` (hero, huisregels, footer).

### Contrast (WCAG)

| Combinatie | Ratio |
| --- | --- |
| roze op bordgroen | 6.27 |
| licht op bordgroen | 9.77 |
| ink op roze | 8.75 |
| bordgroen op roze | 6.27 |
| paper op ink | 13.03 |
| muted op paper | 6.03 |
| roze op paper | **1.49: niet gebruiken** |

## Typografie

- **Display:** Big Shoulders Display 600/800/900, hoofdletters.
- **Tekst:** Spectral 400/600 en 400 italic, 18–20 px, regelafstand 1,5–1,6.
- **Artiestennamen** zoals de spreker ze opgeeft: "de KRONKel" krijgt `.as-given` (`text-transform:none`).

## Beslissingen

- **Hoofdtitel:** de mock gebruikt `clamp(64px, 13.5vw, 196px)`, maar dan breekt "VENNEBORGIAANSE" midden in het woord (op desktop en op 375 px). De titel schaalt nu mee met de containerbreedte: `clamp(40px, (100vw - 80px) / 7, 160px)`, op mobiel `(100vw - 40px) / 7`.
- **Line-up op smal scherm (< 600 px):** namen onder elkaar, zonder de ruitjes die anders aan de regeleinden bleven hangen. Namen breken nooit intern (`.nowrap`).
- **og:image** is een absolute URL (`https://pelledeontwikkelaar.github.io/spreekbeurt/…`): WhatsApp-previews lossen geen relatieve paden op. Pas die aan als de repo een andere naam of een eigen domein krijgt.
- **Teksten** volgen de mock. Waar de master context afwijkt, zie de openstaande punten.

## Teksten

### Line-up
- Bovenste rij: Sibi Bonaparte, Zus Van, de KRONKel
- Tweede rij: Jef, Wout, Pol
- Derde rij: en een geheime spreker

### Onderwerpen
| Spreker | Onderwerp |
| --- | --- |
| Sibi Bonaparte | De Franse monarchie: un jeu pour le trône |
| Zus Van | 50 tinten wit: een collega-analyse door iemand wiens leven momenteel draait om tinten witte verf |
| de KRONKel | Verborgen rivieren |

### Programma
| Tijd | |
| --- | --- |
| 19:00 | Deuren open, borrelplanken en drankstation |
| 19:20 | Officiële opening door Pellekes en generaal Lo |
| 19:30 | Blok 1: drie sprekers, elk exact 10 minuten |
| 20:25 | Grote pauze, warm uit de oven |
| 20:55 | Blok 2: vier sprekers, elk exact 10 minuten |
| 22:00 | Dankwoord en afsluiting |
| 22:15 | Einde. Applaus mag blijven duren. |

### RSVP-bericht
> Hoi Pellekes en generaal Lo! {naam} hier. Ik kom op 9/12 mee als +1 van {spreker}. Tot dan!

## Een spreker toevoegen

Zodra Jef, Wout of Pol een artiestennaam en onderwerp doorgeeft:

1. Verplaats de naam in `index.html` van `.row-2` naar `.row-1` (in een `<span class="nowrap">`, met een `.diamond` ervoor).
2. Voeg een `<article class="card">` toe onder "Wat er op het spel staat" en pas de embargo-zin aan.
3. Pas de `<option>` in de RSVP-keuzelijst aan.

## Openstaande punten

- [ ] Artiestennamen en onderwerpen van Jef, Wout en Pol.
- [ ] De geheime spreker: blijft de naam geheim tot op de avond?
- [ ] **WhatsApp-nummer:** `WHATSAPP_NUMBER` in `index.html` staat nu op het nummer uit koffiebar-chapel. Bevestigen of vervangen.
- [ ] Repo-naam en eventueel eigen domein (dan `og:url` en `og:image` aanpassen).
- [ ] Catering in de master context staat nog niet op "alles veggie" (charcuterie, gehaktballetjes, spek), de site belooft 100% veggie.
- [ ] Master context noemt Katrien en Elisabeth en 4/7 bevestigd, de site zegt "Alle sprekers zijn bevestigd". Nakijken.
- [ ] Optioneel: wallet-pass via pass2u ("festivalbandje").
