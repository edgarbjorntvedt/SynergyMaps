# CLAUDE.md - SynergyMaps

## Project Overview

SynergyMaps er et rammeverk for å lage astrologiske teamanalyser.

## Structure

```
SynergyMaps/
├── templates/utviklingsteam/
│   ├── data/team-members.md
│   ├── profiles/00-innledning.md
│   └── docs/ (profil-mal.md, team-prompts.md)
└── docs/

my-team/  (when you copy template)
├── data/                        # IKKE I GIT - personlige data
├── profiles/                    # IKKE I GIT - genererte profiler
└── output/                      # IKKE I GIT - PDFer
```

## Privacy - CRITICAL

**This project handles sensitive personal data (birth information).**

- ✅ `templates/` og `docs/` committes
- ❌ `data/`, `profiles/`, `output/` committes ALDRI
- Always obtain consent before collecting birth data
- Never commit or share personal data

## Quick Start

```bash
# 1. Copy template
cp -r templates/utviklingsteam/ my-team/

# 2. Edit birth data
nano my-team/data/team-members.md

# 3. Generate profiles (follow docs/guide.md)

# 4. Ask Claude to generate PDF from profiles/
```

## Technology Stack

- **Claude Code** - Profile generation
- **MCP/Swiss Ephemeris** - Astrology calculations
- **pandoc/wkhtmltopdf** - PDF export

## Workflow

1. Collect birth data (with consent)
2. Calculate horoscope (MCP astrology tools)
3. Generate profile (use templates/utviklingsteam/docs/team-prompts.md)
4. Review and quality-check
5. Export to PDF

## Philosophy

1. **Tools, not truths** - Astrology is for reflection, not determinism
2. **Privacy first** - Always protect personal data
3. **Respect individuals** - Analyses should be uplifting

---

**Note to Claude Code:** Prioritize privacy, consent, and constructive interpretations. Never commit personal data.
