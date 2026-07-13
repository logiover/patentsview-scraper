# US Patents Scraper — JavaScript (apify-client) examples

Call the hosted Actor [`logiover/patentsview-scraper`](https://apify.com/logiover/patentsview-scraper) from Node.js with the official `apify-client` package.

## Install

```bash
npm install apify-client
```

## Run and fetch results

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/patentsview-scraper').call({
    query: 'machine learning',
    assignee: 'Google',
    dateFrom: '2023-01-01',
    countryCode: 'US',
    maxResults: 200,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Got ${items.length} patents`);
for (const p of items) {
    console.log(`${p.patent_id} — ${p.title} (${p.assignees})`);
}
```

## Track a competitor's newest patents

```javascript
const run = await client.actor('logiover/patentsview-scraper').call({
    assignee: 'Tesla',
    dateFrom: '2024-01-01',
    sort: 'new',
    maxResults: 300,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.map((p) => `${p.patent_date}  ${p.title}`).join('\n'));
```

## Worldwide search across all offices

```javascript
const run = await client.actor('logiover/patentsview-scraper').call({
    query: 'LiDAR',
    countryCode: 'ALL',
    maxResults: 1000,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

See also: [cli.md](cli.md) · [api-curl.md](api-curl.md) · [python.md](python.md)
