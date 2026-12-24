# CSPL Auction site — handover notes

Give this file to anyone (or any AI assistant) taking over or copying the project.

## What it is
A single-page website for the CS Premier League (CSPL): home page, player tracker, team records,
player cards, scouting reports and a live auction for 2 teams (CS VIKINGS, Cool Finishers).
No server and no build step: plain HTML + JavaScript + data files. Hosted on GitHub Pages.

- Live site: https://lonewolfranger1808.github.io/cspl-auction/
- Public repo (site only): https://github.com/Lonewolfranger1808/cspl-auction

## Files in the public repo
| Path | What it is |
|---|---|
| `index.html` | The whole app (HTML, CSS, JS in one file). Tabs: Home, Auction, Players, Teams, List, Setup |
| `data/stats.js` | `window.CRIC_STATS` — career stats per player (keyed by lowercase auction name) |
| `data/analysis.js` | `window.CRIC_ANALYSIS` — scouting report per player (strengths, weak spots, charts data, titles, awards) |
| `data/home.js` | `window.CSPL_HOME` — player tracker cards, team records, team top 5s, totals |
| `photos/<Player Name>.jpg` | Player photos. File name must match the player name exactly ("/" becomes "-") |
| `logos/<Team Name>.png` | Team logos. Must match team names exactly: `CS VIKINGS.png`, `Cool Finishers.png` |
| `assets/` | Fonts (Barlow Condensed, Inter; SIL OFL) and `ground.jpg` hero photo |

## Where things live in index.html
- `const ROSTER = [...]` — the 44 players: `[name, role, pool note, base price]`. Bump `ROSTER_VERSION` after editing.
- `defaultState()` — purse (₹1 Cr), base price, squad size, timer, bid steps, team names and colours.
- `viewHome()` — home page. `homeTracker()` — tracker. `reportView()` — scouting report.
- `viewAuction()`, `bid()`, `sold()`, `unsold()`, `undo()` — auction logic.
- Theme colours: `:root{--bg ... --accent:#F5B820 ...}` (navy + gold).
- Animations: `animateView()` and the `/* ===== animation ===== */` CSS block. Respects "reduce motion".
- Auction progress is saved in the browser (`localStorage` key `cspl-auction-v1`). Setup > Reset everything clears it.

## Data pipeline (NOT in the public repo — on the owner's PC in `tools/` and `data/`)
Data comes from CricHeroes' unofficial website API (public data, no login). It may break or be blocked.
Order of scripts:
1. `cricheroes_scraper.py <team id> --all-stats` — team members + stats → `data/*.csv` (teams 3355087, 3273707)
2. `fetch_players.py` — single players from `data/extra_players.txt`
3. `build_stats.py` — CSVs + `data/player_map.json` (auction name → CricHeroes ID) → `data/stats.js`
4. `fetch_photos.py` — profile photos (never overwrites hand-added photos)
5. `deep_dive.py` — last 40 scorecards per player: dismissals, pace/spin, spells → `data/deep.json`
6. `build_home.py` — tracker, team records, team top 5 → `data/home.js`, `data/team_caps.json`
7. `bowling_feats.py` — hat-tricks and best spells → `data/bowling_feats.json`
8. `build_analysis.py` — scouting reports → `data/analysis.js`
9. `build_site.py` + `publish.ps1` — builds the public copy in `site/` (strips Regular/Irregular labels) and pushes to GitHub

`weekly_update.ps1` runs steps 1–9; a Windows scheduled task runs it every Monday 1 PM IST.
Hand-edited facts: `data/manual_titles.json` (results decided off the field), `data/manual_awards.json`
(awards CricHeroes doesn't have).

## Rules that matter
- Regular/Irregular is for organisers only: shown on screen nowhere; `build_site.py` removes it from the public copy.
- Batters/keepers never get bowling comments; bowlers never get batting comments.
- Every player gets at least one positive and one weak spot; no generic filler.
- Don't invent stats. Missing data shows "—" or "No stats yet".

## Copying it to another site (e.g. cricketsainagar.in)
Easiest: point the domain at this repo (remove the custom domain in the other repo's Settings > Pages,
add it here). Or download this repo as ZIP and upload it to the other repo, keeping that repo's `CNAME` file.
