---
title: "Inventory Health Check"
subtitle: "2. User Guide"
version: "2.0.0.0"
date: "2026-12-14"
---

# Inventory Health Check: User Guide

This guide is for the people who run the check and review the results: inventory controllers, warehouse managers and finance. Setup, permissions and installation are in the Admin Guide.

## 1. What the app does

Business Central keeps stock in three places: **item ledger entries**, **warehouse entries** and **bin contents**. They should agree. When they do not, pick and put-away go wrong, counts do not match and the inventory value is doubtful.

Inventory Health Check compares them per item, variant, location, bin and lot, and lists every difference as a **finding** with a probable cause and the Microsoft best practice to deal with it.

**The app only reads.** It never posts, never changes a ledger entry and never creates a journal. You decide what to post.

Only locations with **Bin Mandatory** turned on are checked. Locations without bins have no warehouse entries.

## 2. Finding your way

Use Tell Me (search) for these pages and the report:

| Search for | Opens |
|---|---|
| Run Inventory Health Check | The report that runs the check |
| Inventory Health Check Runs | The log of all runs |
| Inventory Health Check Findings | The findings of all runs |
| Inventory Health Check Setup | The setup card |

## 3. Run the check

1. Search for **Run Inventory Health Check**.
2. Set filters on **Locations** and **Items**. You can filter on any field, for example *Item Category Code*, *Vendor No.* or *Blocked*. Leave the location filter blank to use the location filter from the setup, or all locations with Bin Mandatory if the setup has none.
3. Choose **OK**.

When the check finishes you see a message, for example "2 location(s) checked: 4 critical, 6 warning(s) and 1 info finding(s)." The findings open. If nothing differs, the message says the item ledger, the warehouse entries and the bin contents agree.

If no location or item matches your filters, the check stops with the message "No location or item matches the filters you set. Change the filters and run the analysis again."

You can also open **Inventory Health Check Runs** and choose **Run Analysis**.

## 4. The run log

**Inventory Health Check Runs** lists every run, newest first.

| Column | Meaning |
|---|---|
| No. | Run number |
| Started At, Duration | When it started and how long it took |
| Status | Running, Completed or Failed |
| Location Filter, Item Filter | The filters the run used |
| Locations Analysed | How many locations were checked |
| Critical, Warnings, Info, No. of Findings | Number of findings by severity |
| User ID | Who ran it |
| Error Message | Why a failed run failed |

Choose **Findings** to open the findings of the selected run. Choose **Setup** to open the setup.

## 5. Review the findings

**Inventory Health Check Findings** shows one line per difference, with the worst first.

| Column | Meaning |
|---|---|
| Severity | **Critical**: no standard posting fixes it, ask your partner. **Warning**: a standard correction exists or the data is invalid. **Info**: expected, such as a recent pending adjustment |
| Rule | Which check found it (section 6) |
| Location Code, Item No., Item Description, Variant Code, Bin Code | Where the difference is. Unit of Measure Code, Qty. per Unit of Measure and Package No. can be shown with personalisation |
| Lot No., Serial No. | For tracking differences |
| Item Ledger Qty. (Base) | Quantity in the item ledger entries. Choose it to see the entries |
| Warehouse Qty. (Base) | Quantity in the warehouse entries. Choose it to see the entries. For the item ledger check this includes the adjustment bin |
| Difference (Base) | The difference in the base unit of measure |
| First Date | The date the difference first appeared. Look at the documents posted on that date |
| Probable Cause | The most likely reason |
| Advice | What Microsoft best practice recommends |
| Status, Comment | Your review |

### Actions

| Action | What it does |
|---|---|
| Item Ledger Entries | Opens the item ledger entries behind the finding |
| Warehouse Entries | Opens the warehouse entries behind the finding |
| Bin Contents | Opens the bin contents of the item at the location |
| Mark as Reviewed | Sets the status of the selected findings to Reviewed |
| Close | Sets the status of the selected findings to Closed |
| Get Help from GMSOFT | Opens the GMSOFT web page in your browser. Nothing about the finding is sent |

The drill-downs filter on exactly what the finding groups by, blank values included. A finding for entries without a bin code opens only the entries without a bin code, not every bin.

Select several lines to change their status at once. The app records who changed the status and when (Status Changed By and Status Changed At, available through personalisation). The status values are New, Reviewed, Journal Prepared, Accepted and Closed. The actions set Reviewed and Closed; you can pick any value in the Status column.

Findings of a run are not deleted by later runs. Each run creates its own findings, so you can compare runs.

