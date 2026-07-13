# Chess.com Scraper — JavaScript (apify-client) examples

Drive the hosted Actor from Node.js with the official [`apify-client`](https://docs.apify.com/api/client/js/). No Actor source code here — these snippets call the Actor on Apify.

## Install
```bash
npm install apify-client
```

## Run and read results
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/chess-com-scraper').call({
  mode: 'titledPlayers',
  title: 'GM',
  maxResults: 300,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Fetched ${items.length} players`);
console.log(items[0]);
```

## Download a player's games and filter by opening
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/chess-com-scraper').call({
  mode: 'playerGames',
  usernames: ['magnuscarlsen'],
  months: ['2024/01', '2024/02'],
  maxResults: 5000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

// Keep only Sicilian Najdorf games (ECO B90–B99)
const najdorf = items.filter((g) => (g.eco || '').startsWith('B9'));
console.log(`${najdorf.length} Najdorf games`);
```

## Two-step pipeline: rosters → games
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const actor = client.actor('logiover/chess-com-scraper');

// 1) Get GM usernames
const roster = await actor.call({ mode: 'titledPlayers', title: 'GM', maxResults: 50 });
const { items: gms } = await client.dataset(roster.defaultDatasetId).listItems();
const usernames = gms.map((g) => g.username).filter(Boolean).slice(0, 10);

// 2) Pull their last month of games
const games = await actor.call({ mode: 'playerGames', usernames, maxResults: 5000 });
const { items } = await client.dataset(games.defaultDatasetId).listItems();
console.log(`${items.length} games from ${usernames.length} GMs`);
```

## Export to CSV
```javascript
import { writeFileSync } from 'node:fs';
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('logiover/chess-com-scraper').call({ mode: 'leaderboards', maxResults: 500 });

const csv = await client.dataset(run.defaultDatasetId).downloadItems('csv');
writeFileSync('leaderboards.csv', csv);
```
