# Mini #18 — Python ETL #2: Product API to SQLite — Full Documentation

I am Muhammad Hashir. I built this project as a small, complete ETL pipeline. It fetches a full
product catalogue from a public API, flattens the nested JSON into tidy tables, loads the tables
into SQLite, and runs data-quality checks on every load. Ten SQL queries then answer catalogue
questions a store owner would ask.

One point about the data, stated plainly at the start. The data is live-fetched public data, but the
catalogue itself is a demo catalogue. The source is DummyJSON, a free test API. Its products,
prices, stock levels, and reviews are made-up sample data for testing. This is not a real store, and
none of it is client data. The run documented here was fetched live on 2026-11-18. The exact API
response is saved in the repo, so every number below can be replayed and checked offline, with no
new API call.

## 1. Overview

This is my second Python ETL mini. Mini #7 proved live-data loading with a weather API, six cities
by seven days. This one proves the same skill on a different shape of data: a product catalogue.

A catalogue is a harder shape than weather rows. Each product carries nested reviews and a list of
tags. Some products have a brand and some do not. Prices run from under a dollar to almost $37,000.
So the load needs a small star-lite schema with real joins, not one flat table.

The pipeline does four things:

- Extract. One GET to the DummyJSON products endpoint returns the whole catalogue. The raw JSON
  response is saved to disk before anything else happens.
- Validate. The payload is checked for shape before it touches the database. If the API changes
  shape, the run fails loudly instead of loading bad data.
- Load. Products, reviews, tags, categories, and brands are loaded into six SQLite tables. The
  database is built in a temporary file and swapped in only on success, so a failed load never
  destroys the previous good database.
- Verify. A check script with 62 checks reconciles the database against an independent recompute
  from the raw JSON.

The run documented here, fetched 2026-11-18, loaded:

- 194 products, which matches the `total` the API reported.
- 582 reviews, exactly 3 per product.
- 364 product-tag pairs, across 138 different tags.
- 24 categories and 63 brands.
- 9,779 units of stock in total.
- $17,172,492.31 of stock value at list price.

The same load can be rebuilt offline from the saved raw JSON. I verified that path in a clean copy
of the project: the rebuild, the 62 checks, and all ten query outputs reproduce exactly. The details
are in sections 9 and 10.

## 2. Business problem

The question behind this mini is one a small store owner or an analyst would ask:

> Can I pull a live product catalogue into a database I can query, > and how would I know > the
> moment the load goes wrong?

A catalogue trapped in an API response is hard to use. You cannot join it, group it, or filter it
easily. You cannot ask where the stock value is sitting, which categories carry the biggest
discounts, or which products are about to run out. And if you load it once and never check the load,
you cannot trust any answer the database gives you later.

So the problem has two halves.

The first half is the load itself. Nested JSON has to become tidy tables. Reviews belong in their
own table, because one product has many reviews. Tags belong in a bridge table, because one product
has many tags and one tag covers many products. Categories and brands belong in dimension tables, so
the joins are real and a typo in a category name cannot slip in quietly.

The second half is trust. A live pipeline cannot assert fixed prices, because the catalogue can
change between runs. So the checks have to assert what must always be true: counts match the raw
payload exactly, no null titles or prices, ranges hold, no duplicates, no orphans, and the SQL
totals match an independent recompute in plain Python. If any of that breaks, the run says so.

Once the catalogue is loaded and proven, the analysis questions are the ones a store owner asks:

- Where is my stock value sitting, by category?
- Which categories are the most expensive on average?
- What are the ten most expensive products?
- Where are the biggest discounts?
- Which products are running low on stock?
- Which brands carry the catalogue?
- How are ratings distributed?
- Do pricier products rate better?
- What are the most common tags?
- Do the customer reviews agree with the listed rating?

Those ten questions are the ten queries in `sql/analysis_queries.sql`.

## 3. What it delivers

The project delivers a working ETL pipeline, a loaded SQLite database design, ten analysis queries
with their outputs, and a 62-check verification script.

The headline numbers for the 2026-11-18 run are:

