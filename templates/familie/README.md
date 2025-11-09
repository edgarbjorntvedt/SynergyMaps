# Familie Template - SynergyMaps

En template for å lage astrologiske familieanalyser med fokus på familiedynamikk, relasjoner og forståelse.

## Struktur

```
familie/
├── data/
│   └── family-members.md       # Fødselsdata for familiemedlemmer
├── profiles/
│   └── 00-innledning.md        # Forside og introduksjon
└── docs/
    ├── family-prompts.md       # Promptmaler for generering
    └── profil-mal.md           # Profilstruktur og stilguide
```

## Kom i gang

### 1. Kopier templaten til teams/

```bash
cp -r templates/familie/ teams/min-familie/
```

**VIKTIG:** `teams/` er IKKE i git og vil aldri commites. Dette beskytter personvernet.

### 2. Fyll ut fødselsdata

Rediger `teams/min-familie/data/family-members.md` og fyll inn:
- Navn
- Relasjon (Mor, Far, Barn, Partner, osv.)
- Fødselsdato (DD.MM.ÅÅÅÅ)
- Fødselstid (HH:MM) - så nøyaktig som mulig
- Fødested (By, Land)

**Viktig om samtykke:**
- Alle voksne må samtykke
- For barn under 18: Foresatte samtykker
- Respekter hvis noen ikke ønsker å delta

### 3. Generer profiler

Følg instruksjonene i `docs/family-prompts.md` for å generere hver profil med Claude Code.

For hvert familiemedlem:
1. Åpne `family-prompts.md`
2. Kopier prompt-malen
3. Fyll inn personinformasjon
4. Be Claude Code om å generere profilen
5. Profilen lagres i `profiles/[navn].md`

### 4. Eksporter til PDF

Når alle profiler er generert, kan du be Claude Code om å lage PDF:

```
Generer PDF fra profiles/ mappen
```

## Hva skiller familiemalen fra utviklingsteammalen?

Familiemalen har spesielt fokus på:

- **Emosjonelle behov** (Måneposisjoner og 4. hus)
- **Hjem og tilhørighet** (IC og familiedynamikk)
- **Relasjoner** (Venus, 7. hus, synastri)
- **Omsorg og kjærlighet** (Hvordan hver person gir og mottar kjærlighet)
- **Barneprofiler** (Støttende språk, potensial, utviklingsretning)
- **Familiedynamikk** (Hvordan personligheter samspiller)

## Spesielle hensyn

### For barneprofiler
- Fokuser på potensial, ikke fikserte egenskaper
- Bruk støttende språk
- Gi foreldre innsikt i hvordan de kan støtte barnet
- Unngå deterministisk språk

### For tenåringer
- Respekter autonomi og selvstendighet
- Fokuser på identitetsutvikling
- Vis vekstretning og potensial

### For voksne
- Inkluder både personlig vekst og relasjonelle aspekter
- Vis hvordan de kan støtte andre familiemedlemmer
- Balansér styrker og utviklingsområder

## Avansert: Familiesynastri

Etter at individuelle profiler er generert, kan du lage synastri-analyser mellom familiemedlemmer for å utforske relasjonsdynamikk.

Se `docs/family-prompts.md` for synastri-prompter.

## Filosofi

Familiemalen bygger på prinsippene:

1. **Forståelse fremfor fiksering** - Bruk astrologi til å forstå, ikke definere
2. **Empati og respekt** - Verdsett hvert familiemedlems unike vesen
3. **Vekst og støtte** - Hjelp familien med å støtte hverandre
4. **Åpenhet og dialog** - Inviter til samtaler om forskjeller
5. **Personvern** - Beskytt sensitiv informasjon

## Personvern

**ALDRI commit personlige data til git.**

- ✅ `templates/familie/` (denne malen) - kan commites
- ❌ `teams/min-familie/` (dine data) - commites ALDRI

`.gitignore` er konfigurert til å ekskludere `teams/` mappen.

---

*Del av SynergyMaps - Et rammeverk for astrologiske relasjonsanalyser*
