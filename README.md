# Costco Scraper

Scrape Costco search results with SerpApi's Costco Search API. Search costco.com, costco.ca in English or French, and Costco's business sites in the United States and Canada by keyword or category, for a delivery ZIP or postal code and a Costco warehouse, sorted by best match, price, rating, newest, brand, or best sellers, with Costco's filters for delivery, warehouse availability, price ranges, ratings, brands, and product features. Get each product's Costco product ID, title, link, thumbnail, badges, rating, reviews, online or warehouse price, price before the savings on costco.ca, promotion, color options, and delivery and warehouse availability, and its item number on the business sites, plus the warehouse and delivery location of the search, the category breadcrumbs, and the filters with their product counts.

## How to scrape Costco search results

Search Costco with a simple GET request:

```text
https://serpapi.com/search?engine=costco&q=laundry+detergent&api_key=SERPAPI_API_KEY
```

- `q` is the search query: anything you'd use in a regular Costco search, e.g., `laundry detergent`, `coffee`, or `paper towels`. `category` searches a Costco category instead, by the name in its URL, e.g., `coffee-espresso-makers` for `https://www.costco.com/coffee-espresso-makers.html`, with or without `q`. One of them is required.
- `api_key` is your SerpApi API key. Replace `SERPAPI_API_KEY` with it.
- `costco_domain` sets the Costco site: `costco.com` (default), `costco.ca`, or the business sites `costcobusinessdelivery.com` in the United States and `costcobusinesscentre.ca` in Canada. Set `language` to `fr_CA` for French on the Canadian sites.
- `delivery_zip` sets the delivery location: a US ZIP code, with or without ZIP+4, e.g., `10001` or `10001-2062`, on costco.com, or a Canadian postal code, e.g., `M5V 3L9`, on costco.ca. It defaults to 98027 on costco.com and M4V 2H7 on costco.ca. The business sites don't support it.
- `store_id` sets the Costco warehouse by its number, e.g., `110` for Issaquah. On the business sites, it sets the business center, e.g., `115` for Lynnwood Bus Ctr, and without it, products have no price.
- `sort_by` sorts the products: `best_match` (default), `price_low_to_high`, `price_high_to_low`, `top_rated`, or `newest`. On the business sites, `brand_a_to_z` and `best_sellers` replace `top_rated` and `newest`.
- `refinement` applies Costco's filters as `key=value`, with `,` between values and `||` between keys, e.g., `brands=Tide,Kirkland Signature` for both brands, or `brands=Tide||price=(25,50)||rating=(4,5)`. `min_price` and `max_price` set a price range in whole numbers.
- `page` gets the next pages of results, with 24 products per page, or 1 to 120 with `ps`.

`search_information.location` shows the warehouse and the postal code of the search: Issaquah, warehouse 110, and 98027 by default, or Queens, warehouse 243, with `delivery_zip=10001`. For `laundry detergent`, the 22 products that were on both first pages had the same prices, promotions, and availability, and each page had 2 products that the other didn't, e.g., Kirkland Signature Ultra Clean HE Laundry Detergent Pacs, 152-count at $23.49 for 10001, in place of Kirkland Signature Ultra Clean Laundry Detergent Pacs, 152-count at $22.99.

`price` is the online price after the savings in `promotion`: Costco shows the first of the 24 products, Kirkland Signature Ultra Clean Free & Clear HE Liquid Laundry Detergent, 146 loads, 194 fl oz, at an Online Price of $17.89, "After $3.60 OFF". Of the 24 products, 7 had a promotion, from $3.60 OFF to $8 OFF. Members Only products have no price: 12 of the 17 results for `keurig` in `coffee-espresso-makers` were Members Only, e.g., Keurig K-Mini Mate Plus Single-Serve Coffee Maker with Water Filter and K-Cup Pods, with $30 OFF.

