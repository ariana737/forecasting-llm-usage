# OpenRouter usage collector

Daily collection of LLM usage and model metadata from OpenRouter, for my final year project on forecasting LLM usage with time-series foundation models.

Every day a GitHub Action downloads:

| Folder | What | Named by |
| --- | --- | --- |
| `data/raw/rankings/` | daily tokens for the top 50 models + an "other" row | the day it describes |
| `data/raw/models/` | full model catalog: prices, listing date (`created`), free variants | the day it was downloaded |
| `data/raw/endpoints/` | providers, prices and uptime for each top-50 model | the day it was downloaded |

Files are gzip-compressed JSON. The last 3 days of rankings are re-downloaded on every run, in case OpenRouter restates them; git history keeps the older versions.

Data source: OpenRouter, CC BY 4.0. Cite as "Source: OpenRouter (openrouter.ai/rankings), as of {date}".

## Setup

1. Create an API key on OpenRouter (Settings → API keys).
2. In this repository: **Settings → Secrets and variables → Actions → New repository secret**. Name it `OPENROUTER_API_KEY` and paste the key. Never put the key in the code.
3. **Actions** tab → enable workflows if asked → open **Collect OpenRouter data** → **Run workflow**, and enter `2025-01-01` in the backfill field. This downloads the whole usage history once.
4. Check that `data/raw/` appeared in the repository. After that the workflow runs by itself every day at 03:17 UTC.

If the commit step fails with a permission error: **Settings → Actions → General → Workflow permissions → Read and write permissions**.

## Things to keep an eye on

- GitHub disables scheduled workflows in public repos after 60 days without activity. The daily data commits should keep the repo active, but check the Actions tab now and then.
- `endpoints/*.json.gz` has an `unmatched` list: rankings model names that could not be matched to a model in the catalog. If it is not empty, the name mapping needs fixing.
- For free variants (`:free`), `fetched_id` shows whether the variant's own endpoints were found or the base model's were used instead.

## Run locally

```bash
pip install -r requirements.txt
export OPENROUTER_API_KEY=...        # Windows PowerShell: $env:OPENROUTER_API_KEY="..."
python collector/collect.py
```

## Reading the data

```python
import gzip, json, glob
import pandas as pd

rows = []
for path in sorted(glob.glob("data/raw/rankings/*.json.gz")):
    with gzip.open(path, "rt", encoding="utf-8") as f:
        rows += json.load(f)["data"]

usage = pd.DataFrame(rows)
usage["total_tokens"] = usage["total_tokens"].astype("int64")  # stored as strings in the API
usage = usage.pivot_table(index="date", columns="model_permaslug", values="total_tokens")
```
