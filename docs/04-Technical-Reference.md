---
title: "Inventory Health Check"
subtitle: "4. Technical Reference"
version: "2.0.0.0"
date: "2026-12-14"
---

# Inventory Health Check: Technical Reference

For developers and partners. It describes the app as built from the `main` branch of `grigoriosmavrogeorgis/bc-inventory-health-check` at version 2.0.0.0.

## 1. App identity

| Property | Value |
|---|---|
| App ID | `42779fdc-92b9-4834-a9e4-1568ca08bb7a` |
| Name | Inventory Health Check |
| Publisher | GMSOFT Limited |
| Version | 2.0.0.0 |
| Platform / Application | 29.0.0.0 |
| Runtime | 18.0 |
| Target | Cloud |
| Namespace | `GMSOFT.InventoryHealthCheck` (demo: `GMSOFT.InventoryHealthCheck.Demo`) |
| Object IDs | 73569801-73569825 (uses 73569801-73569809) |
| Affix | `GSO ` (mandatory affix in `AppSourceCop.json`; objects are named `GSO IR ...`) |
| Features | `NoImplicitWith`, `TranslationFile` |
| Locales | en-US (source), en-GB, de-DE, fr-FR, es-ES, it-IT, el-GR, nl-NL |
| Dependencies | None |
| Resource exposure | Debugging, source download and source in symbols not allowed |
| Internals visible to | Inventory Health Check Tests (`dc908fa6-3911-4360-bdbc-0b75b80aab01`) |
| Supported countries | 72 (`AppSourceCop.json`) |
| Telemetry | Application Insights connection string in `app.json` |

The app has no table extensions, page extensions, enum extensions, APIs or entitlements (it is free). It has no AppSourceCop baseline: 2.0.0.0 is a new app ID (`app/OBJECT-IDS.md` lists the move from 73031455-73031474).

Companion apps in the same repository:

| App | ID | Version | Object IDs |
|---|---|---|---|
| Inventory Health Check Tests | `dc908fa6-3911-4360-bdbc-0b75b80aab01` | 2.0.0.0 | 50750-50799 |
| Inventory Health Check Demo Data | `596ec9de-18ef-41af-82f6-a59f8cc9f3e9` | 2.0.0.0 | 61100-61199 |

## 2. Repository layout

```
source/
  app/                 the AppSource app (src, Translations, images, AppSourceCop.json, OBJECT-IDS.md)
    src/Codeunits  src/Enums  src/Install  src/Pages  src/PermissionSets
    src/Queries    src/Reports  src/Tables  src/Telemetry  src/Upgrade
  demo/                Inventory Health Check Demo Data
  test/                Inventory Health Check Tests
  docs/                these six documents; docs/development has developer notes
  ai/                  context and workflows for AI assistants
  tools/translation/   glossaries and xlf-check.pl
  .github/workflows/   build.yml, test.yml, release.yml
  AGENTS.md, APP.md, ARCHITECTURE.md, TESTING.md, TELEMETRY.md, CHANGELOG.md
```

## 3. Architecture

One analysis run goes through these layers:

1. **Report** `GSO IR Run Analysis` (73569801) collects the location and item filters from its request page and calls `GSO IR Analysis Mgt.RunAnalysisForSelection`. Filters on fields other than `Code` or `No.` are turned into the matching codes first (`SelectionFilterManagement`).
2. **Analysis Mgt** (73569808) writes the run record with status Running and commits, then runs the engine with `Codeunit.Run`. After the engine it sets status Completed or Failed, finish time, duration and error text, commits again and logs telemetry.
3. **Analysis Engine** (73569807, `TableNo = "GSO IR Analysis Run"`) loops over the locations with Bin Mandatory (and the location filter) and calls `GSO IR Ledger Rules.CheckLocation` and `GSO IR Bin Rules.CheckLocation` for each. Because it runs through `Codeunit.Run`, an error rolls back the findings of the run and the run is logged as Failed.
4. **Rules** read totals through queries with SUM and group by item, variant, bin, unit of measure and tracking. They never write to a ledger table.
5. **Finding Mgt** (73569804) creates findings (status New, creation time, advice by rule), finds the first date of a difference by walking day totals back, and provides the drill-downs and the Get Help action.

The run log is committed before and after the analysis, so a failed run stays in the log. In the background (no GUI) the report calls `CheckRunSucceeded`, which raises the stored error so a job queue entry fails.

The tolerance, severity ages and first-date switch come from the setup record, read once per codeunit instance with `GetRecordOnce`.

## 4. Business rules enforced in code

