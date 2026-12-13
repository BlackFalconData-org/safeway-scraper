# Safeway & Albertsons Grocery Price Scraper

Extract structured data from [safeway.com](https://safeway.com) — grocery products from Safeway, Albertsons, Vons, Jewel-Osco and every other Albertsons Companies store, per store or ZIP code. Get Club Card price, unit price and UPC/GTIN from weekly deals, the full catalog or a keyword search.

**[Safeway & Albertsons Grocery Price Scraper on Apify →](https://apify.com/blackfalcondata/safeway-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword. Filter by 🏬 store brand, and more.

**Multiple input modes** — weekly offers or full catalog or keyword search. Switch modes without re-scraping.

**Incremental mode** — Only get new or changed products since your last run. Content hash per product — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run duplicate detection across runs. Build audit trails of how products evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Result cap** — Stop after N products (up to 100.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every product returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured products from safeway.com on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor products, track trends, and analyze market dynamics with structured, deduplicated data from safeway.com.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired ${NOUNS}. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per product is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "banner": "safeway",
  "mode": "weeklyOffers",
  "maxResults": 100,
  "onlyOffers": false,
  "inStockOnly": false,
  "compact": false,
  "excludeEmptyFields": false,
  "incrementalMode": false,
  "skipReposts": false,
  "notifyOnlyChanges": false,
  "notificationLimit": 5
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Search mode only: product keywords. Use a JSON array for several, e.g. ["milk","coffee"]. |
| `maxResults` | integer | `100` | Maximum products in total (0 = everything). |
| `startUrls` | array | `[]` | Optional: paste search-results, aisle or product URLs from Safeway, Albertsons or a sister store. Each URL becomes its own task; results are de-duplicated by product. |
| `mode` | enum | `"weeklyOffers"` | Weekly offers = the current flyer / deals. Catalog = the whole assortment (or the categories below). Search = products matching your keywords. |
| `banner` | enum | `"safeway"` | Which Albertsons Companies store brand to collect. Prices, offers and stock differ per brand and per store. |
| `categories` | array | `[]` | Departments to browse (weekly offers / catalog): a name such as "Dairy, Eggs & Cheese" or a category id such as 1_11 (aisle 1_11_4, shelf 1_11_4_5). Leave empty for the whole store. |
| `postalCode` | string | — | US ZIP code: prices and stock from the nearest store of the chosen brand. Leave empty for a default store. |
| `storeIds` | array | `[]` | One or more store ids of the chosen brand (the number in the store page URL). Each store is collected separately and every record carries its storeId. |
| `onlyOffers` | boolean | `false` | Drop products at their regular price. |
| `priceMin` | number | — | Lowest shelf price to keep. |
| `priceMax` | number | — | Highest shelf price to keep. |
| `inStockOnly` | boolean | `false` | Drop products the shop marks out of stock. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against previous run state. stateKey is optional — defaults to a value derived from search inputs (mode, categories, keywords, stores and filters) so different filter sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe. Leave empty to auto-generate from search inputs. |
| `skipReposts` | boolean | `false` | When incremental, skip products whose content matches an expired product from a prior run (cross-run duplicate detection). |
| `emitUnchanged` | boolean | `false` | When incremental mode is on, also emit listings whose content has not changed since the last run. |
| `emitExpired` | boolean | `false` | When incremental mode is on, also emit listings that were seen before but are no longer found. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED products. Has no effect outside incremental mode. |
| `notificationLimit` | integer | `5` | Maximum number of products included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every product returns the same 97-field schema. Missing values are `null` — never omitted.

- `recordType`
- `verdict`
- `retailer`
- `banner`
- `country`
- `productId`
- `sku`
- `bpn`
- `upc`
- `gtin`
- `gtinRaw`
- `url`
- `portalUrl`
- `sourceUrl`
- `title`
- `brand`
- `imageUrl`
- `size`
- `category`
- `department`
- `departmentId`
- `aisle`
- `aisleId`
- `shelf`
- `categoryId`
- `price`
- `regularPrice`
- `currency`
- `onSale`
- `isDeal`
- `weeklyAd`
- `priceRequiresMembership`
- `promoDescription`
- `promoEndDate`
- `digitalCouponAvailable`
- `digitalCouponText`
- `offers`
- `coupons`
- `regularUnitPrice`
- `unitOfMeasure`
- `snapEligible`
- `sellByWeight`
- `sellByWeightCode`
- `averageWeight`
- `discountPercent`
- `isOnOffer`
- `offerLabel`
- `offerValidFrom`
- `offerValidUntil`
- `deposit`
- `multiBuyQty`
- `multiBuyPrice`
- `memberPrice`
- `offerType`
- `memberProgram`
- `maxPurchaseQty`
- `minQty`
- `lowestPrice30d`
- `isFromPrice`
- `packSize`
- `packUnit`
- `packCount`
- `unitSize`
- `isWeighed`
- `netWeight`
- `drainedWeight`
- `unitPrice`
- `unitPriceUnit`
- `unitPricePerKg`
- `unitPricePerLiter`
- `unitPriceRaw`
- `unitPriceComputed`
- `unitPriceMismatch`
- `unitPriceBasis`
- `unitSystem`
- `inStock`
- `stockLevel`
- `stockQty`
- `storeId`
- `storeName`
- `storeAddress`
- `storeMetadataFromCache`
- `storeMetadataObservedAt`
- `storeDistanceMiles`
- `storeTimeZone`
- `aisleLocation`
- `searchRank`
- `fulfillment`
- `countryOfOrigin`
- `sourceJobId`
- `searchQuery`
- `contentHash`
- `detailFetched`
- `scrapedAt`
- `source`
- `offerChange`
- `changeType`

---

## Sample output

One object per product. Here is a real example from a production run:

```json
{
  "recordType": "product",
  "verdict": "ok",
  "retailer": "safeway.com",
  "banner": "safeway",
  "country": "US",
  "productId": "960280759",
  "sku": "960280759",
  "bpn": "960280759",
  "upc": "0007989300411",
  "gtin": "0079893004112",
  "gtinRaw": null,
  "url": "https://www.safeway.com/shop/product-details.960280759.html"
}
```

*Truncated — full records contain 97 fields. See Output fields for the complete schema.*

**[Try Safeway & Albertsons Grocery Price Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/safeway-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.0012 |
| Result | $0.00059 |

See the [actor on Apify](https://apify.com/blackfalcondata/safeway-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape safeway.com?**
Use this actor on Apify to extract structured data from safeway.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get safeway.com data as JSON, CSV, or Excel?**
The actor writes each product to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape safeway.com?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check safeway.com's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for ${NOUNS} extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each product gets a content hash. On subsequent runs, only new or changed products are emitted — saving time, compute, and storage. Expired products can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Safeway & Albertsons Grocery Price Scraper](https://apify.com/blackfalcondata/safeway-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 12*
