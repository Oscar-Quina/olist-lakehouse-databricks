# Star schema — gold layer (P1-08)

Design of the `olist.gold` star schema: 2 fact tables and 4 dimensions, built from the 7 silver tables.

## Diagram

```mermaid
erDiagram
    dim_product  ||--o{ fact_order_items : "product_key"
    dim_seller   ||--o{ fact_order_items : "seller_key"
    dim_date     ||--o{ fact_order_items : "purchase_date"
    dim_customer ||--o{ fact_orders : "customer_key"
    dim_date     ||--o{ fact_orders : "purchase_date"
    dim_date     |o--o{ fact_orders : "delivered_date"
    dim_date     ||--o{ fact_orders : "estimated_date"
    fact_orders  ||..o{ fact_order_items : "order_id"

    fact_order_items {
        string  order_id PK
        int     order_item_id PK
        bigint  product_key FK
        bigint  seller_key FK
        date    purchase_date FK
        decimal price
        decimal freight_value
    }

    fact_orders {
        string  order_id PK
        bigint  customer_key FK
        string  order_status
        date    purchase_date FK
        date    delivered_date FK "NULL if not delivered"
        date    estimated_date FK
        decimal total_payment_value "SUM per order; NULL if no payment"
        decimal total_freight_value "SUM per order"
        int     review_score
        int     delivery_days "whole days; NULL if not delivered"
        boolean is_late "NULL if not delivered"
    }

    dim_customer {
        bigint    customer_key PK "one per address version"
        string    customer_unique_id
        string    customer_city
        string    customer_state
        timestamp valid_from
        timestamp valid_to "NULL for the current version"
        boolean   is_current
    }

    dim_product {
        bigint product_key PK
        string product_id
        string product_category_name_english
        int    product_weight_g
        int    product_length_cm
        int    product_height_cm
        int    product_width_cm
    }

    dim_seller {
        bigint seller_key PK
        string seller_id
        string seller_city
        string seller_state
    }

    dim_date {
        date   full_date PK
        int    year
        int    month
        string month_name
        string day_of_week
    }
```

## Grain

| Table | Grain (one row is…) |
|---|---|
| `fact_order_items` | one item inside one order |
| `fact_orders` | one order |
| `dim_customer` | one address version of a real customer (SCD type 2) |
| `dim_product` | one product |
| `dim_seller` | one seller |
| `dim_date` | one calendar day |

## Business questions

| Business question | Fact table | Dimensions |
|---|---|---|
| 1. Sales and average ticket by category and month | `fact_order_items` | `dim_product`, `dim_date` |
| 2. % of orders delivered late, by state and by seller | `fact_orders` (by state); `fact_order_items` + `fact_orders` (by seller) | `dim_customer`, `dim_seller`, `dim_date` |
| 3. Review score when the order arrives late | `fact_orders` | `dim_date` |

## Design rules

- **Each measure lives in the fact table that matches its grain.** `price`, `freight_value`, `product_key` and `seller_key` come from `order_items` (one per item). Payments and reviews belong to the order.
- **Aggregate before joining.** Payments (`SUM(payment_value)`) and freight (`SUM(freight_value)`) are summed with `GROUP BY order_id` first and then joined to `orders`, so no order is duplicated.
- **`NULL` is not `0`.** An order without a payment record keeps `total_payment_value = NULL`. Undelivered orders keep `delivered_date`, `delivery_days` and `is_late` as `NULL`.
- **Late delivery** (`is_late`, `BOOLEAN`) compares `order_delivered_customer_date` with `order_estimated_delivery_date` as `DATE`, because the estimated date has no time. Undelivered orders are excluded from the late percentage. The percentage is `AVG(CAST(is_late AS INT))`.
- **Delivery time** (`delivery_days`, `INT`) is the number of calendar days between purchase and delivery, both as `DATE`. It uses the same unit as `is_late`, which is how the business talks about deliveries ("it took 7 days").
- **`order_status`** stays as text in `fact_orders` (8 values, no attributes of their own); no separate dimension.
- **Customers.** `customer_id` is one per order; the real customer is `customer_unique_id`. `fact_orders` gets it by joining `orders` with silver `customers` on `customer_id`.
- **Customer addresses (SCD type 2).** 122 customers have more than one address and 39 of them change state. `dim_customer` keeps one row per address version with `valid_from`, `valid_to` and `is_current`, so each order points to the address it was delivered to and the late % by state stays exact.
- **Building the versions.** For each customer, orders are sorted by `order_purchase_timestamp` (ties broken by `order_id`). A new version starts only when the address differs from the previous order, so A, A, B, A gives 3 versions. `valid_from` is the timestamp of the first order of the version; `valid_to` is the `valid_from` of the next version, or `NULL` for the current one.
- **Finding the version of an order.** `fact_orders` joins on `customer_unique_id` and a half-open range: `purchase_timestamp >= valid_from AND (purchase_timestamp < valid_to OR valid_to IS NULL)`. The `<` (not `<=`) avoids matching two versions at the boundary.
- **Counting customers.** Because a customer can have several versions, count customers with `COUNT(DISTINCT customer_unique_id)`, never `COUNT(*)` on `dim_customer`.
- **Several sellers in one order.** A late order counts as late for each of its sellers, so per-seller totals can add up to more than the total number of orders. The overall late % is computed from `fact_orders`.
- **Keys.** Customer, product and seller dimensions use surrogate keys generated by a Delta identity column (`BIGINT GENERATED ALWAYS AS IDENTITY`). Values are unique but may have gaps; gold is rebuilt on every run, so keys are regenerated together with the fact tables. `dim_date` is keyed by the date itself (`full_date`, `DATE`). It is generated with every day from the earliest to the latest of the purchase, delivery and estimated dates (estimated dates reach 2018-11-12), including days without orders.

## Not carried to gold

Silver columns not used by the business questions: `order_approved_at`, `order_delivered_carrier_date`, `shipping_limit_date`, the Portuguese category name, product name/description lengths, photo count, zip code prefixes and the audit columns `_ingested_at` / `_source_file`.
