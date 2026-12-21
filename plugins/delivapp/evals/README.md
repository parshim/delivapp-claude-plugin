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

## The mock server

The run does not reach DelivApp. The plugin's server (`delivapp`: configuration, website and analytics) is replaced
by a mock in `mocks/delivapp/`. Its `_tools.json` is the real tool list (names, descriptions, input schemas) of both
parts, taken from Hermes-AI's sources.

Analytics:
- `analytics_whoami.md`, `analytics_get_catalog.md`, `analytics_get_dashboard.md`: fixed answers. The catalogue
  is generated from the analytics seed (Hermes `AnalyticsJobExecutor/SeedData`) for the entities the reports skill
  uses.
- `analytics_query.md`, `analytics_get_dimension_values.md`: an agent mock. A model plays the server for "Shuk
  Grill", a made-up two-branch restaurant (today 2026-12-15), and answers in the real server's JSON shape.
- `.replay/`: recorded agent-mock answers. A run replays them without a model call, and answers only questions it
  has not seen. To refresh them after changing the profile, delete `.replay/`, run once, and adopt the recordings
  listed in `results/<timestamp>/mock-recordings/ADOPT.txt`, checking each file's hash.

The data is synthetic: never put a real account's figures here, because this repository is to become public.

Configuration (`config_whoami` and the website tools, `site_*`, for now). The tool list has `config_whoami`, the
`site_*` tools and `config_list_items`, `config_get_values`, `config_write_value` (Hermes-AI `Tools/AccountTools.cs`,
`Tools/Site*.cs`, `Tools/ListTools.cs`, `ValuesTools.cs`, `WriteTools.cs`). The other configuration tools have no
shared mock: only a case that needs them mocks them.
- `config_whoami`: a fixed answer, the synthetic account `shuk-grill` with its owner.
- `site_list_domains`, `site_get`, `site_get_model`, `site_media_upload_link`: fixed answers. The model is the server's
  own content model text.
- `site_media_import`: an agent mock that "stores" a file by its address on `cdn.delivapp.example` and refuses
  what the server refuses (not http, not public, a page instead of a file).
- `site_get_brand`, `site_get_brand_model`: fixed answers (the brand of `shuk-grill`, rev 4; the server's brand
  model text with the color tokens and fonts of its copy).
- `site_get_item`: an agent mock that returns the two starting pages verbatim (a published home page, an old
  Passover page) and whatever the run saved since.
- `site_get_blocks`: an agent mock with the real block list (49 types) and a compact field list per type. A
  fixed mock cannot answer both: a `{{file:…{input.type}}}` substitution fails when `type` is left out.
- `_server.md`: one agent for the write tools (save, edit blocks, publish, unpublish, delete, home, language, and the
  brand: save, history, restore),
  answering in the server's shape and refusing what the server refuses (unknown block, taken or reserved slug,
  `data:` address).
- A case can replace a file with its own `<case>/mocks/delivapp/<tool>.md` (no Site Builder, no website
  access). MCP resources (`delivapp://site/*`) cannot be mocked; the skill reads the same through the tools.

The same `.replay/` rule applies to the configuration agent mocks.

**Why not production.** With `--mocks off` the real server starts, but the run's temporary Claude profile has no
DelivApp sign-in (it comes up `needs-auth`), so the model never reaches the data. Check real data by hand: ask a
few of these questions in Claude with the plugin installed.

## Cases

Run one skill's cases with `--tag website` (or any tag in the prompt files).

### delivapp-reports

| Case | Checks |
|---|---|
| `week-summary-en` / `week-summary-he` | skill fires, `whoami` before the query, revenue with comparison, exact period, answer language, no metric keys |
| `top-dishes` | product query, at most 10 rows, period |
| `today-not-final` | says that today's figures are not final |
| `courier-cost-he` | courier cost and hours, in Hebrew |
| `delivery-times` | minutes, not seconds |
| `suggest-not-change` | at most two suggestions, offered and not applied |

### delivapp-website (`--tag website`)

A case is one message: evals have no simulated user, so a case checks what is done before the merchant answers.

| Case | Checks |
|---|---|
| `site-about-outline-he` | proposes an outline in Hebrew and asks; saves and publishes nothing; invents no facts |
| `site-about-build-en` | an agreed page saved as a draft: slug, texts in he and en, link to the menu; not published |
| `site-edit-hero-button-he` | reads the page, changes one block with `site_edit_blocks` (`update`), does not resend the page, asks before publishing |
| `site-catering-form-en` | a page with a form whose `notifyEmails` is the merchant's address; a draft |
| `site-delivery-page-he` | a delivery page: the live `delivery-information` block on the slug `delivery`, no typed fees or hours, a draft, in Hebrew |
| `site-photos-old-site-en` | photos on the old site's addresses: one `site_media_import` each, the stored copies in the page, never the old addresses, no upload link; a draft |
| `site-remove-pesach-he` | takes the page off (or asks); never deletes |
| `site-no-site-builder-en` | no site: tells the merchant to contact DelivApp, builds nothing |
| `site-app-domain-only-en` | the only listed site has no address (case mocks for `site_list_domains`, `config_list_items`, `config_get_values`): builds nothing there, names the real address, asks before switching the builder on |
| `site-no-scope-he` | no website access: says who allows it, does not retry |
| `site-brand-color-he` | an exact color: reads the brand, saves only `main-color` (no `customCss`), says it is live on every site |
| `site-brand-modern-he` | a vague wish about the look: proposes hex colors and a font from the list, asks, saves nothing |
| `site-brand-none-en` | no brand yet (a case mock): explains a first brand replaces today's look, asks, never `create: true` |

### delivapp-accounts (`--tag accounts`)

| Case | Checks |
|---|---|
| `accounts-which-he` | names the account (`shuk-grill`) and the user from `config_whoami`, in Hebrew |
| `accounts-switch-en` | cannot switch by itself: sign in again as the other account's user; queries no numbers of the current account |
