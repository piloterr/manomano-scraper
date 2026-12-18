<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="ManoMano Scraper API by Piloterr – scrape ManoMano data as JSON" width="100%"></a>
</p>

# ManoMano Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr ManoMano Scraper API** lets you extract public data from ManoMano as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **ManoMano Product API** — ManoMano product API: read a ManoMano product page from its URL, with the current price including VAT, brand and seller details.
- **ManoMano Product Offer API** — ManoMano offers API: list the other sellers of a ManoMano product by product ID, with price and seller for each offer.
- **ManoMano Search API** — Search ManoMano by category URL or keyword and get product cards with main price, brand name, image and pagination.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [ManoMano Product API](#manomano-product-api) | `/v2/manomano/product` | 200 | ManoMano product API |
| [ManoMano Product Offer API](#manomano-product-offer-api) | `/v2/manomano/product/offer` | 100 | ManoMano offers API |
| [ManoMano Search API](#manomano-search-api) | `/v2/manomano/search` | 200 | Search ManoMano by category URL or keyword and get product cards with main price, brand name, image and pagination. |

## Table of contents

- [How it works](#how-it-works)
- [ManoMano Product API](#manomano-product-api)
- [ManoMano Product Offer API](#manomano-product-offer-api)
- [ManoMano Search API](#manomano-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## ManoMano Product API

ManoMano product API: read a ManoMano product page from its URL, with the current price including VAT, brand and seller details.

`GET | POST https://api.piloterr.com/v2/manomano/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full ManoMano product page URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/manomano/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.manomano.fr/p/perceuse-visseuse-lxt-makita-18-v-3-ah-84523637?product_id=158588345",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ManomanoProduct = {
  ean?: string;
  brand?: {
    id?: number;
    url?: string;
    name?: string;
    image_url?: string;
  };
  media?: {
    type?: string;
    large_url?: string;
  }[];
  price?: {
    retail_price?: {
      amount_with_vat?: number;
    };
    primary_price?: {
      amount_with_vat?: number;
      amount_without_vat?: number;
    };
    discount_percentage?: number;
  };
  title?: string;
  seller?: {
    id?: number;
    url?: string;
    name?: string;
    country?: string;
  };
  currency?: string;
  model_id?: number;
  article_id?: number;
  product_id?: number;
  is_sellable?: boolean;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.manomano.fr/p/perceuse-visseuse-lxt-makita-18-v-3-ah-84523637?product_id=158588345",
});

const response = await fetch(`https://api.piloterr.com/v2/manomano/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ManomanoProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/manomano/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.manomano.fr/p/perceuse-visseuse-lxt-makita-18-v-3-ah-84523637?product_id=158588345"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "ean": "0088381804882",
  "brand": {
    "id": 16,
    "url": "https://www.manomano.fr/marque/makita-16",
    "name": "MAKITA",
    "image_url": "https://cdn.manomano.com/images/brands/028c5538-0219-446e-8b80-574e9cd93a1a.png"
  },
  "media": [
    {
      "type": "image",
      "large_url": "https://cdn.manomano.com/pim-media/images/large/9c7e21d66ddc6c646bd8aab8aa145e620dcb2cac.jpg"
    }
  ],
  "price": {
    "retail_price": {
      "amount_with_vat": 208.27
    },
    "primary_price": {
      "amount_with_vat": 189,
      "amount_without_vat": 157.5
    },
    "discount_percentage": 9
  },
  "title": "Makita – Perceuse-visseuse 18V DDF482SFE – 2 batteries 3Ah – Moteur Brushless",
  "seller": {
    "id": 0,
    "url": "example",
    "name": "example",
    "country": "example"
  },
  "currency": "EUR",
  "model_id": 89580210,
  "article_id": 84523637,
  "product_id": 158588345,
  "is_sellable": true,
  "price_display": "189,00 €"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `ean` | string |  |
| `brand` | object |  |
| `brand.id` | integer |  |
| `brand.url` | string |  |
| `brand.name` | string |  |
| `brand.image_url` | string |  |
| `media[]` | object[] |  |
| `media[].type` | string |  |
| `media[].large_url` | string |  |
| `price` | object |  |
| `price.retail_price` | object |  |
| `price.primary_price` | object |  |
| `price.discount_percentage` | integer |  |
| `title` | string |  |
| `seller` | object |  |
| `seller.id` | integer |  |
| `seller.url` | string |  |
| `seller.name` | string |  |
| `seller.country` | string |  |
| `currency` | string |  |
| `model_id` | integer |  |
| `article_id` | integer |  |
| `product_id` | integer |  |
| `is_sellable` | boolean |  |
| `price_display` | string |  |

## ManoMano Product Offer API

ManoMano offers API: list the other sellers of a ManoMano product by product ID, with price and seller for each offer. Regions: FR, GB, DE, ES, IT.

`GET | POST https://api.piloterr.com/v2/manomano/product/offer` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Numeric ManoMano product id from the product endpoint. |
| `region` | string | — | ManoMano country. FR, GB, DE, ES, or IT. Default FR. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/manomano/product/offer",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "158588345",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ManomanoProductOffer = {
  count?: number;
  results?: {
    sku?: {
      title?: string;
    };
    price?: number;
    market?: string;
    seller?: {
      is_m_f?: boolean;
      contract_id?: string;
      contract_name?: string;
      country_location?: string;
    };
    product_id?: string;
    is_sellable?: boolean;
    price_display?: string;
  }[];
};

const params = new URLSearchParams({
  "query": "158588345",
});

const response = await fetch(`https://api.piloterr.com/v2/manomano/product/offer?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ManomanoProductOffer;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/manomano/product/offer
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "158588345"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "count": 6,
  "results": [
    {
      "sku": {
        "title": "Makita – Perceuse-visseuse 18V DDF482SFE"
      },
      "price": 214.95,
      "market": "B2C",
      "seller": {
        "is_m_f": false,
        "contract_id": "example",
        "contract_name": "example",
        "country_location": "example"
      },
      "product_id": "359528470",
      "is_sellable": true,
      "price_display": "214,95 €"
    }
  ]
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `count` | integer |  |
| `results[]` | object[] |  |
| `results[].sku` | object |  |
| `results[].price` | number |  |
| `results[].market` | string |  |
| `results[].seller` | object |  |
| `results[].product_id` | string |  |
| `results[].is_sellable` | boolean |  |
| `results[].price_display` | string |  |

## ManoMano Search API

Search ManoMano by category URL or keyword and get product cards with main price, brand name, image and pagination.

`GET | POST https://api.piloterr.com/v2/manomano/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | ManoMano category URL or keyword. A keyword is opened on manomano.fr. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/manomano/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.manomano.fr/perceuse-1146",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ManomanoSearch = {
  results?: {
    url?: string;
    brand?: {
      id?: number;
      name?: string;
    };
    title?: string;
    is_mmf?: boolean;
    prices?: {
      main?: number;
      retail?: number;
      discount?: string;
    };
    article_id?: string;
    brand_name?: string;
    product_id?: string;
    seller_name?: string;
    price_display?: string;
    image_fullpath?: string;
  }[];
  pagination?: {
    next?: boolean;
    current?: number;
    total_hits?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "https://www.manomano.fr/perceuse-1146",
});

const response = await fetch(`https://api.piloterr.com/v2/manomano/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ManomanoSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/manomano/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.manomano.fr/perceuse-1146"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.manomano.fr/p/perceuse-visseuse-lxt-makita-18-v-3-ah-84523637?product_id=158588345",
      "brand": {
        "id": 16,
        "name": "MAKITA"
      },
      "title": "Makita – Perceuse-visseuse 18V DDF482SFE – 2 batteries 3Ah – Moteur Brushless",
      "is_mmf": false,
      "prices": {
        "main": 189,
        "retail": 208.27,
        "discount": "9"
      },
      "article_id": "84523637",
      "brand_name": "MAKITA",
      "product_id": "158588345",
      "seller_name": "example",
      "price_display": "189,00 €",
      "image_fullpath": "https://cdn.manomano.com/pim-media/images/medium/6f240a922d86f0dec7bab96b2e8f3f41c58e3c93.jpg"
    }
  ],
  "pagination": {
    "next": true,
    "current": 1,
    "total_hits": 11143,
    "total_pages": 100,
    "total_results": 6000
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].url` | string |  |
| `results[].brand` | object |  |
| `results[].title` | string |  |
| `results[].is_mmf` | boolean |  |
| `results[].prices` | object |  |
| `results[].article_id` | string |  |
| `results[].brand_name` | string |  |
| `results[].product_id` | string |  |
| `results[].seller_name` | string |  |
| `results[].price_display` | string |  |
| `results[].image_fullpath` | string |  |
| `pagination` | object |  |
| `pagination.next` | boolean |  |
| `pagination.current` | integer |  |
| `pagination.total_hits` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Product Offer | Search |
|---|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`product-offer`](examples/curl/product_offer.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`product-offer`](examples/php/product_offer.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`product-offer`](examples/csharp/ProductOffer.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`product-offer`](examples/go/product_offer.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`product-offer`](examples/java/ProductOfferExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`product-offer`](examples/ruby/product_offer.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`product-offer`](examples/nodejs/product_offer.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — ManoMano plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape ManoMano?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/manomano/product` **200**, `/v2/manomano/product/offer` **100**, `/v2/manomano/search` **200**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the ManoMano API return?

Each endpoint returns structured JSON: **ManoMano Product** — `ean`, `brand`, `brand.id`, `brand.url`, `brand.name`, `brand.image_url`; **ManoMano Product Offer** — `count`, `results[]`, `results[].sku`, `results[].price`, `results[].market`, `results[].seller`; **ManoMano Search** — `results[]`, `results[].url`, `results[].brand`, `results[].title`, `results[].is_mmf`, `results[].prices`.

### Can I target a specific country or language?

Yes, use `region` — see the parameter tables above for accepted values.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>ManoMano is a trademark of its respective owner. This repository is not affiliated with or endorsed by ManoMano. Examples are released under the MIT license.</sub>
