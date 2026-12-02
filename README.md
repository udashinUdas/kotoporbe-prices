---
license: cc-by-4.0
language: [en]
pretty_name: KotoPorbe Bangladesh laptop, phone and tablet prices
tags: [prices, bangladesh, e-commerce, laptops, smartphones, tablets, retail]
size_categories: [10K<n<100K]
configs:
- config_name: models
  data_files: data/models.csv
- config_name: offers
  data_files: data/offers.csv
- config_name: price_history
  data_files: data/price_history.csv
---

# Bangladesh laptop, phone and tablet prices (KotoPorbe)

Retail prices of laptops, phones and tablets at 23 Bangladeshi shops, read from the
shops' own websites by [KotoPorbe](https://kotoporbe.com/). The site checks every night (Ryans, TechLand and Vibe Gaming once a week);
this dataset is a monthly snapshot of what the site lists.

**Snapshot: 2026-12-02.** 883 laptops, 630 phones and 190 tablets;
7,188 shop listings; 50,029 daily prices from the last 31 days.
Prices are in Bangladeshi taka (BDT, ৳). The newest prices are always on kotoporbe.com.

## Files

| File | One row per | Notes |
|---|---|---|
| `data/models.csv` | model listed on kotoporbe.com | lowest in-stock price, highest, shops in stock, cheapest shop(s), specs, page URL |
| `data/offers.csv` | shop listing of those models | the shop's own title, variant, price, stock, check time and product URL |
| `data/price_history.csv` | model, shop and day | last 31 days; see the variant note below |
| `releases/YYYY-MM/` | | each month's three files, kept unchanged |

## Columns

| Column | Type | Meaning |
|---|---|---|
| `snapshot_date` | datetime | Day of the snapshot, Dhaka time |
| `date` | datetime | Day of the price, Dhaka time |
| `category` | string | laptop, phone or tablet |
| `brand` | string | Maker, e.g. Lenovo, Samsung |
| `model` | string | Model name as kotoporbe.com shows it |
| `slug` | string | KotoPorbe's model id; joins the three files |
| `kotoporbe_url` | string | The model's page on kotoporbe.com, with today's prices |
| `lowest_price_bdt` | integer | Lowest in-stock, fresh, plausible price in taka |
| `highest_price_bdt` | integer | Highest in-stock, fresh price in taka |
| `shops_in_stock` | integer | Shops with it in stock at a fresh price |
| `cheapest_at` | string | Shop(s) charging the lowest price, separated by ';' |
| `last_checked_utc` | datetime | Newest check of any listing of this model, UTC |
| `processor` | string | Processor (laptops) or chipset (phones, tablets) |
| `ram` | string | RAM as listed, e.g. '16 GB DDR5' |
| `storage` | string | Storage as listed, e.g. '512 GB NVMe SSD' |
| `display_inch` | number | Screen size in inches |
| `graphics` | string | Graphics (laptops) |
| `battery_mah` | integer | Battery capacity in mAh (phones, tablets) |
| `shop_id` | string | Shop id, e.g. startech, ryans |
| `shop_name` | string | Shop name |
| `listing_title` | string | The shop's own product title |
| `variant_ram` | string | RAM of this listing's variant, when the shop states it |
| `variant_storage` | string | Storage of this listing's variant, when the shop states it |
| `price_bdt` | integer | Price in Bangladeshi taka |
| `in_stock` | boolean | The shop showed it as in stock |
| `counts_for_lowest` | boolean | In stock, fresh and plausible: used for the lowest price |
| `checked_at_utc` | datetime | When this listing was read, UTC |
| `shop_url` | string | The listing on the shop's website |

## How the numbers are made

- **Same rules as the site.** A model is in `models.csv` only if kotoporbe.com lists it: at least
  one shop has it in stock, with a fresh price (checked within 24 hours; 8 days for shops checked
  weekly) and a photo. `lowest_price_bdt` uses only offers with `counts_for_lowest = True`: in stock,
  fresh, and not a booking deposit or an obvious typo.
- **One model = one page.** Listings are matched across shops by model and configuration (brand,
  series, processor, RAM, storage). Matching errs on the side of keeping two listings apart; how
  often it agrees with a hand check is published at <https://kotoporbe.com/accuracy/>.
- **Specs** (`processor` to `battery_mah`) are as the site shows them, from shop spec tables,
  the listing title or the maker's site. Shops make mistakes; check before relying on one.
- **Phones have variants.** In `offers.csv`, `variant_ram` / `variant_storage` say which one a
  listing is. A phone's `lowest_price_bdt` is its cheapest variant.
- **Price history is per shop, not per variant**, so `price_history.csv` only has models whose
  listings are all one variant. A phone sold in 256GB and 512GB is left out rather than shown with
  a series that jumps between them.
- No shop pays to be listed or ranked. Shop names and product URLs are the shops' own.

## Licence and citation

CC BY 4.0. Use it for anything, with credit. Please cite as:

> KotoPorbe, *Bangladesh laptop, phone and tablet prices*, snapshot 2026-12-02. https://kotoporbe.com/

and, where you can, link to the model's `kotoporbe_url` so readers find today's price.

A shop that wants its listings left out can email contact@kotoporbe.com; they are removed
promptly, here and on the site.