| Measure | Value |
|---|---|
| Products loaded | 194 (API `total` = 194) |
| Categories | 24 |
| Brands | 63 (92 products have no brand) |
| Reviews loaded | 582 (3 per product) |
| Product-tag pairs loaded | 364 (138 distinct tags) |
| Total stock | 9,779 units |
| Total stock value (price x stock) | $17,172,492.31 |
| Average price | $1,570.10 |
| Median price | $34.99 |
| Average listed rating | 3.80 / 5 |
| Average discount | 10.56% |
| Out-of-stock products | 4 |
| Products with 1-9 units in stock | 21 |
| Biggest category by stock value | vehicle, $10,707,996.59 |
| Most expensive product | Durango SXT RWD, $36,999.99 |
| Cheapest product | Lemon, $0.79 |
| Highest-rated product | Amazon Echo Plus, 4.99 / 5 |
| Deepest single discount | Tennis Racket, 19.61% off |
| Most common tag | "kitchen tools", 19 products |

The average price needs one warning. It is $1,570.10, but the median price is $34.99. A handful of
vehicles and watches pull the average far above what a typical product costs. I report both so the
average is not read as the typical price.

The deliverables in the repo are:

- `src/etl.py` — extract, validate, and load. It fetches live by default, and `--rebuild` reloads
  from the saved raw JSON with no API call.
- `src/run_queries.py` — rebuilds the database from the saved raw JSON (or fetches live first with
  `--live`), runs all ten queries, and writes one CSV per query plus `outputs/findings.md`.
- `src/checks.py` — the 62 data-quality checks.
- `sql/schema.sql` — the six-table schema.
- `sql/analysis_queries.sql` — the ten numbered questions.
- `data/raw/products_2026-11-18.json` — the exact API response for this run, kept so the run can be
  audited and replayed offline.
- `outputs/` — ten CSVs, a run summary, and a findings note.
- `data/products.db` — the loaded database. It is rebuilt by every run, so it is kept out of the
  repo by `.gitignore`. A fresh clone rebuilds it from the scripts and the raw JSON.

## 4. Data

The source is the DummyJSON product catalogue: `https://dummyjson.com/products?limit=0`. It is free,
needs no key and no sign-up, and one GET returns the whole catalogue. The `limit=0` parameter is
what asks for every product in one call.

To be clear about what this data is and is not:

- It is live public data. I fetched it from the real API at run time. Nothing was sampled or
  invented by me.
- It is a demo catalogue. DummyJSON exists for testing and prototyping. The products, prices, stock,
  and reviews are made-up sample data. They do not describe a real store, real sales, or real
  customers.
- I do not present any of it as client work.

### The saved raw response

`data/raw/products_2026-11-18.json` is the exact response for this run. It holds four top-level
keys: `products` (the 194 product objects), `total` (194), `skip` (0), and `limit` (194). Saving the
raw response before loading is a deliberate choice. It means the load can be audited after the fact,
and the whole run can be replayed offline with `--rebuild`, even if the API later changes or goes
away.

Each product object carries 22 fields. The pipeline loads the fields it needs and leaves the rest in
the raw file. Loaded fields are the id, title, category, brand, price, discount percentage, rating,
stock, minimum order quantity, weight, SKU, availability status, tags, and reviews. Fields left only
in the raw JSON include the description, dimensions, images, thumbnail, warranty and shipping text,
return policy, and the `meta` block with barcode and timestamps. They are not lost; they stay in the
raw file. They are just not part of the analysis.

### What the catalogue looks like

The 194 products sit in 24 categories. The biggest categories by product count are
kitchen-accessories (30 products), groceries (27), sports-accessories (17), smartphones (16), and
mobile-accessories (14). Most other categories hold 5 products each. The smallest are skin-care,
tablets, and womens-jewellery, with 3 each.

Only 102 of the 194 products carry a brand. The other 92 have no brand in the API response, and the
load keeps that as a null rather than inventing one. The 102 branded products cover 63 brands. Apple
carries the most products, 14. Rolex carries 6 and Samsung 5.

Every product has exactly 3 reviews, so 582 reviews in total. Review ratings run from 1 to 5: 199
five-star, 192 four-star, 69 three-star, 63 two-star, and 59 one-star. One honest detail: every
review in this payload carries the same date, 2025-04-30. That is how the demo data is made. It
means review dates cannot support any trend-over-time analysis in this project, and I do not attempt
one.

Tags are uneven too. 160 products carry 2 tags, 29 carry 1 tag, and 5 carry 3 tags, for 364
product-tag pairs across 138 distinct tags.

