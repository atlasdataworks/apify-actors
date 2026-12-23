# Atlas DataWorks: Apify Actors for marketplace, job and tender data

Atlas DataWorks makes eight Actors on the Apify Store that return public data from online marketplaces, job boards and public procurement sources as structured rows. This repository holds documentation and input examples for calling them; it holds no Actor source code.

| Actor | What it does | Inputs | Price model | Examples |
|---|---|---|---|---|
| [Amazon products and price changes](https://apify.com/atlasdataworks/amazon-unified-extractor) | Read Amazon products by keyword, Best Sellers category or ASIN, and report what changed between runs | Keywords, categories or ASINs, and the Amazon domain | Pay per product, extra for detail pages and offers | [amazon netherlands asin price changes](https://apify.com/atlasdataworks/amazon-unified-extractor/examples/amazon-netherlands-asin-price-changes)<br>[monitor amazon buy box sellers](https://apify.com/atlasdataworks/amazon-unified-extractor/examples/monitor-amazon-buy-box-sellers)<br>[export amazon best sellers electronics](https://apify.com/atlasdataworks/amazon-unified-extractor/examples/export-amazon-best-sellers-electronics) |
| [Amazon Best Sellers top 100](https://apify.com/atlasdataworks/amazon-bestsellers-scraper) | Read the full top 100 of any Amazon Best Sellers, New Releases or Movers and Shakers list, and mark what climbed, dropped, entered or left since your last run | List URLs, and optionally a zip code, a language and change tracking | Pay per product row | [amazon electronics best sellers top 100](https://apify.com/atlasdataworks/amazon-bestsellers-scraper/examples/amazon-electronics-best-sellers-top-100)<br>[track amazon best seller rank changes](https://apify.com/atlasdataworks/amazon-bestsellers-scraper/examples/track-amazon-best-seller-rank-changes)<br>[amazon germany digital cameras best sellers](https://apify.com/atlasdataworks/amazon-bestsellers-scraper/examples/amazon-germany-digital-cameras-best-sellers) |
| [Walmart products](https://apify.com/atlasdataworks/walmart-scraper) | Read prices, was-prices, ratings and sellers from walmart.com | Keywords, list page URLs or item ids | Pay per product, a separate rate for item detail rows | [walmart tv discounts was price](https://apify.com/atlasdataworks/walmart-scraper/examples/walmart-tv-discounts-was-price)<br>[walmart first party vs marketplace sellers](https://apify.com/atlasdataworks/walmart-scraper/examples/walmart-first-party-vs-marketplace-sellers)<br>[get walmart product details by item id](https://apify.com/atlasdataworks/walmart-scraper/examples/get-walmart-product-details-by-item-id) |
| [AliExpress search results](https://apify.com/atlasdataworks/aliexpress-search-scraper) | Read prices, orders sold, ratings and ship-from data for a chosen market | Keywords or category URLs, ship-to country and currency | Pay per product | [find dropshipping products for germany](https://apify.com/atlasdataworks/aliexpress-search-scraper/examples/find-dropshipping-products-for-germany)<br>[aliexpress uk delivery days and ship from](https://apify.com/atlasdataworks/aliexpress-search-scraper/examples/aliexpress-uk-delivery-days-and-ship-from)<br>[aliexpress regular price without welcome deal](https://apify.com/atlasdataworks/aliexpress-search-scraper/examples/aliexpress-regular-price-without-welcome-deal) |
| [Etsy listings](https://apify.com/atlasdataworks/etsy-scraper) | Read listing prices, sale prices, shop ratings and badges | Keywords, or category and search page URLs | Pay per listing | [research etsy prices before listing](https://apify.com/atlasdataworks/etsy-scraper/examples/research-etsy-prices-before-listing)<br>[etsy wall art 20 to 50 usd](https://apify.com/atlasdataworks/etsy-scraper/examples/etsy-wall-art-20-to-50-usd)<br>[etsy star seller check soy candle](https://apify.com/atlasdataworks/etsy-scraper/examples/etsy-star-seller-check-soy-candle) |
| [Poland IT jobs and salaries](https://apify.com/atlasdataworks/cee-tech-jobs-scraper) | Read IT job posts from justjoin.it, it.pracuj.pl and NoFluffJobs into one schema | A keyword, the boards and a row limit | Pay per job, extra for full descriptions | [java developer salaries poland](https://apify.com/atlasdataworks/cee-tech-jobs-scraper/examples/java-developer-salaries-poland)<br>[benchmark devops salaries in poland](https://apify.com/atlasdataworks/cee-tech-jobs-scraper/examples/benchmark-devops-salaries-in-poland)<br>[latest it jobs poland all roles](https://apify.com/atlasdataworks/cee-tech-jobs-scraper/examples/latest-it-jobs-poland-all-roles) |
| [Greenhouse, Lever and Ashby jobs](https://apify.com/atlasdataworks/greenhouse-lever-ashby-jobs-scraper) | Read jobs from Greenhouse, Lever and Ashby company job boards, for your own list of companies or all 9,332 boards in its directory, and report what is new since your last run | Company names or board links, or a search of all companies with filters | Pay per job row, plus one charge per search of all boards | [airbnb jobs greenhouse job board](https://apify.com/atlasdataworks/greenhouse-lever-ashby-jobs-scraper/examples/airbnb-jobs-greenhouse-job-board)<br>[search data engineer jobs all companies](https://apify.com/atlasdataworks/greenhouse-lever-ashby-jobs-scraper/examples/search-data-engineer-jobs-all-companies)<br>[new engineer jobs since last run](https://apify.com/atlasdataworks/greenhouse-lever-ashby-jobs-scraper/examples/new-engineer-jobs-since-last-run) |
| [Public tender notices](https://apify.com/atlasdataworks/procurement-monitor) | Deliver notices from TED (EU) and BZP (Poland) filtered by CPV code, keyword and country | CPV codes, keywords, countries | Pay per notice delivered | [track software tenders in germany](https://apify.com/atlasdataworks/procurement-monitor/examples/track-software-tenders-in-germany)<br>[czech it tenders and awards ted](https://apify.com/atlasdataworks/procurement-monitor/examples/czech-it-tenders-and-awards-ted)<br>[construction tenders poland below eu threshold](https://apify.com/atlasdataworks/procurement-monitor/examples/construction-tenders-poland-below-eu-threshold) |

Current prices are on each Actor's Store page. Runs are billed to your own Apify account.

## The Actors

### Amazon products and price changes

Store page: [atlasdataworks/amazon-unified-extractor](https://apify.com/atlasdataworks/amazon-unified-extractor)

Input ([examples/amazon.json](examples/amazon.json)), the same as the published example [track amazon germany prices](https://apify.com/atlasdataworks/amazon-unified-extractor/examples/track-amazon-germany-prices):

```json
{
  "searchQueries": [
    "lego technic"
  ],
  "bestsellerCategories": [],
  "domain": "www.amazon.de",
  "maxItemsPerQuery": 20,
  "maxPagesPerQuery": 1
}
```

Output. A real row from a product-detail run on amazon.de on 2026-10-17, trimmed. It comes from an ASIN run, not from the input above.

```json
[
  {
    "asin": "B08X19VZN8",
    "title": "TP-Link RE330 WLAN Amplifier Repeater | EasyMesh | up to 1.2 Gbps",
    "price": {"amount":24.55,"currency":"EUR","raw":"€24.55"},
    "soldBy": "Amazon",
    "surface": "detail",
    "url": "https://www.amazon.de/dp/B08X19VZN8"
  }
]
```

### Amazon Best Sellers top 100

Store page: [atlasdataworks/amazon-bestsellers-scraper](https://apify.com/atlasdataworks/amazon-bestsellers-scraper)

Input ([examples/amazon-best-sellers.json](examples/amazon-best-sellers.json)), the same as the published example [amazon electronics best sellers top 100](https://apify.com/atlasdataworks/amazon-bestsellers-scraper/examples/amazon-electronics-best-sellers-top-100):

```json
{
  "lists": [
    "https://www.amazon.com/Best-Sellers-Electronics/zgbs/electronics/"
  ],
  "maxItemsPerList": 100
}
```

Output. A real row from a run on amazon.com on 2026-12-23, with the title shortened. With `trackChanges` on, each row also says whether the product climbed, dropped, is new or is unchanged since your last run, and products that left the list come as rows of their own.

```json
[
  {
    "marketplace": "amazon.com",
    "listType": "bestsellers",
    "categoryName": "Electronics",
    "rank": 2,
    "asin": "B0GJTXVN9Z",
    "url": "https://www.amazon.com/dp/B0GJTXVN9Z",
    "title": "Apple AirTag (2nd Generation) - 4 Pack: Tracker for Keychain, Wallet, and More",
    "price": {"amount":78.99,"currency":"USD","raw":"$78.99"},
    "rating": 4.6,
    "reviewCount": 15313,
    "listComplete": true,
    "deliveryLocation": "New York 10001",
    "scrapedAt": "2026-12-23T07:59:51.839Z"
  }
]
```

### Walmart products

Store page: [atlasdataworks/walmart-scraper](https://apify.com/atlasdataworks/walmart-scraper)

Input ([examples/walmart.json](examples/walmart.json)), the same as the published example [track walmart prices by keyword](https://apify.com/atlasdataworks/walmart-scraper/examples/track-walmart-prices-by-keyword):

```json
{
  "searchQueries": [
    "air fryer"
  ],
  "maxItemsPerQuery": 40
}
```

Output. A real row from a run on 2026-10-18, trimmed.

```json
[
  {
    "itemId": "5144605607",
    "title": "Ninja Air Fryer Pro XL 5-Qt, 3-in-1, 400°F Air Crisp Technology, Nonstick Crisper Plate, AF140 Black",
    "price": 79.97,
    "wasPrice": null,
    "currency": "USD",
    "rating": 4.6,
    "reviewCount": 7412,
    "seller": "Walmart.com",
    "soldByWalmart": true,
    "availability": "IN_STOCK",
    "source": "search:air fryer",
    "scrapedAt": "2026-10-18T07:24:51.405Z"
  }
]
```

### AliExpress search results

Store page: [atlasdataworks/aliexpress-search-scraper](https://apify.com/atlasdataworks/aliexpress-search-scraper)

Input ([examples/aliexpress.json](examples/aliexpress.json)), the same as the published example [aliexpress orders sold and ratings us](https://apify.com/atlasdataworks/aliexpress-search-scraper/examples/aliexpress-orders-sold-and-ratings-us):

```json
{
  "searchQueries": [
    "wireless earbuds"
  ],
  "maxItemsPerQuery": 20,
  "shipTo": "US",
  "currency": "USD"
}
```

Output. A real row from a US run on 2026-10-13, trimmed.

```json
[
  {
    "itemId": "1005012374506428",
    "title": "HTC NE76 Bluetooth Earphones, AI Translator Earbuds Mini Invisible Sleep Earbuds Soft Wireless Headphones Orange",
    "price": 11.79,
    "originalPrice": 26,
    "currency": "USD",
    "rating": 4.9,
    "soldCount": 1806,
    "shipFrom": "CN",
    "deliveryMinDays": 6,
    "deliveryMaxDays": 11,
    "shipTo": "US",
    "source": "search:wireless earbuds",
    "scrapedAt": "2026-10-13T07:11:43.023Z"
  }
]
```

### Etsy listings

Store page: [atlasdataworks/etsy-scraper](https://apify.com/atlasdataworks/etsy-scraper)

Input ([examples/etsy.json](examples/etsy.json)), the same as the published example [etsy necklaces category listings](https://apify.com/atlasdataworks/etsy-scraper/examples/etsy-necklaces-category-listings):

```json
{
  "searchQueries": [],
  "categoryUrls": [
    {
      "url": "https://www.etsy.com/c/jewelry/necklaces"
    }
  ],
  "maxItemsPerQuery": 20
}
```

Output. A real row from a run on 2026-10-30, trimmed.

```json
[
  {
    "listingId": "1095910732",
    "title": "Family Birthstone Necklace, Personalized Initial Leaf Charm Necklace",
    "price": 36.4,
    "wasPrice": 56,
    "discountPct": 35,
    "currency": "USD",
    "shopName": "BedrockBijoux",
    "shopRating": 4.78,
    "shopReviewCount": 5644,
    "starSeller": false,
    "source": "url:https://www.etsy.com/c/jewelry/necklaces",
    "scrapedAt": "2026-10-30T07:04:54.108Z"
  }
]
```

### Poland IT jobs and salaries

Store page: [atlasdataworks/cee-tech-jobs-scraper](https://apify.com/atlasdataworks/cee-tech-jobs-scraper)

Input ([examples/poland-it-jobs.json](examples/poland-it-jobs.json)), the same as the published example [data engineer salaries poland](https://apify.com/atlasdataworks/cee-tech-jobs-scraper/examples/data-engineer-salaries-poland):

```json
{
  "keyword": "data engineer",
  "boards": [
    "justjoin",
    "pracuj",
    "nofluffjobs"
  ],
  "maxJobsPerBoard": 8
}
```

Output. **Sample shape.** Field names follow the Actor's output schema. The values are placeholders, not real data.

```json
[
  {
    "source": "justjoin",
    "title": "<job title>",
    "company": "<employer name>",
    "locations": [{ "city": "<city>", "country": "PL" }],
    "remote": "hybrid",
    "seniority": "senior",
    "contractTypes": ["b2b"],
    "salary": { "min": 0, "max": 0, "currency": "PLN", "period": "<period>" },
    "techStack": ["<technology>"],
    "sourceUrl": "<offer URL>"
  }
]
```

### Greenhouse, Lever and Ashby jobs

Store page: [atlasdataworks/greenhouse-lever-ashby-jobs-scraper](https://apify.com/atlasdataworks/greenhouse-lever-ashby-jobs-scraper)

Input ([examples/greenhouse-lever-ashby-jobs.json](examples/greenhouse-lever-ashby-jobs.json)), the same as the published example [jobs with published salary](https://apify.com/atlasdataworks/greenhouse-lever-ashby-jobs-scraper/examples/jobs-with-published-salary):

```json
{
  "companies": [
    "ashby:ramp",
    "greenhouse:figma",
    "greenhouse:reddit"
  ],
  "hasSalary": true,
  "maxItemsPerCompany": 7,
  "maxItems": 100
}
```

Output. A real row from Ramp's Ashby board, read on 2026-12-23 by a run of the input above, trimmed.

```json
[
  {
    "source": "ashby",
    "company": "ramp",
    "title": "Paid Growth Lead, International",
    "locationText": "London, UK",
    "workplaceType": "on-site",
    "salary": {"min":92000,"max":126000,"currency":"GBP","period":"year"},
    "postedAt": "2026-12-19T06:47:34.720Z",
    "jobUrl": "https://jobs.ashbyhq.com/ramp/a6f959cb-1076-40d5-bfd1-7293cc77826b"
  }
]
```

### Public tender notices

Store page: [atlasdataworks/procurement-monitor](https://apify.com/atlasdataworks/procurement-monitor)

Input ([examples/tenders.json](examples/tenders.json)), the same as the published example [monitor it tenders in poland](https://apify.com/atlasdataworks/procurement-monitor/examples/monitor-it-tenders-in-poland):

```json
{
  "sources": "both",
  "cpvCodes": [
    "72"
  ],
  "tedCountries": [
    "POL"
  ],
  "maxNotices": 50,
  "deltaMode": true
}
```

Output. **Sample shape.** Field names follow the Actor's output schema and the values illustrate the format. This is not a copy of a real notice.

```json
[
  {
    "source": "ted",
    "noticeId": "<notice number>",
    "type": "contract-notice",
    "title": "<notice title>",
    "buyer": { "name": "<buyer name>", "country": "<country code>" },
    "cpv": ["72000000"],
    "publishedAt": "<date>",
    "deadlineAt": "<date>",
    "sourceUrl": "<notice page URL>"
  }
]
```

## How to call an Actor

You need an Apify account. Get your API token in Apify Console under Settings, API & Integrations, and keep it out of source control. The examples use the Walmart Actor; swap the name and the input file for any other.

| Actor name | Input file |
|---|---|
| `atlasdataworks/amazon-unified-extractor` | `examples/amazon.json` |
| `atlasdataworks/amazon-bestsellers-scraper` | `examples/amazon-best-sellers.json` |
| `atlasdataworks/walmart-scraper` | `examples/walmart.json` |
| `atlasdataworks/aliexpress-search-scraper` | `examples/aliexpress.json` |
| `atlasdataworks/etsy-scraper` | `examples/etsy.json` |
| `atlasdataworks/cee-tech-jobs-scraper` | `examples/poland-it-jobs.json` |
| `atlasdataworks/greenhouse-lever-ashby-jobs-scraper` | `examples/greenhouse-lever-ashby-jobs.json` |
| `atlasdataworks/procurement-monitor` | `examples/tenders.json` |

### Apify API

One request starts a run and returns the rows. In the URL, the slash in the Actor name becomes a tilde. The endpoint waits up to 300 seconds; for longer runs, start the run and read its dataset afterwards.

```bash
curl -X POST "https://api.apify.com/v2/actors/atlasdataworks~walmart-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer <YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d @examples/walmart.json
```

### JavaScript

`npm i apify-client`

```js
import { readFile } from 'node:fs/promises';
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: '<YOUR_APIFY_TOKEN>' });
const input = JSON.parse(await readFile('examples/walmart.json', 'utf8'));

const run = await client.actor('atlasdataworks/walmart-scraper').call(input);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### Python

`pip install apify-client`

```python
import json
from apify_client import ApifyClient

client = ApifyClient('<YOUR_APIFY_TOKEN>')
with open('examples/walmart.json', encoding='utf-8') as f:
    run_input = json.load(f)

run = client.actor('atlasdataworks/walmart-scraper').call(run_input=run_input)
if run is None:
    raise SystemExit('Actor run failed')
for item in client.dataset(run.default_dataset_id).list_items().items:
    print(item)
```

### AI agents (MCP)

Apify runs an MCP server at `https://mcp.apify.com`. Name the Actors you want in the `tools` query parameter, separated by commas. Your client opens a browser window to sign in to Apify on first connection.

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=atlasdataworks/walmart-scraper"
    }
  }
}
```

In Claude Code:

```bash
claude mcp add --transport http apify "https://mcp.apify.com?tools=atlasdataworks/walmart-scraper"
```

To load all eight:

```text
https://mcp.apify.com?tools=atlasdataworks/amazon-unified-extractor,atlasdataworks/amazon-bestsellers-scraper,atlasdataworks/walmart-scraper,atlasdataworks/aliexpress-search-scraper,atlasdataworks/etsy-scraper,atlasdataworks/cee-tech-jobs-scraper,atlasdataworks/greenhouse-lever-ashby-jobs-scraper,atlasdataworks/procurement-monitor
```

See [Apify's MCP documentation](https://docs.apify.com/platform/integrations/mcp).

### n8n

For any of the eight Actors, use Apify's node, `@apify/n8n-nodes-apify` (n8n Cloud and self-hosted; see [Apify's n8n guide](https://docs.apify.com/platform/integrations/n8n)). Run the Actor by its name, paste an input file as the input JSON, and read the run's dataset.

For Amazon on self-hosted n8n there is also a community node, [`n8n-nodes-amazon-scraper`](https://www.npmjs.com/package/n8n-nodes-amazon-scraper): Settings, Community Nodes, Install.

## Support

Open an issue in this repository, or use the Issues tab on the Actor's Apify Store page.

## License and terms

The examples and documentation in this repository are under the [MIT License](LICENSE). The Actors run on Apify and are not open source. Marketplace, job board and source names belong to their owners; Atlas DataWorks is not affiliated with them.
