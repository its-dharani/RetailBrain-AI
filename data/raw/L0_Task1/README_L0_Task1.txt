# The Daily Loaf — RetailBrain AI L0 Task 1

## Data origin
All business names, stores, customers, transactions, prices, reports and events in this package are **invented/simulated data** created for the RetailBrain AI learning project. They are not real business records.

## Business
- Business: The Daily Loaf
- Location: Madurai, Tamil Nadu, India
- Store S001: College Area (college-area customer profile)
- Store S002: Residential Area (residential customer profile)
- Channels: CH01 Counter; CH02 Online
- Products: P001 White Bread ₹40; P002 Whole Wheat Bread ₹50; P003 Multigrain Bread ₹60; P004 Milk Bread ₹45
- Operating hours: 7:00 AM–7:00 PM
- Reporting period: 14–27 December 2026 inclusive
- Daily report deadline: 9:00 PM on the business date
- Missing-report calculation: 6:00 AM the following day

## Reporting expectations
There are 2 stores × 2 channels × 14 days = 56 expected daily reports.
A report received with zero sales is a valid received report (`RECEIVED_ZERO`).
A report not received by the next-day 6:00 AM check is marked missing (`MISSING_AT_6AM_CHECK`).
Missing is not equivalent to zero.

## Files
- `counter_sales_export.csv`: counter transaction/item-line export. Contains one intentional duplicate upload row.
- `online_orders_export.csv`: online transaction/item-line export. Includes a large college-event order.
- `daily_report_register.csv`: one expected report row per store/channel/day, including received-with-sales, received-zero and missing statuses.
- `manager_weekly_summary.csv`: manager's weekly store/product summary, supplied as a separate spreadsheet-style source for comparison.
- `stores.csv`, `products.csv`, `sales_channels.csv`: reference/master data.
- `source_registry.csv`: source inventory and descriptions.

## Keys and relationships
- `transaction_id` identifies a transaction. One transaction can have multiple product lines.
- `line_id` identifies an item line in the simulated source system.
- `product_id` connects sales lines to `products.csv`.
- `store_id` connects sales lines and reports to `stores.csv`.
- `channel_id` connects sales lines and reports to `sales_channels.csv`.
- `report_id` uniquely identifies an expected daily report.
- `source_record_id` identifies a source upload row. A repeated transaction/line with a different source record ID may indicate a duplicate upload and must be investigated, not automatically deleted.

## Designed investigation situations
- One counter sales line is intentionally repeated as a second upload row.
- Two different customers have genuinely identical purchases.
- A large online order is tagged `COLLEGE_EVENT_BULK` and references `EVT-COLLEGE-2026-12`.
- One daily report explicitly confirms zero sales.
- One expected daily report is missing at the next-day 6:00 AM check.
- Discounts are present in transaction line records.
- Week 2 whole-wheat sales are designed to be lower than Week 1.
- The two stores have different customer profiles and sales patterns.

## Important
Do not treat the designed situations as conclusions before inspecting the evidence. In later tasks, reconcile source exports against report totals and manager summaries, document decisions, and preserve raw files unchanged.