[Register at SerpApi](https://serpapi.com?utm_source=github_costco_scraper) to get your API key, and keep it private.

### Playground

Try the request live in the [SerpApi Playground](https://serpapi.com/playground?engine=costco&q=laundry+detergent&utm_source=github_costco_scraper).

[![Costco Search API results in the SerpApi Playground](images/playground.png)](https://serpapi.com/playground?engine=costco&q=laundry+detergent&utm_source=github_costco_scraper)

## Code examples

The code examples read your API key from the `SERPAPI_API_KEY` environment variable:

```bash
export SERPAPI_API_KEY="SERPAPI_API_KEY"
```

Each example searches Costco for laundry detergent and prints the title, price, and promotion of each product on the first page.

### curl integration

Send the request with curl, which prints the full JSON response:

```bash
curl --get https://serpapi.com/search \
 --data-urlencode engine="costco" \
 --data-urlencode q="laundry detergent" \
 --data-urlencode api_key="$SERPAPI_API_KEY"
```

### JavaScript integration

Install the [SerpApi JavaScript library](https://github.com/serpapi/serpapi-javascript) and set your project to use ES modules:

```bash
npm install serpapi
npm pkg set type=module
```

Create an `index.js` file:

```javascript
import { getJson } from "serpapi";

const results = await getJson({
  engine: "costco",
  api_key: process.env.SERPAPI_API_KEY,
  q: "laundry detergent",
});

for (const product of results.organic_results ?? []) {
  console.log(product.title, product.price ?? "", product.promotion ?? "");
}
```

Run it with `node index.js`.

### Python integration

Install the [SerpApi Python library](https://github.com/serpapi/serpapi-python):

```bash
pip install serpapi
```

Create a `main.py` file:

```python
import os
import serpapi

client = serpapi.Client(api_key=os.getenv("SERPAPI_API_KEY"))
results = client.search({
    "engine": "costco",
    "q": "laundry detergent",
})

for product in results.get("organic_results", []):
    print(product["title"], product.get("price"), product.get("promotion"))
```

Run it with `python main.py`.

### Ruby integration

Install the [SerpApi Ruby library](https://github.com/serpapi/serpapi-ruby):

```bash
gem install serpapi
```

Create a `main.rb` file:

```ruby
require "serpapi"

client = SerpApi::Client.new(engine: "costco", api_key: ENV.fetch("SERPAPI_API_KEY"))
results = client.search(q: "laundry detergent")

results.fetch(:organic_results, []).each do |product|
  puts "#{product[:title]} #{product[:price]} #{product[:promotion]}"
end

client.close
```

Run it with `ruby main.rb`.

### PHP integration

Install the [SerpApi PHP library](https://github.com/serpapi/serpapi-php):

```bash
composer require serpapi/serpapi-php
```

Create an `index.php` file:

```php
<?php
require 'vendor/autoload.php';

use SerpApi\Client;

$client = new Client(getenv('SERPAPI_API_KEY'), 'costco');
$results = $client->search([
  'q' => 'laundry detergent',
]);

foreach ($results->organic_results ?? [] as $product) {
  echo $product->title . ' ' . ($product->price ?? '') . ' ' . ($product->promotion ?? '') . PHP_EOL;
}
```

Run it with `php index.php`.

### Go integration

Create a Go module and install the [SerpApi Go library](https://github.com/serpapi/serpapi-golang):

```bash
go mod init example.com/costco
go get github.com/serpapi/serpapi-golang
```

Create a `main.go` file:

```go
package main

import (
	"fmt"
	"os"

	"github.com/serpapi/serpapi-golang"
)

func main() {
	setting := serpapi.NewSerpApiClientSetting(os.Getenv("SERPAPI_API_KEY"))
	setting.Engine = "costco"
	client := serpapi.NewClient(setting)

	results, err := client.Search(map[string]string{
		"q": "laundry detergent",
	})
	if err != nil {
		panic(err)
	}

	products, _ := results["organic_results"].([]interface{})
	for _, item := range products {
		product := item.(map[string]interface{})
		price, _ := product["price"].(string)
		promotion, _ := product["promotion"].(string)
		fmt.Println(product["title"], price, promotion)
	}
}
```

Run it with `go run .`.

### Rust integration

Create a Cargo project and add the [SerpApi Rust library](https://github.com/serpapi/serpapi-rust) and Tokio:

```bash
cargo new costco && cd costco
cargo add serpapi tokio --features tokio/full
```

Replace `src/main.rs` with:

```rust
use serpapi::serpapi::Client;
use std::collections::HashMap;
use std::env;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut default = HashMap::new();
    default.insert("api_key".to_string(), env::var("SERPAPI_API_KEY")?);
    default.insert("engine".to_string(), "costco".to_string());
    let client = Client::new(default)?;

    let mut parameter = HashMap::new();
    parameter.insert("q".to_string(), "laundry detergent".to_string());

    let results = client.search(parameter).await?;
    if let Some(products) = results["organic_results"].as_array() {
        for product in products {
            println!(
                "{} {} {}",
                product["title"].as_str().unwrap_or_default(),
                product["price"].as_str().unwrap_or_default(),
                product["promotion"].as_str().unwrap_or_default()
            );
        }
    }
    Ok(())
}
```

Run it with `cargo run`.

### Other programming languages

Official libraries are also available for [Java](https://github.com/serpapi/serpapi-java), [.NET](https://github.com/serpapi/serpapi-dotnet), [Swift](https://github.com/serpapi/serpapi-swift), and [C++](https://github.com/serpapi/serpapi-cpp). See [SerpApi integrations](https://serpapi.com/integrations?utm_source=github_costco_scraper) for setup guides, or use a simple GET request from any programming language.

### Errors

Failed requests return an HTTP error status and a JSON body with an `error` message. The most common are `401` for an invalid API key, `400` for a missing or invalid parameter, such as a request without `q` or `category`, which returns "Missing query `q` or `category` parameter.", and `429` when you exceed your hourly throughput limit or run out of searches. Invalid values also return `400`, e.g., "Unsupported `fr_CA` language parameter for `costco.com`.", "`delivery_zip` parameter isn't supported for `costcobusinessdelivery.com`.", "Unsupported `top_rated` sort_by parameter for `costcobusinessdelivery.com`.", "`refinement` parameter should be in the format of `key=value`, with `,` between values and `||` between keys (e.g., `brands=Kirkland Signature||rating=(4,5)`).", or "`ps` parameter must be an integer between 1 and 120." See [API status and error codes](https://serpapi.com/api-status-and-error-codes?utm_source=github_costco_scraper) for the full list.

A search without results still returns `200`, with `search_metadata.status` set to `Success`, `search_information.organic_results_state` set to `Fully empty`, and the error "Costco hasn't returned any results for this query.", so check for `error` before reading `organic_results`. This happens for a query Costco has no products for, e.g., `qwxzvbnmplk`, for a category that doesn't exist, e.g., `nonexistent-category-xyz`, and for a page after the last, e.g., page 6 of `laundry detergent`, whose 110 results end on page 5. A ZIP code or warehouse number that Costco doesn't know also returns `200` and an error, without `search_information`, e.g., "Unsupported `00000` delivery_zip parameter." or "Unsupported `99999` store_id parameter.", and so do a `refinement` key that Costco doesn't have, e.g., `nonsense=xyz`, with "Unsupported `refinement` parameter.", and a filter that isn't available for the location, e.g., `mdoPickup=true` at the default 98027, with "`mdoPickup` refinement isn't available for this location."

## Output formats: JSON and Markdown

Choose structured JSON for applications or Markdown for LLMs and AI agents:

- JSON is the default output and is useful when you need individual result fields.
- Add `output=md` to receive Markdown instead, which is more token-efficient.

Markdown is plain text, not JSON: YAML front matter with the search metadata and parameters, followed by the search information with the location, the breadcrumbs of a category search as a numbered list of links to Costco, a table of the products with a column for each field, with the title linked to Costco, the thumbnail as an image, and the badges and color names joined with commas, a table of the options of each filter with their values and counts, with the categories linked to their searches in Markdown, and links to the other pages in Markdown. The prices as numbers, in the `extracted_` fields, the images of the colors, the Costco `link` of the filter options, and the `serpapi_link` of the breadcrumbs and of the filter options other than categories are only in the JSON response. Read the response body as text instead of parsing it.

| Client | Markdown request |
|--------|------------------|
| curl | `--data-urlencode output="md"` |
| Python | `client.search({..., "output": "md"})` |
| PHP | `$client->md([...])` |
| Go | `client.Md(map[string]string{...})` |
| Rust | `client.md(parameter).await?` |

If your SDK doesn't have a Markdown helper yet, send a plain HTTP request with `output=md` and read the body as text. Learn more about [Markdown output](https://serpapi.com/markdown-output?utm_source=github_costco_scraper).

## Costco Search API parameters

See the [Costco Search API documentation](https://serpapi.com/costco-search-api?utm_source=github_costco_scraper) and its pages on [organic results](https://serpapi.com/costco-organic-results?utm_source=github_costco_scraper), [filtering](https://serpapi.com/costco-filtering?utm_source=github_costco_scraper), [price bounds](https://serpapi.com/costco-price-bound?utm_source=github_costco_scraper), [sorting](https://serpapi.com/costco-sorting?utm_source=github_costco_scraper), [spell check](https://serpapi.com/costco-spell-check?utm_source=github_costco_scraper), and [pagination](https://serpapi.com/costco-pagination?utm_source=github_costco_scraper) for more details.

| Name | Description | Requirement |
|------|-------------|-------------|
| **Search query** | | |
| `q` | The search query: anything you'd use in a regular Costco search (e.g., `laundry detergent`, `coffee`, or `paper towels`). When Costco fixes the spelling (e.g., `toilt paper`), you get the results of the fixed query, in `search_information.spelling_fix` (e.g., toilet paper). A query can lead to a Costco category, as on Costco: `tv` returned the TVs category, with its `breadcrumbs`, and its `serpapi_pagination.next` link searches `category=televisions` without `q`. | Required, unless `category` is set |
| **Localization** | | |
| `costco_domain` | The Costco site to search: `costco.com` for the United States (default), `costco.ca` for Canada, or the business sites `costcobusinessdelivery.com` for the United States and `costcobusinesscentre.ca` for Canada. Other values (e.g., `costco.co.uk`) return a `400` error. The business sites add the `item_number` of each product, show prices only with `store_id`, and have no ratings, reviews, promotions, or warehouse availability. | Optional |
| `language` | The language of the results: `en_US` (default) on the US sites, and `en_CA` (default) or `fr_CA` for French on the Canadian sites. In French, the titles, prices, badges, promotions, availability, and filters are in French, e.g., 42,99 $, Épicerie Costco, 15 $ d'économie, Disponible, and Catégorie. Other values (e.g., `fr_CA` on costco.com, or `de_DE` on costco.ca) return a `400` error. | Optional |
| `delivery_zip` | The ZIP or postal code to deliver to: a 5-digit US ZIP code, optionally with ZIP+4, on costco.com (e.g., `10001` or `10001-2062`), or a Canadian postal code on costco.ca (e.g., `M5V 3L9`). It defaults to 98027 on costco.com and M4V 2H7 on costco.ca, and `search_information.location.postal_code` shows it as sent, e.g., 10001-2062. Without `store_id`, it also sets the warehouse, e.g., Queens, 243, for 10001. A code of the other country (e.g., `M5V 3L9` on costco.com) returns a `400` error, and a ZIP code that Costco doesn't know (e.g., `00000`) returns an error without results. The business sites don't support it. | Optional |
| `store_id` | The number of the Costco warehouse, like My Warehouse on Costco (e.g., `110` for Issaquah), which sets the warehouse of `warehouse_availability`. Without it, the warehouse depends on the delivery location, e.g., 110 for the default 98027 on costco.com, and 1316, Thorncliffe Park, for the default M4V 2H7 on costco.ca. To find a warehouse number, search with `delivery_zip` and read `search_information.location`. On the business sites, it's the number of a business center (e.g., `115` for Lynnwood Bus Ctr, or `595` for Scarborough Bus Ctr), and without it, products have no price or delivery availability, and there's no Price filter. A number that Costco doesn't know (e.g., `99999`) returns an error without results, and other values (e.g., `abc`) return a `400` error. | Optional |
| **Advanced parameters** | | |
| `sort_by` | The sort order: `best_match` for Best match (default), `price_low_to_high` for Price (low to high), or `price_high_to_low` for Price (high to low), plus `top_rated` for Ratings (high to low) and `newest` for Newest on costco.com and costco.ca, or `brand_a_to_z` for Brand (A to Z) and `best_sellers` for Best sellers on the business sites. With `top_rated`, the first product for `laundry detergent` was Downy Light Laundry Scent Beads, Ocean Mist, 39.9 oz, rated 5.0 from 2 reviews. Values of the other kind of site (e.g., `top_rated` on costcobusinessdelivery.com) return a `400` error. | Optional |
| **Advanced filters** | | |
| `category` | The Costco category to search in, by the name in its URL (e.g., `coffee-espresso-makers` for `https://www.costco.com/coffee-espresso-makers.html`), with or without `q`. The `serpapi_link` of each Category option in `filters` has its `category`, e.g., `grocery-household` for Grocery & Household Essentials. A category search without `q` has `breadcrumbs`, e.g., Appliances, Small Kitchen Appliances, and Coffee, Tea & Espresso Makers. A category that doesn't exist returns an error without results, and a value with spaces (e.g., `coffee espresso`) returns a `400` error. | Required, unless `q` is set |
| `refinement` | Costco's filters, as `key=value`, with `,` between the values of a key and `\|\|` between keys (e.g., `brands=Tide\|\|price=(25,50)\|\|rating=(4,5)`). The values are in `filters[].value[].value`, e.g., `programType=2DayDelivery`, `buyInWarehouse=true`, `showOutOfStock=true`, `price=(0,25)`, `rating=(4,5)`, or `brands=Kirkland Signature`. Price ranges take whole numbers, from low to high, and rating ranges can have decimals (e.g., `rating=(4.5,5)`, which returned 61 results for `laundry detergent`). Other ranges (e.g., `price=(25.5,50)`) return a `400` error, and a key that isn't in `filters` (e.g., `nonsense=xyz`) returns an error without results. The business sites support only the keys of their own filters, e.g., `programType` on costcobusinessdelivery.com returns a `400` error. | Optional |
| `min_price` | The lowest price, as a whole number (e.g., `10`). With `max_price=20`, `coffee` returned 223 results, with prices from $10.49 to $19.99 on the first page. With a `price` range in `refinement`, you get the products of both: `price=(0,25)` with `min_price=50` and `max_price=100` returned 55 results for `laundry detergent`, the 46 of $0 to $25 and the 9 of $50 to $100 in `filters`. Members Only products, which have no price, can match, e.g., 2 Members Only washers for `laundry detergent` with `min_price=100`. | Optional |
| `max_price` | The highest price, as a whole number (e.g., `20`). It must be greater than or equal to `min_price`, or it returns a `400` error. | Optional |
| **Pagination** | | |
| `page` | The page number (e.g., `1` (default) for the first page, `2` for the second). A page after the last returns an error without results. | Optional |
| `ps` | The number of products per page, from `1` to `120`. Defaults to `24`, as on Costco. `ps=120` returned all 110 products of `laundry detergent`, and other values (e.g., `121`) return a `400` error. | Optional |
| **SerpApi parameters** | | |
| `engine` | Set to `costco`. | Required |
| `api_key` | Your private SerpApi API key. | Required |
| `device` | Set to `desktop` (default), `tablet`, or `mobile`. | Optional |
| `no_cache` | Set to `true` to request fresh results instead of using the one-hour cache. Can't be combined with `async`. | Optional |
| `async` | Set to `true` for later retrieval through the [Searches Archive API](https://serpapi.com/search-archive-api?utm_source=github_costco_scraper). Can't be combined with `no_cache` or used with Ludicrous Speed enabled. | Optional |
| `zero_trace` | Enterprise only. Set to `true` to skip storing search parameters, files, and metadata on SerpApi servers. | Optional |
| `output` | Set to `json` (default), `html` for the raw HTML retrieved from Costco, or `md` for Markdown. | Optional |
| `json_restrictor` | Limit the JSON response to the fields you need. See the [JSON Restrictor](https://serpapi.com/json-restrictor?utm_source=github_costco_scraper) documentation. | Optional |

## Available data on Costco search results (JSON response)

Each item in `organic_results` is a product of the Costco site, with its prices in the site's currency. `search_information` has the number of results and the warehouse and delivery location of the search, `breadcrumbs` has the category path of a category search, and `filters` lists Costco's filters for the search, with the `refinement` value of each option and the number of products with it. The field guides below describe the possible fields and their types; they aren't literal API responses.

### What you get depends on the site and the product

Some fields appear only on some sites, for some products, or in some searches:

| Site, product, or search | Fields |
|--------------------------|--------|
| A product with savings or a deal | `promotion`, e.g., $3.60 OFF for Kirkland Signature Ultra Clean Free & Clear HE Liquid Laundry Detergent, 146 loads, 194 fl oz at $17.89, Price valid through 1/3/27 for Samsung 75" Class - U7900H Crystal UHD Series - 4K Smart TV at $399.99, or $40 OFF & Free Shipping* for a Members Only Nespresso coffee maker. 88 of the 339 costco.com products in the responses had one |
| A product with savings on costco.ca | `old_price`, the price before the savings, e.g., $58.99 for The Unscented Company Laundry Refill Box 400 loads, 10L (2.64 gal.) at $44.99, with $14 OFF. No costco.com product had one |
| A Members Only product | No `price`. None of the 26 Members Only products in the responses, 24 on costco.com and 2 on costco.ca, had one |
| A Warehouse Only product | `warehouse_price` instead of `price`, and no `delivery_availability`, for 4 of the 7 Warehouse Only products in the responses, e.g., $19.99 for Downy Light Laundry Scent Beads, Ocean Mist, 39.9 oz. The 3 others had a `price` and `delivery_availability`, e.g., Tide Advanced Care Liquid Laundry Detergent, Free & Gentle, 125 Loads, 154 fl oz at $23.99 |
| A product with options | `multiple_options_available` set to true, for 26 of the 339 costco.com products, and sometimes a price range in `price`, e.g., $54.99 - $74.99 for Kohler Terzet 3-piece Bath Accessory Set, with an `extracted_price` of 54.99 |
| A product in several colors | `variant_swatches`, with the name and images of each color, e.g., Stainless Steel, Matte Black, and Matte White for Café Specialty Coffee Maker with 10-Cup Glass Carafe, WiFi at $139.99. Only 3 products in the responses had them |
| A product with reviews | `rating` and `reviews`, e.g., 4.7419 and 2483 for Kirkland Signature Ultra Clean Free & Clear HE Liquid Laundry Detergent, 146 loads, 194 fl oz. New products can have `reviews` set to 0 and no `rating`, e.g., Cleancult Liquid Laundry Detergent, Fresh Linen, 192 Loads, 96 fl oz at $28.99 |
| A product sold in the warehouse | `warehouse_availability` in the warehouse of the search: In Stock, Low Stock, or Out of Stock. None of the 137 Online Only products on costco.com had one |
| A product on the business sites | `item_number`, e.g., 4054210, and `price` and `delivery_availability` only with `store_id` |
| A category search without `q`, or a query that leads to a category | `breadcrumbs`, e.g., Electronics and TVs for `tv` |
| A query Costco fixes the spelling of, e.g., `toilt paper` | `search_information.spelling_fix`, e.g., toilet paper, with `organic_results_state` set to Showing results for fixed spelling |
| A search with one page of results | No `serpapi_pagination`, e.g., for the 17 results of `keurig` in `coffee-espresso-makers` |

`product_id` is Costco's ID of the product, e.g., 100525739, which ends its `link`, e.g., `https://www.costco.com/p/-/kirkland-signature-ultra-clean-free--clear-he-liquid-laundry-detergent-146-loads-194-fl-oz/100525739`, with `?langId=-25` added in French. A product has another ID on another site, e.g., Kirkland Signature Ultra Clean Laundry Detergent Pacs, 152-count is 4000281659 on costco.com and 4000200504 on costco.ca. Prices are returned as displayed, in the site's currency and format, e.g., $17.89, or 42,99 $ in French, with a no-break space before the $, and as numbers in the matching `extracted_` fields, e.g., 17.89. `search_metadata.costco_url` links to the same search on Costco, e.g., `https://www.costco.com/s?keyword=laundry+detergent`.

Each page has up to 24 products, or up to 120 with `ps`. To get the next page, increase `page` or follow `serpapi_pagination.next`. `position` starts again from 1 on each page, and `serpapi_pagination.other_pages` links to up to 10 nearby pages, e.g., pages 1 and 3 to 11 from page 2 of `coffee`. `total_results` can change between requests, e.g., 112 or 110 for `laundry detergent`, whose page 5 had the last 14 products, a `previous` link, and no `next`.

### Organic results

Each product in `organic_results` can include these fields:

```json
{
  "organic_results": [
    {
      "position": "Integer - Position of the product on the page, from 1",
      "product_id": "String - Costco product ID, e.g., 100525739",
      "item_number": "String - Costco item number of a product on the business sites, e.g., 4054210",
      "title": "String - Title of the product, e.g., Kirkland Signature Ultra Clean Free & Clear HE Liquid Laundry Detergent, 146 loads, 194 fl oz",
      "link": "String - Link to the product on Costco",
      "thumbnail": "String - Link to the image of the product",
      "badges": "Array[String] - Badges of the product, e.g., 2-Day Delivery, Online Only, Members Only, Instant Savings, Costco Direct, Warehouse Only, or New",
      "variant_swatches": [
        {
          "name": "String - Name of the color, e.g., Stainless Steel",
          "swatch_image_url": "String - Link to the image of the color swatch",
          "image_url": "String - Link to the image of the product in this color"
        }
      ],
      "rating": "Float - Average rating out of 5, e.g., 4.7419",
      "reviews": "Integer - Number of reviews, e.g., 2483",
      "price": "String - Online price, as displayed, e.g., $17.89, 42,99 $, or $54.99 - $74.99 for a product with options",
      "extracted_price": "Float - Price as a number, the lowest of a price range, e.g., 17.89",
      "old_price": "String - Price before the savings on costco.ca, as displayed, e.g., $58.99",
      "extracted_old_price": "Float - Price before the savings as a number, e.g., 58.99",
      "warehouse_price": "String - Price of a Warehouse Only product in the warehouse, as displayed, e.g., $19.99",
      "extracted_warehouse_price": "Float - Warehouse price as a number, e.g., 19.99",
      "promotion": "String - Savings or deal, as written on Costco, e.g., $3.60 OFF, $40 OFF & Free Shipping*, Price valid through 1/3/27, or 15 $ d'économie",
      "multiple_options_available": "Boolean - true for a product with several options, e.g., colors",
      "delivery_availability": "String - Delivery availability, e.g., Available or Out of Stock",
      "warehouse_availability": "String - Availability in the warehouse of the search: In Stock, Low Stock, or Out of Stock"
    }
  ]
}
```

Every product has `position`, `product_id`, `title`, `link`, and `thumbnail`. Of the 339 costco.com products in the responses, 311 had a `price`, and the 28 others were the 24 Members Only products and the 4 Warehouse Only products with a `warehouse_price`. Of those 339, 313 had a `rating` and 327 had `reviews`: the 14 with `reviews` but no `rating` had 0 reviews. A promotion can have several lines, joined with `<br>`, e.g., "Price includes $400 savings.<br>Price valid through 12/30/26" for LG 5.5 cu. ft. Top Load Washer with AI Sensing and ezDispense. In French, the availability values are Disponible, En stock, and En rupture de stock. On the business sites, products have only `item_number`, `price`, and `delivery_availability` besides the fields of every product, and one product on costcobusinesscentre.ca had the badge NEW.

### Filters

Each filter in `filters` has its options, with their values for `refinement`:

```json
{
  "filters": [
    {
      "key": "String - Name of the filter, e.g., Category, Delivery Location, My Warehouse, Price, Member Reviews, Brand, Form, or Features",
      "value": [
        {
          "name": "String - Name of the option, e.g., Kirkland Signature",
          "count": "Integer - Number of products Costco shows for the option, e.g., 12",
          "value": "String - Value of the option for refinement, e.g., brands=Kirkland Signature",
          "selected": "Boolean - true if the option is applied",
          "link": "String - Link to the search on Costco with the option applied, or without it if it's selected",
          "serpapi_link": "String - SerpApi link to the search with the option applied, or without it if it's selected"
        }
      ]
    }
  ]
}
```

The filters depend on the search and the site. For `laundry detergent` on costco.com, `filters` had Category, with 8 options, Delivery Location, with 2-Day Delivery (37) and Delivery (112), My Warehouse, with Buy In Warehouse (34) and Show Out of Stock Items, which has no count, Price, Member Reviews, e.g., 4 & Up (97), Brand, with 40 options, e.g., Kirkland Signature (12) and Tide (11), Form, Features, Washer Load Type, Washer Size, and Power Source. A product matches a filter if it matches one of its values, and must match every filter: `brands=Tide,Kirkland Signature` returned 23 results, and `brands=Tide||price=(25,50)||rating=(4,5)` returned 6. Category options have no `value`: their `serpapi_link` sets `category`. In a category search, the parent categories have no `count`, and the selected category has only `name`, `count`, and `selected`. On costco.ca, the 2-day delivery option is Costco Grocery, with the value `programType=2DayDelivery`, and Member Reviews has 4 & Plus. The business sites have Category, Brand, What's New, e.g., NEW (3), with the value `whatSNew=NEW`, filters for the query, e.g., Roast Type, Certifications, Dietary Features, and Chip Type for `coffee`, and a Price filter only with `store_id`. In French, the filters have French names, e.g., Catégorie, Prix, Marque, and Nouveau, with the value `whatSNew=Nouveau`. The counts are Costco's and can differ slightly from the results with the option applied: 2-Day Delivery (37) returned 38 results, and Buy In Warehouse (34) returned 34.

### Search information, breadcrumbs, and pagination

`search_information` describes the search, `breadcrumbs` has the category path, and `serpapi_pagination` links to the other pages:

```json
{
  "search_information": {
    "total_results": "Integer - Number of products Costco counts for the search, e.g., 112",
    "organic_results_state": "String - Results for exact spelling, Showing results for fixed spelling, or Fully empty",
    "spelling_fix": "String - Query Costco searched instead when it fixed the spelling, e.g., toilet paper for toilt paper",
    "location": {
      "store_id": "String - Number of the warehouse of the search, e.g., 110",
      "store_name": "String - Name of the warehouse, e.g., Issaquah, Queens, Thorncliffe Park, or Lynnwood Bus Ctr",
      "postal_code": "String - Delivery ZIP or postal code of the search, as sent, e.g., 98027, 10001-2062, or M4V 2H7"
    }
  },
  "breadcrumbs": [
    {
      "name": "String - Name of the category, from the broadest, e.g., Appliances",
      "link": "String - Link to the category on Costco, e.g., https://www.costco.com/appliances.html",
      "serpapi_link": "String - SerpApi link to the search in the category"
    }
  ],
  "serpapi_pagination": {
    "current": "Integer - Current page",
    "previous": "String - SerpApi link to the previous page",
    "next": "String - SerpApi link to the next page",
    "other_pages": {
      "2": "String - SerpApi link to page 2"
    }
  }
}
```

On the business sites, `location` has no `postal_code`, and there's no `location` without `store_id`. A search without results keeps `search_information`, with `total_results` set to 0 for `qwxzvbnmplk` and to 110 for page 6 of `laundry detergent`, but has no `organic_results`, `filters`, or `serpapi_pagination`.

## AI agents and no-code

### MCP

Give AI agents and assistants a Costco search tool with the hosted [SerpApi MCP server](https://github.com/serpapi/serpapi-mcp) at `https://mcp.serpapi.com/mcp`.

Claude Code:

```bash
claude mcp add --transport http serpapi https://mcp.serpapi.com/mcp --header "Authorization: Bearer $SERPAPI_API_KEY"
```

Codex, which reads the key from `SERPAPI_API_KEY`:

```bash
codex mcp add serpapi --url https://mcp.serpapi.com/mcp --bearer-token-env-var SERPAPI_API_KEY
```

Other MCP clients:

```json
{
  "mcpServers": {
    "serpapi": {
      "type": "http",
      "url": "https://mcp.serpapi.com/SERPAPI_API_KEY/mcp"
    }
  }
}
```

The server's engine catalog includes the `costco` engine, and its `serpapi://engines/costco` resource describes the parameters. Ask your agent to search Costco with the `costco` engine, e.g., to compare the prices and promotions of laundry detergents. The resulting tool call looks like this:

```json
{
  "name": "search",
  "arguments": {
    "params": {
      "engine": "costco",
      "q": "laundry detergent"
    }
  }
}
```

See the [MCP integration guide](https://serpapi.com/integrations/mcp?utm_source=github_costco_scraper) for more clients and self-hosting.

### CLI

Search Costco from your terminal or from AI agent workflows with the [SerpApi CLI](https://github.com/serpapi/serpapi-cli):

```bash
brew tap serpapi/homebrew-tap
brew install serpapi-cli
```

The CLI picks up `SERPAPI_API_KEY` from your environment. You can also run `serpapi login` to save a key.

```bash
serpapi search engine=costco q="laundry detergent"
serpapi search engine=costco q="laundry detergent" delivery_zip=10001 --fields "organic_results[].{title, price, delivery_availability, warehouse_availability}"
serpapi search engine=costco q="laundry detergent" output=md
```

### No-code tools

Use SerpApi APIs without writing code:

- [NoCodeSerpApi](https://nocodeserpapi.com/)
- [SerpApi with n8n](https://serpapi.com/blog/tag/n8n/)
- [SerpApi with Make](https://serpapi.com/blog/tag/make/)
- [More integrations](https://github.com/serpapi/serpapi-integrations/)

## Use cases

- Compare prices across brands and sizes, e.g., Kirkland Signature Ultra Clean HE Liquid Laundry Detergent, 146 loads, 194 fl oz at $17.89 and Tide Ultra Concentrated Liquid Laundry Detergent, Original, 152 Loads, 170 fl oz at $29.99 on the first page of `laundry detergent`.
- Compare prices across Costco sites with `costco_domain`, e.g., Kirkland Signature Ultra Clean Laundry Detergent Pacs, 152-count at $22.99 on costco.com and $31.99 on costco.ca, in US and Canadian dollars.
- Track promotions and instant savings, e.g., 7 of the 24 products on the first page of `laundry detergent` had one, up to $8 OFF for Tide PRO Commercial Liquid Laundry Detergent, 243 Loads, 2.5 gal at $40.99, and on costco.ca, The Unscented Company Laundry Refill Box 400 loads, 10L (2.64 gal.) was $44.99 instead of its `old_price` of $58.99.
- Check delivery and warehouse availability for a ZIP code or a warehouse with `delivery_zip` and `store_id`, e.g., Kirkland Signature Powder Laundry Detergent, 200 Loads, 348.8 oz was Available for delivery but Out of Stock in the warehouses of Issaquah (110) and Queens (243).
- Monitor where your brand's products rank in Costco searches, e.g., Kirkland Signature at positions 1, 2, 5, and 8 on the first page of `laundry detergent`, and Tide with 9 of the 24 products from position 10, with 12 and 11 products in the Brand filter for the whole search.
- Get business prices for a business center with `store_id`, e.g., item 4054210, Kirkland Signature Organic Summit Roast Coffee, Medium Roast, Keurig K-Cup Pods, 120 ct, at $45.59 at Lynnwood Bus Ctr on costcobusinessdelivery.com.
- Size up a product category with the filter counts, e.g., of the 112 results for `laundry detergent`, 37 with 2-Day Delivery, 34 to buy in the warehouse, 46 from $0 to $25, and 54 from $25 to $50.
- Give AI agents and shopping assistants a Costco search tool with prices, promotions, and delivery and warehouse availability for a ZIP code.

## Related scrapers

- [Amazon Fresh Scraper](https://github.com/serpapi/amazon-fresh-scraper): grocery search results for a delivery ZIP code
- [Tesco Scraper](https://github.com/serpapi/tesco-scraper): Tesco search results, with prices, Clubcard offers, and filters
- [Google Shopping Scraper](https://github.com/serpapi/google-shopping-scraper): products and prices from Google Shopping
- [Amazon Scraper](https://github.com/serpapi/amazon-scraper): Amazon search results

## Contact

Feel free to reach out at [contact@serpapi.com](mailto:contact@serpapi.com).
