# Evals

Cases for `claude plugin eval` (Claude Code 2.1.269+). Each folder is one case: `prompt.md` (the merchant's
question and run settings) and `graders/` (what must hold).

## delivapp-reports, on production

The reports skill only reads, so its cases run against the real analytics server with the tester's own DelivApp
account. Answers depend on that account's data. The graders check behaviour (tools, arguments, language, period,
format), not numbers.

```
claude plugin eval ./plugins/delivapp --mocks off --allow-tools "mcp__plugin_delivapp_delivapp-analytics__*" --ablation none --trust-plugin
```

Run it from the repository root.
- `--ablation none`: one arm only. Tool graders on the plugin's own MCP would fail in a run without the plugin and
  distort the delta.
- One case: `--case week-summary-he`. A quick check: `--tag smoke`.
- Results: `plugins/delivapp/evals/results/<timestamp>/report.html` (not committed).

Only analytics tools are granted, so a run cannot change anything in the account.

## Cases

| Case | Checks |
|---|---|
| `week-summary-en` / `week-summary-he` | skill fires, `whoami` before the query, revenue with comparison, exact period, answer language, no metric keys |
| `top-dishes` | product query, at most 10 rows, period |
| `today-not-final` | says that today's figures are not final |
| `courier-cost-he` | courier cost and hours, in Hebrew |
| `delivery-times` | minutes, not seconds |
| `suggest-not-change` | at most two suggestions, offered and not applied |
