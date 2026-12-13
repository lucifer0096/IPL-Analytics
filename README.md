# IPL Analytics

[![CI](https://github.com/lucifer0096/IPL-Analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/lucifer0096/IPL-Analytics/actions/workflows/ci.yml)
[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://ipl-analytics.streamlit.app/)

**Live app: <https://ipl-analytics.streamlit.app/>**

Built by **Rahul Bhaskaran** (Auckland, NZ) — a data / business analyst
portfolio project: a stdlib-only Python collector that turns
ball-by-ball JSON into auditable aggregates, a Streamlit + Plotly
dashboard over the committed build, offline tests (synthetic fixtures +
AppTest renders), pinned dependencies, and CI with lint + coverage.

Every IPL season from the inaugural 2008 campaign through 2026,
built on [Cricsheet](https://cricsheet.org)'s official ball-by-ball
record (1,243 matches, 19 seasons, 813 players; committed data
generated 2026-10-16 — refreshed by rerunning one script, see
[Refreshing the data](#refreshing-the-data)).

Ten tabs, one rule: **every number is either a plain sum over the
official record or a clearly-labelled toy model.** Nothing is invented,
nothing is inferred beyond what the data carries, and when the record is
silent the UI says so.

| Tab | What it answers |
| --- | --- |
| Points Table | The official league-phase table: points, NRR with the all-out quota, league topper and season champion |
| Fixtures & Results | Every match of the season with the recorded scoreline, stage, venue and player of the match |
| Season Insights | Per-team over phases (powerplay 1-6, middle 7-15, death 16-20: runs and run rate), the all-time phase profile, and the top grounds with their most successful visitors (same-ground spellings merged) |
| Head-to-Head | All-history rivalries (franchise renames merged), most-played pairings |
| Franchises | A franchise's whole arc: every season's league position and finish, title timeline, era names, all-time record vs each opponent |
| Records & Ladder | The season's formula XI + MVP, Orange/Purple Caps, the published-weights all-time ladder, and the milestone gaps active players are sitting on |
| GOAT Rankings | All-time rankings blending **hardware** (titles, finals lost, Orange/Purple Caps, official player-of-the-match awards) with **production** (career runs/wickets, an era-par strike-rate premium and economy bonuses parred to the seasons he played), both subtotals shown; role views (batters / bowlers / all-rounders) rank within the role on the same 0-100 index |
| Player Journey | A player card (generated initials avatar on his last team's colours, career + accolades + GOAT blend) and every season he took the field: teams across eras, runs, wickets, the whole career line |
| Compare | Two players side by side: career metrics, honours, the GOAT sum per column, and runs/wickets by season overlaid |
| Season Replay | A transparent toy model: replay every league match 5,000 times from seed, playoff and title odds -- plus a backtest of the same model seeded ONLY from the prior season's NRR, scored against the real playoff teams |

## Why it looks like this

- **Official math, printed.** Points (win 2 / tie 1 each / no result 1
  each), NRR with a bowled-out side credited the full 20-over quota,
  bowler charges including wides and no-balls but not byes or leg-byes,
  wicket credit excluding run outs and retirements. Fielding credit
  goes to the first fielder listed (caught and bowled to the bowler; a
  fielderless direct-hit run out to nobody). Every formula shown in
  the UI is the formula the collector computes.
- **One published weights config.** The all-time ladder, the season XI
  and the MVP all run off `GOAT_WEIGHTS` in
  `src/collector/cricsheet.py`; the GOAT Rankings tab runs off
  `GOAT_ACCOLADES` (a hardware block plus a ROLE-GATED production
  block -- batters on runs + a strike-rate premium over his era's
  rate, bowlers on wickets + economy parred to his own era + average +
  hauls, everyone on catches, stumpings and run outs -- reported as
  two columns that sum to the score, rescaled onto a 0-100 index).
  Change a config, everything recomputes, the tests pin the schema.
- **The replay owns its label.** The Season Replay tab is a toy: team
  strength is the actual NRR gap through a logistic curve, no form,
  injuries or home advantage. It prints its method, its seed and its
  verdict -- "finished NOT as champion" when it was wrong.
- **The backtest owns its cutoff.** The same model, replayed with
  strengths from the PRIOR season's final NRR only -- nothing from the
  season being replayed -- then scored against the four teams that
  actually reached the playoffs. Average overlap: 2.11 of 4 across 18
  seasons, zero exact top fours, worst year the 2022 expansion season
  no prior table could know. The blind spot is printed, not hidden.
- **Attribution everywhere.** Data: Cricsheet (cricsheet.org),
  Open Data Commons Attribution License. Every tab carries the credit,
  as the license requires.

## Quickstart

```bash
pip install -r requirements.txt -r requirements-dev.txt

# (re)build the committed data from Cricsheet's official zip
python src/collector/cricsheet.py            # downloads + builds
python src/collector/cricsheet.py --zip PATH # or point at a saved zip

# run the app
streamlit run app/app.py

# tests (offline: synthetic Cricsheet fixtures + AppTest renders)
pytest -q
ruff check app src
```

The collector is stdlib-only; the app needs the pins in
`requirements.txt`. Both data files are committed, so a fresh clone runs
the app without the collector.

## Refreshing the data

Cricsheet republishes the zip after matches are finalized. To refresh:

```bash
python src/collector/cricsheet.py   # conditional GET: only refetches when republished
git add data/ipl_seasons.json data/ipl_players.json
git commit -m "Refresh IPL data"
```

See `docs/IPL.md` for the full formula reference and `docs/DEPLOYMENT.md`
for Streamlit Cloud setup.

## Layout

```
app/app.py                    the Streamlit app (ten tabs)
src/collector/cricsheet.py    collector + every computed aggregate
src/collector/test_cricsheet.py  synthetic-fixture tests for every rule
data/ipl_seasons.json         per-season tables, fixtures, phases, caps,
                              XI, replay + the prior-season backtest
data/ipl_players.json         registry-keyed careers + ladder scores
docs/                         formula reference, collector, deployment
```
