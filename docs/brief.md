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
- **og:image** is een absolute URL (`https://info.pelledeontwikkelaar.be/spreekbeurt/…`): WhatsApp-previews lossen geen relatieve paden op. De site draait onder het eigen domein van de user site (`info.pelledeontwikkelaar.be`); pas de URL aan als de repo een andere naam krijgt.
- **Teksten** volgen de mock. Waar de master context afwijkt, zie de openstaande punten.

## Teksten

> **Deze repo en de paginabron zijn publiek.** Zet de echte namen van de geheime sprekers en de echte titels van de onderwerpen nergens in deze repo: niet in de HTML (ook niet verborgen of in een data-attribuut), niet in de docs, niet in commitberichten.

### Line-up
- Bovenste rij (6 aangekondigd): Sibi Bonaparte, Zus Van, de KRONKel, Pollokrates, Jebbametdepet, Ministerie van romantische tegenslag (een duo). Op brede schermen vaste regels (`<br class="poster-br">`): Sibi Bonaparte ◆ Zus Van / de KRONKel ◆ Pollokrates / Jebbametdepet / Ministerie van romantische tegenslag, zodat er geen ruitjes aan de regeleinden hangen.
- De duonaam is te lang voor een regel naast een andere naam (~15,6em, de regel is ~11,2em). Hij staat als `.long` (`display:table`, zodat hover-foto en focusrand de tekst volgen) op een eigen regel, op 0,6em boven 600 px; daaronder op volle grootte, brekend tussen woorden. Geen ruitje ervoor: dat zou aan het begin van de regel hangen. Lettergrootte `clamp(44px, 8vw, 100px)`: bij 112 px brak de middelste regel vanaf 1440 px breed.
- Tweede rij: één zwarte balk (1 geheim), voor schermlezers één afbeelding "naam nog geheim"
- Derde rij (roze): en één geheime spreker
- Embargo-zin: "De naam van de laatste geheime spreker volgt nog."
- Noot: "De volgorde op de affiche is compleet willekeurig."

### Onderwerpen
Geheim tot de spreker het woord neemt. Elke kaart toont per woord een roze blok (`<span style="--n:LETTERS">`, ~0,52em per letter), als één afbeelding met `aria-label="Onderwerp nog geheim"`. In de bron staan alleen woordlengtes.

De woordlengtes van Pollokrates en Jebbametdepet zijn voorlopig placeholders.

### Foto's (polaroid)
Foto's staan in `assets/sprekers/`, ~640 px breed, zonder metadata, met een alt-tekst die beschrijft wat je ziet. Nu: `sibi-bonaparte.jpg`, `zusvan.jpg`, `dekronkel.jpg`, `pollokrates.jpg`, `ministerie.jpg` (zwart-wit), `jebbametdepet.jpg` (uitgesneden op de spreker alleen; de bron was maar 369 px breed, dus deze is 220 × 330). Twee plekken:

- **Affiche:** een naam met foto is een `.act` met `tabindex="0"` en daarin `<img class="act-photo">`; de polaroid verschijnt op hover en focus boven de naam.
- **Kaarten ("Wat er op het spel staat"):** de foto staat altijd links naast de naam, als polaroid (`<div class="pic"><img …></div>`), om en om schuin. Zonder foto: `<div class="pic" aria-hidden="true"><span class="ph">?</span></div>`, een bordgroen vlak met een roze vraagteken (nu geen: alle aangekondigde sprekers hebben een foto).

### Food line-up
- Apero(l) (vanaf 19:00): Nog aan te kondigen.
- Warm uit de oven (in de pauze, 20:25): Nog aan te kondigen.
- Drankstation (de hele avond): Wijn, pintekes, water, melk, koffie, thee, ...

### Programma
| Tijd | |
| --- | --- |
| 19:00 | Deuren open, apero(l) en drankstation |
| 19:20 | Officiële opening door Pellekes en generaal Lo |
| 19:30 | Blok 1: drie sprekers, elk exact 10 minuten |
| 20:25 | Grote pauze, warm uit de oven |
| 20:55 | Blok 2: vier sprekers, elk exact 10 minuten |
| 22:00 | Dankwoord en afsluiting |
| 22:15 | Einde. Applaus mag blijven duren. |

### RSVP-bericht
> Hoi Pellekes en generaal Lo! {naam} hier. Ik kom op 9/12 mee als +1 van {spreker}. Tot dan!

## Een spreker toevoegen

Zodra een geheime spreker een artiestennaam doorgeeft en op de site mag:

1. Voeg de artiestennaam in `index.html` toe aan `.row-1` (in een `<span class="nowrap">`, met een `.diamond` ervoor) en haal één `.redacted` balk weg uit `.row-2`. Pas "en één geheime spreker" en de embargo-zin aan. Zet de `<br class="poster-br">` zo dat de regels niet breder worden dan de container (controleer van 601 tot 1920 px).
2. Voeg een `<article class="card">` toe onder "Wat er op het spel staat", met alleen de woordlengtes van het onderwerp, en pas de embargo-zin aan.
3. Voeg een `<option>` toe aan de RSVP-keuzelijst.
4. Met foto: zet ze in `assets/sprekers/`, maak de naam op de affiche een `.act` en vervang het vraagteken op de kaart door de `<img>` (zie Pollokrates).

## Openstaande punten

- [ ] Artiestennaam en onderwerp van de laatste geheime spreker.
- [ ] Wanneer de laatste geheime spreker op de site komt, met foto, 
- [ ] Huisregel "Zestien zitjes": met het duo komt er een persoon bij. Nog te beslissen hoe de +1 voor het duo werkt.
- [ ] Woordlengtes van de onderwerpen van Pollokrates en Jebbametdepet.
- [ ] Grotere foto van Jebbametdepet (nu 220 px breed).
- [ ] **WhatsApp-nummer:** `WHATSAPP_NUMBER` in `index.html` staat nu op het nummer uit koffiebar-chapel. Bevestigen of vervangen.
- [x] Repo `spreekbeurt`, live op https://info.pelledeontwikkelaar.be/spreekbeurt/
- [ ] Catering in de master context staat nog niet op "alles veggie" (charcuterie, gehaktballetjes, spek), de site belooft 100% veggie.
- [ ] Bevestigingsstatus in de master context loopt achter op de site ("Alle sprekers zijn bevestigd"). Nakijken.
- [ ] Optioneel: wallet-pass via pass2u ("festivalbandje").
