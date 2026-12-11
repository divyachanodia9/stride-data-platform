# Data Model: Stride Athletics

> **How to use:** fill in the tables marked **TODO**. Always write the **grain** first:
> "one row = ...". `orders` is filled in as an example of the level of detail.

## 0. Conventions (decide once, follow everywhere)
| Rule | Choice |
|---|---|
| Naming | `snake_case`, plural table names in source (`orders`), `fct_` / `dim_` in gold |
| Timestamps | Stored in **UTC**; local time zone kept in a separate column when needed |
| Money | `DECIMAL(18,2)` + a `currency` column. **Never** use float for money (rounding errors) |
| IDs | Source IDs kept as **natural keys**; gold dimensions get **surrogate keys** (`customer_sk`) |
| Audit columns | Every source table has `created_at`, `updated_at` |
| Deletes | Soft delete with `is_deleted` flag in sources; hard delete only for privacy requests |

**Key terms:**
- **Natural key:** the ID the business uses (`order_id = NA-100045`).
- **Surrogate key:** a new internal ID we create in the warehouse (`customer_sk = 98213`), used so one customer can have several history versions (SCD2).
- **Fiscal year:** starts **June 1**. FY27 = June 1, 2026 – May 31, 2027.

---

## 1. Entity relationship diagram (source / OLTP)

```mermaid
erDiagram
  REGIONS ||--o{ STORES : has
  REGIONS ||--o{ CUSTOMERS : has
  CUSTOMERS ||--o{ ORDERS : places
  STORES ||--o{ ORDERS : "sells (store channel)"
  ORDERS ||--|{ ORDER_ITEMS : contains
  PRODUCTS ||--o{ ORDER_ITEMS : "sold as"
  ORDERS ||--o{ PAYMENTS : "paid by"
  PAYMENTS ||--o{ CHARGEBACKS : "disputed by"
  ORDERS ||--o{ SHIPMENTS : "shipped via"
  ORDER_ITEMS ||--o{ RETURNS : "returned as"
  PROMOTIONS ||--o{ ORDERS : "applied to"
```

Reference tables: `fx_rates`, `tax_rates`, `budget`, `product_code_map` (GC codes → global SKU).
Event streams (Kafka): `page_view`, `add_to_cart`, `checkout`, `login`.

---

## 2. Source tables (OLTP)

### orders ✅ (example)
**Grain:** one row per customer order.

| Column | Type | Key | Notes |
|---|---|---|---|
| order_id | STRING | PK | e.g. `NA-100045` (region prefix keeps IDs unique globally) |
| customer_id | STRING | FK → customers | |
| store_id | STRING NULL | FK → stores | NULL for web/app |
| channel | STRING | | `web`, `app`, `store` |
| region_code | STRING | FK → regions | `NA`, `EMEA`, `GC`, `APLA` |
| order_ts | TIMESTAMP | | UTC |
| local_tz | STRING | | e.g. `Europe/Berlin` |
| currency | STRING | | ISO code |
| order_status | STRING | | `placed`, `paid`, `shipped`, `cancelled` |
| promo_code | STRING NULL | FK → promotions | |
| created_at / updated_at | TIMESTAMP | | used for incremental loads |

**Design notes:** totals are **not** stored here; they are derived from `order_items` to avoid two copies disagreeing.

### customers: TODO
**Grain:** one row per ...
Hints: signup date, region, loyalty member flag, email (personal data → masking), birth year (not full date: privacy).

### products (SKU level): TODO
**Grain:** one row per ...
Hints: `style_id`, `style_color_id`, `sku`, size, category, gender, `list_price`, `cost_price`, launch date.
Question to answer: what happens to past profit reports if `cost_price` changes next month?

### order_items: TODO
**Grain:** one row per ...
Hints: quantity, **unit price at time of sale**, discount, tax. Why not look up today's price from `products`?

### payments: TODO
Hints: method, card fingerprint (hashed), status (`authorized`, `captured`, `failed`, `refunded`), attempt number.

### returns: TODO
Hints: link to `order_item`, reason, refund amount, return date. Partial returns?

### shipments, stores, regions, promotions, chargebacks: TODO (lighter)

### fx_rates: TODO
**Grain:** one row per currency pair per day. Also a `budget_rate` per fiscal year (for constant currency).

---

## 3. Regional differences (what the generator simulates)
| Region | Differences from the clean model |
|---|---|
| NA | None (baseline) |
| EMEA | `cust_no` instead of `customer_id`; dates as text `DD/MM/YYYY`; EUR and GBP |
| GC | Local product codes (needs `product_code_map`); timestamps in China local time |
| APLA | ~2% rows arrive 1–3 days late; ~0.5% exact duplicates; multiple currencies |

---

## 4. Analytics model (gold star schema)

```mermaid
erDiagram
  DIM_DATE ||--o{ FCT_ORDER_LINES : ""
  DIM_CUSTOMER ||--o{ FCT_ORDER_LINES : ""
  DIM_PRODUCT ||--o{ FCT_ORDER_LINES : ""
  DIM_STORE ||--o{ FCT_ORDER_LINES : ""
  DIM_CHANNEL ||--o{ FCT_ORDER_LINES : ""
```

### fct_order_lines: TODO
**Grain:** one row per order item.
Measures: quantity, gross_amount, discount, net_amount, cost_amount, tax, amounts in `USD_actual` and `USD_constant`.

### dim_customer (SCD Type 2): TODO
Columns: `customer_sk`, `customer_id`, segment, region, `valid_from`, `valid_to`, `is_current`.
Why SCD2: if a customer moves from EMEA to NA, last year's sales should stay in EMEA.

### dim_product (SCD Type 2): TODO
Why SCD2: category or cost changes must not rewrite history.

### dim_date: TODO
Calendar + fiscal columns: `fiscal_year`, `fiscal_quarter`, `fiscal_week`, `is_holiday`.

### Other facts (later phases)
- `fct_inventory_daily_snapshot`: one row per SKU per store per day (snapshot fact)
- `fct_invoices`, `fct_credit_notes`
- `fct_sessions`, `fct_fraud_decisions`

---

## 5. Interview practice questions
1. What is the grain of `fct_order_lines`, and why not one row per order?
2. Why surrogate keys in dimensions?
3. SCD Type 1 vs Type 2: when would you use each?
4. Why store unit price on `order_items`?
5. How do you model a partial return?
6. Why not one giant flat table?
