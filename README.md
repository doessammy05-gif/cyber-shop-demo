# SM Tech Solutions — Sales & Stock

**A point-of-sale and inventory system made for a Kenyan cyber café**, built by **SM Tech
Solutions** and used by **Kevcer Cybers**. Printing, photocopying, internet, stationery, eCitizen
and other services — with stock that counts itself, cash and M-Pesa kept apart, and selling that
keeps working when the internet drops.

> **This is the public showcase repository.** It shows what SM Tech Solutions does and how to buy
> a licensed copy. The app's source code is **not** here — licensed shops receive a private copy.
> See [Licence and how to buy](#licence-and-how-to-buy).

![Sell screen with item grid and running total](screenshots/sell.jpg)

## What it does

### Sell in seconds
- Tap items on a simple grid grouped by category (Print & Copy, Stationery, Online services,
  Other services), with favourites and instant search.
- Take **Cash** or **M-Pesa** (transaction code optional — leave it blank if the customer has not
  shared it yet) with a change calculator and quick
  cash buttons (`Exact`, `200`, `500`, `1,000`, `2,000`).
- Items can have different units — a biro is sold per pen, printing per page, paper bought by
  the ream and used by the sheet.
- **Model numbers for the same product.** Type a model number when adding an item (for example
  earphones: `TWS Pro` and `C50`) and they stay separate items — searchable by model, shown as
  `Earphones (TWS Pro)` on sale records and reports, and importable with the CSV template.
- **Sales grouped by category and seller.** Each branch's **Sales** screen opens on a **By
  category** view: **Products** and **Services** sections, then item categories such as Print &
  Copy, Online services, Stationery and Accessories. Inside each category, sales are split into
  **Sold by shop owner** and **Sold by attendants**, each listing the exact items sold with their
  quantities and sales. Individual receipts stay under **Receipts & returns** for returns and
  voids; attendants see only their own sales, under **Sold by you**.

| Cash / M-Pesa checkout | Dashboard for the day |
|---|---|
| ![Current sale with Cash and M-Pesa buttons](screenshots/checkout.jpg) | ![Daily dashboard: cash, M-Pesa, profit, official fees](screenshots/dashboard.jpg) |

### Stock that counts itself
- **There is no stock box to type over.** Stock only moves through real records: sales,
  deliveries (restocks), returns and voids, wastage/misprints, stock counts and cartridge
  changes.
- Every movement appears in the **Stock ledger** with what happened, change and balance after —
  so you can always see where a number came from.

| Stock ledger | Restock (delivery) |
|---|---|
| ![Stock ledger showing sales deductions and balances](screenshots/stock-ledger.jpg) | ![Restock screen with supplier and unit conversion](screenshots/stock-restock.jpg) |

- A sale is never blocked by zero stock. It goes through and raises an alert for the owner.
- Records are **permanent**: sales, movements, returns, restocks, wastage and counts cannot be
  edited or deleted by anyone. Mistakes are fixed with a linked record that leaves the original
  visible.

### Money that makes sense for a Kenyan shop
- All amounts in **KES**; reports are grouped by **Nairobi time**.
- **Cash and M-Pesa are reported separately**, so M-Pesa received can be checked against the
  M-Pesa statement.
- **Government fees are kept out of profit.** Sell eCitizen or other pass-through services,
  enter the official fee, and it is tracked separately from shop charges and profit.
- Profit uses the **price and cost at the moment of sale**, so later price changes don't rewrite
  old reports.
- **Operating expenses and net profit / loss.** The owner records the branch's running costs
  (rent, salaries, electricity, water, internet, transport, licences, repairs, security and
  other) on the owner-only **Expenses** page. Dashboard and reports show gross profit and then
  **net profit / loss = gross profit − wastage − operating expenses**. Stock purchases are not
  entered as expenses — a delivery recorded under **Stock → Restock** is already counted through
  cost of goods when the items are sold (or as wastage when lost).
- Reports, CSV exports and a daily **Day close** per attendant (expected cash against counted
  cash). The owner also sees when each attendant logged in and when they closed the day — for
  example, a login at 8:05 AM and a day close at 8:10 PM. Attendants never see these times.

### Two staff roles
- **Attendant:** sell, record wastage, view their own sales, close their day. Cannot see item
  costs, expenses, profit, reports or settings.
- **Owner:** everything — dashboard with net profit / loss, items and prices, restock, stock
  counts, returns and voids, cartridges, staff accounts, operating expenses, reports, import and
  backup, plus owner-only attendant login and day-close times.

The rules live inside the database itself (restricted database roles and triggers), so they
hold even if a screen misbehaves.

### One owner, several cyber branches
- Every branch (for example **Kevcer Cybers — Milango Saba, Sakina and Topps**) runs as its own
  separate copy with its **own database**, **own hosting project** and **own owner login** —
  branch data never mixes.
- The owner gets a **My shops** page (owner only) that switches between branches in the **same
  browser tab**, with no repeated tab-hopping. Attendants never see it.
- **Live summaries across all shops:** each branch card shows its net sales, gross profit,
  expenses and net profit / loss for the chosen dates, and the **All shops summary** combines
  them with a day-by-day comparison. The branch you are viewing reads its own database and asks
  the other branches for **aggregate totals only** over a private server-to-server link protected
  by tokens — no database, login, item, customer or individual sale is shared. If a branch is
  offline or unreachable, the others still show and the missing branch is clearly marked as left
  out of the combined totals.
- **Expenses belong to each branch:** to record Sakina's rent, the owner opens Sakina and uses
  Sakina's own Expenses page. Entries are stored only in that branch's database.
- Each branch keeps its own offline queue and login on the device, so switching branches cannot
  mix up sales or stock.

### Keeps selling offline
- Installable web app (PWA) that opens without internet.
- Sales and wastage made offline wait on the device and sync automatically when the internet
  returns — without duplicating them.

### Also included
- **Toner & ink** tracking and cartridge counters.
- **Import / export:** download an Excel-compatible item template, fill it and import; export
  reports as CSV.
- **Backup:** download a backup file or rely on your database host's backups.
- **Built-in guide:** a plain-language walkthrough for setting up and teaching staff.

![Sales list with cash and M-Pesa receipts](screenshots/sales.jpg)

> Screenshots show **sample data** (marked `SAMPLE`). Your shop's items, prices and stock are
> replaced with your own after setup.

## How each shop runs it

Every licensed shop gets its **own** copy of the app, its **own** hosted PostgreSQL database and
its **own** hosting project:

- No shared database and no shared hosting account with any other shop — data never mixes.
- The database is hosted in the cloud (for example Neon or Supabase), so nothing is stored on
  the shop computer.
- Phones and the shop PC simply open the website; no computer needs to stay switched on.
- The shop's free-plan limits and backups belong to the shop's own accounts.

## Licence and how to buy

SM Tech Solutions is **proprietary software**, not free to use. **One paid licence is required
per shop.** See [LICENSE](LICENSE) for the full terms.

Buying a licence gives you:

1. A **private copy** of the app — access to the private repository or a clean ZIP (never made
   public).
2. The step-by-step **Shop Setup Guide** (database, hosting, staff accounts, printing, backups).
3. Updates to the app when it improves.

**Price, payment and a live walkthrough:** contact
[@doessammy05-gif](https://github.com/doessammy05-gif) on GitHub. Payment and delivery details
are given there.

*Running costs are separate:* a shop uses its own free/paid database and hosting accounts.
Check the terms of those providers for business use.

## What this repository is — and is not

- It is a **showcase** for shop owners and anyone evaluating SM Tech Solutions.
- It does **not** contain the application source code, database schema or setup scripts.
- Viewing this repository grants no right to deploy or use the software — only a paid licence
  does.

---

© 2026 SM Tech Solutions. All rights reserved.
