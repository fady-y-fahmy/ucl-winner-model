# UCL Winner Model 2026-27

A model that rates all 36 Champions League teams using only this season's stats, to estimate which team is most likely to win the 2026-27 title. I update it after every matchday and will compare my predictions with the real result at the end of the season.

## Status

Work in progress. Last update: after Matchday 6.

- [x] Data collection (after Matchday 6)
- [x] Data cleaning (Excel, then pandas)
- [x] Feature engineering (pandas)
- [x] Team strength score (v1: hand-picked weights)
- [x] Per-team match logs with shots, checked against season totals
- [x] Test my weights on matches the model has not seen (v2)
- [ ] Add home advantage and test on more rounds (walk-forward)
- [ ] Learn the weights from match results
- [ ] Match predictions and tournament simulation

## First test result

The model only sees rounds 1-4, then predicts rounds 5-6 (36 matches). The team with the higher score is the pick. Win = 1, draw = 0.5, loss = 0.

| Model | Score | Accuracy |
|---|---|---|
| My weights | 20.5 / 36 | 57% |
| "Home team always wins" | 19.5 / 36 | 54% |

My weights beat the simple baseline by one point. With only 36 matches, that gap could be luck, so I can't call it a real improvement yet.

## Data

- Source: FBref.com (Sports Reference), the only source, so team names match across all tables
- `UCL_MD6_clean.csv`: one row per team, season totals after Matchday 6 (36 teams, 18 columns)
- `ucl_fixtures_raw.csv`: all league phase fixtures and results
- `ucl_matchlogs_clean.csv`: one row per team per match (216 rows), with goals, shots, shots on target, and the opponent's shots
- Every team's match-by-match totals were checked against the season totals and the fixture results. All 36 teams match.

## Project structure

```
ucl-winner-model/
├── data/         # raw and cleaned CSV files
└── notebooks/
    ├── 01_explore.ipynb   # v1: season totals, features, hand-picked weights
    └── 03_model.ipynb     # v2: match logs, team table up to round N, test
```

## How to run

```
python3 -m venv .venv
source .venv/bin/activate
pip install pandas ipykernel
```

Then open a notebook in `notebooks/` and choose the `.venv` kernel.

## What I learned so far

- One stat alone can mislead. Shakhtar conceded the fewest goals (5), but scored only 7 and won only 2 games. That's why I build new features like goal difference instead of ranking by one column.
- Code can run with no error and still be wrong. My first goal difference column was all zeros because I subtracted a column from itself. Now I check one team by hand after every new column.
- Don't trust column names. Gls and GF look the same, but GF includes opponent own goals. I compared the numbers before deciding which one to use.
- A model must be tested on matches it has never seen. Season totals already contain the results I wanted to predict (data leakage), so I rebuilt the data match by match and split it by time: past rounds to learn, later rounds to test.
- Always compare with a simple baseline. Home teams lost only 11 of 36 matches, so "home team always wins" is harder to beat than I expected. My model doesn't use home advantage yet.
- Only 6 games per team means the model will be shaky for now. The goal is probabilities, not certainties.