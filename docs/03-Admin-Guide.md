---
title: "Inventory Health Check"
subtitle: "3. Admin Guide"
version: "2.0.0.0"
date: "2026-12-14"
---

# Inventory Health Check: Admin Guide

This guide is for the Business Central administrator or partner who installs and configures Inventory Health Check. Day-to-day use is in the User Guide.

## 1. Requirements

| Item | Requirement |
|---|---|
| Business Central | Online, version 29.0 (2026 release wave 2) or later |
| Dependencies | None |
| Warehouse | At least one location with **Bin Mandatory**. Locations without bins are not checked |
| Target | Cloud (SaaS) only |

## 2. Installation

1. In Business Central open **Extension Marketplace** (or AppSource) and find **Inventory Health Check** by GMSOFT Limited.
2. Choose **Get it now** and install it in the environment.
3. On install, the app creates its setup record in every company. A company created later gets it when a user who may insert records first opens the setup page; until then the check uses the default values.
4. Assign permission sets (section 4).

The app has no wizard and no data to migrate. It adds no fields to standard tables and no objects to the standard user interface.

## 3. Licensing

Inventory Health Check is **free**. It has no plans, no trial and no licence to assign. It needs no AppSource entitlement.

## 4. Permission sets

| Permission set | For | Grants |
|---|---|---|
| **Inventory Health Check - Read** (`GSO IR Read`) | Everyone who runs the check and reviews findings | Run the analysis; read the setup; insert and read the run log; read findings and change their status and comment; read-only access to Item Ledger Entry, Warehouse Entry, Bin Content, Bin, Item, Item Unit of Measure, Item Tracking Code, Location, Warehouse Journal Template and Warehouse Journal Line; execute rights on the app's pages, report, codeunits and queries |
| **Inventory Health Check - Prepare** (`GSO IR Prepare`) | Administrators and the person who owns the setup | Everything in Read, plus full access to the setup and the findings tables |

Neither set can insert, modify or delete a ledger entry or bin content. The run log is written only by the app's own code.

Assign the sets in **Users** or through a security group. A user needs the Read set to run the check; to change the setup the user needs the Prepare set.

If a run fails with a permission error, the user is missing read access to one of the tables above; the error is stored on the run and shown in **Inventory Health Check Runs**.

## 5. Setup

Open **Inventory Health Check Setup** (Tell Me). The page is created automatically. Records cannot be added or deleted on it.

| Field | Default | Use |
|---|---|---|
| Location Filter | blank | The locations the check uses when the location filter on the request page is blank. Leave blank to check every location with Bin Mandatory |
| Tolerance (Base) | 0 | The largest difference, in the base unit of measure, that is not reported. 0 reports every difference. Used by R1, R2, R3, R4, R5 and R9, and for the first-date search |
| Max. Pending Adjustment Age (Days) | 1 | How many days quantity may stay in the adjustment bin before the R3 finding becomes a Warning. Microsoft recommends posting warehouse adjustments regularly, for example daily |
| Find First Date of Difference | On | Walks back through the entries to find the date each difference first appeared. It points to the document that created the difference but makes the check slower. For R3 the date is always looked up, because the age decides the severity |

The action **Analysis Runs** opens the run log.

The setup table also holds the fields Reason Code, Item Journal Template and Batch, Warehouse Journal Template and Batch, and Notification User ID. They are not on the page and no code uses them in version 2.0.0.0. They are reserved for later features; leave them alone.

## 6. Running the check on a schedule

The check is a processing-only report, **Run Inventory Health Check** (report 73569801). To run it unattended, create a job queue entry of type Report for it, for example every night, and set the location and item filters on the request page of the entry.

When the report runs without a user interface, a failed analysis makes the report fail, so the job queue entry shows the error. The failed run itself stays in **Inventory Health Check Runs** with its error message.

The check reads only. On large warehouses, run it outside working hours and keep **Find First Date of Difference** off if the run takes too long.

## 7. Integrations

None. The app has no API, no web service and no events for other apps. It does not call external services. The **Get Help from GMSOFT** action opens https://gmsoftdynamics.com/apps/free/inventory-health-check/ in the user's browser and sends nothing about the finding.

## 8. Telemetry and privacy

The app sends technical telemetry to GMSOFT's Application Insights: that a run completed or failed, how long it took, how many locations were checked, how many critical, warning and info findings it found, how many findings changed status, and how often **Get Help from GMSOFT** was used. It never sends item numbers, location codes, quantities, error texts or user names. Event IDs are in the Technical Reference. See the GMSOFT privacy statement: https://gmsoftdynamics.com/privacy-statement-uk/

The app stores, per finding and per run, the user ID of the person who ran the check or changed a status (classified as end-user identifiable information).

## 9. Upgrades

- Install the new version over the old one in the environment. The upgrade creates the setup record in companies that do not have it.
- Upgrade steps are guarded by upgrade tags (`GSO-IHC-EnsureSetup-1.29`), so each runs once per company. A fresh install sets all tags at once.
- Version 2.0.0.0 has a new app ID (`42779fdc-92b9-4834-a9e4-1568ca08bb7a`). It is a new app on AppSource and does not upgrade from earlier builds with another app ID.

## 10. Uninstall

Uninstall from **Extension Management**. Choose whether to delete the app's data: the setup, the run log and the findings. Ledger entries, warehouse entries and bin contents are never changed by the app, so they are not affected.

## 11. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| A location is not in the results | Only locations with Bin Mandatory are checked. Check the Location Filter on the request page and in the setup |
| "No location or item matches the filters you set" | The filters select nothing. Change them |
| The run shows Failed | Open **Inventory Health Check Runs** and read the Error Message. A missing read permission is the usual cause |
| A lot-tracked item is not reported by R2 | The item tracking code has no Warehouse Tracking for that number, so the warehouse entries do not hold it |
| The run is slow | Turn off Find First Date of Difference, or filter on fewer locations or items |
| A directed location shows R3 "no adjustment bin" | Set the Adjustment Bin Code on the location card |
| A scheduled run fails and the job queue shows the error | The error is the one on the run in the log |
