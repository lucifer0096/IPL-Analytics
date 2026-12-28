# IPL Analytics — agent instructions

Every IPL season (2008 → latest) from Cricsheet's official ball-by-ball record, presented in a 10-tab Streamlit dashboard.

## Layout
- `src/collector/cricsheet.py` — stdlib-only collector/loader (`--zip PATH`, `--no-download`; cache in `.cricsheet/`)
- `app/app.py` — the whole dashboard (points table, fixtures, season insights, head-to-head, franchises, records/ladder, …)
- `docs/` — COLLECTOR.md, IPL.md, DEPLOYMENT.md

## Commands
```bash
pip install -r requirements.txt -r requirements-dev.txt
streamlit run app/app.py
python src/collector/cricsheet.py       # refresh from Cricsheet (network) or --zip/--no-download for local cache
pytest -q                               # all offline: synthetic fixtures + committed-data render checks
ruff check app src
```

## Rules
- One rule: every number is a plain sum over the official record or a clearly-labelled toy model. Never invent data or infer beyond the record; when the record is silent, the UI says so.
- The collector stays stdlib-only — only the app may use third-party packages.
- Franchise renames and same-ground spelling merges are intentional logic — check tests before "simplifying" them.
- `requirements.txt` / `requirements-dev.txt` pins mirror FPL/NBA-Analytics — edit `requirements.in` floors first, re-resolve both pin files, and mirror shared-package changes in siblings.
- Verify with `pytest -q` + `ruff check app src` (or `/check`).

## OpenCode setup in this repo
- `.opencode/agents/sports-analyst.md` — IPL/Cricsheet specialist
- `.opencode/commands/check.md` — `/check` runs offline tests + lint
- Global agents also apply: `scout`, `reviewer`, `job-hunter`
