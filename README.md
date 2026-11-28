# Rent Reconciliation & Ledger Dashboard — Maplewood Apartments

A single-file web app that reconciles monthly rent for a 12-unit apartment
building (April–September 2026): who paid, who paid late, what late fee
applies, and what is still outstanding — all computed live from the ledger.

## What it does

- **Reconciled ledger** — month-by-month rent owed, paid, days late, late fee
  and running balance for every unit, with overpayment credit carried forward
  to the next month.
- **Late-fee engine** — configurable grace period and flat or percentage
  fees, with five presets: Standard, Strict, Percentage, Lenient and
  Fee Forgiveness. Every KPI, chart and forecast updates when the rules change.
- **Collection rate on net amount due** — collected ÷ (rent − credits + fees),
  so the rate moves with the fee rules instead of staying fixed.
- **Charts** — rent collected vs. amount due per unit, and monthly collected
  dollars with the collection-rate line.
- **Smart insights & October forecast** — best month, most reliable tenant,
  biggest balance, riskiest tenant, and an October forecast from each unit's
  average payment.
- **Leaderboard & awards** — units ranked by collection rate; Top Collector,
  Perfect Payers, Comeback King and Watch List, all computed from the data.
- **Payment heatmap** — all 72 payments as coloured cells (paid, late,
  partial, missed); click a cell to open that unit.
- **Preset comparison** — all five fee presets side by side; click a row to
  apply it.
- **Tenant story** — reliability, on-time streak, average days late and late
  fees paid for the selected unit.
- **Receipts & notices** — a printable rent receipt for any payment and a
  formal demand notice for delinquent units.
- **Record payments & export** — add a payment for any unit and month, export
  the ledger as CSV, and take an 8-step guided tour of the dashboard.

## The numbers (Standard preset)

- Rent roll: $119,400 · Deposit credits: $1,600 · Late fees: $600
- Net amount due: $118,400 · Collected: $113,050 · Outstanding: $5,350
- Collection rate: 95.5% · 72 payments: 60 paid in full, 7 late, 2 partial,
  3 missed

## How to run

Open `index.html` in a browser. No build step and no server needed.
Charts load from a CDN, so an internet connection is needed for those;
everything else works offline. Payments you record are saved in the browser.

## Team — Section SD

- Keshav Jha — 23
- Harsh Singh Rathore — 21
- Kamal Pandey — 22
- Khushi Yadav — 24
- Kritika Aggarwal — 25
