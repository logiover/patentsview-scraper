# US Patents Scraper — REST API & curl examples

Call the hosted Actor [`logiover/patentsview-scraper`](https://apify.com/logiover/patentsview-scraper) over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with your token from https://console.apify.com/account/integrations.

## Run synchronously and get dataset items in one call

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~patentsview-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "machine learning",
    "assignee": "Google",
    "dateFrom": "2023-01-01",
    "countryCode": "US",
    "maxResults": 200
  }'
```

## Get results as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~patentsview-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "query": "quantum computing", "maxResults": 500 }' \
  -o patents.csv
```

## Start a run asynchronously (non-blocking)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~patentsview-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "assignee": "Apple", "dateFrom": "2024-01-01", "maxResults": 300 }'
```

The response contains the run `id` and its `defaultDatasetId`.

## Fetch items from a dataset later

```bash
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json&clean=true"
```

## Worldwide search across all offices

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~patentsview-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "query": "mRNA vaccine", "countryCode": "ALL", "maxResults": 1000 }'
```

See also: [cli.md](cli.md) · [javascript.md](javascript.md) · [python.md](python.md)