## 6. The checks

| Rule | Severity | What it finds | What to do |
|---|---|---|---|
| **R1 Item ledger vs. warehouse** | Critical | The item ledger total and the warehouse total (all bins, including the adjustment bin) differ for an item, variant and location. The cause says if the warehouse has no quantity, the item ledger has none, or both differ | No standard posting changes only one side. Do not try to fix it with an item or warehouse journal. Export the evidence and ask your partner |
| **R2 Item tracking mismatch** | Critical | The item total agrees, but the quantity per lot, serial or package number differs. Only the numbers the warehouse tracks are compared | Check the item tracking lines of the documents posted on the First Date, then ask your partner |
| **R3 Pending adjustment bin** | Info; Warning when older than the setup allows or when there is no adjustment bin | Quantity registered in the adjustment bin but not yet posted to the item ledger, per unit of measure and lot, serial or package number. The difference shows the quantity that will be posted. A directed put-away and pick location without an adjustment bin is also reported | Run **Calculate Warehouse Adjustment** in the item journal and post it. Use Preview Posting first |
| **R4 Negative bin content** | Warning | A bin holds less than zero (beyond the tolerance) | Check the warehouse entries of the bin, then move or reclassify quantity into it |
| **R5 Unit of measure mismatch** | Warning | Quantity x Qty. per Unit of Measure does not equal Qty. (Base) in the warehouse entries; the unit of measure no longer exists on the item; or its Qty. per Unit of Measure changed | Correct the unit of measure before you run Calculate Warehouse Adjustment. Do not change Qty. per Unit of Measure while the unit is used in bins |
| **R6 Quantity in invalid bin** | Warning; Info for a bin blocked for outbound or all movement | Quantity without a bin code, or in a bin that no longer exists. A bin blocked for outbound or all movement usually holds stock on purpose (quarantine). A bin blocked for inbound only is not reported | Move the quantity to a valid bin with a movement or a warehouse reclassification journal. For a quarantine bin, check that the stock should stay there |
| **R7 Open item ledger entries** | Critical | The remaining quantity of the open item ledger entries does not match the inventory, including inventory with no open entries. Also inventory zero while open inbound and outbound entries remain (the known Microsoft item application issue) | For the known issue, Microsoft's workaround is a positive adjustment with Applies-from Entry and a negative adjustment of the same quantity with Applies-to Entry. Otherwise ask your partner |
| **R8 Count with pending adjustment** | Warning | A warehouse physical inventory journal has lines for a location while its adjustment bin still holds pending adjustments | Run Calculate Warehouse Adjustment and post it before you count |
| **R9 Missing bin content** | Warning | The warehouse entries hold quantity in a bin, but the Bin Content line for the item, variant and unit of measure is missing, so the stock is not shown in Bin Contents | Create the Bin Content line on the Bin Contents page. Its quantity is calculated from the warehouse entries, so no posting is needed |

R2 does not repeat an item that R1 already reports. The adjustment bin is never reported as negative bin content (R4).

## 7. Typical routine

1. Run the check for all locations once a week, or before every physical count.
2. Open the findings and sort out the **Critical** ones first. Use the **First Date** and the drill-downs to find the document.
3. For Warning and Info findings, follow the Advice and post the corrections yourself.
4. Mark each finding **Reviewed**, add a **Comment**, and **Close** it when done.
5. Run the check again. The new run shows what is left.

## 8. Common messages

| Message | Meaning |
|---|---|
| "No location or item matches the filters you set. Change the filters and run the analysis again." | Your filters select nothing. Change them |
| "Analysis %1 failed: %2" | The run failed. The run number and the error are shown, and the error is kept on the run in the log |
| "%1 location(s) checked. The item ledger, the warehouse entries and the bin contents agree." | No differences found |

## 9. Questions

**A location is not checked.** Only locations with Bin Mandatory are checked. Check the Location Filter on the request page and in the setup.

**An item with lot numbers is not reported by R2.** R2 compares only the numbers the warehouse tracks. If the item tracking code does not have Warehouse Tracking for lot, serial or package numbers, Business Central leaves them blank on warehouse entries and the app leaves them out too.

**The check takes long.** Turn off **Find First Date of Difference** in the setup, or filter on fewer locations or items.

**Can the app correct the differences?** No. It diagnoses only. You review and post every correction.

## 10. Support

Use **Get Help from GMSOFT** on the findings page, or visit https://gmsoftdynamics.com/apps/free/inventory-health-check/.
