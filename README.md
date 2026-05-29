# TMZpilot-ad-term-matcher

# ADKP Data Model Term Matcher

A browser-based tool for comparing a draft metadata template CSV against the current [AD Knowledge Portal data model](https://github.com/adknowledgeportal/data-models) (`AD.model.csv`), to find potential gaps and duplicate terms before adding new attributes or valid values to the data model.

**Live tool:** [https://tmzintel.github.io/TMZpilot-ad-term-matcher/](https://tmzintel.github.io/TMZpilot-ad-term-matcher/)

Part of the [ADKP Data Model Tooling pilot](https://tmzintel.github.io/TMZpilot-ad-metadata-dictionary/).

---

## What it does

Given a draft metadata template CSV, the tool runs three types of analysis:

1. **Gap detection** — finds attributes already in the data model that are relevant to your domain but absent from your draft
2. **Attribute duplicate detection** — finds existing model attributes that may be the same as or equivalent to new attributes in your draft
3. **Enum / valid value duplicate detection** — finds existing model valid values that may match or be synonymous with new enum values in your draft

Results are sorted by confidence (high → medium) and displayed in a tabbed interface.

---

## Usage

1. Open the [live tool](https://tmzintel.github.io/TMZpilot-ad-term-matcher/)
2. Enter your Anthropic API key (stored in `localStorage`, never sent anywhere except the Anthropic API)
3. Paste your draft template CSV
4. Set a domain context (e.g. `immunoassay, ELISA, Luminex`)
5. Click **Analyze draft**

### Expected CSV format

| Column | Required | Notes |
|--------|----------|-------|
| `Attribute` | Yes | Column name must start with `Attribute` (case-insensitive) |
| `Description` | Recommended | Any column containing `desc` (case-insensitive) |
| `Valid Values` | Optional | Any column matching `valid val`; values can be `;` or `,` separated |

Extra columns are ignored. Column order doesn't matter.

---

## How it works

- Fetches `AD.model.csv` live from the [adknowledgeportal/data-models](https://github.com/adknowledgeportal/data-models) repo via the GitHub Contents API
- Splits model attributes (~1,400) and valid values (~thousands) into chunks
- Sends each chunk alongside your draft terms to `claude-sonnet-4` via the Anthropic API
- Merges and sorts results by confidence

**Runtime:** approximately 1–3 minutes depending on draft size and number of valid values.

---

## API key

This tool requires an Anthropic API key to run the semantic analysis. The key is:
- Entered once via the input at the top of the page
- Stored in your browser's `localStorage`
- Sent only to `api.anthropic.com` — never to any other server
- Cleared when you clear your browser storage

If you don't have an API key, you can create one at [console.anthropic.com](https://console.anthropic.com).

---

## Deployment

This is a fully static single-file tool — no build step, no dependencies, no server.

To deploy your own copy:
1. Fork this repo
2. Enable GitHub Pages on the `main` branch (Settings → Pages → Deploy from branch → `main` / `/ (root)`)
3. The tool will be live at `https://<your-username>.github.io/<repo-name>/`

---

## Related tools

- [TMZpilot-ad-metadata-dictionary](https://github.com/tmzintel/TMZpilot-ad-metadata-dictionary) — browsable dictionary of the current AD.model.csv
- [adknowledgeportal/data-models](https://github.com/adknowledgeportal/data-models) — the source data model
