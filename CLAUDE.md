# CLAUDE.md - SynergyMaps

## Project Overview

SynergyMaps er et generaliserbart rammeverk for å lage astrologiske teamanalyser. Det ble laget som en generalisering av TeamBank-prosjektet og kan brukes for:

- Utviklingsteam
- Familier
- Ekteskap/Partnerskap
- Skoleprosjekter
- Ledergrupper
- Andre typer team

## Project Structure
TODO

## Important Notes

### What is committed to git

✅ **Committed:**
- `templates/` - Generiske maler uten persondata
- `docs/` - Dokumentasjon
- `README.md`, `CLAUDE.md`, `.gitignore`
- `generate-pdf.sh` - PDF-genereringsskript

❌ **NOT committed (in .gitignore):**
- `data/` - Faktiske fødselsdata
- `profiles/` - Genererte profiler med personlige data
- `output/` - PDF-filer
- `.idea/`, `__pycache__/`, etc.

### Privacy and Consent

**CRITICAL:** This project handles sensitive personal data (birth information). Always:

1. **Obtain consent** before collecting birth data
2. **Never commit** actual personal data to git
3. **Never share** profiles without permission
4. **Use .gitignore** to protect personal data

## How to Use This Project

### For Users (Creating Team Analyses)

1. **Choose a template:**
   ```bash
   cp -r templates/utviklingsteam/ my-team/
   ```

2. **Fill in birth data:**
   Edit `my-team/data/team-members.json`

3. **Generate profiles:**
   Follow `docs/guide.md`

4. **Export to PDF:**
   ```bash
   cd my-team/
   ../generate-pdf.sh
   ```

### For Developers (Extending Templates)

1. **Add new template type:**
   ```bash
   mkdir -p templates/new-type/{data,profiles,docs}
   ```

2. **Create template files:**
   - `data/members.json` - Structure for birth data
   - `profiles/00-innledning.md` - Introduction template
   - `docs/profil-mal.md` - Profile template
   - `README.md` - Template documentation

3. **Add example (optional):**
   Create corresponding example in `examples/new-type/`

## Technology Stack

- **Claude Code** - AI assistant for generating profiles
- **MCP (Model Context Protocol)** - For astrology calculations
- **Swiss Ephemeris** - Astronomical calculations
- **pandoc** - Markdown to PDF conversion
- **wkhtmltopdf** - PDF engine
- **Git** - Version control

## Development Commands

```bash
# Verify installation
./docs/installation.md  # Follow installation guide

# Generate PDF (when in a project directory)
./generate-pdf.sh

# Check directory structure
tree -I '.git|.idea|__pycache__'
```

## Workflow for Profile Generation

See `templates/utviklingsteam/docs/workflow-generering.md` for detailed workflow.

**Summary:**
1. Collect birth data (with consent)
2. Calculate horoscope (using MCP astrology)
3. Generate profile (using Claude Code + template)
4. Review and quality-check
5. Export to PDF

## Related Projects

- **TeamBank** - The original project that inspired SynergyMaps
  - Location: `/home/edgar/github/TeamBank`
  - Contains: Real team analysis for a development team

## Philosophy

SynergyMaps is built on these principles:

1. **Tools, not truths** - Astrology is for reflection, not determinism
2. **Complexity over simplification** - Humans are nuanced
3. **All placements are neutral** - No "good" or "bad" charts
4. **Context is everything** - Same placement manifests differently
5. **Respect for individuals** - Analyses should be uplifting

## Contributing

To contribute:

1. **New templates** - Create templates for other team types
2. **Documentation** - Improve guides and interpretations
3. **Tools** - Build automation or MCP servers
4. **Examples** - Share anonymized examples (with consent)

## License

MIT License - Use freely, but respect privacy and obtain consent.

## Contact

For questions or contributions, see README.md

---

**Note to Claude Code:** This project is designed to help people understand team dynamics through astrology. Always prioritize privacy, consent, and constructive interpretations.
