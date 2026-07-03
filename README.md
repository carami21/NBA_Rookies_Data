# NBA 2026 Draft Class — Power BI Dashboard

Designed and built a portfolio-grade Power BI dashboard for the 2026 NBA Draft class. Collected and cleaned a 60-player dataset by scraping ESPN, CBS Sports, and Wikipedia — covering pick order, college stats (PPG/RPG/APG/FG%), physical measurements, and pre-draft rankings. Built a DAX measure library, custom dark theme, and a dynamic rookie profile card driven by a player name slicer. Pages include a draft class overview with scatter plots and bar charts, a toggleable player profile card with stat-vs-class-average comparisons, a team breakdown view, and statistical leaderboard pages.

---

## Files

| File | Description |
|------|-------------|
| `nba_2026_draft_class.csv` | Master dataset — all 60 picks with college stats |
| `NBA_Theme_Dark.json` | Custom Power BI dark theme (import via View → Themes) |
| `DAX_Measures.txt` | All DAX measures + Power Query M code |
| `screenshots/` | Dashboard page exports (added after .pbix build) |

---

## Dataset

**Source:** ESPN (draft order) · CBS Sports (college stats) · Wikipedia (confirmations)  
**Coverage:** All 60 picks, both rounds · 54/60 players with real college stats · 6 international pros with blank stats (expected — no NCAA data)

| Column | Description |
|--------|-------------|
| `pick_overall` | Overall pick number (1–60) |
| `round` | 1 or 2 |
| `team` | NBA franchise |
| `player_name` | Full name |
| `position` | PG / SG / SF / PF / C |
| `college_country` | College or home country |
| `height` | e.g. 6-9 |
| `weight_lbs` | Weight in pounds |
| `ppg` | Points per game (2025-26 college season) |
| `rpg` | Rebounds per game |
| `apg` | Assists per game |
| `fg_pct` | Field goal % (e.g. 51.0 = 51%) |
| `predraft_rank_cbs` | CBS Sports pre-draft ranking |
| `team_primary_hex` | Team primary color for conditional formatting |

---

## Dashboard Pages

- **Page 1 — Draft Class Overview:** Cards, picks by team, picks by position, scatter plot of pick # vs PPG
- **Page 2 — Rookie Profile Card:** Player name slicer updates all visuals — pick, team, stats vs class average, physical profile
- **Page 3 — Team Breakdown:** Filter by franchise, view all picks and aggregate stats
- **Page 4 — Statistical Leaders:** Top 10 by PPG, RPG, APG, and pre-draft ranking

**Theme:** Dark navy/black background · NBA red (#E3191E) and gold (#F9A31B) accents · Segoe UI · Desktop only (1920×1080)

---

## How to Use

1. Open Power BI Desktop (Windows)
2. **Home → Get Data → Text/CSV** → select `nba_2026_draft_class.csv`
3. Paste the Power Query M code from `DAX_Measures.txt` to set column types
4. **View → Themes → Browse** → select `NBA_Theme_Dark.json`
5. Create DAX measures from `DAX_Measures.txt` and build pages per the inline comments

To refresh with Summer League stats: add `summer_ppg`, `summer_rpg`, `summer_apg`, `summer_gp` columns to the CSV and hit **Home → Refresh** in Power BI.
