@../ai-config/instructions/claude.core.md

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
├── docs/
└── teams/                       # IKKE I GIT - all personlig data
    └── mitt-team/               # when you copy template
        ├── data/                # personlige data
        ├── profiles/            # genererte profiler
        └── output/              # PDFer
```

## Privacy - CRITICAL

**This project handles sensitive personal data (birth information).**

- ✅ `templates/` og `docs/` committes
- ❌ `teams/` committes ALDRI (all personlig data)
- Always obtain consent before collecting birth data
- Never commit or share personal data

## Quick Start

```bash
# 1. Copy template
cp -r templates/utviklingsteam/ teams/mitt-team/

# 2. Edit birth data
nano teams/mitt-team/data/team-members.md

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

## Analysis Goals
- Foster team understanding
- Highlight synergies and challenges
- Provide practical advice for collaboration
- Support personal growth within team context
- Save all analyses locally in the `teams` folder

---

**Note to Claude Code:** Prioritize privacy, consent, and constructive interpretations. Never commit personal data.
