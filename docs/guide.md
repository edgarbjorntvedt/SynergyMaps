# SynergyMaps - Kom i gang guide

Denne guiden hjelper deg å komme i gang med å lage dine egne astrologiske teamanalyser.

## Oversikt

SynergyMaps er et rammeverk for å:
1. Beregne horoskop-kart for hver person
2. Generere dyptgående personlighetsprofiler
3. Lage relasjonelle analyser mellom medlemmer
4. Eksportere til lesbare PDF-dokumenter

Eneste nødvenig input er fødselsdata, men profilene kan redigeres i etterkant for mer tilpasning.

## Steg 1: Installasjon

Se [installation.md](installation.md) for detaljert installasjonsveiledning.

Du trenger:
- Claude Code
- MCP astrology server
- pandoc (for PDF-generering)
- wkhtmltopdf (for PDF-generering)

## Steg 2: Kopier template

Kopier template-mappen til teams/ katalogen:

```bash
cp -r templates/utviklingsteam/ teams/mitt-team/
cd teams/mitt-team/
```

Nå har du:
- `data/team-members.md` - Fyll ut fødselsdata
- `profiles/00-innledning.md` - Innledning til rapporten
- `docs/profil-mal.md` - Mal for profiler
- `docs/team-prompts.md` - Prompts for generering

## Steg 3: Samle fødselsdata

**VIKTIG:** Innhent alltid samtykke før du samler fødselsdata!

For hver person trenger du:
- **Fødselsdato**: År, måned, dag
- **Fødselstid**: Så nøyaktig som mulig (helst +/- 5 minutter)
- **Fødested**: By/sted

### Tips for å finne fødselstid

- Sjekk fødselsattest
- Spør foreldre/fødeklinikk
- Hvis ukjent: Kan bruke 12:00 (middagstid), men nøyaktighet lider

## Steg 4: Fyll ut team-members.md

Rediger `teams/mitt-team/data/team-members.md` og fyll ut for hvert teammedlem:

```markdown
## Person 1 - Tech Lead

### Personinformasjon

- **Navn:** Ola Nordmann
- **Rolle:** Tech Lead
- **Fødselsdato:** 15.05.1990
- **Fødselstid:** 14:30
- **Tidssone:** Lokal tid
- **Fødested:** Oslo, Norge

```

**Notater:**
- Fyll ut all informasjon nøyaktig
- Prompten er allerede ferdigskrevet i filen
- Spesifiser tidssone (ellers lokal tid)

## Steg 5: Generer profiler

### Enkel arbeidsflyt

1. Naviger til team-katalogen: `cd teams/mitt-team/`
2. Åpne `data/team-members.md`
3. Finn seksjonen for personen du vil generere profil for
4. Kjør `/clear` i Claude Code (viktig for unik profil!)
5. Kopier persondata inn i Claude Code
6. Kopier prompten fra `docs/team-prompts.md` inn i Claude Code
7. Claude Code vil:
   - Beregne horoskop med Swiss Ephemeris MCP-verktøyet
   - Generere profilen basert på `docs/profil-mal.md`
   - Lagre til `profiles/[fornavn-etternavn].md`

### Viktig arbeidsflyt

- **Kjør `/clear` mellom hver profil** - Dette sikrer at hver profil er unik
- **Én profil om gangen** - Ikke generer flere samtidig
- **Gjennomgå kvalitet** - Sjekk at alle seksjoner er med

### Eksempel

```
/clear

# Lim inn fra team-members.md:

**Til Claude Code:**

Jeg trenger en detaljert horoskopprofil for et utviklingsteam-medlem.

**Persondata:**
- Navn: Ola Nordmann
- Rolle: Tech Lead
- Født: 15. mai 1990 kl 14:30 i Oslo (59.91°N, 10.75°E)

**Steg:**
1. Beregn horoskop med Swiss Ephemeris MCP-verktøyet
...
```

## Steg 6: Lag innledning

Få Claude til å oppdatere `teams/mitt-team/profiles/00-innledning.md` basert på teammedlemmene i `data/team-members.md`.


## Steg 7: Generer PDF

Be Claude Code om å generere PDF:

```
Generer PDF fra alle profiler i profiles/ og lagre til output/
```

Claude vil:
- Samle alle `.md` filer fra `profiles/`
- Bruke pandoc/wkhtmltopdf
- Generere `output/team-profiles-YYYYMMDD.pdf`

## Steg 8: Relasjonelle analyser (valgfritt)

For å lage analyser av relasjoner mellom to personer:

Se [interpretation.md](interpretation.md) for veiledning om:
- Synastrianalyse (sammenligning av horoskop)
- Composite-chart (felles horoskop)
- Relasjonsdynamikk

## Steg 9: Deling

**Personvern:**
- Del aldri profiler uten samtykke
- Hvis du deler prosjektet på git: Kun commit templates, IKKE faktiske data
- `.gitignore` er satt opp til å ekskludere hele `teams/` mappen

## Arbeidsflyt-diagram

// TODO trengs oppdatering

```
Samle fødselsdata
       ↓
Fyll ut team-members.json
       ↓
Beregn horoskop (MCP astrology)
       ↓
Generer profiler (Claude Code + profil-mal)
       ↓
Gjennomgå og kvalitetssjekk
       ↓
Lag innledning
       ↓
Generer PDF
       ↓
Del med teamet (med samtykke)
```

## Hjelp og support

- Sjekk dokumentasjonen i `/docs/`
- Se templates for eksempler
- Spørsmål? Åpne en issue på GitHub

God fornøyelse med SynergyMaps!
