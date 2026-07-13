# Chess.com Scraper — Apify CLI examples

Client-side usage of the hosted Actor with the [Apify CLI](https://docs.apify.com/cli). Nothing here contains the Actor's source code — these commands call the Actor running on the Apify platform.

## Install & log in
```bash
npm install -g apify-cli
apify login   # paste your Apify API token when prompted
```

## Run with empty input (leaderboards sample)
With no input, the Actor returns the top players across every leaderboard category.
```bash
apify call logiover/chess-com-scraper
```

## Run from an input file
Create `input.json`:
```json
{
  "mode": "titledPlayers",
  "title": "GM",
  "maxResults": 300
}
```
Then:
```bash
apify call logiover/chess-com-scraper --input-file=input.json
```

## Download a player's monthly games
`games.json`:
```json
{
  "mode": "playerGames",
  "usernames": ["magnuscarlsen", "hikaru"],
  "months": ["2024/01", "2024/02", "2024/03"],
  "maxResults": 5000
}
```
```bash
apify call logiover/chess-com-scraper --input-file=games.json
```

## All players in a country
`country.json`:
```json
{ "mode": "countryPlayers", "country": "IN", "maxResults": 2000 }
```
```bash
apify call logiover/chess-com-scraper --input-file=country.json
```

## Fetch the dataset after a run
Every `apify call` prints the dataset ID. Export it to a file:
```bash
# Replace DATASET_ID with the id printed by the run
apify datasets get-items DATASET_ID --format=csv > chess.csv
apify datasets get-items DATASET_ID --format=json > chess.json
```

## Tips
- Leave `months` empty in `playerGames` mode to fetch only last month.
- Set `maxResults` to `0` for unlimited, or keep a cap for fast, cheap runs.
- Combine modes: run `titledPlayers` to collect usernames, then feed them into `playerGames`.