Availability comes from the API as a status string: 176 products "In Stock", 14 "Low Stock", and 4
"Out of Stock". The status lines up with the stock numbers in this run. The 4 out-of-stock products
all have stock 0. The 14 low-stock products hold 1 to 7 units. Seven more products hold 7 to 9 units
but are still marked "In Stock", so the status threshold is the API's, not mine. In total 21
products hold between 1 and 9 units.

### Why DummyJSON

REST Countries was my first choice for this mini, and it failed. The planned source,
restcountries.com v3.1, now returns a deprecation error, and its replacement host requires an
authorization key. So it is no longer a free no-key API. I verified DummyJSON live before building
on it, and recorded the switch in the README rather than hiding it.

## 5. Architecture / pipeline

The pipeline is three small Python scripts and two SQL files. The only dependency is `requests`,
pinned in `requirements.txt`. SQLite comes from the Python standard library.

The flow is:

```
DummyJSON API
    |  one GET, limit=0, up to 3 attempts
    v
data/raw/products_<date>.json     (exact response, saved first)
    |  validate()
    v
src/etl.py load()                 (temp database file)
    |  swap in only on success
    v
data/products.db                  (6 tables)
    |                    |
    v                    v
src/checks.py      src/run_queries.py
62 checks          10 queries -> outputs/*.csv + findings.md
```

### Extract

`fetch()` in `src/etl.py` makes one GET request with `limit=0` and a 30-second timeout. If the
request fails, it retries up to 3 attempts, waiting 2 seconds, then 4, then 6 between attempts.
After 3 failures it raises an error and the run stops. One call per run is well inside the free tier
of the API.

On a live run, the response is written to `data/raw/products_<today>.json` before validation and
loading. The raw file is the audit trail. Even if the load then fails, the exact payload that caused
the failure is on disk.

### Validate

`validate()` checks the payload shape before any database work:

- The payload is an object with a `products` key.
- `products` is a non-empty list.
- If the payload reports a `total`, it equals the number of products returned.
- Product ids are unique.
- SKUs are unique, where present.
- Every product has the eight required fields: `id`, `title`, `category`, `price`, `rating`,
  `stock`, `discountPercentage`, and `availabilityStatus`, and none of them is null.
- `reviews` and `tags`, where present, are lists.

Any failure raises an error with the product id and the problem. The duplicate-SKU check matters
more than it looks. The schema makes SKU unique, so a duplicate used to crash the load halfway
through. Now it is rejected at validation, before the database is touched, and a regression check in
`src/checks.py` locks that behaviour in.

### Load

`load()` builds the database in a temporary file, `data/products.db.tmp`, from `sql/schema.sql`. It
inserts the category and brand dimensions first, then the products, then the reviews and tag pairs,
then one `run_meta` row recording the run. Only when every insert succeeds does it swap the
temporary file over `data/products.db`. A failed load leaves the previous good database in place.

Each run rebuilds the whole database. Only the latest catalogue is in the database at any time.
History lives in `data/raw/`, which keeps one JSON file per run date.

### Offline replay

`python3 src/etl.py --rebuild` skips the API entirely. It loads the newest saved raw file, or a
specific file passed with `--raw`. The fetched date is taken from the raw file name, so a replay of
the 2026-11-18 response stamps the run 2026-11-18, not today. This is the path I used to verify
every number in this document, and it is the path a fresh clone should use first.

### Query runner

`src/run_queries.py` rebuilds the database from the saved raw JSON, or fetches live first if passed
`--live`. It parses `sql/analysis_queries.sql` into its ten numbered queries, runs each one, and
writes `outputs/q01_...csv` through `outputs/q10_...csv`, plus `outputs/findings.md` with each
question, its row count, and its top row. It asserts that exactly 10 queries were found and that
none of them returns zero rows.

## 6. Database design

The schema in `sql/schema.sql` is star-lite: one product fact table, two small dimensions, one
review fact table, one bridge table for tags, and one run-metadata table. Six tables in total.

### dim_category

One row per category. A single column, `category`, as the primary key. 24 rows in this run. Keeping
categories in their own table means every product's category must match a known category, and the
category list can be read without scanning products.

### dim_brand

One row per brand. A single column, `brand`, as the primary key. 63 rows in this run. Only brands
that actually appear are loaded; the 92 brandless products keep a null brand instead of a fake one.

### fact_product

One row per product, 194 rows. The primary key is `product_id`, the DummyJSON product id.

