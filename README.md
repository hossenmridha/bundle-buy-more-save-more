# bundle-buy-more-save-more

A drop-in Shopify **snippet** that renders a "Buy More Save More" volume-bundle
widget on a product page: tiered quantity options (Buy 1–4) with per-tier
discounts, crossed-out compare-at totals, a "Best Value" highlight, and
add-to-cart that applies the matching discount code automatically.

## Install

1. In your theme: **Snippets → Add a new snippet** named
   `bundle-buy-more-save-more` and paste `bundle-buy-more-save-more.liquid`.
2. In your product template, render it (pass `product` — `render` is
   scope-isolated):

   ```liquid
   {% render 'bundle-buy-more-save-more', product: product %}
   ```

3. Set the product's **Price** and **Compare-at price** in admin — the widget
   computes every tier from these.

## Configure

Edit the lists at the top of the snippet:

| Variable     | Purpose                                  |
|--------------|------------------------------------------|
| `tier_qty`   | Quantities per tier (e.g. `1,2,3,4`)     |
| `tier_disc`  | Discount % per tier (e.g. `0,20,30,40`)  |
| `tier_code`  | Discount code per tier (`none` = no code)|
| `best_index` | 0-based index of the "Best Value" tier   |

Colors are the `c_*` variables right below.

## Pricing logic

```
per-unit  = ceil( price * (100 - discount%) / 100 )
bundle    = per-unit * quantity
crossed   = compare_at_price * quantity
```

## Discount codes (create in Admin → Discounts → Amount off products)

| Code      | Discount | Min quantity | Applies to   |
|-----------|----------|--------------|--------------|
| BUNDLE20  | 20%      | 2            | this product |
| BUNDLE30  | 30%      | 3            | this product |
| BUNDLE40  | 40%      | 4            | this product |
