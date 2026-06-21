# Power BI model: Olist exports

**Data source:** Run the notebook section **Export tables for Power BI** to generate CSVs under `exports/`.
**Grain:** `fact_order_items.csv` = one row per **order line** (item). `line_revenue` = `price` + `freight_value`.
**Sanity check:** Sum of `line_revenue` should be close to the sum of `order_payment_total` at order level (payments are order-level; line sum is the Olist GMV definition).

## Get Data

1. Power BI Desktop: **Get data** → **Text/CSV** (or folder).
2. Load:
   - `exports/fact_order_items.csv`
   - `exports/dim_date.csv`
   - `exports/fact_order_payments_raw.csv` (optional, payment installments)
   - `exports/customer_rfm_segments.csv` (optional, after running the RFM cell)

## Relationships

- **dim_date[date]** → **fact_order_items[purchase_date]**
  - Ensure both columns are **Date** (not text). If `purchase_date` imports as text, change data type in Power Query or use `DATEVALUE`.
- **Do not** relate `fact_order_payments_raw` directly to `fact_order_items` on `order_id` if you also sum `line_revenue` on the same report: you would double-count revenue. Use payments only for **payment mix** or **installment** visuals, or build a **separate page** with only the payments table.

Suggested cardinality: **dim_date (1) → fact_order_items (many)**.

## Recommended measures (DAX)

Paste into **Modeling → New measure** (adjust table names to match your model).

```dax
GMV = SUM ( fact_order_items[line_revenue] )
```

```dax
Order count = DISTINCTCOUNT ( fact_order_items[order_id] )
```

```dax
Avg order value =
DIVIDE ( [GMV], [Order count] )
```

```dax
Freight pct of GMV =
DIVIDE ( SUM ( fact_order_items[freight_value] ), [GMV] )
```

```dax
On-time order =
CALCULATE (
    DISTINCTCOUNT ( fact_order_items[order_id] ),
    fact_order_items[delivery_delay] <= 0,
    NOT ISBLANK ( fact_order_items[delivery_delay] )
)
```

```dax
Late order =
CALCULATE (
    DISTINCTCOUNT ( fact_order_items[order_id] ),
    fact_order_items[delivery_delay] > 0
)
```

```dax
On-time rate =
DIVIDE ( [On-time order], [On-time order] + [Late order] )
```

```dax
Avg review =
AVERAGE ( fact_order_items[review_score] )
```

For **optional** RFM table linked on `customer_id`:

```dax
Customers in segment =
DISTINCTCOUNT ( customer_rfm_segments[customer_id] )
```

## Dashboard pages (align with notebook)

1. **Executive:** KPI cards — GMV, orders, AOV, on-time rate, avg review.
2. **Geography:** Map or bar of `customer_state` (or city Top N) by GMV.
3. **Categories:** GMV and avg review by `product_category_en`.
4. **Logistics:** Histogram or bucket of `delivery_delay`; table of worst states.
5. **Payments:** From `payments_agg` logic in notebook — use `fact_order_payments_raw` grouped by `payment_type` for share of payment rows or sum `payment_value` (order-level totals require summing per `order_id` first in Power Query).

## Logistics: delay buckets and “worst states” (order grain)

**Why charts break:** `fact_order_items` has **one row per line item** (~112,650 rows) but only **~98,700 unique `order_id`s** (approx.). `delivery_delay` repeats for every line in an order. If you `COUNT` rows, you count **items**, not **orders**. Use **`DISTINCTCOUNT ( fact_order_items[order_id] )`**, or dedupe in **Power Query** to one row per order for logistics.

**~2,450+** rows can have **blank** `delivery_delay` (e.g. not delivered). For logistics, exclude: `NOT ISBLANK ( fact_order_items[delivery_delay] )`.

**Type check:** `delivery_delay` must be **Decimal** (not Text), or DAX filters like `> 0` fail silently / behave oddly.

**Buckets:** Early = `< 0`; On time = `0`; 1–5 days late: `1`–`5`; 6+ days late: `>= 6`. (To use “5+” instead, set the last measure to `>= 5` and end the 1–5 bucket at `4`.)

### Base count

```dax
Orders with known delay =
CALCULATE (
    DISTINCTCOUNT ( fact_order_items[order_id] ),
    NOT ISBLANK ( fact_order_items[delivery_delay] )
)
```

### Bucket measures (use a Field parameter for the column chart)

```dax
Orders Early =
CALCULATE (
    DISTINCTCOUNT ( fact_order_items[order_id] ),
    NOT ISBLANK ( fact_order_items[delivery_delay] ),
    fact_order_items[delivery_delay] < 0
)
```

```dax
Orders On time =
CALCULATE (
    DISTINCTCOUNT ( fact_order_items[order_id] ),
    fact_order_items[delivery_delay] = 0
)
```

```dax
Orders 1-5 days late =
CALCULATE (
    DISTINCTCOUNT ( fact_order_items[order_id] ),
    fact_order_items[delivery_delay] >= 1,
    fact_order_items[delivery_delay] <= 5
)
```

```dax
Orders 6+ days late =
CALCULATE (
    DISTINCTCOUNT ( fact_order_items[order_id] ),
    fact_order_items[delivery_delay] >= 6
)
```

### State table: average delay and Late %

**Signed average (early pulls the mean down):**

```dax
Avg delivery delay (days) =
AVERAGEX (
    VALUES ( fact_order_items[order_id] ),
    CALCULATE ( MAX ( fact_order_items[delivery_delay] ) )
)
```

**If you need average only among late orders (often matches “how late in days” style KPIs):**

```dax
Avg delay days (late orders only) =
AVERAGEX (
    FILTER (
        VALUES ( fact_order_items[order_id] ),
        CALCULATE ( MAX ( fact_order_items[delivery_delay] ) ) > 0
    ),
    CALCULATE ( MAX ( fact_order_items[delivery_delay] ) )
)
```

**Late % (share of orders with known delay that are late):**

```dax
Late % =
VAR LateOrders =
    CALCULATE (
        DISTINCTCOUNT ( fact_order_items[order_id] ),
        fact_order_items[delivery_delay] > 0
    )
VAR Denom =
    CALCULATE (
        DISTINCTCOUNT ( fact_order_items[order_id] ),
        NOT ISBLANK ( fact_order_items[delivery_delay] )
    )
RETURN
    DIVIDE ( LateOrders, Denom )
```

Format **Late %** as a percentage. Use `customer_state` in the table’s **Rows**; sort by `Avg delivery delay` or `Late %` and apply **Top N** if needed.

## Mark as date table

Select **dim_date** → **Table tools** → **Mark as date table** → column **date**.
