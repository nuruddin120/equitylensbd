# EquityLens Bangladesh v1 — static research MVP

## Deploy
1. Extract the ZIP. Create a new GitHub repository named equitylens-bangladesh.
2. Upload the extracted files (index.html must be at repository root), then commit.
3. In Vercel choose Add New > Project, import the GitHub repository.
4. Framework preset: Other. Root directory: repository root. Build command: leave empty. Output directory: `.`. No environment variables needed.
5. Deploy, then open the URL Vercel provides. Subsequent GitHub commits trigger redeployment.

Local: `npm run dev` (Python 3 required), then open http://localhost:8000. `npm test` runs the Node tests. `npm run build` checks JavaScript syntax only. Node 22 tested.

## Usage
Choose a fictional demo or add a company. Select/add annual year. Enter annual report subtotals in Raw data. Select monetary unit; shares are actual counts, per-share amounts are BDT, rates are percentage points. Blank means missing. Enter zero only when confirmed. Use three consecutive annual periods for Piotroski. Ohlson USD assets must be on the original compatible scale, entered in the selected unit; the price index is unscaled. DCF uses forecast percentages of revenue and book debt as market-debt proxy. Open calculation details for formulas and numerical inputs. Export JSON backups regularly; local browser storage is not cloud storage and is not shared between devices. Print the current view to PDF or export analysis CSV.

## Scope / limitations
This is a dependency-free HTML/CSS/JavaScript static MVP, not the requested full Next.js/TypeScript/Supabase application. It includes company and annual period CRUD, reported financial subtotals, ratio registry, all nine primary model families (basic variants), five fictional five-year datasets, basic bank metrics, six warning rules, same-sector comparison, historical tables, JSON backup/import, CSV results export and browser printing. Financial institutions have restricted model coverage. No verified DSE/CSE data feed. No authentication, server database, Excel import, complete raw line-item derivation, corporate action adjustments, quarterly/TTM, complete sector profiles, composite score, stock screener, watchlists, full scenario lab, FCFE DCF, multi-stage DDM, beta regression, private Altman variant, balance-sheet Sloan variant, complete bilingual UI or comprehensive research report. Model definitions are based on supplied specification and have not been independently source-verified. The demo dataset is illustrative, not a complete audited set of statements. No browser end-to-end or live Vercel test was performed. Do not use for investment decisions without independent validation.

## Tests
Six Node unit tests passed: normalization, P/E and dividend, missing/negative EPS, CAPM/Gordon, ROE/DuPont, Sloan. Syntax checks passed. Other models require independent reference tests before production use.
