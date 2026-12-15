# Sizwe Coffee – Commercial & Receivables Report (Power BI)

A Power BI report that replaces Sizwe Coffee's hand-built monthly Excel pack. The Financial Director and National Sales Manager can pick a period and see how the business is trading and where the cash is.

Witle Plus Power BI project · Dataset: Sizwe Coffee (FY2024–FY2025, July–June financial year)

## The business questions
1. **How are we trading?** Revenue, gross margin, growth against prior year, and the monthly trend
2. **What are we selling, and to whom?** Product-line and channel mix, and how mix drives margin
3. **Who is selling it?** Reps and territories against target, key customers, visits vs revenue
4. **Where is our cash?** Debtors ageing by channel, days-to-settle trend, and a collections list

## Data model
Star schema built from 8 CSV files (about 280,000 rows in total).

| Table | Role |
|---|---|
| Sales (sales_lines merged with sales_orders) | Fact: one SKU on one order |
| Invoices (ar_ledger) | Fact: one customer invoice |
| Visits (rep_visits) | Fact: one rep visit |
| Customer, Product, Rep | Dimensions |
| Date (DAX) | Continuous calendar with financial year and financial quarter |
| As At, Ageing Bucket | Helper tables for ageing at a user-chosen date |

- One-to-many, single-direction relationships throughout; no bidirectional filters.
- An inactive Date → settlement date relationship, used with `USERELATIONSHIP`.
- **No shared key between invoices and orders.** I kept the two as separate facts, linked only through Customer and Date, and documented what that allows and prevents.
- **Control total:** revenue and invoiced value both reconcile to R921,000,020.82.

## DAX highlights
- Time intelligence on a July–June year: Revenue PY, YoY %, FYTD, and margin change in percentage points
- Rep Target, which totals a monthly target correctly over any filtered period
- Avg Days to Settle vs Weighted Days to Settle (weighted by invoice value)
- A "mature" days-to-settle measure that excludes recent unpaid invoices, so the trend isn't distorted at the data cut-off
- Ageing buckets (Current, 1–30, 31–60, 61–90, 90+) that respond to an as-at date

## Key findings (FY2025)
- Revenue grew **8.8% to R480.0m**, but gross margin fell **1.7 points to 33.0%**. The fall comes from a shift towards low-margin Bulk Commercial products (25% → 34% of revenue).
- Wholesale customers now take **about 88 days to pay, up from about 51**. The cause is Sizwe's own decision to move Wholesale terms from 30 to 60 days on 1 January 2024, not customers becoming slower payers. It ties up roughly **R34m** of extra cash.
- **R88.6m** is owed at year end, of which **R25.9m** is overdue. Almost all of it is Wholesale.

## Files
| File | What it is |
|---|---|
| `Sizwe_Commercial_AsandaMatiwane.pbix` | The Power BI report (Import mode) |
| `Sizwe_Memo_AsandaMatiwane.pdf` | One-page memo to the Financial Director on debtor days |
| `Sizwe_ModelNote_AsandaMatiwane.pdf` | Model note: tables, relationships, the invoice-to-order decision |
| `Sizwe_DataModel_AsandaMatiwane.pdf` | Screenshot of the data model |

## Tools
Power BI Desktop · Power Query · DAX

## Author
Asanda Matiwane, Johannesburg
