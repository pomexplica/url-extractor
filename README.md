# URL Extractor: Any Supported Page to JSON · 20 Sites, One Input

Paste the URL of a public page and get its data as JSON, read by the dedicated scraper for that site: Trustpilot, Shopee, Telegram, YouTube, Instagram, LinkedIn, Facebook, Threads, Reddit, TikTok, AliExpress, Amazon, Indeed and more. You pay only the matching scraper's own price.

**[Run it on Apify](https://apify.com/pomlabs/url-extractor?utm_source=github&utm_medium=readme&utm_campaign=url-extractor)**: no install, free credit on a new Apify account.

Paste the URL of a public page. The Actor finds the dedicated Pom Labs scraper for that site, runs it with your URL, and returns its items here, as JSON, CSV or Excel. One input for many sites: no need to learn twenty different Actors.

## What you pay

Only the price of the scraper that reads the page, the same as running it yourself. This Actor adds no event of its own; you pay only its small platform usage while it waits (128 MB). Each item says which scraper read it (`sourceActor`) and its run (`sourceRunId`), so you can see the charge in your Console.

## Supported pages

| Site | Pages | Scraper |
|---|---|---|
| Trustpilot | company review page | trustpilot-reviews-scraper |
| Shopee | shop or product | shopee-brazil-scraper |
| Telegram | `t.me/<channel>` | telegram-channel-scraper |
| YouTube | video (comments or transcript), channel | youtube-comments-scraper, youtube-transcript-scraper, youtube-channel-email-scraper |
| Instagram | profile; post or reel (comments or transcript) | instagram-profile-data, instagram-comments-scraper, social-video-transcript |
| LinkedIn | company, profile | linkedin-company-scraper, linkedin-profile-scraper |
| Facebook | page or post | facebook-page-posts-scraper |
| Threads | post or profile | threads-scraper |
| Reddit | subreddit, post or user | reddit-posts-comments-scraper |
| TikTok | video | social-video-transcript |
| AliExpress | product or store | aliexpress-scraper |
| Amazon | product | amazon-reviews-deep |
| Indeed | search or job | indeed-jobs-scraper |

Glassdoor, Reclame Aqui, Bilibili and Douyin pages are recognized too; until those scrapers are public on Apify, the run returns `not_available` for them, free, and they work at once when they go public.

## Input

```json
{ "urls": [{ "url": "https://www.trustpilot.com/review/www.amazon.com" }], "maxItems": 20 }
```

- `urls`: up to 20 per run.
- `data`: for YouTube videos and Instagram posts, `comments` (default) or `transcript`.
- `maxItems`: items per URL, passed to the matching scraper.

## Output

The matching scraper's items, unchanged, plus `sourceUrl`, `sourceActor` and `sourceRunId`. A URL that is not a supported page returns one item with `status: "error"` and the reason; nothing runs and nothing is charged for it.

## Also as an API

The same extraction is on our HTTP API, `GET /v1/url-extract?url=...`: https://pom-data-api.pomlabs.workers.dev/openapi.json

## Data and privacy

Each scraper reads only public pages that you choose. Questions or removal requests: https://pom-data-api.pomlabs.workers.dev/privacy.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~url-extractor/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": [{"url": "https://www.trustpilot.com/review/www.amazon.com"}], "maxItems": 20}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/url-extractor").call(run_input={"urls": [{"url": "https://www.trustpilot.com/review/www.amazon.com"}], "maxItems": 20})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add url-extractor "https://mcp.apify.com?tools=pomlabs/url-extractor" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=url-extractor)
