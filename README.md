<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Zyvor Retail: every store, every detail, one place.">

# Zyvor Retail

### Every store. Every detail. One place.

**Sell at the counter, count the shelf, pay the supplier and close the books from one calm console. Built for a company that runs several stores.**

[![Release](https://img.shields.io/badge/pilot%20release-0.29.0-f0397a?labelColor=1d1d1f)](docs/INTENDED-USE.md) [![Website](https://img.shields.io/website?url=https%3A%2F%2Fzyvorai.github.io%2Fzyvor-retail-site%2F&label=website&labelColor=1d1d1f&up_color=f0397a)](https://zyvorai.github.io/zyvor-retail-site/) [![Data](https://img.shields.io/badge/data-fictional%20only-30d158?labelColor=1d1d1f)](docs/INTENDED-USE.md) [![Tax](https://img.shields.io/badge/tax%20system-not%20certified-ff9f0a?labelColor=1d1d1f)](docs/INTENDED-USE.md) [![Runtime packages](https://img.shields.io/badge/runtime%20packages-0-0a84ff?labelColor=1d1d1d)](docs/MODULES.md) [![Self-hosted](https://img.shields.io/badge/self--hosted-yes-86868b?labelColor=1d1d1f)](docs/GETTING-STARTED.md)

[**Try it on your computer**](https://zyvorai.github.io/zyvor-retail-site/try/) · [**Live demo**](https://zyvorai.github.io/zyvor-retail-site/#demo) · [**Watch**](https://zyvorai.github.io/zyvor-retail-site/#watch) · [**Docs**](docs/README.md) · [**Ask about a pilot**](mailto:sales@zyvor.dev?subject=Zyvor%20Retail%20pilot)

</div>

> [!IMPORTANT]
> **Zyvor Retail is a pilot release with a working core.** It uses **fictional data only** and is **not a certified tax or accounting system**: pilot tax invoices, GSTR worksheets and stub IRN/e-Way are included; no live GSTN filing, no certified tax system, no live payment gateway. Start with a controlled pilot whose workflows match the implemented scope. Read [Intended use and limits](docs/INTENDED-USE.md).

This repository is the **public home of the Zyvor Retail website**. The application source is private; you can ask for access to evaluate it.

| **5** switchable capability packs | **5** staff roles, scoped to branch | **0** runtime packages, CDNs or build steps | **318** automated tests in the repository |
|:---:|:---:|:---:|:---:|

[Client overview (PDF)](docs/Zyvor-Retail-Client-Overview.pdf)

---

## Watch it

[![A trading day in thirty-four seconds: sign in, read the overview, open a product and a batch, ring up a sale with change due, then browse the pickup storefront.](media/poster.jpg)](media/walkthrough.mp4)

**A trading day in thirty-four seconds.** Recorded on the running app, fictional data, no sound. ([Open the video](media/walkthrough.mp4), or watch it on the [website](https://zyvorai.github.io/zyvor-retail-site/#watch).)

## See it

Real screens from the running application. The catalogue, prices and stock shown are fictional. Light and dark follow your system setting.

| Overview | Point of sale |
|:---:|:---:|
| <picture><source media="(prefers-color-scheme: dark)" srcset="shots/dark-overview.jpg"><img src="shots/light-overview.jpg" alt="Overview: what needs attention, ranked, with a seven-day chart"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="shots/dark-pos.jpg"><img src="shots/light-pos.jpg" alt="Point of sale: scan, tender and change due"></picture> |
| **Inventory** | **Suggestions** |
| <picture><source media="(prefers-color-scheme: dark)" srcset="shots/dark-inventory.jpg"><img src="shots/light-inventory.jpg" alt="Inventory: batches, expiry and stock"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="shots/dark-suggestions.jpg"><img src="shots/light-suggestions.jpg" alt="Suggestions: reorder and expiry advice that shows its arithmetic"></picture> |

<details>
<summary><b>More screens</b></summary>

| Products | Finance |
|:---:|:---:|
| <picture><source media="(prefers-color-scheme: dark)" srcset="shots/dark-products.jpg"><img src="shots/light-products.jpg" alt="Products"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="shots/dark-finance.jpg"><img src="shots/light-finance.jpg" alt="Finance: trial balance, margin and supplier balances"></picture> |
| **Pickup storefront** | **Sign in** |
| <picture><source media="(prefers-color-scheme: dark)" srcset="shots/dark-shop.jpg"><img src="shots/light-shop.jpg" alt="The public pickup storefront"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="shots/dark-login.jpg"><img src="shots/light-login.jpg" alt="Sign in"></picture> |

All of them: **[Gallery](docs/GALLERY.md)**.

</details>

---

## Built for the whole shop

- **At the counter.** Scan or search, pick a customer, take cash, card or UPI (including cash+UPI split), print a tax invoice. Partial returns reverse the original sale exactly, with the right batch and a credit note.
- **In the back room.** Receive against a purchase order, capture batch, expiry and input tax, count the shelf, transfer between stores. Expired stock is blocked and sold first-expiry-first-out.
- **In the office.** Every movement posts to a double-entry ledger. Trial balance, margin, supplier balances, GSTR-1 CSV, shifts and tasks, and exports your accountant can open.

### Made for speed

- **Tells you what to do next.** The overview ranks what needs attention (expired stock, low stock, pickup requests, due tasks) with one clear action per item.
- **Keyboard first.** Scan a barcode and it is in the bag. `/` searches, `+` and `-` change quantity, `Cmd+K` finds anything, `?` lists every shortcut.
- **Change due, instantly.** Type the cash received and see the change, or how much is short.
- **Calm when things go wrong.** Offline or a failed refresh shows a clear banner with the time of the last good data. Pending sales wait safely.

## What a trading day needs

| Module | What it covers |
|---|---|
| **Capability packs** | Toggle Retail, Restaurant, Aggregators, HR and Tasks in Settings; navigation and APIs follow |
| **Point of sale** | Barcode scan, gift-card redeem, cash/card/UPI split, park/recall, blind Z and printable tax invoices |
| **Catalogue** | SKUs, daypart prices, 86/MRP/allergens, CSV/Excel import with upsert |
| **Restaurant / channels / HR** | Floor and KOT, tips, reservations; aggregator stubs; attendance, leave and pay runs (not live delivery APIs or biometrics) |
| **Inventory & purchasing** | Batches, FEFO, transfers, stock counts, POs, invoice paste, supplier returns |
| **Customers and markets** | Loyalty, CRM labels; IN/EU/US/UK/AE market locale; pickup storefront |

Every row is implemented and covered by the repository's tests. Details: **[Modules](docs/MODULES.md)**.

## The books

**Stock and money cannot disagree.** A sale, a receipt, a write-off and a return each write to the stock ledger and to the double-entry journal in the same transaction, so there is no end-of-day sync to forget. Quoted prices and discounts are checked again at commit, and a retried checkout is idempotent and never consumes a promotion twice. **Pilot tax invoices and GSTR-1 CSV are included; this is not certified GST, not e-invoicing, and not a certified accounting system.**

## Security

Hashed passwords, opaque HttpOnly sessions, CSRF protection, persistent throttle counters and session revocation. Optional OpenID Connect SSO (off by default). Five roles with branch scope, checked on the server. An Envoy edge with HTTPS, redirects, token buckets, body and header limits, timeouts and private routes for backup and metrics. **No independent security review has been done yet.** See **[Security overview](docs/SECURITY-OVERVIEW.md)**, and [SECURITY.md](SECURITY.md) to report a vulnerability.

## From a laptop to a cluster

| Local / desktop | Compose with HTTPS | Kubernetes |
|---|---|---|
| Python 3.12 with SQLite, or an optional native desktop shell (Tauri + sidecar) for macOS / Linux / Windows. One command, no packages, no build step, nothing leaves your machine. | A standalone stack with Envoy terminating TLS, redirects, rate limits and private operations routes. | Non-root pods, probes, default-deny network policies, data and backup volumes, an edge-only autoscaler and a scheduled verified backup. |

---

## Try the live demo

A running copy with a fictional store: four weeks of sales, low stock, a pickup request and an expiring batch are already there, so the reorder suggestions have something to work from.

- **Storefront**, no login needed: browse, search, add to the bag and send a pickup request. Nothing is charged online.
- **Staff console**, login on request: [ask for one](mailto:sales@zyvor.dev?subject=Zyvor%20Retail%20demo%20login&body=Hi%2C%20please%20send%20me%20the%20demo%20login%20for%20Zyvor%20Retail.%0A%0AName%3A%0ACompany%3A). It is a cashier account.
- **Please note:** every visitor shares the same fictional data, so you may see other people's test sales. It is a shared demo on a test machine, not for real customer data.

Open it from the **[website](https://zyvorai.github.io/zyvor-retail-site/#demo)**. A 60-second tour is in **[Getting started](docs/GETTING-STARTED.md#sixty-seconds-what-to-click)**.

## Try it on your computer

One command, about five minutes, Mac / Windows / Linux. Guided steps: **[Try it](https://zyvorai.github.io/zyvor-retail-site/try/)**.

```bash
curl -fsSL https://github.com/zyvorai/zyvor-retail-site/releases/latest/download/get.sh | sh -s -- up --demo
```

Windows PowerShell uses `get.ps1` (WSL 2). The installer prints a one-time password and opens `http://127.0.0.1:8080`. More: **[Getting started](docs/GETTING-STARTED.md)** · **[Releases](docs/RELEASES.md)**.

Evaluators who need the private source can still [ask sales for a ZIP](mailto:sales@zyvor.dev?subject=Zyvor%20Retail%20pilot).

## Honest limits

- **Maturity.** A pilot release with a working core. Pilot it alongside your existing process first.
- **Tax and statutory.** Pilot tax invoices, GSTR worksheets, stub IRN/e-Way and period lock/close are included. Not certified GST, not live GSTN filing. **Not a certified accounting system.**
- **Migration.** Import products, customers, suppliers and opening stock from Tally/Vyapar-style CSV/Excel exports. No native Tally `.tsf` / Busy DB readers.
- **Payments and hardware.** Tenders are recorded, not initiated. Cash+UPI split and on-account credit are supported. No live payment gateway, calibrated scales or fiscal printer drivers.
- **Offline.** Service worker caches the console shell; a loaded tab keeps a pending checkout for manual retry. Native desktop is not durable offline POS.
- **Suggestions.** Statistical estimates from your own sales, not a trained model. Nothing is ordered or marked down unless a person submits it.
- **Storefront.** Pickup and delivery requests with stock reserve; no live SMS OTP or shipping APIs.
- **Security.** Optional TOTP MFA and OIDC SSO (off by default). No independent review yet, no audit signing, no encrypted application fields.
- **Scale.** One application instance on SQLite. No high availability and no PostgreSQL migration yet.

The full table and what is not built yet: **[Intended use and limits](docs/INTENDED-USE.md)**.

---

## Trial and pricing

Ask sales@zyvor.dev for a free 30-day trial key (Zyvor Retail 0.32.0 and later; paste it under **Enter licence key**), then a one-year licence key. Soft enforcement: up to 3 nodes are free for your own internal operations, production included, under the Zyvor Retail Free Use Addendum; other production use beyond 3 nodes (see the [Free Use Addendum](FREE-USE-ADDENDUM.md)) needs a commercial license and no data is touched. List prices (one-year licence): store ₹5,999 per year, about US$61 excl. tax outside India (up to 3 registers; extra register ₹999, about US$10); Chain ₹4,999 per store per year, about US$50, minimum 3 stores (₹14,997, about US$151). Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: sales@zyvor.dev. [Buy](https://zyvor.dev/buy#zyvor-retail).

---

## Documentation

| | |
|---|---|
| [Getting started](docs/GETTING-STARTED.md) | One-command trial, live demo, source ZIP |
| [Try it](https://zyvorai.github.io/zyvor-retail-site/try/) | Guided Mac / Windows / Linux install |
| [FAQ](docs/FAQ.md) | Can I run my real shop on it, AI, internet, stores, data, source |
| [Modules](docs/MODULES.md) | Everything a trading day needs, and what is not built yet |
| [Security overview](docs/SECURITY-OVERVIEW.md) | Controls you can point at, and what has not been done |
| [Intended use and limits](docs/INTENDED-USE.md) | What Zyvor Retail is not, yet |
| [Gallery](docs/GALLERY.md) | Every screen, light and dark |

## Feedback and contact

- **Pilots and demos:** [sales@zyvor.dev](mailto:sales@zyvor.dev?subject=Zyvor%20Retail%20pilot)
- **Security:** [security@zyvor.dev](mailto:security@zyvor.dev?subject=Zyvor%20Retail%20security%20questions)
- **GitHub issues** are welcome for feedback. **Never include customer data, passwords or payment details.** See [CONTRIBUTING.md](CONTRIBUTING.md).

---

<div align="center">

<sub>Zyvor Retail is built by [Zyvor AI Labs](https://zyvor.dev), who also make [ZYVORA, the hospital OS](https://zyvorai.github.io/zyvor-zyvora-site/). Release 0.29.0 pilot. All screens use fictional data. No application source is published here.</sub>

</div>

## License

Source-available under the [Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`). Copyright © 2026 Zyvor AI Labs Private Limited.

**Free, with no order** ([Retail Site Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. Other use needs a paid Order.
