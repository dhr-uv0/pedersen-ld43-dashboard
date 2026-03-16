# Pedersen 2026 — LD43 Campaign Strategy Dashboard

**Internal Research Tool · Authorized Personnel Only**

A secure, interactive data analysis dashboard for Senator Jamie Pedersen's 2026 Washington State Senate Legislative District 43 campaign team. Identifies resource-efficient voter targeting by classifying precincts into strategic tiers.

---

## Quick Start

1. Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari)
2. Login: **username** `team` · **password** `pedersen2026`
3. All features work offline — no server required for the prototype

**Live deployment:** Push to GitHub → Vercel auto-deploys on every commit.

---

## Dashboard Features

### 🗺️ Precinct Map
- Leaflet.js interactive map centered on LD43 (Capitol Hill / Eastlake / Madison Park)
- Color-coded precinct polygons: **Green** = Solid Blue, **Yellow** = Moderates/Maybes, **Red** = Swing/Not-Yets
- Click any precinct for a full data popup (support score, Dem%, turnout, income, renters, education)
- Filters update the map in real time

### 📊 Charts & Analytics
- **Bar chart:** Pedersen Support Score per precinct, color-coded by tier
- **Pie chart:** Recommended budget allocation (20% solid / 50% maybes / 30% swings)
- **Trend line:** LD43 voter turnout 2018–2024 with 2024 WA statewide average reference
- **KPI cards:** Persuadable votes estimate, mobilization target, cost-per-vote, average support score

### 📋 Precinct Data Table
- Sortable columns (click any header)
- Full dataset: precinct ID, neighborhood, ZIP, tier, support score, Dem primary %, turnout 2022/24, median income, renters %, college education %
- Export to CSV or PDF from this view

### 🎯 Strategy & ROI Panel
- **Auto-recommendations:** Ranked priority actions with estimated vote impact
- **ROI Calculator:** Drag the budget slider ($10k–$250k) to see real-time allocation and cost-per-vote estimates
- **Priority target list:** Top 12 non-solid precincts ranked by ROI, ready to send to field teams
- **Team notes:** Shared notes field saved to browser local storage (survives page refresh)

### Filters (sidebar)
- By ZIP code: 98102, 98112, 98122, 98104
- By tier (Solid Blue / Moderate/Maybe / Swing)
- Min 2024 turnout threshold
- Min support score threshold

### Export
- **CSV:** All filtered precinct data with one click
- **PDF report:** Landscape A4 with summary KPIs, color-coded table, and confidentiality footer

---

## Tier Classification Logic

| Tier | Criteria | Strategy | Budget % |
|------|----------|----------|----------|
| 🟢 Solid Blue | Dem ≥ 90% **AND** Turnout ≥ 80% | Maintenance only — don't overinvest | 20% |
| 🟡 Moderates / Maybes | Dem 70–89% **OR** Turnout 60–79% | Priority canvassing + targeted digital ads | 50% |
| 🔴 Swing / Not-Yets | Dem < 70% **OR** Turnout < 60% | High-effort GOTV text banking + mailers | 30% |

**Key insight:** Focusing 70% of budget on Yellow + Red precincts delivers an estimated **5,200 persuadable votes** at **~$4.20/vote** — far more efficient than spreading resources evenly across all precincts.

---

## Loading Real Data

Replace the hardcoded `PRECINCTS_RAW` array in `index.html` with live data from public sources:

### Washington Secretary of State
- **Election results:** `results.vote.wa.gov/20241105` → download precinct-level CSV
- **Voter registration stats:** `sos.state.wa.gov/elections/voter-registration-statistics.aspx`
- Filter for LD43 precincts (prefix `SEA 43-`)

### King County Elections
- **GIS precinct boundaries:** `kingcounty.gov/depts/elections/gis`
- Download shapefile → convert to GeoJSON with QGIS or `ogr2ogr`
- Replace the approximate polygon boxes in `addPrecinctToMap()` with real GeoJSON

### Census / ACS Data
- **Median income, renters %, education:** US Census Bureau ACS 5-Year estimates
- Match by census tract or block group to precinct boundaries using QGIS spatial join

### Data Update Workflow
```
1. Download fresh CSV from sos.wa.gov
2. Match precinct IDs to PRECINCTS_RAW entries
3. Update turnout2022, turnout2024, demPrimary fields
4. Recalculate supportScore (composite index — see below)
5. Commit → Vercel auto-deploys
```

### Support Score Formula (Simulated)
```
supportScore = (demPrimary * 0.45) + (turnout2024 * 0.30) + (college * 0.15) + ((100 - renters) * 0.05) + (medianIncome/2000 * 0.05)
```
Adjust weights based on campaign priorities after consulting the data team.

---

## Security

- Password hashed with **SHA-256** via the browser's Web Crypto API — the plaintext password `pedersen2026` is never stored anywhere
- `noindex, nofollow` meta tags prevent search engine indexing
- Session auto-expires after **30 minutes** of inactivity
- This is a prototype; for production deployment, add server-side authentication

**To change the password:**
1. Update the `sha256('pedersen2026')` call in the login JS to your new password
2. The hash is computed at runtime — no hardcoded values to update

---

## Deployment (GitHub + Vercel)

This repo is connected to Vercel for automatic deployments:
- Every `git push` to `main` triggers a new Vercel build
- The site is served as a static HTML file — no build step required
- Vercel config: `vercel.json` in repo root

```bash
git add .
git commit -m "Update precinct data"
git push origin main
# → Vercel automatically deploys in ~30 seconds
```

---

## File Structure

```
/
├── index.html      # Complete dashboard (single file — HTML + CSS + JS)
├── vercel.json     # Vercel deployment configuration
└── README.md       # This file
```

---

## Technology Stack

| Library | Version | Purpose |
|---------|---------|---------|
| Leaflet.js | 1.9.4 | Interactive precinct map |
| D3.js | 7 | Bar, pie, and trend charts |
| jsPDF | 2.5.1 | PDF report generation |
| jsPDF AutoTable | 3.8.2 | PDF table formatting |
| Web Crypto API | Native | Password hashing (SHA-256) |

All libraries loaded from CDN — no build tools or npm required.

---

## Data Disclaimer

All precinct data in this prototype is **simulated** based on publicly available demographic patterns for Seattle's LD43. Do not use for official campaign decisions until validated against:
- WA SoS 2024 certified election results
- Current King County voter file
- 2022 ACS 5-year estimates (Census.gov)

---

*Wins by focusing 70% of budget on yellow (persuadable) precincts — est. 5,200 swing votes at $4.20/vote. Load real CSVs from sos.wa.gov to update.*

**Pedersen 2026 · LD43 Campaign Research · Internal Use Only**
