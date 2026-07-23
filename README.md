# Parlay Desk — WC26 betting analytics platform

Dixon–Coles + Elo engine, honest odds (real vig), ticket builder with beam-search
"Smart" mode, correlation guard, Monte Carlo cup simulator.

## Layout
- `frontend/` — the Parlay Desk (single-file HTML app; open in any browser)
- `engine/` — Python model: Elo ratings, DC prediction, edge vs live odds
- `server/` — Flask live-odds board (The Odds API; hourly snapshot + quota guardian)
- `data/` — current Elo ratings + fixtures (JSON; refresh each round)
- `research/` — backtests on 1,900 real PL matches vs Pinnacle closing lines
- `docs/` — model math + the honest verdict

## Run
Frontend: open `frontend/index.html`.
Live server: `cd server && pip install -r requirements.txt && ODDS_API_KEY=xxx python app.py`

## The honest verdict (research/)
Backtested vs closing lines: Elo −10.0%/bet, Dixon–Coles −8.2%/bet, CLV ≈ 0.
This platform is calibration + entertainment, not an edge. Bet small.
