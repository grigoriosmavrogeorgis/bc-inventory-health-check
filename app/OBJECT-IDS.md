# Object IDs - moved on 4 Dec 2026

All objects, table-extension fields and enum-extension values of **Inventory Health Check** moved from `73033900-73033959, 73031485-73031504` into **`73031455-73031474`**, a block in a Microsoft-assigned GMSOFT range (registry: `00-Portfolio/GMSOFT_Object_ID_Ranges.xlsx`, plan: `00-Portfolio/GMSOFT_Renumber_Plan_2026-12-04.xlsx`). The old range lies in 73032000-73034059, which Microsoft assigned to other partners. Because released versions cannot be upgraded to these IDs, the app has a NEW app ID `849ee150-f134-4c08-a149-3ad458802a61` (was `22b44ef7-69c0-4a5a-9dc7-7d5ddc45cc2a`); it does not upgrade the old app, so existing customers install it as a new app. AppSourceCop has no baseline until it is released.

| Kind | Type / base table | Name | Object | Old ID | New ID |
|---|---|---|---|---|---|
| object | codeunit | GSO IR Install |  | 73031485 | 73031455 |
| object | codeunit | GSO IR Upgrade |  | 73031486 | 73031456 |
| object | codeunit | GSO IR Telemetry |  | 73031487 | 73031457 |
| object | codeunit | GSO IR Finding Mgt |  | 73031488 | 73031458 |
| object | codeunit | GSO IR Ledger Rules |  | 73031489 | 73031459 |
| object | codeunit | GSO IR Bin Rules |  | 73031490 | 73031460 |
| object | codeunit | GSO IR Analysis Engine |  | 73031491 | 73031461 |
| object | codeunit | GSO IR Analysis Mgt |  | 73031492 | 73031462 |
| object | enum | GSO IR Rule |  | 73031485 | 73031455 |
| object | enum | GSO IR Severity |  | 73031486 | 73031456 |
| object | enum | GSO IR Finding Status |  | 73031487 | 73031457 |
| object | enum | GSO IR Run Status |  | 73031488 | 73031458 |
| object | page | GSO IR Setup |  | 73031485 | 73031455 |
| object | page | GSO IR Analysis Runs |  | 73031486 | 73031456 |
| object | page | GSO IR Findings |  | 73031487 | 73031457 |
| object | permissionset | GSO IR Read |  | 73031485 | 73031455 |
| object | permissionset | GSO IR Prepare |  | 73031486 | 73031456 |
| object | query | GSO IR ILE Totals |  | 73031485 | 73031455 |
| object | query | GSO IR ILE Tracking Totals |  | 73031486 | 73031456 |
| object | query | GSO IR ILE Open Entries |  | 73031487 | 73031457 |
| object | query | GSO IR ILE Daily |  | 73031488 | 73031458 |
| object | query | GSO IR Whse Totals |  | 73031489 | 73031459 |
| object | query | GSO IR Whse Tracking Totals |  | 73031490 | 73031460 |
| object | query | GSO IR Whse Bin Totals |  | 73031491 | 73031461 |
| object | query | GSO IR Whse UoM Totals |  | 73031492 | 73031462 |
| object | query | GSO IR Whse Daily |  | 73031493 | 73031463 |
| object | report | GSO IR Run Analysis |  | 73031485 | 73031455 |
| object | table | GSO IR Setup |  | 73031485 | 73031455 |
| object | table | GSO IR Analysis Run |  | 73031486 | 73031456 |
| object | table | GSO IR Finding |  | 73031487 | 73031457 |
