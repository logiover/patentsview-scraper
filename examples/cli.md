# US Patents Scraper — Apify CLI examples

Client-side usage of the hosted Actor [`logiover/patentsview-scraper`](https://apify.com/logiover/patentsview-scraper) via the Apify CLI. Nothing here is Actor source code — these commands call the Actor that runs on Apify.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Run with default input (newest patents)

```bash
apify call logiover/patentsview-scraper
```

## Run with an input file

Create `input.json`:

```json
{
  "query": "solid-state battery",
  "dateFrom": "2023-01-01",
  "countryCode": "US",
  "sort": "new",
  "maxResults": 500
}
```

Run it:

```bash
apify call logiover/patentsview-scraper --input-file=input.json
```

## Track a competitor's patents (by assignee)

```bash
apify call logiover/patentsview-scraper --input '{
  "assignee": "Tesla",
  "dateFrom": "2024-01-01",
  "maxResults": 300
}'
```

## Worldwide search across all offices

```bash
apify call logiover/patentsview-scraper --input '{
  "query": "LiDAR",
  "countryCode": "ALL",
  "maxResults": 1000
}'
```

## Download the results

```bash
# Get the default dataset of the last run as CSV
apify datasets get-items --format=csv > patents.csv

# …or as JSON
apify datasets get-items --format=json > patents.json
```

See also: [api-curl.md](api-curl.md) · [javascript.md](javascript.md) · [python.md](python.md)
