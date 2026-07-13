# Chess.com Scraper — Python (apify-client) examples

Drive the hosted Actor from Python with the official [`apify-client`](https://docs.apify.com/api/client/python/). No Actor source code here — these snippets call the Actor on Apify.

## Install
```bash
pip install apify-client
```

## Run and iterate results
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/chess-com-scraper").call(run_input={
    "mode": "titledPlayers",
    "title": "GM",
    "maxResults": 300,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item.get("username"), item.get("ratingBlitz"))
```

## Download a player's games and analyse with python-chess
```python
import io
import chess.pgn
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/chess-com-scraper").call(run_input={
    "mode": "playerGames",
    "usernames": ["magnuscarlsen"],
    "months": ["2024/01"],
    "maxResults": 5000,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    pgn = item.get("pgn")
    if not pgn:
        continue
    game = chess.pgn.read_game(io.StringIO(pgn))
    print(item["eco"], item["opening"], "->", game.headers.get("Result"))
```

## Load into pandas
```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/chess-com-scraper").call(run_input={
    "mode": "leaderboards",
    "maxResults": 500,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
df = pd.DataFrame(items)
print(df[["rank", "username", "score", "country"]].head(20))
```

## Export to CSV
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/chess-com-scraper").call(run_input={"mode": "countryPlayers", "country": "IN", "maxResults": 2000})

with open("india_players.csv", "wb") as f:
    f.write(client.dataset(run["defaultDatasetId"]).download_items(item_format="csv"))
```
