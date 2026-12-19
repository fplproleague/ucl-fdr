# UCL FDR

Fixture Difficulty Rating-tool voor de competitiefase van de UEFA Champions League, gericht op UCL Fantasy-spelers.
Live: https://ucl-fdr.vercel.app (Vercel deployt automatisch vanaf `main`). Zie `README.md` voor alle features.

## Stack

- React 18 + Vite 6, Tailwind CSS 3, `lucide-react`-iconen. Geen backend: alles is statische data in `src/data/`.
- Routing via de hash (`#/table`, `#/players`, `#/odds`, …). De view-state zit in de URL (`src/utils/urlState.js`).
- Tests: Node's eigen test runner (`node --test`, bestanden in `tests/`). Lint: ESLint 9.
- Hosting: Vercel (Hobby), met `@vercel/analytics` (Speed Insights is in dec 2026 verwijderd: geen data op Hobby).

## Opstarten (Windows, Git Bash)

```bash
npm ci          # dependencies installeren
npm run dev     # dev-server op http://localhost:5173 (of het volgende vrije poortnummer)
npm test        # tests
npm run lint    # lint
npm run build   # productie-build naar dist/
```

In de Claude-app start `.claude/launch.json` de dev-server (naam `dev`).

## Data en scripts

- `src/data/fixtures.js` komt uit `scripts/raw-fixtures.txt` via `node scripts/build-fixtures.mjs`.
- `src/data/odds.js` wordt elke dag ververst door de GitHub Action `.github/workflows/odds.yml`, die rechtstreeks
  naar `main` commit ("Odds: scheduled update"). Dat doet ook de Availability-Action (blessures, elke 3 uur,
  `src/data/availability.js`). Elke commit herdeployt de site. **Doe altijd eerst `git pull` op `main` voor je
  een branch maakt**, en merge `main` in je branch voor je klaar meldt.
- `npm run build` draait eerst `scripts/build-players.mjs --soft`. Dat herschrijft `src/data/players.js` met de
  actuele Google Sheet. Na een lokale build staat dat bestand dus als gewijzigd; dat is normaal. Zet het terug met
  `git restore src/data/players.js` als je het niet wil committen.
- Sleutels voor de odds-scripts staan in `*.local`-bestanden in de root (`api-football-key.local`,
  optioneel `odds-api-key.local`) of in `~/.ucl-fdr/`. Die zijn gitignored. Lees of toon ze nooit.
- `.env` (lokaal, staat in `.gitignore`) bevat dezelfde namen (`API_FOOTBALL_KEY`, `ODDS_API_KEY`).
  De scripts laden hem niet vanzelf: gebruik `node --env-file=.env scripts/build-odds.mjs`.
  De site zelf heeft geen omgevingsvariabelen nodig.

## Openstaand werk

- **PR #17 "Knockouts"** (branch `claude/eloquent-ramanujan-em891s`, lokale kopie `knockouts-na-md8`):
  bracket, knock-out-odds en planners. **Pas mergen na MD8** (27 jan 2027), als de stand van de competitiefase
  bekend is. Niet verwijderen. Op 18 nov 2026 is `main` erin gemerged (met een merge-commit, dus niet rebasen:
  dat herschrijft de geschiedenis van de branch). Vóór het mergen na MD8: nog één keer `main` erin mergen, en de
  knock-out-schermen aanpassen aan de design pass (kaarten, labels).

## Werkafspraken

- De eigenaar (DSK) is geen ervaren programmeur: leg stappen eenvoudig uit, in het Nederlands. Alles wat DSK
  moet doen, moet in de browser kunnen (GitHub, Vercel, de site).
- Werk op een eigen branch en open een **draft-PR**. Nooit zelf mergen, nooit force-pushen, nooit rechtstreeks
  naar `main` pushen: DSK merget zelf, en een merge staat meteen live.
- Vraag eerst toestemming voor: kosten (betaalde API's), handmatig wijzigen van `src/data/odds.js` of
  `availability.js`, `.github/workflows/`, `vercel.json` of omgevingsvariabelen, en nieuwe npm-pakketten.
- Commits en PR's in het Engels, in de stijl van de bestaande geschiedenis (bv. "Odds: …").
- PR-beschrijving in het Nederlands, met de koppen **Wat verandert er voor de gebruikers**, **Technisch**,
  **Getest** en **Wat moet ik doen**, plus de link naar de Vercel-preview (de Vercel-bot plaatst die).

## Controles voor je klaar meldt

- `npm ci`, `npm test` (alles groen; 1 test staat bewust op skip), `npm run lint` (0 fouten).
- `npx vite build`. `npm run build` haalt eerst de Google Sheet op; is die geblokkeerd, gebruik dan `npx vite build`.
- Zet `src/data/players.js` terug (`git restore src/data/players.js`) tenzij de wijziging bedoeld is.
- Er is geen TypeScript, dus geen typecheck.
