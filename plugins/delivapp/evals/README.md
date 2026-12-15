# Evals

Cases for `claude plugin eval` (Claude Code 2.1.269+). Each folder is one case: `prompt.md` (the merchant's
question and run settings) and `graders/` (what must hold).

Run them from the repository root:

```
claude plugin eval ./plugins/delivapp --ablation none --trust-plugin --no-publish
```

- `--ablation none`: one arm only. Tool graders on the plugin's own MCP would fail in a run without the plugin and
  distort the delta.
- One case: `--case week-summary-he`. A quick check: `--tag smoke`.
- Results: `plugins/delivapp/evals/results/<timestamp>/report.html` (not committed).
- On Windows PowerShell, call `claude.cmd`. The `claude.ps1` wrapper is blocked when script execution is off.

## The mock analytics server

The run does not reach DelivApp. The plugin's servers are replaced by mocks in `mocks/delivapp-analytics/`:
- `_tools.json`: the real tool list (names, descriptions, input schemas).
- `analytics_whoami.md`, `analytics_get_catalog.md`, `analytics_get_dashboard.md`: fixed answers. The catalogue
  is generated from the analytics seed (Hermes `AnalyticsJobExecutor/SeedData`) for the entities the reports skill
  uses.
- `analytics_query.md`, `analytics_get_dimension_values.md`: an agent mock. A model plays the server for "Shuk
  Grill", a made-up two-branch restaurant (today 2026-12-15), and answers in the real server's JSON shape.
- `.replay/`: recorded agent-mock answers. A run replays them without a model call, and answers only questions it
  has not seen. To refresh them after changing the profile, delete `.replay/`, run once, and adopt the recordings
  listed in `results/<timestamp>/mock-recordings/ADOPT.txt`, checking each file's hash.

The data is synthetic: never put a real account's figures here, because this repository is to become public.
`delivapp-config` has no mock, so it does not start and a run cannot change anything.

**Why not production.** With `--mocks off` the real servers start, but the run's temporary Claude profile has no
DelivApp sign-in (they come up `needs-auth`), so the model never reaches the data. Check real data by hand: ask a
few of these questions in Claude with the plugin installed.

## Cases (delivapp-reports)

| Case | Checks |
|---|---|
| `week-summary-en` / `week-summary-he` | skill fires, `whoami` before the query, revenue with comparison, exact period, answer language, no metric keys |
| `top-dishes` | product query, at most 10 rows, period |
| `today-not-final` | says that today's figures are not final |
| `courier-cost-he` | courier cost and hours, in Hebrew |
| `delivery-times` | minutes, not seconds |
| `suggest-not-change` | at most two suggestions, offered and not applied |
