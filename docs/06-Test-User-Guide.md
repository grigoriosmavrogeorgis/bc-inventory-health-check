---
title: "Inventory Health Check"
subtitle: "6. Test User Guide"
version: "2.0.0.0"
date: "2026-12-14"
---

# Inventory Health Check: Test User Guide

This guide is for developers, QA and key users. Part A explains the automated test app. Part B is the user acceptance test (UAT) checklist to run before go-live or before an AppSource submission.

# Part A: Automated tests

## A1. The test app

| Property | Value |
|---|---|
| Name | Inventory Health Check Tests |
| ID | `dc908fa6-3911-4360-bdbc-0b75b80aab01` |
| Version | 2.0.0.0, depends on Inventory Health Check 2.0.0.0 |
| Other dependencies | Library Assert, Application Test Library (Microsoft, 29.0.0.0) |
| Object IDs | 50750-50799 |
| Folder | `source/test` |

The tests are in a separate app, so the AppSource package contains no test code. All test codeunits run with `TestPermissions = Disabled`. The helper codeunit `GSO IR Test Helper` (50751) builds locations, items, bins and ledger entries; `GSO IR Failing Subscriber` (50760) forces a failed run.

## A2. Test codeunits

| ID | Codeunit | Tests | Covers |
|---|---|---|---|
| 50750 | GSO IR Analysis Tests | 16 | Whole analysis per rule: balanced location, R1 to R9 scenarios, first date, pending adjustment age, location without bins, item filter |
| 50752 | GSO IR Ledger Rule Tests | 14 | R1 and R2 tolerance, variants, serial and package numbers, tracking not kept by the warehouse; R7 closed entries, missing open entries, inbound-only entries; first date switch; a run in Italian |
| 50753 | GSO IR Bin Rule Tests | 15 | R3 to R9 detail: no bin code, blocked bins, missing bin content, negative residue within tolerance, adjustment bin, opposite adjustments per lot and unit of measure, non-directed locations |
| 50754 | GSO IR Analysis Run Tests | 11 | Run log (filters, user, times), long filters, filters on other item fields, empty selection, failed run rolled back and logged, background failure, counts by severity, several locations, setup location filter, deleting a run |
| 50755 | GSO IR Finding Tests | 10 | Finding defaults, advice per rule, status change stamps, first-date search, totals helper |
| 50756 | GSO IR Setup Tests | 6 | Setup creation and defaults; changing a journal template clears the batch |
| 50757 | GSO IR Page Tests | 11 | Mark as Reviewed, Close, drill-downs (item ledger, warehouse, unit of measure, bin, bin contents), Get Help, Analysis Runs to Findings, setup page |
| 50758 | GSO IR Report Tests | 3 | Report messages for no findings, findings, and failure |
| 50759 | GSO IR Upgrade Tests | 2 | Upgrade tag naming, tags set after install |

Total: 88 tests. `GSO IR Test Runner` (50799, `TestIsolation = Codeunit`) runs all nine codeunits.

## A3. Running the tests

### In VS Code

1. Open `InventoryHealthCheck.code-workspace`.
2. Download symbols for `app` and `test` (AL: Download Symbols).
3. Publish the app, then the test app, to a sandbox with Business Central 29 (launch configurations are in `.vscode/launch.json` of each folder).
4. Run the tests with the AL Test Runner extension, or open page **130451 AL Test Tool**, choose **Get Test Codeunits > Select Test Codeunits**, select 50750 to 50759 and choose **Run**. You can also run codeunit 50799.

The tests insert ledger entries directly, so run them in a sandbox or a container, never in a production company.

### In a pipeline

The repository has `.github/workflows/test.yml`, which runs on pull requests and on demand. Use BcContainerHelper or AL-Go with the test folder, Business Central 29 artifacts and the ALCops analyzers (`ALCops.Common.dll`, `ALCops.LinterCop.dll`) with CodeCop, AppSourceCop and UICop.

### Expected result

All 88 tests pass. A failure names the procedure, for example `OldPendingAdjustmentIsWarning`; the name states the scenario and the expected result.

## A4. Writing new tests

- Add a test for every new rule or rule change in the matching codeunit, using the helper to build the data.
- Name tests as scenario and expected result, like the existing ones, and use `// [SCENARIO]`, `[GIVEN]`, `[WHEN]`, `[THEN]` comments.
- Do not depend on existing company data: each test creates its own locations and items.
- Add a new codeunit to `GSO IR Test Runner`.

