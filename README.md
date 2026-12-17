# UCL Winner Model 2026-27

A model that rates all 36 Champions League teams using only this season's stats, to estimate which team is most likely to win the 2026-27 title. I update it after every matchday and will compare my predictions with the real result at the end of the season.

## Status

Work in progress. Last update: after Matchday 6.

- [x] Data collection (after Matchday 6)
- [x] Data cleaning (Excel)
- [x] Feature engineering (pandas)
- [x] Team strength score (v1: hand-picked weights)
- [ ] Learn the weights from match results
- [ ] Match predictions and tournament simulation

## Data

- Source: FBref.com (Sports Reference), the only source, so team names match across all tables
- 36 teams, 18 columns, 6 games per team
- Columns: squad info (players used, age, possession), attack (goals, assists, shots, shots on target, penalties), discipline (yellow and red cards), results (W, D, L, goals for, goals against), and recent form (last 5 results in all competitions)

## Project structure

```
ucl-winner-model/
├── data/         # cleaned CSV files
└── notebooks/    # exploration notebooks
```

## How to run

```
python3 -m venv .venv
source .venv/bin/activate
pip install pandas ipykernel
```

Then open `notebooks/01_explore.ipynb` and choose the `.venv` kernel.

## What I learned so far

- One stat alone can mislead. Shakhtar conceded the fewest goals (5), but scored only 7 and won only 2 games. That's why I build new features like goal difference instead of ranking by one column.
- Code can run with no error and still be wrong. My first goal difference column was all zeros because I subtracted a column from itself. Now I check one team by hand after every new column.
- Don't trust column names. Gls and GF look the same, but GF includes opponent own goals. I compared the numbers before deciding which one to use.
- Only 6 games per team means the model will be shaky for now. The goal is probabilities, not certainties.