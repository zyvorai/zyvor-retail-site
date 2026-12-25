# Releases

**Pilot release 0.32.0 · Fictional data only · Not a certified tax or accounting system.**

[Download the latest release](https://github.com/zyvorai/zyvor-retail-site/releases/latest). Releases here carry the Mac app only; there is **no application source** in this repository.

| Asset | Purpose |
|---|---|
| `Zyvor-Retail-0.32.0.dmg` | The app for Macs with Apple silicon. Signed with Developer ID, notarized by Apple and stapled. |
| `Zyvor-Retail-0.32.0.dmg.sha256` | Checksum: `shasum -a 256 -c Zyvor-Retail-0.32.0.dmg.sha256` |

The app declares macOS 11 or later; 0.32.0 was tested on macOS 27.4 only. Intel Macs are not supported.

Windows and Linux installers and the one-command container trial (`get.sh`, `get.ps1`) are no longer published.

## 0.32.0

30-day trial and licence key (soft enforcement: nothing is disabled without a key). Mac-only distribution. Schema **30**.

## 0.29.0

Switchable capability packs, hospitality depth (tips, modifiers, reservations, aggregator lifecycle, CRM lite), and IN/EU/US table-stakes: gift cards, manager PIN and drawer/Z, markets (currency/locale), 86/MRP/age, daypart prices, tip pool, waste, layaway. Schema **24**. **318** automated tests in the private source tree. Not live Swiggy/Zomato, biometrics, or payment processors.

## 0.28.0

Hospitality depth on packs: tips and voluntary service charge, guest check, modifiers, merge/split settle, tokens, reservations/waitlist, aggregator reject→complete, CRM labels and AR reminders. Schema **23**.

## 0.27.0

Switchable packs in Settings: Restaurant floor/KOT/recipes, aggregator stubs, HR attendance/leave/payroll, task verify/report. Schema **22**.

## 0.26.2

Smooth Windows desktop install (NSIS Start Menu, WebView2 embed, first-run password card) and clearer one-command trial. Schema **21**.

## 0.26.0

Native desktop shell (Tauri + sidecar), deeper India GST worksheets (debit notes, advances, CMP-08, GSTR-9, portal 2A JSON — not live GSTN filing), CSV/Excel migration import. Schema **21**.

## 0.25.0

Invoice text paste → draft PO, local product photos, park sale with optional stock hold, per-supplier lead days in Suggestions, copy-only supplier reorder message. Schema **20**.

## Desktop installers (private)

The macOS (Apple silicon) DMG and the Windows setup are **pilot builds published only on a private release**, not on this public page, because they bundle the
application. They are unsigned: macOS Gatekeeper and Windows SmartScreen will warn. Ask [sales@zyvor.dev](mailto:sales@zyvor.dev?subject=Zyvor%20Retail%20desktop%20installer)
for access. Verified: macOS app on a Mac (all console pages, normal quit) and the Windows installer on a Windows 11 VM (install, launch, quit, restart). Not covered: Intel Macs and Windows 10.