| Column | Type | Meaning |
|---|---|---|
| `product_id` | INTEGER PK | DummyJSON product id |
| `title` | TEXT NOT NULL | Product name |
| `category` | TEXT NOT NULL, FK to `dim_category` | Category |
| `brand` | TEXT, FK to `dim_brand` | Brand, null where the API gives none |
| `price` | REAL NOT NULL, >= 0 | List price, USD |
| `discount_pct` | REAL NOT NULL, 0-100 | Discount percentage |
| `rating` | REAL NOT NULL, 0-5 | Catalogue-listed rating |
| `stock` | INTEGER NOT NULL, >= 0 | Units in stock |
| `min_order_qty` | INTEGER NOT NULL, >= 1 | Minimum order quantity |
| `weight_kg` | REAL, > 0 where present | Product weight, kg |
| `sku` | TEXT UNIQUE | Stock-keeping unit |
| `availability` | TEXT NOT NULL | "In Stock", "Low Stock", or "Out of Stock" |
| `fetched_date` | TEXT NOT NULL | Date the catalogue was fetched |

The range rules are enforced in the schema itself with CHECK constraints, not only in Python. A
negative price or a rating above 5 cannot be inserted even if the loader had a bug. The
`fetched_date` stamps every row with the run it came from, so a load can never silently mix two
runs. The checks prove only one fetched date exists in the table.

### fact_review

One row per customer review, 582 rows. Columns: `review_id` (auto-increment primary key),
`product_id` (foreign key to `fact_product`), `reviewer`, `rating` (integer, 1-5, enforced by a
CHECK), `comment`, and `review_date` (kept as the first 10 characters of the API timestamp, so
`YYYY-MM-DD`). Reviews get their own table because the join to products is the interesting part: it
is what lets query 10 compare review ratings against the listed rating.

### bridge_product_tag

One row per product-tag pair, 364 rows. The primary key is the pair (`product_id`, `tag`), so the
same tag cannot be attached to the same product twice. This is the standard bridge for a
many-to-many link, and it is what query 9 counts.

### run_meta

One row per run, and this load keeps exactly one run. Columns: `fetched_date` (primary key),
`source_url`, `api_total`, and the counts loaded per table: `products_loaded`, `reviews_loaded`,
`tags_loaded`. This row is the audit stamp. The checks anchor to it, so they verify the stored run
on any later day, not just on the day it was fetched.

### Indexes

Four indexes support the joins and groupings: product by category, product by brand, review by
product, and tag by tag name. At 194 products nothing here is slow either way. The indexes are there
because the same schema should still behave if the catalogue were much larger.

## 7. Transformation & analysis logic

The transformation is deliberately small. The API data is already clean, so the work is flattening
and renaming, not cleaning.

### Flattening rules

- Each product object becomes one `fact_product` row. Field names are renamed to plain snake case:
  `discountPercentage` becomes `discount_pct`, `minimumOrderQuantity` becomes `min_order_qty`,
  `weight` becomes `weight_kg`, and `availabilityStatus` becomes `availability`.
- A missing brand stays null. A missing minimum order quantity defaults to 1. A missing reviewer
  name defaults to "Anonymous".
