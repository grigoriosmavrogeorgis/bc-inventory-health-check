---
title: "Inventory Health Check"
subtitle: "5. Demo User Guide"
version: "2.0.0.0"
date: "2026-12-14"
---

# Inventory Health Check: Demo User Guide

This guide is for consultants, sales engineers and trial users who want to show or try Inventory Health Check. It explains how to create the demo data and gives a 15-minute demo script.

## 1. Where to run the demo

- A Business Central **sandbox** or a **trial** company, version 29.0 or later.
- **Inventory Health Check** installed from AppSource (free).
- The optional app **Inventory Health Check Demo Data** installed in the same environment. It depends on Inventory Health Check 2.0.0.0 and nothing depends on it.
- A user with the permission set **Inventory Health Check - Prepare** (or Read).

**Use a demo, trial or training company only.** The demo data inserts item ledger entries and warehouse entries directly, because the differences it shows cannot come from normal posting. Never create it in a production company.

## 2. Demo data

### 2.1 How it is created

| Way | When |
|---|---|
| Automatically | When the Demo Data app is installed in an **evaluation company** (such as CRONUS), a background task creates the data right after the installation |
| By action | In any other company, open **Inventory Health Check Setup** and choose **Create Demo Data**. A confirmation asks you to agree. A message names the two locations when it is done |

If the data already exists, the action only tells you the two location codes. Nothing is created twice.

### 2.2 What it creates

| Object | Code | Notes |
|---|---|---|
| Location | `IHC-DIRECT` | Bin Mandatory, directed put-away and pick, adjustment bin `ADJUSTMENT`; bins `ADJUSTMENT`, `STOCK-1`, `STOCK-2` |
| Location | `IHC-BINS` | Bin Mandatory; bins `STOCK-1` and `QUARANTINE` (blocked for outbound). A bin `OLD-BIN` is deliberately not created |
| Units of measure | `PCS`, `BOX` | Created if missing |
| Item tracking code | `IHC-LOT` | Lot specific and lot warehouse tracking |
| Warehouse journal template | `IHC-PHYS` | Physical inventory, with one open line |
| Items | `IHC-1001` to `IHC-1004`, `IHC-2001` to `IHC-2005` | One scenario each (table below) |

### 2.3 The scenarios

| Item | Location | Rule | What is wrong |
|---|---|---|---|
| IHC-1001 | IHC-DIRECT | none | Healthy item: 100 in the item ledger and in the warehouse |
| IHC-1002 | IHC-DIRECT | R3 | A count found 3 less; the warehouse adjustment was registered 5 days ago but never posted. The pending adjustment is older than the allowed age, so it is a Warning |
| (location) | IHC-DIRECT | R8 | A warehouse physical inventory journal line is open while the adjustment bin is not empty |
| IHC-1003 | IHC-DIRECT | R1 | Item ledger 40, warehouse 30 |
| IHC-1004 | IHC-DIRECT | R4 | Bin `STOCK-2` holds -10 |
| IHC-2001 | IHC-BINS | R2 | Lot quantities swapped: item ledger 10 and 10, warehouse 15 in `LOT-A` and 5 in `LOT-B`. Two findings |
| IHC-2002 | IHC-BINS | R5 | Warehouse entries in boxes of 10; the item now says a box is 12 |
| IHC-2003 | IHC-BINS | R6 | 15 in the deleted bin `OLD-BIN` (Warning) and 10 in `QUARANTINE`, blocked for outbound (Info) |
| IHC-2004 | IHC-BINS | R9 | 12 in `STOCK-1` without a Bin Content line |
| IHC-2005 | IHC-BINS | R7 | Remaining quantity of open entries is 30, the inventory is 20 |

With the default setup (tolerance 0, maximum pending adjustment age 1 day) and all locations, the first run should report 4 critical, 6 warning and 1 info finding. These counts follow from the demo code; if your numbers differ, check that the setup still has its default values and that the location filter is blank.

## 3. Demo script (about 15 minutes)

| # | Show | Steps | Message to the audience |
|---|---|---|---|
| 1 | The problem | Open **Item Ledger Entries**, **Warehouse Entries** and **Bin Contents** for item `IHC-1003` | Three places hold the same stock. Nobody checks that they agree |
| 2 | Setup | Open **Inventory Health Check Setup**. Show Location Filter, Tolerance, Max. Pending Adjustment Age and Find First Date of Difference | A few settings, sensible defaults |
| 3 | Run | Search **Run Inventory Health Check**. Leave filters blank, choose OK | One click. The message counts critical, warning and info findings |
| 4 | Findings | The findings list opens, worst first. Point at Severity, Rule, Probable Cause and Advice | Each line says what is wrong, why, and what Microsoft recommends |
| 5 | Critical: R1 | Select `IHC-1003`. Choose the Item Ledger Qty. figure, then the Warehouse Qty. figure | Drill-down shows exactly the entries behind the number. No standard posting fixes this, so the advice says to ask a partner |
| 6 | First date | Show **First Date** on a finding | It points to the day the difference appeared, so you know which documents to look at |
| 7 | Tracking: R2 | Select the two `IHC-2001` lines. Open **Warehouse Entries** | The totals agree, the lots do not |
| 8 | Pending adjustment: R3 | Select `IHC-1002`. Read the cause and advice | A warehouse adjustment waits to be posted. The fix is Calculate Warehouse Adjustment in the item journal, which the app does not do for you |
| 9 | Invalid bins: R6 | Select the `IHC-2003` lines. Choose **Bin Contents** | The deleted bin is a Warning; the quarantine bin is Info, because stock there is usually intentional |
| 10 | Other rules | Briefly show R4 (`IHC-1004`), R5 (`IHC-2002`), R7 (`IHC-2005`), R8 and R9 (`IHC-2004`) | Nine rules cover the usual causes of mismatch |
| 11 | Review | Select several lines, choose **Mark as Reviewed**, add a **Comment**, choose **Close** on one | Findings have a status and a comment; the app records who and when |
| 12 | Filters | Run the check again for location `IHC-BINS` and item filter `IHC-2*` | Filter on any item field, for example Item Category Code |
| 13 | Run log | Open **Inventory Health Check Runs** | Every run is logged. Choose **Findings** to open one run's findings |
| 14 | Safety | Open **Inventory Health Check - Read** in Permission Sets | The app only reads. It never posts, so nothing in the ledgers changed during this demo |

## 4. Resetting after a demo

The app has no reset action. The demo data adds ledger entries, which Business Central does not let you delete, and the run log and findings pages do not allow deletion.

- To repeat the demo on the same data, run the check again. Each run creates a new run with new findings; the data is unchanged because the app only reads.
- To start clean, use a new sandbox, or a Business Central environment copy made before you installed the Demo Data app. Uninstall the Demo Data app and delete the items and locations beginning with `IHC-` only if you accept that the ledger entries stay.
- Create Demo Data does nothing while either demo location exists.

## 5. Tips

- Use a company without other warehouse data when you can: the counts in section 2.3 then match.
- To show the tolerance, set **Tolerance (Base)** to 10 and run again: findings with a difference of 10 or less, such as the R1 finding for `IHC-1003`, disappear. Set it back to 0 afterwards.
- To show the pending adjustment age, set **Max. Pending Adjustment Age (Days)** to 10 and run again: the R3 finding becomes Info.
- Switch the display language to German, French, Spanish, Italian, Greek or Dutch to show the translated captions.
