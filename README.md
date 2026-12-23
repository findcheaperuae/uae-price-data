# UAE price data

Open data on what things cost in online stores in the United Arab Emirates, counted by [FindCheaperUAE](https://findcheaperuae.com), a free price comparison of 94 UAE stores.

Free to use, also commercially, with credit and a link: see [How to credit](#how-to-credit).

## 1. Supermarket price levels

How much more the same groceries cost at each supermarket. 14,988 identical products (same barcode or same product and pack), 42,201 prices, 24 December 2026:

| Supermarket | Price level | Products compared | Has the lowest price on |
|---|---|---|---|
| Nesto Hypermarket | cheapest | 311 | 39% |
| Union Coop | +3.2% | 5,210 | 63% |
| Lulu Hypermarket | +5.5% | 3,749 | 29% |
| Kibsons | +5.8% | 807 | 57% |
| Grandiose Supermarket | +7.1% | 3,252 | 35% |
| Day To Day | +12.5% | 1,231 | 23% |
| Choithrams | +15.2% | 1,923 | 17% |
| Spinneys | +30.7% | 4,064 | 6% |
| Waitrose | +34.5% | 4,040 | 2% |

The live version, counted again every few hours: [Which supermarket is cheapest in Dubai and the UAE?](https://findcheaperuae.com/cheapest-supermarket)

Files in [`supermarkets/`](supermarkets), a folder for each date:

| File | What is in it |
|---|---|
| `stores.csv` | each store's price level against the cheapest one |
| `store_pairs.csv` | two stores at a time, only on the products both sell |
| `departments.csv` | the cheapest store for pantry, dairy, frozen and so on |
| `basket.csv` | 20 everyday products and their price at five stores |

[`supermarkets/index.csv`](supermarkets/index.csv) holds the price levels of every date in one file.

**How it is counted.** Every price is split into the product's own level and the store's level (least squares on the logarithm of the prices, known in statistics as the country-product-dummy method). So a store is not called expensive for selling expensive things. Prices are those shown online in the 48 hours before, without delivery. A price far from the same product's other prices (under 0.55 or over 1.8 times their middle) is left out as another pack or a misreading. A store needs 300 shared products to be listed; the ones compared on a few hundred are less certain than the ones compared on thousands.

## 2. Are UAE sale prices real?

16,565 products that 52 UAE stores sold at 20% off or more on 23 December 2026, against the price of the same product at the same store on 22 November 2026:

| Now, against a month before | Share of products |
|---|---|
| Cheaper | 33.4% |
| The same price | 48.1% |
| More expensive | 18.4% |

91.4% of them were already on sale a month before. The usual sale tag says 33% off; the usual change against a month before is 0%.

The full study: [Are UAE sale prices real?](https://findcheaperuae.com/are-uae-sales-real)

Files in [`discounts/`](discounts): the same split by department and by size of the advertised discount, as CSV and JSON.

**How it is counted.** New products in stock, AED 15 and up, whose price was read at the store in the last 3 days and had been followed since before the first date. A price within 2% of the old one counts as the same. Stores are counted, never named.

## What is left out

Amazon.ae's prices are not in these files. Prices in physical shops can differ from the online ones.

## How to credit

> Source: [FindCheaperUAE](https://findcheaperuae.com), UAE price data, 24 December 2026

For papers and articles, GitHub's **Cite this repository** button gives the reference. License: [Creative Commons Attribution 4.0](LICENSE).

## Questions

Something looks wrong, or you need another cut of the data? Open an [issue](https://github.com/findcheaperuae/uae-price-data/issues) or write to support@findcheaperuae.com.
