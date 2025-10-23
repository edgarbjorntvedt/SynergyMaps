# SynergyMaps - Astrologisk Teamanalyse

> Et fleksibelt rammeverk for å lage dyptgående horoskopiske analyser og personlighetsprofiler for team, familier og grupper.

## Hva er SynergyMaps?

SynergyMaps er en generaliserbar mal for å lage strukturerte astrologiske analyser av grupper av mennesker. Basert på eksakte fødselsdata (dato, tid og sted) kan du:

- Generere dyptgående personlighetsprofiler
- Analysere relasjonsdynamikk mellom medlemmer
- Forstå teamsynergier og utfordringer
- Skape dokumentasjon som støtter samarbeid og selvforståelse

## Bruksområder

SynergyMaps kan brukes til ulike typer grupper:

- **Utviklingsteam** - Forstå hvordan programmerere, designere og produkteiere samarbeider
- **Familier** - Utforsk dynamikken mellom familiemedlemmer
- **Ekteskap/Partnerskap** - Dyp relasjonell analyse mellom partnere
- **Skoleprosjekter** - Optimaliser samarbeid i studentgrupper
- **Ledergrupper** - Forstå styrker og blindsoner i ledelsen
- **Kreative team** - Kartlegg hvordan ulike kreative personligheter utfyller hverandre

## Kom i gang

### 1. Velg en mal

```bash
# Se tilgjengelige maler
ls templates/

# Kopier en mal til ditt prosjekt
cp -r templates/utviklingsteam/ mitt-team/
```

### 2. Legg inn fødselsdata

Rediger `mitt-team/data/team-members.md` og fyll inn:

- Navn og rolle for hvert teammedlem
- Fødselsdato (DD.MM.ÅÅÅÅ)
- Fødselstid (HH:MM) og tidssone
- Fødested (by, land)

**Viktig:** Innhent samtykke før du samler fødselsdata!

### 3. Generer profiler

Følg guiden i `docs/guide.md` for å generere horoskopprofiler med Claude Code og astrologiske MCP-verktøy.

### 4. Eksporter til PDF

Be Claude Code om å generere PDF fra alle profiler i `profiles/`.

## Prosjektstruktur

```
SynergyMaps/
├── templates/              # Maler for ulike team-typer
│   └── utviklingsteam/     # Template for software teams
│       ├── data/           # team-members.md (template)
│       ├── profiles/       # 00-innledning.md (intro)
│       └── docs/           # profil-mal.md, team-prompts.md
│
├── docs/                   # Hovedokumentasjon
│   ├── guide.md            # Kom i gang-guide
│   ├── installation.md     # Installasjon av verktøy
│   ├── interpretation.md   # Tolkningsveiledning
│   └── astrology-basics.md # Grunnleggende astrologi
│
└── README.md, CLAUDE.md, .gitignore

mitt-team/  (når du kopierer template)
├── data/                   # Dine faktiske team-data (IKKE I GIT)
├── profiles/               # Genererte profiler (IKKE I GIT)
├── output/                 # Genererte PDFer (IKKE I GIT)
└── docs/                   # Fra template
```

**Committes til git:** `templates/`, `docs/`, README.md, CLAUDE.md
**Ekskludert fra git:** `*/data/`, `*/profiles/`, `*/output/` (personlige data)

## Installasjon av verktøy

Se [docs/installation.md](docs/installation.md) for detaljert veiledning om:

- Claude Code setup
- MCP (Model Context Protocol) server
- Astrologiske beregningsverktøy
- PDF-generering

## Personvern

**VIKTIG:** SynergyMaps er designet for å holde faktiske persondata utenfor git-repositoryet.

- `templates/` og `docs/` - Committes til git (ingen personlige data)
- `mitt-team/data/`, `mitt-team/profiles/`, `mitt-team/output/` - Ekskludert fra git (personlige data)
- Innhent alltid samtykke før du samler fødselsdata
- Del aldri profiler uten tillatelse fra personen

## Filosofi

SynergyMaps bygger på følgende prinsipper:

1. **Verktøy, ikke sannheter** - Astrologi er et refleksjonsverktøy, ikke deterministisk
2. **Kompleksitet over forenkling** - Mennesker er nyanserte, og analysene reflekterer dette
3. **Alle plasseringer er nøytrale** - Det finnes ingen "gode" eller "dårlige" horoskop
4. **Kontekst er alt** - Samme plassering kan manifestere seg ulikt hos ulike personer
5. **Respekt for individet** - Analysene skal være oppløftende og gi rom for vekst

## Bidra

SynergyMaps er et åpent prosjekt. Bidrag med:

- Nye templates for ulike team-typer
- Forbedringer av dokumentasjonen
- Utvidelser av tolkningsveiledninger
- Verktøy for automatisering

## Lisens

MIT License - bruk fritt, men husk å respektere personvern og innhente samtykke.

## Ansvarsfraskrivelse

Dette verktøyet er ment for refleksjon, vekst og samarbeid. Det er ikke ment som erstatning for profesjonell psykologisk rådgivning, coaching eller teamutvikling. Bruk innsiktene med visdom og respekt for fri vilje.

---

**Lykke til med din SynergyMaps-reise!**

For spørsmål og veiledning, se [docs/guide.md](docs/guide.md)
