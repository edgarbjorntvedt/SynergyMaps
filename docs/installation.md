# Installasjonsveiledning for SynergyMaps

Denne guiden viser hvordan du installerer alle nødvendige verktøy for å bruke SynergyMaps.

## Oversikt

For å bruke SynergyMaps trenger du:

1. **Claude Code** - AI-assistent for å generere profiler
2. **Swiss Ephemeris MCP Server** - For horoskopberegninger
2. **PDF-generering** - pandoc og wkhtmltopdf for å lage PDFer
3. **Git** - For versjonskontroll (valgfritt)

## Operativsystemer

Denne guiden dekker:
- Ubuntu/Pop!_OS (primær)
- Debian-baserte Linux
- macOS (generelle tips)
- Windows (via WSL)

## 1. Claude Code

### Installasjon

Claude Code er Anthropic's offisielle CLI. Følg installasjonsguiden på:

https://docs.anthropic.com/claude/docs/claude-code

### For Ubuntu/Pop!_OS:

```bash
# Installer via npm (krever Node.js)
npm install -g @anthropic-ai/claude-code

# Eller last ned fra GitHub releases
# https://github.com/anthropics/claude-code/releases
```

### Konfigurasjon

```bash
# Første gangs oppsett
claude-code init

# Legg til API-nøkkel
# Følg instruksjonene i terminalen
```

### Verifiser installasjon

```bash
claude-code --version
```

## 2. Swiss Ephemeris MCP Server

Swiss Ephemeris MCP Server lar Claude Code beregne horoskop direkte.

**Repo:** https://github.com/ducrouxolivier/swiss-ephemeris-mcp-server

### Forutsetninger

```bash
# Installer Node.js (hvis ikke allerede installert)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verifiser
node --version  # Should be v20 or higher
npm --version
```

### Installer Swiss Ephemeris MCP Server

```bash
# Klon repositoryet
cd ~/github  # Eller hvor du vil ha det
git clone https://github.com/ducrouxolivier/swiss-ephemeris-mcp-server.git
cd swiss-ephemeris-mcp-server

# Installer dependencies
npm install

# Bygg prosjektet
npm run build
```

### Konfigurer Claude Code for MCP

Rediger Claude Code-konfigurasjonen:

```bash
# Åpne konfigurasjonsfilen
nano ~/.config/claude/claude_desktop_config.json
```

Legg til MCP-serveren (juster path til hvor du klonet repoet):

```json
{
  "mcpServers": {
    "swiss-ephemeris": {
      "command": "node",
      "args": ["~/github/swiss-ephemeris-mcp-server/build/index.js"]
    }
  }
}
```

**Merk:** Bytt ut `~/github/` med din faktiske path.

### Test MCP-serveren

Start Claude Code og test:

```bash
# I Claude Code, be om:
"Beregn horoskop for en person født 15. mai 1990 kl 14:30 i Oslo (59.91°N, 10.75°E)"
```

Claude Code vil nå kunne bruke Swiss Ephemeris-verktøyet til å beregne nøyaktige horoskop.

## 3. PDF-generering

For å generere PDF-filer fra markdown trenger du pandoc og wkhtmltopdf.

### Installer pandoc

```bash
# Ubuntu/Pop!_OS
sudo apt-get update
sudo apt-get install -y pandoc

# Verifiser
pandoc --version
```

### Installer wkhtmltopdf

```bash
# Ubuntu/Pop!_OS
sudo apt-get update
sudo apt-get install -y wkhtmltopdf

# Verifiser
wkhtmltopdf --version
```

### Alternative: Installer fra binær (nyere versjon)

```bash
# Last ned nyeste versjon
cd /tmp
wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-2/wkhtmltox_0.12.6.1-2.jammy_amd64.deb

# Installer
sudo dpkg -i wkhtmltox_0.12.6.1-2.jammy_amd64.deb
sudo apt-get install -f  # Fix dependencies

# Verifiser
wkhtmltopdf --version
```

### Test PDF-generering

```bash
# Lag en test markdown-fil
echo "# Test\n\nHello World" > test.md

# Generer PDF
pandoc test.md -o test.pdf --pdf-engine=wkhtmltopdf

# Sjekk at test.pdf ble laget
ls -lh test.pdf
```

## 4. Git (valgfritt)

For versjonskontroll av templates og dokumentasjon.

```bash
# Ubuntu/Pop!_OS
sudo apt-get update
sudo apt-get install -y git

# Konfigurer
git config --global user.name "Ditt Navn"
git config --global user.email "din@epost.no"

# Verifiser
git --version
```

## 5. PDF-generering

Når du er klar til å lage PDF, be Claude Code om å generere PDF fra profilene. Claude vil lage et script tilpasset ditt oppsett.

## Verifiser hele oppsettet

Kjør denne sjekklisten for å verifisere at alt er installert:

```bash
# Sjekkliste
echo "=== SynergyMaps Installasjonsstatus ==="

# Claude Code
if command -v claude-code &> /dev/null; then
  echo "✅ Claude Code: $(claude-code --version)"
else
  echo "❌ Claude Code: Ikke installert"
fi

# Node.js
if command -v node &> /dev/null; then
  echo "✅ Node.js: $(node --version)"
else
  echo "❌ Node.js: Ikke installert"
fi

# pandoc
if command -v pandoc &> /dev/null; then
  echo "✅ pandoc: $(pandoc --version | head -1)"
else
  echo "❌ pandoc: Ikke installert"
fi

# wkhtmltopdf
if command -v wkhtmltopdf &> /dev/null; then
  echo "✅ wkhtmltopdf: $(wkhtmltopdf --version | head -1)"
else
  echo "❌ wkhtmltopdf: Ikke installert"
fi

# Git
if command -v git &> /dev/null; then
  echo "✅ Git: $(git --version)"
else
  echo "⚠️  Git: Ikke installert (valgfritt)"
fi

echo "=== Ferdig ==="
```

## Feilsøking

### Problem: Claude Code kan ikke finne Swiss Ephemeris MCP-serveren

**Løsning:**
1. Sjekk at path i `~/.config/claude/claude_desktop_config.json` er korrekt
2. Sjekk at MCP-serveren kan kjøres manuelt: `node ~/github/swiss-ephemeris-mcp-server/build/index.js`
3. Verifiser at `npm run build` kjørte uten feil i swiss-ephemeris-mcp-server mappen
4. Restart Claude Code

### Problem: wkhtmltopdf gir dårlig PDF-kvalitet

**Løsning:**
- Installer nyere versjon fra binær (se over)
- Bruk `--enable-local-file-access` flag
- Juster CSS i markdown-filene

### Problem: Tilgangsproblemer ved PDF-generering

**Løsning:**
```bash
# Fra team-katalogen, sørg for at katalogene er skrivbare
cd mitt-team/
chmod +w profiles/
chmod +w output/
```

## Neste steg

Etter installasjon, gå til [guide.md](guide.md) for å komme i gang med å lage profiler.

## Ressurser

- **Claude Code dokumentasjon**: https://docs.anthropic.com/claude/docs/claude-code
- **Swiss Ephemeris MCP Server**: https://github.com/ducrouxolivier/swiss-ephemeris-mcp-server
- **MCP dokumentasjon**: https://modelcontextprotocol.io
- **Swiss Ephemeris**: https://www.astro.com/swisseph/
- **pandoc manual**: https://pandoc.org/MANUAL.html

---

Lykke til med installasjonen!
