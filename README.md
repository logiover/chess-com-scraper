# Chess.com Scraper — Players, Games (PGN), Leaderboards & Titled Player Lists (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Run%20Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/chess-com-scraper)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/chess-com-scraper)
[![No login](https://img.shields.io/badge/No%20login-required-2ea44f)](https://apify.com/logiover/chess-com-scraper)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/chess-com-scraper)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/chess-com-scraper)

> ### ▶️ [**Run the Chess.com Scraper on Apify →**](https://apify.com/logiover/chess-com-scraper)
> Pull chess players, full-PGN games, live leaderboards and titled-player rosters as clean structured rows. **No API key, no login — just run and export thousands of rows.**

**Chess.com Scraper** turns Chess.com into a clean, structured dataset. In one Actor you get **five modes**: global **leaderboards** across every category, **player profiles** with ratings and follower counts, **player games** with the **full PGN**, opening name and ECO code, complete **titled-player rosters** (GM, IM, FM, WGM and more), and **country player lists**. It is the fast, no-code way to **build a chess game database**, study opening theory across thousands of games, or track rating movement — with **no API key and no login required**. Leave the input empty and it returns the top players across every leaderboard category instantly; point it at a player and a month and it returns every game they played, ready for analysis in `python-chess`, `chess.js`, a spreadsheet or a database.

Each run streams straight into an Apify dataset you can **export to CSV, JSON, JSONL, Excel or XML**, or pipe to Google Sheets, a database or a webhook. Whether you are a chess researcher, a coach building study material, a data scientist training a move-prediction model, or a fantasy-chess app developer, this scraper hands you clean rows instead of raw pages.

---

## ✨ What you get

Every run writes rows with a `mode` field so you always know which mode produced them. Fields returned across the five modes:

### Player & leaderboard fields
| Field | Description |
|---|---|
| `mode` | Which scrape mode produced this row (`leaderboards`, `playerProfile`, `titledPlayers`, `countryPlayers`, `playerGames`) |
| `username` | Player username |
| `name` | Display name |
| `title` | Chess title (GM, IM, FM, WGM…), if any |
| `country` | Player country ISO code |
| `followers` | Follower count (number) |
| `rank` | Leaderboard rank (number) |
| `score` | Leaderboard score (number) |
| `winCount` / `lossCount` / `drawCount` | Leaderboard wins, losses, draws (numbers) |
| `ratingRapid` / `ratingBlitz` / `ratingBullet` | Latest rapid / blitz / bullet rating |
| `ratingChess960` | Latest daily Chess960 rating |
| `status` | Account status (basic / premium…) |
| `joined` | ISO timestamp the player joined |
| `avatar` | Avatar image URL |
| `url` | Profile URL |

### Game fields (`playerGames` mode)
| Field | Description |
|---|---|
| `url` | Game URL |
| `pgn` | Full game PGN |
| `timeClass` | Game time class (`rapid`, `blitz`, `bullet`, `daily`, `chess960`) |
| `timeControl` | Time control string (e.g. `180+2`) |
| `rated` | Whether the game was rated (boolean) |
| `endTime` | ISO timestamp the game ended |
| `whiteUsername` / `whiteRating` / `whiteResult` | White player, rating at game time, result |
| `blackUsername` / `blackRating` / `blackResult` | Black player, rating at game time, result |
| `eco` | ECO opening code parsed from the PGN (e.g. `B92`) |
| `opening` | Opening name parsed from the PGN |

## 💡 Use cases

- **Build a chess game database** — download every Grandmaster game for a month and load PGNs into your analysis pipeline.
- **Opening theory research** — filter thousands of games by `eco` or `opening` to study how a line performs at the top level.
- **Rating & leaderboard tracking** — snapshot live leaderboards on a schedule to chart daily/weekly rating movement.
- **Titled-player directory** — export the full roster of active GMs (or IMs, FMs, WGMs) with ratings and country for a fantasy-chess or news app.
- **Country talent maps** — pull all players registered under a country code to study the distribution of chess skill in a nation.
- **ML training data** — feed PGNs, openings and rating pairs into a move-prediction or rating-estimation model.
- **Coaching material** — bulk-import a role model's games for a student to review by opening and time class.

## 🚀 Quick start

### 1) Apify Console (no code)
Open the **[Chess.com Scraper](https://apify.com/logiover/chess-com-scraper)** and click **Try for free**. With **empty input** it defaults to `leaderboards` mode and returns the top players across every category. Switch **Mode** to `titledPlayers` and pick a title, or `playerGames` and add usernames + months. Click **Save & Start**, then export from the **Output** tab.

### 2) Apify CLI
```bash
npm install -g apify-cli
apify login
# Empty input → top-of-every-leaderboard sample
apify call logiover/chess-com-scraper
# Or pass input from a file
apify call logiover/chess-com-scraper --input-file=input.json
```

### 3) API / curl (run and get dataset items in one call)
```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~chess-com-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "titledPlayers", "title": "GM", "maxResults": 200 }'
```

### 4) JavaScript (apify-client)
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/chess-com-scraper').call({
  mode: 'playerGames',
  usernames: ['magnuscarlsen', 'hikaru'],
  months: ['2024/01', '2024/02'],
  maxResults: 5000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'rows');
```

### 5) Python (apify-client)
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/chess-com-scraper").call(run_input={
    "mode": "leaderboards",
    "maxResults": 500,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["rank"], item.get("username"), item.get("score"))
```

More detailed snippets: [`examples/cli.md`](examples/cli.md) · [`examples/api-curl.md`](examples/api-curl.md) · [`examples/javascript.md`](examples/javascript.md) · [`examples/python.md`](examples/python.md).

## 📥 Input

Every field is optional — **empty input works** and returns leaderboard rows. Use the **Mode** dropdown to pick what to scrape.

| Field | Type | Default | Description |
|---|---|---|---|
| `mode` | string (dropdown) | `leaderboards` | `leaderboards`, `playerProfile`, `playerGames`, `titledPlayers`, `countryPlayers` |
| `usernames` | array | `[]` | Usernames for `playerGames` / `playerProfile` modes |
| `months` | array | `[]` | Months to fetch games for, format `YYYY/MM`. Empty = last month |
| `title` | string (dropdown) | `GM` | Title for `titledPlayers` mode: GM, WGM, IM, WIM, FM, WFM, NM, WNM, CM, WCM |
| `country` | string (dropdown) | `US` | 2-letter ISO country code for `countryPlayers` mode (100+ options) |
| `clubId` | string | `""` | Club URL-id (reserved for club-members mode) |
| `maxResults` | integer | `1000` | Max rows to return (`0` = unlimited) |
| `proxyConfig` | object | Apify Proxy (auto) | Proxy settings |

**Example — a player's monthly games**
```json
{
  "mode": "playerGames",
  "usernames": ["magnuscarlsen", "hikaru"],
  "months": ["2024/01", "2024/02", "2024/03"],
  "maxResults": 5000
}
```

**Example — all Grandmasters**
```json
{ "mode": "titledPlayers", "title": "GM", "maxResults": 500 }
```

**Example — players in a country**
```json
{ "mode": "countryPlayers", "country": "IN", "maxResults": 2000 }
```

## 📤 Output

One row per player, leaderboard entry or game. Sample game row:

```json
{
  "mode": "playerGames",
  "url": "https://www.chess.com/game/live/12345678",
  "pgn": "[Event \"Live Chess\"][Site \"Chess.com\"] 1. e4 c5 2. Nf3 d6 ...",
  "timeClass": "blitz",
  "timeControl": "180+2",
  "rated": true,
  "endTime": "2024-03-15T21:42:00.000Z",
  "whiteUsername": "magnuscarlsen",
  "whiteRating": 2882,
  "whiteResult": "win",
  "blackUsername": "hikaru",
  "blackRating": 3301,
  "blackResult": "resigned",
  "eco": "B92",
  "opening": "Sicilian Defense: Najdorf Variation"
}
```

Sample leaderboard row:

```json
{
  "mode": "leaderboards",
  "username": "hikaru",
  "name": "Hikaru Nakamura",
  "title": "GM",
  "country": "US",
  "followers": 1100000,
  "rank": 1,
  "score": 3301,
  "timeClass": "live_blitz",
  "url": "https://www.chess.com/member/hikaru"
}
```

## 🔌 Integrations & automation

- **Schedules** — run the Actor monthly to keep a fresh game database, or daily to snapshot leaderboards. Use the Apify Scheduler (e.g. cron `0 3 1 * *` for monthly).
- **Webhooks** — fire a webhook on run completion to POST dataset stats to your own endpoint or notify Slack/Discord.
- **Google Sheets** — push results into a spreadsheet with the Apify → Google Sheets integration for a live leaderboard dashboard.
- **Zapier / Make / n8n / Pipedream** — connect the Apify app to trigger downstream workflows (email, CRM, database) when a run finishes.
- **Amazon S3 / storage** — export the dataset to S3 or your data warehouse for archival and BI.
- **AI agents (MCP)** — call the Actor from Claude, ChatGPT or any tool-calling agent via the Apify MCP server and get structured chess data back.

## 📦 Export formats

Download from the dataset or fetch via API in **CSV, JSON, JSONL (JSON Lines), Excel (XLSX) and XML**.

## ❓ FAQ

### How do I scrape Chess.com without an API key?
Just run this Actor — no API key or login is required. Set a **Mode** (or leave the input empty for leaderboards) and start. Results stream into a dataset you can export.

### Is there a Chess.com API alternative that returns clean rows?
Yes — this Actor is the no-code alternative. It flattens players, games and leaderboards into tidy columns (with the full PGN, ECO and opening for games) and paginates for you, so you don't have to stitch together paginated JSON yourself.

### How do I download every game for a player?
Use `playerGames` mode, add one or more `usernames`, and list the `months` in `YYYY/MM` format. Leave `months` empty to get last month. A prolific player's single month can be dozens to hundreds of games.

### Can I get all Grandmasters (or IMs / FMs / WGMs)?
Yes — use `titledPlayers` mode and choose a title from the dropdown (GM, WGM, IM, WIM, FM, WFM, NM, WNM, CM, WCM). You get the roster with ratings, country and follower counts.

### How do I export chess games to CSV or Excel?
Run the Actor, open the **Output** tab and choose **CSV** or **XLSX** — or call the API with `format=csv` / `format=xlsx`. The PGN is included as a column you can parse later.

### How many results can I get per run?
Thousands. Leaderboards return the top players per category; titled-player rosters return the full list for a title; a single player's yearly game history can be well over a thousand games. Use `maxResults` to cap or set `0` for unlimited.

### What time controls do the games cover?
The `timeClass` field returns `rapid`, `blitz`, `bullet`, `daily` or `chess960`, and `timeControl` gives the exact time+increment (e.g. `180+2`). Filter by `timeClass` after export to isolate one control.

### How do I parse the PGN?
The `pgn` field is standard PGN text. Load it into `python-chess`, `chess.js` or any PGN reader to replay moves, extract positions or run engine analysis. The `eco` and `opening` fields are already parsed out for you.

### Which country codes are supported?
Any ISO 3166-1 alpha-2 code where players are registered — 100+ options in the dropdown, including US, IN, RU, DE, GB, FR, TR, BR, PL and UA.

### Is it free to try?
You can run it on the Apify free tier, then scale up. Pricing is pay-per-result — see the **Pricing** tab on the Actor page for the current rate.

## 🔗 Related actors by logiover

- [CoinGecko Scraper](https://apify.com/logiover/coingecko-scraper) — live crypto markets, trending, exchanges & categories, no API key.
- [Company Deep Research Scraper](https://apify.com/logiover/company-deep-research-scraper) — a full company intelligence dossier from a name or domain.

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — this repository contains no source code. The Actor runs on the Apify platform. ▶️ **Run it:** https://apify.com/logiover/chess-com-scraper

Licensed under the [MIT License](LICENSE) · © 2026 logiover. Not affiliated with, endorsed by or connected to Chess.com. Use extracted data responsibly and in line with the source's terms of service.
