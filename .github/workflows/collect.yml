#!/usr/bin/env python3
"""Daily collector for OpenRouter usage and model metadata.

Saves raw API responses as gzip-compressed JSON under data/raw/:

    rankings/YYYY-MM-DD.json.gz   daily tokens per model (top 50 + "other" row)
    models/YYYY-MM-DD.json.gz     full model catalog snapshot (prices, listing date, ...)
    endpoints/YYYY-MM-DD.json.gz  providers, prices and uptime for each top-50 model

Rankings files are named by the day they describe. Models and endpoints files
are named by the day they were downloaded (the API only shows current values).

Usage:
    python collector/collect.py                            # normal daily run
    python collector/collect.py --backfill-from 2025-01-01 # also download usage history

Needs the environment variable OPENROUTER_API_KEY.
Data: OpenRouter, CC BY 4.0 (cite "Source: OpenRouter (openrouter.ai/rankings), as of {date}").
"""
from __future__ import annotations

import argparse
import datetime as dt
import gzip
import json
import os
import sys
import time
from pathlib import Path

import requests

API = "https://openrouter.ai/api/v1"
RAW = Path(__file__).resolve().parents[1] / "data" / "raw"
EARLIEST = dt.date(2025, 1, 1)  # first day covered by rankings-daily
MAX_SPAN_DAYS = 366             # API limit for one rankings request
LOOKBACK_DAYS = 3               # re-download the last few days in case they were restated
PAUSE_SECONDS = 0.5             # pause between endpoint requests

session = requests.Session()


def now_iso() -> str:
    return dt.datetime.now(dt.timezone.utc).isoformat(timespec="seconds")


def api_key() -> str:
    key = os.environ.get("OPENROUTER_API_KEY")
    if not key:
        sys.exit("OPENROUTER_API_KEY is not set")
    return key


def get(path: str, params: dict | None = None, auth: bool = False, retries: int = 4) -> requests.Response:
    """GET with retries on rate limits (429) and server errors (5xx)."""
    headers = {"Authorization": f"Bearer {api_key()}"} if auth else {}
    resp = None
    for attempt in range(retries):
        resp = session.get(f"{API}{path}", params=params, headers=headers, timeout=60)
        if resp.status_code == 429 or resp.status_code >= 500:
            wait = 10 * 2**attempt
            print(f"  {resp.status_code} on {path}, retrying in {wait}s")
            time.sleep(wait)
            continue
        return resp
    return resp


def save(path: Path, obj) -> None:
    """Write gzip JSON deterministically, so unchanged data produces no git diff."""
    path.parent.mkdir(parents=True, exist_ok=True)
    raw = json.dumps(obj, ensure_ascii=False, sort_keys=True, separators=(",", ":")).encode("utf-8")
    with open(path, "wb") as fh:
        with gzip.GzipFile(filename="", fileobj=fh, mode="wb", mtime=0) as gz:
            gz.write(raw)


def fetch_rankings(start: dt.date, end: dt.date) -> dict[str, list[dict]]:
    """Download rankings-daily for [start, end] and save one file per day."""
    by_day: dict[str, list[dict]] = {}
    chunk_start = start
    while chunk_start <= end:
        chunk_end = min(end, chunk_start + dt.timedelta(days=MAX_SPAN_DAYS - 1))
        resp = get(
            "/datasets/rankings-daily",
            params={"start_date": chunk_start.isoformat(), "end_date": chunk_end.isoformat()},
            auth=True,
        )
        resp.raise_for_status()
        payload = resp.json()
        chunk: dict[str, list[dict]] = {}
        for row in payload.get("data", []):
            chunk.setdefault(row["date"], []).append(row)
        for day, rows in sorted(chunk.items()):
            save(RAW / "rankings" / f"{day}.json.gz", {"meta": payload.get("meta", {}), "data": rows})
        print(f"rankings {chunk_start}..{chunk_end}: {len(chunk)} days saved")
        by_day.update(chunk)
        chunk_start = chunk_end + dt.timedelta(days=1)
    return by_day


def fetch_models(today: dt.date) -> list[dict]:
    """Save a snapshot of the full model catalog."""
    resp = get("/models", params={"output_modalities": "all"})
    if resp.status_code == 400:  # parameter not accepted: fall back to the default list
        resp = get("/models")
    resp.raise_for_status()
    models = resp.json().get("data", [])
    save(RAW / "models" / f"{today}.json.gz", {"fetched_at": now_iso(), "data": models})
    print(f"models: {len(models)} saved")
    return models


def model_index(models: list[dict]) -> dict[str, str]:
    """Map both id and canonical_slug to the catalog id."""
    index: dict[str, str] = {}
    for m in models:
        for key in (m.get("id"), m.get("canonical_slug")):
            if key:
                index[key] = m["id"]
    return index


def resolve(permaslug: str, index: dict[str, str]) -> str | None:
    """Find the catalog id for a rankings permaslug, keeping variants like ':free'."""
    if permaslug in index:
        return index[permaslug]
    base, sep, variant = permaslug.partition(":")
    if sep and base in index:
        return f"{index[base]}:{variant}"
    return None


def fetch_endpoints(day: str, rows: list[dict], models: list[dict], today: dt.date) -> None:
    """Save providers, prices and uptime for every model in one day's top 50."""
    index = model_index(models)
    results: dict[str, dict] = {}
    unmatched: list[str] = []
    for row in rows:
        slug = row["model_permaslug"]
        if slug == "other":
            continue
        model_id = resolve(slug, index)
        if model_id is None:
            unmatched.append(slug)
            continue
        fetched_id = model_id
        resp = get(f"/models/{fetched_id}/endpoints", auth=True)
        if resp.status_code == 404 and ":" in model_id:  # variant not addressable: try the base model
            fetched_id = model_id.split(":")[0]
            resp = get(f"/models/{fetched_id}/endpoints", auth=True)
        try:
            data = resp.json().get("data") if resp.ok else None
        except ValueError:
            data = None
        results[slug] = {"model_id": model_id, "fetched_id": fetched_id, "status": resp.status_code, "data": data}
        time.sleep(PAUSE_SECONDS)
    save(
        RAW / "endpoints" / f"{today}.json.gz",
        {"fetched_at": now_iso(), "rankings_day": day, "results": results, "unmatched": unmatched},
    )
    ok = sum(1 for r in results.values() if r["data"] is not None)
    print(f"endpoints: {ok}/{len(results)} fetched, {len(unmatched)} unmatched {unmatched}")


def main() -> None:
    parser = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    parser.add_argument("--backfill-from", type=dt.date.fromisoformat, help="also download rankings from this date")
    args = parser.parse_args()

    today = dt.datetime.now(dt.timezone.utc).date()
    yesterday = today - dt.timedelta(days=1)  # only completed UTC days
    start = args.backfill_from or yesterday - dt.timedelta(days=LOOKBACK_DAYS - 1)
    start = max(start, EARLIEST)

    rankings = fetch_rankings(start, yesterday)
    models = fetch_models(today)

    if not rankings:
        sys.exit("No rankings rows returned: check the API key and the API status")
    latest = max(rankings)
    fetch_endpoints(latest, rankings[latest], models, today)


if __name__ == "__main__":
    main()
