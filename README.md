# E-Commerce SQL Analysis (BigQuery)

## Objective
Explore a relational e-commerce database with SQL, understand how its tables
connect, and check data quality before analysing sales and customer behaviour.

## Dataset
Google's public dataset `bigquery-public-data.thelook_ecommerce` (synthetic
e-commerce data), queried in the free BigQuery sandbox. No installation needed.

| Table | Rows | Description |
|---|---|---|
| orders | 124,729 | One row per order, with status and timestamps |
| order_items | 180,701 | One row per item in an order, with sale price |
| products | 29,120 | Category, brand, cost, retail price |
| users | 100,000 | Demographics, location, traffic source |

Date range: 12 Jan 2019 to 24 Nov 2026.

## Tools
SQL, Google BigQuery

## Table relationships
- order_items.product_id = products.id
- order_items.order_id = orders.order_id
- order_items.user_id = users.id
- orders.user_id = users.id

Note: the primary key is `order_id` in orders but `id` in the other tables.

## Order status breakdown
| Status | Orders |
|---|---|
| Shipped | 37,584 |
| Complete | 31,126 |
| Processing | 24,819 |
| Cancelled | 18,649 |
| Returned | 12,551 |

## Data quality findings
- Dates are NULL by design and follow the order lifecycle. `shipped_at` is
  empty for Processing and Cancelled items, `delivered_at` is also empty for
  Shipped items (in transit), and `returned_at` is filled only for Returned items.
- The `city` column in `users` holds the text `'null'` instead of a real NULL,
  so `IS NULL` misses it. Filter with `city != 'null'`.
- Cancelled and Returned orders must be excluded from revenue calculations.

## Queries
See `queries.sql` for the exploration queries (row counts, status breakdown,
date range, NULL checks).

## Next steps
- Monthly revenue and month-over-month growth
- Profit and return rate by product category
- Repeat vs one-time customers
- Revenue by traffic source