# Part B: User acceptance test checklist

Use a sandbox with the Demo Data app (Demo User Guide, section 2) and a user with **Inventory Health Check - Prepare**. Record Pass or Fail in the Result column.

## B1. Setup and permissions

| ID | Case | Expected result | Result |
|---|---|---|---|
| A1 | Open **Inventory Health Check Setup** | Page opens; Tolerance 0, Max. Pending Adjustment Age 1, Find First Date on | |
| A2 | Enter a negative tolerance | Not accepted | |
| A3 | User with only the Read set opens the setup | Values shown; cannot change the setup | |
| A4 | User without either permission set runs the report | Not allowed | |

## B2. Running the check

| ID | Case | Expected result | Result |
|---|---|---|---|
| B1 | Run Inventory Health Check with blank filters | Message with counts; Findings open | |
| B2 | Counts with the demo data and default setup | 4 critical, 6 warning, 1 info | |
| B3 | Filter Items on `IHC-2*` and Locations on `IHC-BINS` | Only findings of that location and those items | |
| B4 | Filter Items on another field so that no item matches | Message that no location or item matches | |
| B5 | Run in a company with no Bin Mandatory location | Message that everything agrees, 0 locations | |
| B6 | Open the run log | New run with status Completed, user, duration and counts | |

## B3. Rules

| ID | Case | Expected result | Result |
|---|---|---|---|
| C1 | IHC-1003 | R1 Critical, item ledger 40, warehouse 30, difference 10 | |
| C2 | IHC-2001 | Two R2 Critical findings, `LOT-A` -5 and `LOT-B` 5 | |
| C3 | IHC-1002 | R3 Warning (older than 1 day), difference -3 | |
| C4 | Location IHC-DIRECT | R8 Warning at location level | |
| C5 | IHC-1004 | R4 Warning in bin `STOCK-2` | |
| C6 | IHC-2002 | R5 Warning, cause mentions 10 base units per unit against 12 | |
| C7 | IHC-2003 | R6 Warning for `OLD-BIN`; R6 Info for `QUARANTINE` | |
| C8 | IHC-2004 | R9 Warning in `STOCK-1` | |
| C9 | IHC-2005 | R7 Critical, remaining 30 against inventory 20 | |
| C10 | IHC-1001 | No finding | |
| C11 | Set Max. Pending Adjustment Age to 10 and run again | C3 becomes Info | |
| C12 | Set Tolerance to 10 and run again | C1 disappears | |
| C13 | Turn off Find First Date and run again | First Date empty on R1 and R2 findings | |

## B4. Review

| ID | Case | Expected result | Result |
|---|---|---|---|
| D1 | Select three findings, Mark as Reviewed | All three Reviewed; Status Changed By and At set | |
| D2 | Close a finding and add a comment | Status Closed; comment kept | |
| D3 | Item Ledger Entries and Warehouse Entries on IHC-1003 | Entries of that item at that location only | |
| D4 | Warehouse Entries on an R6 finding without a bin code | Only the entries without a bin code | |
| D5 | Bin Contents on a bin finding | Bin contents of that bin | |
| D6 | Get Help from GMSOFT | GMSOFT page opens in the browser | |
| D7 | Try to edit Probable Cause or Difference on a finding | Not editable | |

## B5. Read-only guarantee

| ID | Case | Expected result | Result |
|---|---|---|---|
| E1 | Count Item Ledger Entries, Warehouse Entries and Bin Contents before and after a run | Unchanged | |
| E2 | Look for item or warehouse journal lines created by the app | None | |

## B6. Failure and background

| ID | Case | Expected result | Result |
|---|---|---|---|
| F1 | Run as a user who lacks read permission on Warehouse Entry (remove it from a copy of the Read set) | The run fails; if the error occurs inside the analysis the run shows Failed with its Error Message | |
| F2 | Schedule the report in a job queue entry | The run appears in the log; a failed run shows its error on the job queue entry | |

## B7. Languages

| ID | Case | Expected result | Result |
|---|---|---|---|
| G1 | Switch to German, French, Spanish, Italian, Greek, Dutch | Captions, Probable Cause and Advice translated | |

## B8. Exit criteria

- All cases in B2, B3 and B5 pass.
- No open Critical or High defects.
- The business owner accepts any open Medium or Low defect with a fix date.

| Role | Name | Accept / Reject | Date |
|---|---|---|---|
| Business owner | | | |
| QA lead | | | |
| Administrator | | | |
