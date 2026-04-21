# Osasuna: Home vs. Away Analysis (2024/25)

A data analysis of the largest home/away performance gap in Europe's top 5 leagues during the 2024/25 season — and an investigation into *why* the team responsible, **CA Osasuna**, was so much worse on the road.

> **TL;DR** — Across the Premier League, La Liga, Serie A, Bundesliga, and Ligue 1, **Osasuna had the biggest home-vs-away gap of any club: 1.05 points per game**. They earned 36 points at home (6th in La Liga) and just 16 away (15th). The drop-off can't be fully explained by chance creation — it's largely a **finishing problem**, and it's concentrated in one player.

---

## Headline findings

### 1. Osasuna had the worst away-vs-home split in Europe's top 5 leagues

| League | Worst-affected team | Home PPG | Away PPG | Gap |
|---|---|---|---|---|
| **La Liga** | **Osasuna** | **1.89** | **0.84** | **1.05** |
| Ligue 1 | Monaco | 2.29 | 1.29 | 1.00 |
| Bundesliga | Dortmund | 2.12 | 1.24 | 0.88 |
| Serie A | Fiorentina | 2.11 | 1.32 | 0.79 |
| Premier League | Aston Villa | 2.11 | 1.37 | 0.74 |

Two ways to read Osasuna's season:

- **At home:** 10W-6D-3L, 36 points → would finish **6th** in La Liga (Europa League form).
- **Away:** 2W-10D-7L, 16 points → would finish **15th** (relegation-zone form).

### 2. They created chances away from home — they just didn't take them

Totals across the season (Osasuna only):

| Metric | Home | Away |
|---|---|---|
| Goals For | 33 | 15 |
| Shots | 227 | 182 |
| Shots on Target | 74 | 49 |
| xG | 25.0 | 18.8 |
| npxG | 20.2 | 17.5 |
| Shot-Creating Actions | 398 | 328 |
| **Goal-Creating Actions** | **56** | **26** |

Shot volume drops ~20% on the road, but **goals drop by more than half**. Their non-penalty xG only falls from 20.2 to 17.5 — they were generating reasonable chances away, just not converting them.

### 3. The story narrows to one striker: Ante Budimir

Budimir's per-venue totals (similar minutes, similar shot volume):

| Metric | Home | Away |
|---|---|---|
| Minutes | 1,613 | 1,339 |
| Shots | 51 | 40 |
| Shots on Target | 15 | 14 |
| **npxG** | **5.9** | **6.1** |
| **Goals** | **15** | **6** |

**His underlying performance was virtually identical home and away** (npxG 5.9 vs 6.1) — but he scored 15 at home and 6 on the road. That's a striker overperforming his expected goals by ~9 at home and underperforming by ~0 on the road. Whatever the cause (crowd, finishing variance, opponent pressure, set-piece deliveries), the gap doesn't show up in his shot quality.

---

## Method

The analysis works top-down through three levels:

1. **League level** — for each of the top 5 leagues, merge home and away tables on `Squad`, compute points-per-game differentials, and rank.
2. **Team level** — once Osasuna is identified as the worst case, pull their per-match shooting and shot-creation data from FBref. Aggregate by venue and split by result to see whether the home/away gap is driven by chance creation or finishing.
3. **Player level** — drill into Ante Budimir's per-match log to test whether team-level finishing differences are concentrated in one player.

This progressive narrowing — league → team → player — is the part of the project I'd most want a reviewer to look at.

## Tech stack

- **Python** (pandas) for data wrangling
- **matplotlib / seaborn** for visualization
- **Jupyter Notebook** for the analysis narrative

## Data

All data was scraped from [FBref.com](https://fbref.com/) for the **2024/25** season:

- League standings split by venue, for the top 5 European leagues
- Per-match shooting and shot-creation logs for Osasuna
- Per-match player log for Ante Budimir

Files are stored as CSVs in [`data/`](data/).

## Reproducing the analysis

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Open the notebook
jupyter notebook home_vs_away.ipynb
```

Run the cells top to bottom. The notebook is self-contained and reads directly from `data/`.

## What I'd do next

A few honest limitations and follow-ups, listed because they're the kind of thing I'd want to discuss in an interview:

- **Sample size.** 19 away matches is a small sample — Budimir's home/away xG conversion split could partly be variance. A multi-season comparison would tighten the story.
- **Opponent strength.** I didn't control for fixture difficulty. If Osasuna's home schedule was systematically softer (it wasn't, but this should be confirmed), the home PPG is inflated.
- **Game state.** Splitting xG by score state (leading vs. trailing) would clarify whether Osasuna's away chances came mostly when they were already losing — i.e., low-quality chase-the-game shots.
- **Set pieces.** El Sadar is famous for its atmosphere on set pieces. Splitting goals by open-play vs. dead-ball would test whether the home edge is structural (set-piece routines, crowd-influenced refereeing) rather than psychological.
- **Visualization.** The notebook leans on tables; production-grade portfolio work would include shot maps and a per-90 dashboard.

---

*This was a personal project to practice end-to-end exploratory data analysis on a question I was genuinely curious about. Feedback welcome.*
