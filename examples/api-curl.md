# Chess.com Scraper — API & curl examples

Call the hosted Actor over the [Apify API](https://docs.apify.com/api/v2). Replace `YOUR_APIFY_TOKEN` with your token. These examples only call the Actor — no source code is included.

## Run synchronously and get dataset items in one call
Best for small/medium runs — returns the results directly.
```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~chess-com-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "titledPlayers", "title": "GM", "maxResults": 200 }'
```

### Return CSV instead of JSON
```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~chess-com-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "leaderboards", "maxResults": 500 }' \
  -o leaderboards.csv
```

## Start an async run (large jobs)
```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~chess-com-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "mode": "playerGames",
        "usernames": ["magnuscarlsen", "hikaru"],
        "months": ["2024/01", "2024/02"],
        "maxResults": 5000
      }'
```
The response includes the run `id` and `defaultDatasetId`.

## Poll run status
```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"
```

## Fetch dataset items when the run finishes
```bash
# JSON
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&clean=true&format=json"
# Excel
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=xlsx" -o chess.xlsx
```

## Input examples

Country players:
```json
{ "mode": "countryPlayers", "country": "IN", "maxResults": 2000 }
```

Player profiles:
```json
{ "mode": "playerProfile", "usernames": ["magnuscarlsen", "gothamchess"] }
```

## Notes
- `format` supports `json`, `csv`, `xlsx`, `xml`, `jsonl` and `html`.
- Add `&clean=true` to omit empty/internal fields.
- Empty input (`{}`) is valid and returns leaderboard rows.
