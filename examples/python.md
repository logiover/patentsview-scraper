# US Patents Scraper — Python (apify-client) examples

Call the hosted Actor [`logiover/patentsview-scraper`](https://apify.com/logiover/patentsview-scraper) from Python with the official `apify-client` package.

## Install

```bash
pip install apify-client
```

## Run and fetch results

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/patentsview-scraper").call(run_input={
    "query": "machine learning",
    "assignee": "Google",
    "dateFrom": "2023-01-01",
    "countryCode": "US",
    "maxResults": 200,
})

for patent in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(patent["patent_id"], "-", patent["title"], "|", patent.get("assignees"))
```

## Track a competitor's newest patents

```python
run = client.actor("logiover/patentsview-scraper").call(run_input={
    "assignee": "Tesla",
    "dateFrom": "2024-01-01",
    "sort": "new",
    "maxResults": 300,
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"{len(items)} patents")
```

## Export to a pandas DataFrame / CSV

```python
import pandas as pd

run = client.actor("logiover/patentsview-scraper").call(run_input={
    "query": "solid-state battery",
    "maxResults": 500,
})

rows = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(rows)
df.to_csv("patents.csv", index=False)
print(df[["patent_id", "title", "assignees", "patent_date"]].head())
```

See also: [cli.md](cli.md) · [api-curl.md](api-curl.md) · [javascript.md](javascript.md)
