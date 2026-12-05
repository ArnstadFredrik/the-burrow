# PLAN — Arnstad-familiens dashboard (navn TBD)

Utgangspunkt: *the-burrow* (theNetworkChuck, MIT). Mål: lokalt familiedashboard
for vegg + nettbrett/telefon med oversikt over kalendere, Home Assistant,
familiemedlemmer, oppgaver, handlelister og familiebilder — i skandinavisk,
lys og varm design (Maris smak).

## 0. Hvorfor fork (og ikke bygge fra null)

- Stack: **Bun + TypeScript + React + SQLite** på én maskin. `/` = familieportal
  (mobil/desktop), `/panel` = 1920×1080 vegg-dashboard.
- Alle funksjonene du nevnte finnes allerede: kalender med medlemsringer,
  oppgaver/poeng, handleliste og middagsplan, familiebilder («On this day» +
  skjermsparer med bevegelige bilder), notatbrett, huskart via Home Assistant,
  musikk, og et læringskort-modul.
- 100 % lokalt: én SQLite-fil (`var/burrow.sqlite`), ingen sky, ingen
  abonnement, ingen analyse. Eksport til lesbar Markdown/JSON.
- Tilpasning er designet inn: `data/family.local.json` er gitignored (barnas
  navn/bursdager/PIN-er havner aldri i repoet) og `PROMPTS.md` gir ferdige
  AI-prompter for oppsett.
- Krever Bun på maskinen (eller Docker Compose på NAS — samme funksjon).

## 1. Faser

### Fase 0 — Fork + oppstart (~1 time)
1. Trykk fork-knappen på https://github.com/theNetworkChuck/the-burrow
   (Hermes-tokenene er bundet til utvalgte repos og kan ikke fork-e selv).
2. Klone fork-en, legg inn `upstream` som ekstra remote.
3. `bun install && bun run seed && bun run build && bun start`
   → http://localhost:7780 (portal) og `/panel` (vegg).
4. Skru av demo-dataene: `BURROW_DEMO_MODE=off` i `.env`.

### Fase 1 — Skandinavisk lyst tema («Nordlys») — første kodejobb
Ikke ha farger i komponentene: hele designet ligger i `design/tokens.css`.
Legg til én blokk av samme form som de eksisterende temablokkene:

    :root[data-theme="nordic"]   (+ gjør den til default)

Forslag til palett (lys, varm, skandinavisk):

| Token | Foreslått verdi | Rolle |
|---|---|---|
| `--bg` | `#f7f2eb` (varm off-white) | side-bakgrunn |
| `--bg-2` | `#efe8dd` | sekundær flate |
| `--surface` | `#fffdf8` | kortfront |
| `--surface-2` | `#f5edde` | hevet kortflate |
| `--surface-3` | `#ebe0cc` | dypest flate |
| `--line` | `#d9c9ae` | myk sand-kant (erstatter gullnøkler) |
| `--line-soft` | `#e6dcc8` | |
| `--ink` | `#2c2620` | tekst på kort (varm tusksort) |
| `--ink-2` | `#6b5f4e` | sekundærtekst |
| `--on-bg` | `#2c2620` | tekst på den lyse grunnen (skalaen bytter retning) |
| `--on-bg-2` | `#6b5f4e` | |
| `--accent` | `#c97e57` | terrakotta (knapper, tellere) |
| `--accent-2` | `#6e7f5a` | salvie (suksess/sekundær) |
| `--gold` | `#b9985a` | dempet messing (beholdes for poeng) |
| `--shadow` | `0 2px 0 rgba(184,152,90,.35)` | svak skygge, ingen hard offset |

Tre strukturelle regler fra tokens-fila (ikke bryt dem):
- **Et tema endrer bare farge og ornamenter — aldri layout.** Valideres av
  geometri-sjekken i `bun run verify-custom`.
- **To blekk-skalaer:** `--ink*` (på kort) vs `--on-*` (på bakgrunnen),
  valgt ut fra «maler dette elementet sin egen bakgrunn?». På en lys bakgrunn
  snur `--on-*` til mørk tekst.
- Seriffen Iowan Old Style/Palatino er allerede varm og passer godt; vurder
  litt lavere bokstavavstand (`--track`) for mindre plakatfølelse.

Verifisering: `bun run verify-custom` + `bun test` + blikk på `/panel` i 1920×1080.

### Fase 2 — Familiens innhold (ingen kode)
- Kjør PROMPTS.md-prompt 1: intervju om familiemedlemmer (Fredrik, Mari,
  barn), PIN-er, oppgaver og poeng → `data/family.local.json` + ny seed.
- Midlertidig demo-familie fjernes; verifiser vegg-innlogging uten PIN.

### Fase 3 — Integrasjonene (én om gangen, uavhengige)
- **Kalender:** enklest først — ICS/abonnements-URL fra Google-kalenderen
  (repot støtter .ics); senere valgfri direkte-mirror via `BURROW_CAL_*`.
- **Home Assistant:** `BURROW_HASS_URL` + langlivet token → hus-kartet erstattes
  av planleggingen deres (PROMPTS.md prompt 3 trenger et bilde/skisse av
  plantegningen); rom, lys og entiteter matches en og en.
- **Familiebilder:** lokal mappe-modus eller Immich (`BURROW_IMMICH_*`) —
  «On this day» og skjermspareren går fra demo-bilder til de ekte fotoene.
- **Musikk:** kun hvis Music Assistant finnes i HA-installasjonen, ellers drop.

### Fase 4 — Kjøretid + skjerm
- Kjøres på maskinen som er på hele tiden (NAS/Mac mini/HA-apparat), kun på
  LAN — ingen åpning mot internett.
- `/panel` på veggskjerm/nettbrett i kiosk-modus; `BURROW_WALL_NETS` settes
  til hjemmenettet (f.eks. `192.168.1.0/24`).

## 2. Re-modulering (norsk + skandinavisk tone)

- **Owlery** → «Posten»: notatbrett og post-lapp beholdes som funksjon,
  navnet byttes kun i UI-tekster.
- **Marauder's Map** → «Hjemmet»/«Huset»: samme interaktive kart, men
  uten Hogwarts-stil-tema — passer datidens bruk med lys grafikk.
- **Remembrall/Scriptorium** (mønster-lære med FSRS-6.0): perfekt som
  «ukens bibeltekst» — samme driftsmekanisme, men mat fra kirkeårs­tekster
  (samme kilder som #kirkeåret-kanalen).
- **Burrow Koin**-belønningshjul: behold som «poeng» hvis det funker for barna.

## 3. Vedlikehold og data

- Hold `data/family.local.json` ut av git — aldri reell familie-informasjon
  i et offentlig repo.
- Nattlig backup av `var/burrow.sqlite` (rsync) pluss `bun run export`
  til lesbar snapshot.
- Oppdateringer fra upstream hentes med `git fetch upstream` + cherry-pick
  av interessante endringer — prøv å unngå merge-konflikt i tema-fila ved å
  holde nordic-blokken i sin egen fil seksjon nederst.
