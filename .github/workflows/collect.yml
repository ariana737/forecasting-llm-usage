name: Collect OpenRouter data

on:
  schedule:
    - cron: "17 3 * * *"  # every day at 03:17 UTC
  workflow_dispatch:
    inputs:
      backfill_from:
        description: "Optional - download usage history from this date, e.g. 2025-01-01"
        required: false
        default: ""

permissions:
  contents: write

concurrency:
  group: collector
  cancel-in-progress: false

jobs:
  collect:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Collect
        env:
          OPENROUTER_API_KEY: ${{ secrets.OPENROUTER_API_KEY }}
          BACKFILL_FROM: ${{ inputs.backfill_from }}
        run: |
          if [ -n "$BACKFILL_FROM" ]; then
            python collector/collect.py --backfill-from "$BACKFILL_FROM"
          else
            python collector/collect.py
          fi

      - name: Commit new data
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add data
          if git diff --cached --quiet; then
            echo "No new data"
          else
            git commit -m "data: $(date -u +%F)"
            git push
          fi
