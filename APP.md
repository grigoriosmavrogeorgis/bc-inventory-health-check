# APP.md - Inventory Health Check

Generic rules live in [AGENTS.md](./AGENTS.md). This file holds only what is true for **this one app**.

## Identity

| | |
|---|---|
| App name | **Inventory Health Check** |
| App ID | 42779fdc-92b9-4834-a9e4-1568ca08bb7a |
| Version | 2.0.0.0 (Major.BC.Release.Fix) |
| Publisher | GMSOFT Limited |
| `app.json` folder | `./app` |
| Test app | `./test` (IDs 50750-50799, depends on Microsoft Application Test Library) |
| Demo data app | `./demo` (IDs 61100-61199) |
| Object ID range | `73569801-73569825` |
| Affix | `GSO ` (objects named `GSO IR ...`) |
| Target | Cloud (BC online, application 29.0 or later) |
| Debug sandbox | `GMSOFT_AP` (`.vscode/launch.json` in each project) |
| Locales | en-GB, el-GR, it-IT |

## Purpose

Diagnose differences between Item Ledger Entries, Warehouse Entries and Bin Content (quantity, rules R1-R8) and between Value Entries and the General Ledger (value, rules V1-V7), explain the cause and prepare standard journals. Specification: `..\docs\04-Technical-Design.md`, `..\docs\06-GL-Reconciliation.md`.

## Hard rules for this app

- Read-only on Item Ledger Entry (32), Warehouse Entry (7312), Bin Content (7302), Value Entry (5802), G/L Entry (17), G/L - Item Ledger Relation (5823).
- No Insert/Modify/Delete on those tables, no `Permissions` property giving write access to them.
- Never call posting or register codeunits (Item Jnl.-Post, Whse. Jnl.-Register, Post Inventory Cost to G/L, Adjust Cost). Only fill journal lines; the user posts.
- Aggregations with Query objects (SUM), never CALCFIELDS in loops over entries.

## Object IDs in use

Each object type has its own numbering, so every type starts at 73033900. Next free: table 73033903, query 73033909, codeunit 73033908, page 73033903, report 73033901, enum 73033904, permission set 73033902.

| Type | ID | Object |
|---|---|---|
| table | 73569801 | GSO IR Setup |
| table | 73569802 | GSO IR Analysis Run |
| table | 73569803 | GSO IR Finding |
| enum | 73569801 | GSO IR Rule (R1-R8; V1-V7 to follow) |
| enum | 73569802 | GSO IR Severity |
| enum | 73569803 | GSO IR Finding Status |
| enum | 73569804 | GSO IR Run Status |
| query | 73569801-73569804 | GSO IR ILE Totals / ILE Tracking Totals / ILE Open Entries / ILE Daily |
| query | 73569805-73569809 | GSO IR Whse Totals / Whse Tracking Totals / Whse Bin Totals / Whse UoM Totals / Whse Daily |
| codeunit | 73569801 | GSO IR Install |
| codeunit | 73569802 | GSO IR Upgrade |
| codeunit | 73569803 | GSO IR Telemetry |
| codeunit | 73569804 | GSO IR Finding Mgt |
| codeunit | 73569805 | GSO IR Ledger Rules (R1, R2, R7) |
| codeunit | 73569806 | GSO IR Bin Rules (R3, R4, R5, R6, R8) |
| codeunit | 73569807 | GSO IR Analysis Engine |
| codeunit | 73569808 | GSO IR Analysis Mgt |
| page | 73569801 | GSO IR Setup |
| page | 73569802 | GSO IR Analysis Runs |
| page | 73569803 | GSO IR Findings |
| report | 73569801 | GSO IR Run Analysis |
| permissionset | 73569801 | GSO IR Read |
| permissionset | 73569802 | GSO IR Prepare |
| test codeunit | 50750 | GSO IR Analysis Tests |
| test codeunit | 50751 | GSO IR Test Helper |
| test codeunit | 50799 | GSO IR Test Runner |

## Local build

Symbols are not in git. Copy the BC 29 packages into `app\.alpackages` and `test\.alpackages` (the test app also needs Application Test Library, Library Assert, Library Variable Storage, Business Foundation Test Libraries, Any, Permissions Mock, System Application Test Library, Tests-TestLibraries), then run `scripts\Build.ps1 -IncludeTests`. The output goes to `artifacts\`.

`app\images\logo.png` is a placeholder. Replace it with the real logo before AppSource submission.
