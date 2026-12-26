---
title: "Inventory Health Check"
subtitle: "1. Features"
version: "2.0.0.0"
date: "2026-12-14"
---

# Inventory Health Check: Features

| | |
|---|---|
| Publisher | GMSOFT Limited |
| Version | 2.0.0.0 |
| Price | Free |
| Platform | Microsoft Dynamics 365 Business Central online, version 29.0 (2026 release wave 2) or later |
| Dependencies | None |
| Languages | English (US source, UK), German, French, Spanish, Italian, Greek, Dutch |

Inventory Health Check is a free diagnosis for warehouse stock. It compares the three places where Business Central keeps stock quantities: the item ledger entries, the warehouse entries and the bin contents. It shows where they do not agree, the probable cause, what Microsoft best practice recommends, and the entries behind each difference.

**The app only reads.** It never posts, never changes a ledger entry and never creates a journal. You review every finding and post any correction yourself. All data stays in your Business Central environment.

## 1. What it checks

Nine rules run for every location that has Bin Mandatory turned on.

| Rule | Severity | Finds |
|---|---|---|
| R1 Item ledger vs. warehouse | Critical | The item ledger total and the warehouse total (all bins, including the adjustment bin) differ for an item, variant and location |
| R2 Item tracking mismatch | Critical | The item total agrees, but the quantity per lot, serial or package number differs |
| R3 Pending adjustment bin | Info, or Warning when old | Quantity registered in the adjustment bin but not yet posted to the item ledger; also a directed location with no adjustment bin |
| R4 Negative bin content | Warning | A bin holds less than zero |
| R5 Unit of measure mismatch | Warning | Warehouse quantity that does not match its unit of measure, a unit the item no longer has, or a changed quantity per unit |
| R6 Quantity in invalid bin | Warning, or Info | Quantity without a bin code or in a bin that no longer exists; Info for a bin blocked for outbound or all movement |
| R7 Open item ledger entries | Critical | Remaining quantity of open entries does not match the inventory, or the known item application issue |
| R8 Count with pending adjustment | Warning | A warehouse physical inventory journal is open while the adjustment bin still holds a pending adjustment |
| R9 Missing bin content | Warning | Quantity in a bin whose Bin Content line is missing |

## 2. What you get for each finding

| Feature | What it does |
|---|---|
| Probable cause | A plain-language reason for the difference |
| Advice | What Microsoft best practice recommends, including when no standard posting can fix it and you should ask a partner |
| Quantities | Item ledger quantity, warehouse quantity and difference, in the base unit of measure |
| First date | The date on which the difference first appeared, so you know which documents to look at (can be switched off for speed) |
| Drill-down | Open the item ledger entries, warehouse entries or bin contents behind the finding, filtered exactly to it |
| Review status | New, Reviewed or Closed, with a comment; the app records who changed the status and when |
| Run log | Every run is logged with its filters, user, duration, status and the number of critical, warning and info findings |

## 3. Running the check

| Feature | What it does |
|---|---|
| Filters | Filter by location and by item. Item filters can use any item field, such as Item Category Code or Vendor No. |
| Tolerance | Ignore differences up to a size you set, in the base unit of measure |
| Pending adjustment age | Set how many days quantity may wait in the adjustment bin before the finding becomes a Warning |
| Background run | The check is a report, so it can also run unattended; a failed unattended run reports its error |
| Failure handling | A failed run is logged with its error message and leaves no partial findings |

## 4. Safe by design

- Read only on item ledger entries, warehouse entries and bin contents. The app writes only to its own setup, run log and findings.
- Two permission sets: **Read** to run the check and review findings, **Prepare** to change setup and findings.
- Telemetry holds counts, codes and durations only: no item numbers, locations, quantities or user names.
- No external service is called. The **Get Help from GMSOFT** action only opens the GMSOFT web page in your browser; nothing about the finding is sent.

## 5. Good to know

- Only locations with Bin Mandatory are checked, because only they have warehouse entries.
- The app proposes; it does not correct. For differences that no standard posting fixes (R1, R2, R7), the advice is to ask your partner.
- Free: no plans, no licence needed and no trial.

## 6. Demo data

A separate, optional app, **Inventory Health Check Demo Data**, creates two demo locations and nine demo items with deliberate differences, so every rule has something to report. Install it in demo, trial or training environments only.