- Each nested review becomes one `fact_review` row, with the review date cut to `YYYY-MM-DD`.
- Each tag in a product's tag list becomes one `bridge_product_tag` row. The insert uses `INSERT OR
  IGNORE`, so a repeated tag on the same product would be stored once.
- Categories and brands are collected as sorted distinct values and loaded into the dimensions
  before the products.

No values are recalculated during the load. Prices, ratings, discounts, and stock are stored exactly
as the API sent them. All derived numbers are computed in the queries, where the definition is
visible.

### Definitions used in the analysis

- Stock value is `price x stock`, summed where needed. It uses the list price, not the discounted
  price. That is a choice, and I state it wherever the number appears. At discounted prices the same
  stock would be worth about $15.52 million instead of $17.17 million. The list-price figure answers
  "what is this stock priced at", not "what would it sell for today".
- Price after discount, in query 3, is `price x (1 - discount_pct / 100)`, rounded to cents.
- Rating buckets in query 7 are under 3.0, 3.0-3.9, 4.0-4.4, and 4.5 and above. The bucket edges are
  `< 3`, `< 4`, and `< 4.5`, so a rating of exactly 4.0 falls in the 4.0-4.4 bucket.
- Price bands in query 8 are under $10, $10-$49, $50-$199, $200-$999, and $1,000 and above, again
  with the edge value falling in the higher band.
- The review gap in query 10 is the average review rating minus the listed rating, per product,
  ordered by the size of the gap in either direction. Only products with reviews are included; in
  this run that is all 194.
- Averages are plain means over products. They are not weighted by stock or by review count, and I
  do not present them as if they were.

### The ten queries

1. Stock value by category, with product count, average price, and average rating per category.
2. Average price by category, with minimum and maximum price.
3. The 10 most expensive products, with discount and price after discount.
4. Average and maximum discount by category.
5. The 15 lowest-stock products, out of stock first, then lowest positive stock, ties broken by
   higher price first.
6. Products per brand, with average price, average rating, and total stock. Brandless products are
   excluded, so this query covers 102 of the 194 products.
7. Rating distribution across the four buckets, with each bucket's share of the catalogue.
8. Average rating and discount by price band.
9. The 15 most common tags, ties broken alphabetically.
10. The 10 products where the average review rating is furthest from the listed rating.

## 8. Outputs

Every run writes the same set of outputs into `outputs/`.

### outputs/summary.md

The run summary, written by `src/etl.py` from the loaded database: products, reviews, and tags
loaded, total stock value, average price, biggest category by stock value, most expensive product,
and highest-rated product, all stamped with the fetched date.

### outputs/findings.md

Written by `src/run_queries.py`. For each of the ten questions it records the question, the CSV file
name, the row count, and the top row. It is a quick index into the CSVs, not a separate analysis.

### The ten CSVs

| File | Rows | What it holds |
|---|---|---|
| `q01_category_stock_value.csv` | 24 | Stock value, avg price, avg rating per category |
| `q02_category_avg_price.csv` | 24 | Min, avg, max price per category |
| `q03_top10_most_expensive.csv` | 10 | Top 10 products by price, with discounted price |
| `q04_avg_discount_by_category.csv` | 24 | Avg and max discount per category |
| `q05_low_stock_products.csv` | 15 | Lowest-stock products, out of stock first |
| `q06_products_per_brand.csv` | 63 | Products, avg price, avg rating, stock per brand |
| `q07_rating_distribution.csv` | 4 | Products and share per rating bucket |
| `q08_rating_by_price_band.csv` | 5 | Avg rating and discount per price band |
| `q09_most_common_tags.csv` | 15 | Most common tags |
| `q10_reviews_vs_listed_rating.csv` | 10 | Biggest review-vs-listed rating gaps |

Row counts exclude the header row. The database itself, `data/products.db`, is also an output of
every run, but it is not kept in the repo. It is rebuildable from the scripts and the raw JSON, and
`.gitignore` keeps every `.db` file out.

## 9. Data-quality checks

`src/checks.py` runs 62 checks. All 62 pass on the stored run, and all 62 pass again on a clean-copy
rebuild. The script exits non-zero if any check fails, and it fails cleanly with a message, not a
traceback, if the database was never loaded.

The checks assert invariants, never fixed values. That is the right design for a live pipeline: if
DummyJSON changes a price tomorrow, the checks should still pass, because the load is still correct.
If the load corrupts anything, they should fail.

The checks fall into groups:

- Raw payload (3 checks). At least one saved raw response exists, its product list is non-empty, and
  its `total` matches the number of products returned.
- Schema and run stamp (11 checks). The database exists, all six tables exist, `run_meta` holds
  exactly one row, and its fetched date, source, and API total match the raw file.
- Count reconciliation (7 checks). Product, review, tag, category, and brand counts in the database
  match the raw payload exactly, the `run_meta` counts match the tables, and only one fetched date
  exists in `fact_product`.
- Nulls and ranges (11 checks). No null titles, categories, prices, availability, or review dates.
  Prices and stock never negative, discounts within 0-100%, product ratings within 0-5, review
  ratings within 1-5, minimum order quantity at least 1, and review dates in `YYYY-MM-DD` form.
- Uniqueness and referential integrity (8 checks). No duplicate product ids, SKUs, or product-tag
  pairs. No orphan reviews, tags, products, or brands. `PRAGMA foreign_key_check` is clean.
- Per-product detail (3 checks). Review count and tag count per product match the raw payload for
  every product, and every product's price, rating, stock, and SKU match the raw JSON exactly.
- SQL against Python (10 checks). This is the strong group. Total stock value, total stock, average
  price, average rating, most expensive product, cheapest product, top category, most common tag,
  out-of-stock count, and low-stock count are recomputed in plain Python from the raw JSON and
  compared with the SQL results. Money and averages must agree within one cent.
- Query invariants (4 checks). The rating buckets and price bands each sum to the product count,
  every category has at least one product, and the low-stock list returns 15 rows with out-of- stock
  products first.
- Repo hygiene and summary (3 checks). `.gitignore` excludes every `.db` file with no un-ignore
  exception, and the run summary exists, names this run's date, and states the product count.
- Regression and floor (2 checks). `validate()` rejects a duplicate SKU before load, and a floor
  check proves 61 checks ran before it, so a check can never silently go missing. That floor check
  is the 62nd check.

The checks anchor to the run stored in the database. They read the fetched date from `run_meta`,
match it to the raw file on disk, and verify that run. They do not compare against today's date. So
a clone made tomorrow sees the same green run I see.

One note about this document itself: the check suite has no file-inventory or file-count check.
Adding `DOCUMENTATION.md` to the repo does not break any check. I confirmed the suite still passes
62 of 62 with this file present.

What the checks do not prove is also worth stating. They prove the database faithfully holds the
saved raw payload. They cannot prove the API sent true data, because the catalogue is demo data to
begin with. And the summary checks are light: they confirm the summary names the date and the
product count, not every figure in it. The figures themselves are covered by the SQL-against-Python
group.

## 10. How to run / reproduce

From a fresh clone, five steps reproduce everything in this document. The offline path is the one to
use first, because it replays the exact run documented here.

1. Install the one dependency: `pip install -r requirements.txt` This installs `requests`, pinned at
   version 2.34.2. Everything else is Python 3 standard library, including SQLite.
2. Rebuild the database from the saved raw JSON, with no API call: `python3 src/etl.py --rebuild`
   Expected output: 194 products, 582 reviews, 364 tags loaded for 2026-11-18, stock value
   $17,172,492.31, average price $1,570.10, top category vehicle, priciest product Durango SXT RWD.
3. Verify the load: `python3 src/checks.py` Expected result: 62 passed, 0 failed.
4. Run the ten analysis queries: `python3 src/run_queries.py` This rebuilds from the raw JSON again,
   then writes the ten CSVs and `outputs/findings.md`. The outputs match the committed ones byte for
   byte.
5. Optional, fetch the catalogue live instead: `python3 src/etl.py` This makes one GET to DummyJSON,
   saves a new raw file dated today, and loads the current catalogue. Numbers may differ from this
   document if DummyJSON has changed its data. The checks should still pass, because they assert
   invariants, not fixed values. I did not re-fetch live while writing this document; every number
   here is from the saved 2026-11-18 response, verified by offline replay.

## 11. Results

All results below are from the 2026-11-18 run: 194 products, 24 categories, 582 reviews. Remember
the catalogue is demo data. The patterns show what the pipeline and queries can surface. They are
not claims about a real market.

### Stock value sits in a few expensive categories

Total stock value at list price is $17,172,492.31. The vehicle category alone holds $10,707,996.59
of it, about 62%, from just 5 products at an average price of $31,199.99. The next categories are
mens-watches at $2,696,876.51 (6 products) and womens-watches at $1,327,558.42 (5 products). The top
three categories together hold about 86% of all stock value. At the other end, skin-care holds
$2,235.77 and womens-jewellery $3,463.72.

The lesson for a store owner is concentration risk. If vehicles stop selling, most of the money tied
up in stock stops moving. The catalogue count says the opposite story: kitchen-accessories and
groceries hold 57 of the 194 products but only a small share of the value.

### Price does not buy rating

Average rating by price band:

| Price band | Products | Avg rating | Avg discount |
|---|---|---|---|
| under $10 | 46 | 3.75 | 9.75% |
| $10 - $49 | 71 | 3.85 | 10.56% |
| $50 - $199 | 27 | 4.07 | 10.88% |
| $200 - $999 | 24 | 3.62 | 12.73% |
| $1,000 and above | 26 | 3.60 | 9.64% |

The $50-$199 band rates highest at 4.07 out of 5. The $1,000 and above band rates lowest at 3.60. In
this catalogue, paying more does not mean a better-rated product. The most expensive product, the
Durango SXT RWD at $36,999.99, sits in the vehicle category, which averages only 3.39.

### Ratings skew middling

78 products (40.2%) sit in the 3.0-3.9 bucket. 38 products (19.6%) sit at 4.0-4.4, 44 (22.7%) reach
4.5 or above, and 34 (17.5%) fall under 3.0. The catalogue average is 3.80. The highest-rated
product is the Amazon Echo Plus at 4.99. Only about one product in five is rated 4.5 or better, so a
"top rated" filter would cut the catalogue down hard.

### Discounts are widest in skin-care

The average discount across the catalogue is 10.56%. By category, skin-care discounts deepest on
average at 16.09%, then womens-dresses at 15.70% and tops at 14.40%. Sunglasses discount least,
4.72% on average, then mens-shoes at 6.27% and laptops at 8.73%. The deepest single cut is the
Tennis Racket at 19.61% off. No product is discounted more than about a fifth, so the discount
column is a nudge, not a clearance.

### Low stock is small but pointed

4 products are out of stock: a Sportbike Motorcycle at $7,499.99, a Watch Gold for Women at $799.99,
a Samsung Galaxy S8 at $499.99, and a Volleyball at $11.99. 21 more products hold 1 to 9 units. The
low-stock list is not only cheap items. It includes a Rolex Datejust Women at $10,999.99 with 4
units left. A reorder decision on that one line matters more than the whole volleyball line.

### Brands: Apple carries the count, Rolex carries the price

Apple has the most products, 14, at an average price of $454.28 and 537 units of stock. Rolex has 6
products at an average price of $12,333.32. Samsung has 5 at $489.99. Remember that 92 products have
no brand at all, so the brand table describes just over half the catalogue. Any brand-share claim
has to say that.

### Reviews often disagree with the listed rating

This is the most useful finding in the project. Each product has 3 reviews, and their average often
sits far from the listed rating. The biggest gap is the Dress Pea: listed at 4.88, but its 3 reviews
average 2.33, a gap of -2.55. Next are the Annibale Colombo Bed (listed 4.77, reviews 2.33, gap
-2.44) and the Rolex Cellini Date Black Dial (listed 4.97, reviews 2.67, gap -2.30). Eight of the
ten biggest gaps are negative: products listed near 5 stars whose reviews average 3.00 or under.
Only two of the ten run the other way, the Rolex Submariner Watch (listed 2.69, reviews 4.67) and
the Gray Dress (listed 2.72, reviews 4.67).

Even the highest-rated product shows the pattern. The Amazon Echo Plus is listed at 4.99, but its 3
reviews average 3.00. With only 3 reviews per product, no single gap proves the listed rating is
wrong. But as a pattern it says the listed rating should not be trusted on its own, and that is
exactly the kind of thing a catalogue analyst should flag before anyone sorts by rating.

### Tags describe the catalogue loosely

The most common tag is "kitchen tools" on 19 products, then "electronics" and "sports equipment" on
17 each, "smartphones" on 16, and "clothing" on 15. With 138 distinct tags for 194 products, the tag
vocabulary is wide and shallow. Tags would help a shopper browse, but they are too loose to replace
the category field for reporting.

## 12. Limitations & honest notes

- Demo catalogue, not a real store. DummyJSON products are made-up sample data. Prices, stock,
  discounts, and reviews are illustrative. Nothing here is real sales data or client work, and no
  result above should be read as a market finding.
- One run kept. Every run rebuilds `data/products.db`, so only the latest catalogue is in the
  database. There is no price or stock history table. History lives only in the raw JSON files, one
  per run date. Comparing two runs means loading each raw file in turn.
- The live fetch was not re-run for this document. Every number here comes from the saved 2026-11-18
  response, verified by offline replay in a clean copy. A live fetch today could return a changed
  catalogue. The README records that the API was verified live when the project was built.
- Stock value uses list price. The $17,172,492.31 headline does not apply discounts. At discounted
  prices the figure would be about $15.52 million. Neither number is profit; there is no cost side
  anywhere in this data.
- Averages are unweighted and easily skewed. The average price of $1,570.10 against a median of
  $34.99 is the clearest case. Category averages over 3 to 6 products, like skin-care's discount
  average over 3 products, should be read as small-sample figures.
- Brand analysis covers half the catalogue. 92 of 194 products have no brand. Query 6 excludes them
  rather than grouping them under a fake brand, so brand counts and shares describe 102 products
  only.
- Reviews are thin and undated in practice. Three reviews per product is a small sample, and every
  review carries the same date, 2025-04-30. Review gaps are a flag to investigate, not a verdict,
  and no time trend can be built from these dates.
- Some API fields are not loaded. Description, dimensions, images, warranty, shipping, return
  policy, and the `meta` block stay in the raw JSON only. An analysis needing product size or return
  terms would have to extend the schema first.
- Query 7's output order is alphabetical, not bucket order. The rating-distribution CSV lists
  3.0-3.9, 4.0-4.4, 4.5 and above, and under 3.0 last, because it orders by the bucket label. The
  numbers are correct; the row order is not the natural one. I left the query as it is and noted it
  here rather than silently changing a committed output.
- The run summary always says "fetched live". `write_summary()` uses that wording even on an offline
  `--rebuild`, where the date in the title is the original fetch date. The numbers and date are
  right; the wording is loose on a replay.
- `run_meta.source_url` differs by path. A live run stores the URL with `?limit=0`; a rebuild stores
  the bare endpoint. Both name dummyjson.com, which is all the checks require, but the stored value
  is not identical between the two paths.
- Tag counts in `run_meta` count rows before de-duplication. The loader records the number of tag
  rows it built, while the bridge table ignores duplicate pairs. In this run there are no duplicate
  tags on any product, so both counts are 364 and the checks agree. A future payload with a repeated
  tag on one product would make `run_meta` overstate the stored count, and the checks would catch
  it.
- Foreign keys are verified, not enforced during load. The loader does not switch on SQLite
  foreign-key enforcement. Integrity rests on the insert order, the schema constraints, and the
  checks afterwards, including `PRAGMA foreign_key_check`. That is adequate for a single-writer
  batch load, but it is not the same as enforcement at insert time.
- Validation checks shape, not sense. `validate()` confirms required fields exist and ids and SKUs
  are unique. It does not check that prices are numbers in a sane range or that review objects carry
  every field; a malformed review would fail at load time instead. The schema CHECK constraints and
  the check suite catch range problems after the fact.
- One API call, no pagination handling. `limit=0` returns the whole catalogue in one GET, and
  validation fails if the reported `total` does not match the products returned. If the catalogue
  grew past what one call returns, this design would fail loudly rather than page through results.
  For 194 products that is fine.
- No scheduling or alerting. This is a pipeline you run by hand. It does not fetch on a schedule,
  watch for catalogue changes, or notify anyone when a check fails. Those would be the next steps if
  this were feeding a real store.

- Fixed 2026-12-26 (testing cycle): query 7 orders buckets under 3.0 / 3.0-3.9 / 4.0-4.4 / 4.5+; summary wording now says rebuilt offline on `--rebuild`; `source_url` is stored identically on both paths. Verified from stored raw JSON only, no live API call. 62 checks pass.
## 13. File structure

```
mini18-python-etl-api-sqlite-2/
|-- README.md                     Project overview and verified numbers
|-- DOCUMENTATION.md              This document
|-- LICENSE                       Proprietary licence, viewing only
|-- requirements.txt              One dependency: requests==2.34.2
|-- .gitignore                    Keeps *.db, bytecode, venvs out
|-- src/
|   |-- etl.py                    Extract, validate, load; --rebuild for offline replay
|   |-- run_queries.py            Runs the 10 queries, writes CSVs + findings
|   `-- checks.py                 62 data-quality checks
|-- sql/
|   |-- schema.sql                Six-table star-lite schema
|   `-- analysis_queries.sql      The 10 numbered questions
|-- data/
|   |-- README.md                 Source, schema, and replay notes
|   |-- raw/
|   |   `-- products_2026-11-18.json   Exact API response for this run
|   `-- products.db               Loaded database (rebuilt each run, not in repo)
`-- outputs/
    |-- summary.md                Run headline numbers
    |-- findings.md               Index of the 10 questions and top rows
    |-- q01_category_stock_value.csv
    |-- q02_category_avg_price.csv
    |-- q03_top10_most_expensive.csv
    |-- q04_avg_discount_by_category.csv
    |-- q05_low_stock_products.csv
    |-- q06_products_per_brand.csv
    |-- q07_rating_distribution.csv
    |-- q08_rating_by_price_band.csv
    |-- q09_most_common_tags.csv
    `-- q10_reviews_vs_listed_rating.csv
```

That is the whole project: three Python scripts, two SQL files, one saved raw response, ten query
outputs, and a check suite that proves the load. The catalogue is demo data, but the pipeline is
real, and every number in this document can be reproduced from a fresh clone with the five steps in
section 10.
