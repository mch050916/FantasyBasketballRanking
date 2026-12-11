# DURANT Fantasy Basketball Ranker

![License: MIT](https://img.shields.io/badge/license-MIT-green)

A ranking and in-season toolkit for a 14-category head-to-head fantasy basketball league. It scores players with DURANT (Dynamic Unbiased Rankings Applying Normalised Transformations), a z-score that also penalises week-to-week volatility, then turns those scores into a draft board, a trade analyzer and season simulations.

Built for my own 10-team league, which scores double-doubles, triple-doubles, personal fouls and technicals on top of the usual stats, so Yahoo's default rankings don't fit it.

**Stack:** Python · pandas · NumPy · SciPy · nba_api · Basketball Reference data · Yahoo Fantasy API

![Draft board: players ranked by DURANT score with per-category values](docs/screenshots/draft-board.png)

## What it does

- **Rankings.** Projects every player's per-game output from three seasons of game logs and scores them across all 14 categories. Output goes to the console and to `durant_rankings_2026_27.csv`, plus a separate rookie list.
- **Draft board.** A single offline HTML file: search, filter by position, sort by any category, and click a rank to mark a player drafted. During a Yahoo draft it can mark picks automatically.
- **Trade analyzer and finder.** Scores a two-team trade by how it changes each side's expected categories won per week, or searches every 1-for-1 swap for trades that help both teams.
- **Season tools.** Punt planner, projected standings from the real schedule, championship odds (Monte Carlo), buy-low/sell-high from this season's game logs, and weekly schedule strength.
- **Dashboard.** `scripts/serve_dashboard.py` puts every in-season tool behind a form on a local web page instead of a command line.
- **Backtests.** A walk-forward harness projects each past season using only earlier data and scores the result against what actually happened.

## How the score works

Yahoo uses plain z-scores: how far a player sits above the league average. DURANT divides by a bigger number when the player is inconsistent:

```
G = (player_stat − league_mean) / √(σ² + κ · τ²)
```

- **σ**: standard deviation across the rostered player pool
- **τ**: the player's own week-to-week variance in that category
- **κ**: a roster-size factor, `1 + 1/roster_size`

A player who scores 30 one week and 8 the next has the same average as a steady 19-point scorer, but in head-to-head the 8-point week usually loses you the category. DURANT ranks the steady player higher.

The league's 14 categories:

| Category | Better | Notes |
|---|---|---|
| FGM, FTM, 3PTM, PTS, REB, AST, ST, BLK | High | |
| FG% | High | Weighted by attempts |
| DD, TD | High | Double- and triple-doubles per game |
| TO, PF | Low | |
| TECH | Low | Estimated from foul rate |

Flagrant fouls were dropped: the NBA API has no reliable per-player source, and giving everyone the same value just produces a score of zero for all of them.

## Run it locally

You need Python 3.10+.

```bash
git clone https://github.com/mch050916/FantasyBasketballRanking
cd FantasyBasketballRanking
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

python main.py                         # rankings (first run fetches game logs, ~6–8 min, then cached)
python scripts/build_draft_board.py    # writes draft_board_2026_27.html
python scripts/serve_dashboard.py      # in-season tools at http://localhost:8731
```

Trade and season tools need every team's roster: copy `rosters_example.csv` to `rosters.csv` and fill it in. For example:

```bash
python scripts/analyze_trade.py --team "Chester" --partner "Bob" \
    --give "Jalen Johnson,Kyrie Irving" --get "Alperen Sengun"
```

To sync picks from a Yahoo draft room, run `scripts/setup_yahoo_oauth.sh` once, serve the board with `python3 -m http.server 8000`, open it at `http://localhost:8000/draft_board_2026_27.html`, and run `python3 scripts/live_draft_sync.py` in a second terminal. Picks it can't match to a name show up as a toast so you can mark them by hand.

### New season

1. Download the season totals CSV from [Basketball Reference](https://www.basketball-reference.com/leagues/NBA_2025_totals.html) (Share → CSV) into the project root.
2. Update `game_log_seasons` and the season-totals file list in `config.py`, most recent first.
3. Delete `game_log_cache.pkl` and `tech_cache.pkl`, then run `python main.py`.

Category weights, league size and roster settings all live in `config.py`. FG% and TO are discounted to 0.5 and ST, BLK, 3PTM, DD and TD to 0.8, because those categories swing a lot from week to week.

## Tests

```bash
python -m pytest tests
```

About 400 tests cover the data loading, the DURANT model, the head-to-head simulator, the trade tools, the dashboard and the backtest harness. `main.py` also compares its output with Yahoo's real 2024-25 9-category rankings (`actual_9cat_24_25.csv`) as a rough check: Spearman correlation, share within ±5 ranks, and mean absolute error.

## Layout

```
main.py              entry point: load data, project, score, save rankings
config.py            league settings, category weights, seasons
data.py              Basketball Reference CSVs + NBA API game logs (cached)
model.py             projections, τ and DURANT scores
h2h_sim.py           simulated weeks, resampled from real game logs
trade.py             expected categories won, matchup win rates
backtest.py          walk-forward backtests
dashboard_server.py  form → CLI arguments for the local dashboard
scripts/             draft board, Yahoo sync, trade and season tools
tests/               unit and regression tests
docs/                design decisions and research notes
```

## Known limits

- The simulator resamples each player's real past weeks rather than assuming a normal distribution, so players with few games in the cache get thin samples.
- Technical fouls are estimated from foul rate, not measured.
- Tuned for one league's 14 categories. Another format needs changes in `config.py`.