- Only locations with `Bin Mandatory = true` are analysed.
- R1 and R7 are per item, variant and location; R2 per item, variant, lot, serial and package number, and only for the numbers the warehouse tracks (`Lot/SN/Package Warehouse Tracking` on the item tracking code). An item that R1 reports is not reported again by R2.
- R3 groups the adjustment bin by item, variant, unit of measure and tracking, so opposite balances do not cancel. Severity is Info; Warning when `Today - First Date > Max. Pending Adj. Age (Days)`. A directed put-away and pick location without an adjustment bin gets an R3 Warning at location level.
- R4 and the bin checks exclude the adjustment bin. R4 needs a negative quantity beyond the tolerance.
- R5 allows a rounding tolerance of 0.00001 per entry, or the setup tolerance if larger.
- R6: no bin code or a bin that does not exist gives Warning; a bin with `Block Movement` Outbound or All gives Info; inbound-blocked bins are not reported.
- R8 is checked only when the location has pending adjustments (R3), against warehouse journal templates of type Physical Inventory.
- R9 is checked only for bins that exist.
- Tolerance applies to R1, R2, R3, R4, R5 and R9.
- Findings of a run are deleted with the run (`OnDelete` on the run table). The run list page does not allow deletion.

## 5. Tables

| ID | Name | Purpose |
|---|---|---|
| 73569801 | GSO IR Setup | Single record, key `Primary Key`. Fields: Location Filter (10), Tolerance (Base) (11), Max. Pending Adj. Age (Days) (12, init 1), Find First Date (13, init true), Reason Code (20), Item Jnl. Template Name (21), Item Jnl. Batch Name (22), Whse. Jnl. Template Name (23), Whse. Jnl. Batch Name (24), Notification User ID (30). Fields 20-30 are reserved and unused. Procedures `GetRecordOnce`, `InsertIfNotExists` |
| 73569802 | GSO IR Analysis Run | Run log. Key `No.` (auto-increment). Started At, Finished At, User ID, Status, Location Filter, Item Filter (250 characters each), Locations Analysed, Error Message (2048), Duration. FlowFields No. of Findings, No. of Critical, No. of Warnings, No. of Info |
| 73569803 | GSO IR Finding | One difference. Key `Entry No.` (auto-increment); keys `RunSeverity` (Run No., Severity) and `ItemLocation`. Fields: Run No., Rule, Severity, Status, Item No., Variant Code, Location Code, Bin Code, Unit of Measure Code, Lot No., Serial No., Package No., Qty. per Unit of Measure, Item Ledger Qty. (Base), Warehouse Qty. (Base), Difference (Base), First Date, Probable Cause, Advice, Comment, Created At, Status Changed By, Status Changed At, FlowField Item Description. Changing Status stamps Status Changed By and At |

User ID and Status Changed By are classified `EndUserIdentifiableInformation`; the rest `CustomerContent`.

## 6. Enums

All enums are `Extensible = false`.

| ID | Name | Values |
|---|---|---|
| 73569801 | GSO IR Rule | blank (0), R1 to R9 (1-9) |
| 73569802 | GSO IR Severity | Info (0), Warning (1), Critical (2) |
| 73569803 | GSO IR Finding Status | New (0), Reviewed (1), Journal Prepared (2), Accepted (3), Closed (4) |
| 73569804 | GSO IR Run Status | Running (0), Completed (1), Failed (2) |

## 7. Codeunits

All are `Access = Internal`.

| ID | Name | Purpose |
|---|---|---|
| 73569801 | GSO IR Install | Install: creates the setup, sets all per-company upgrade tags |
| 73569802 | GSO IR Upgrade | Upgrade: tag `GSO-IHC-EnsureSetup-1.29` creates the setup; registers the tags with `Upgrade Tag` |
| 73569803 | GSO IR Telemetry | Telemetry events (section 11) |
| 73569804 | GSO IR Finding Mgt | `InitFinding`, `InsertFinding`, `GetAdvice`, first-date search (`FindFirstDate`, `FindFirstWarehouseDate`, `FindFirstTrackingDate`), tracking helpers, drill-downs (`ShowItemLedgerEntries`, `ShowWarehouseEntries`, `ShowBinContents`), `OpenGetHelp` |
| 73569805 | GSO IR Ledger Rules | R1, R2, R7 |
| 73569806 | GSO IR Bin Rules | R3, R4, R5, R6, R8, R9 |
| 73569807 | GSO IR Analysis Engine | Runs the rules per location; `SetFilters` passes filters of any length |
| 73569808 | GSO IR Analysis Mgt | `RunAnalysisForSelection`, `RunAnalysis`, `CheckRunSucceeded` |

## 8. Pages and report

| ID | Name | Type | Notes |
|---|---|---|---|
| 73569801 | GSO IR Setup | Card | Caption "Inventory Health Check Setup", Administration. Shows the four analysis fields. Action Analysis Runs |
| 73569802 | GSO IR Analysis Runs | List | Caption "Inventory Health Check Runs", Lists, read only. Actions Run Analysis, Findings, Setup |
| 73569803 | GSO IR Findings | List | Caption "Inventory Health Check Findings", Lists. Actions Item Ledger Entries, Warehouse Entries, Bin Contents, Mark as Reviewed, Close, Get Help from GMSOFT. Status and Comment are editable |
| 73569801 (report) | GSO IR Run Analysis | Processing only | Caption "Run Inventory Health Check", Tasks. Data items Location (Bin Mandatory) and Item with request filters |

## 9. Queries

Each query groups ledger entries and sums them; the rules filter on the sums (for example `<>0`) so groups that add up to zero are not read.

| ID | Name | Source | Used for |
|---|---|---|---|
| 73569801 | GSO IR ILE Totals | Item Ledger Entry | R1: quantity per item, variant, location |
| 73569802 | GSO IR ILE Tracking Totals | Item Ledger Entry | R2: per lot, serial, package |
| 73569803 | GSO IR ILE Open Entries | Item Ledger Entry | R7: remaining quantity, positive or negative, number of entries |
| 73569804 | GSO IR ILE Daily | Item Ledger Entry | First-date walk |
| 73569805 | GSO IR Whse Totals | Warehouse Entry | R1 |
| 73569806 | GSO IR Whse Tracking Totals | Warehouse Entry | R2, R3 |
| 73569807 | GSO IR Whse Bin Totals | Warehouse Entry | R4, R6, R9 |
| 73569808 | GSO IR Whse UoM Totals | Warehouse Entry | R5 |
| 73569809 | GSO IR Whse Daily | Warehouse Entry | First-date walk |

## 10. APIs and events

The app has no API pages or queries and publishes no events. It subscribes to one event: `Upgrade Tag.OnGetPerCompanyUpgradeTags` (in `GSO IR Upgrade`).

## 11. Telemetry

Logged with `Session.LogMessage`, `DataClassification::SystemMetadata`, `TelemetryScope::ExtensionPublisher`. Only counts, codes and durations are logged.

| Event ID | Message | Verbosity | Custom dimensions |
|---|---|---|---|
| GSOIHC-0001 | Feature used | Normal | `feature` ("Get Help"), `result` (rule number) |
| GSOIHC-0010 | Analysis completed | Normal | `locations`, `critical`, `warnings`, `info`, `durationMs`, `itemFiltered` |
| GSOIHC-0011 | Analysis failed | Warning | same as 0010; no error text |
| GSOIHC-0020 | Finding status changed | Normal | `newStatus` (enum integer), `findings` (count) |

Keep event IDs stable once released.

## 12. Security

| ID | Name | Includes | Grants |
|---|---|---|---|
| 73569801 | GSO IR Read | none | Setup R; Analysis Run Rim; Finding RiM; execute on the app's tables, pages, report, queries and codeunits; read on Item Ledger Entry, Warehouse Entry, Bin Content, Bin, Item, Item Unit of Measure, Item Tracking Code, Location, Warehouse Journal Template, Warehouse Journal Line |
| 73569802 | GSO IR Prepare | GSO IR Read | Setup and Finding RIMD |

Both are assignable. The codeunits that write the run log and findings carry their own `Permissions` property (`GSO IR Analysis Mgt` rim on the run, `GSO IR Analysis Engine` m on the run, `GSO IR Finding Mgt` ri on findings), so users need no write access to the log.

## 13. Build and release

- Open `InventoryHealthCheck.code-workspace` in VS Code with the AL Language extension. Download symbols for `app`, `demo` and `test`.
- Analyzers: CodeCop, AppSourceCop, UICop and ALCops (`ALCops.Common.dll` and `ALCops.LinterCop.dll`). Do not use BusinessCentral.LinterCop.
- GitHub workflows: `build.yml`, `test.yml` (on pull requests) and `release.yml`.
- The release package is signed with Azure Artifact Signing before upload to Partner Center.
- Translations are `app/Translations/Inventory Health Check.<locale>.xlf`; `tools/translation/xlf-check.pl` and the glossaries support them.
- Object IDs: record any new ID in `app/OBJECT-IDS.md` and in the GMSOFT ID registry before use.

## 14. Extending

- Add a rule: add a value to enum `GSO IR Rule`, a check procedure to `GSO IR Ledger Rules` or `GSO IR Bin Rules` (use `FindingMgt.InitFinding` and `InsertFinding`), an advice label and case in `GSO IR Finding Mgt.GetAdvice`, and the drill-down helpers (`IsPerBin`, `IsPerUnitOfMeasure`, `IsPerItemTracking`) if the rule groups by them. Add tests.
- Never change an existing event ID, enum value or object ID after release.
- Use queries with SUM for totals; do not loop over ledger entries.
