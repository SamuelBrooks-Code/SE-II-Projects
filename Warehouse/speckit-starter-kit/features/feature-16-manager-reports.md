# Feature: Manager Reports

**Feature ID:** 16  
**Branch pattern:** `feature/16-manager-reports`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Give the warehouse manager actionable reports on which items have been out of stock, which suppliers do not ship what we order, which deliveries do not match what we shipped, and how much of each item we ship out each month.  
**Depends on:** [Feature 8 — Inventory Management](feature-8-inventory-management.md), [Feature 10 — Supplier Order Receiving](feature-10-supplier-order-receiving.md), [Feature 13 — Order Picking](feature-13-order-picking.md), [Feature 14 — Order Shipping](feature-14-order-shipping.md), [Feature 15 — Order Delivery](feature-15-order-delivery.md)  
**Related:** Warehouse Manager interview — Provide Actionable Reporting to Manager

---

## User Stories

### US-16.1: Out-of-stock items report
**As a** manager  
**I want to** see which items have been out of stock during a period, how often, for how long, and how many customer units we could not pick  
**So that** I can reorder sooner and raise reorder points for items that keep running out

**Priority:** P1  
**Independent test:** With two `ITM-1002` stock-outs in December 2026 in `OKC1`, the report shows `ITM-1002` with 2 stock-outs, total days out, and units short  
**Acceptance scenarios:** see ### US-16.1 under Gherkin AC

### US-16.2: Supplier fulfillment report
**As a** manager  
**I want to** see, for each supplier, how much we ordered versus how much arrived good, arrived damaged, never arrived in good condition, and arrived late  
**So that** I can tell which suppliers do not ship what we order and talk to them or replace them

**Priority:** P1  
**Independent test:** With `SUP-100` ordered 48, received 40 good and 4 damaged, and the order closed, the report shows fill rate `83.3%`, 4 damaged, and 8 short  
**Acceptance scenarios:** see ### US-16.2 under Gherkin AC

### US-16.3: Delivery mismatch report
**As a** manager  
**I want to** see every delivery line where the customer received a different quantity than we shipped, with the route, driver, and reason  
**So that** I can find problems with loading, handling, or particular drivers and customers

**Priority:** P1  
**Independent test:** With `CO-000007` delivered 8 of 10 `ITM-1001` (reason `damaged`), the report lists that line with difference `-2` and the summary shows 1 mismatched delivery  
**Acceptance scenarios:** see ### US-16.3 under Gherkin AC

### US-16.4: Monthly shipped quantities report
**As a** manager  
**I want to** see the total quantity of each item shipped out in a selected month  
**So that** I can plan stock levels and supplier orders around real demand

**Priority:** P1  
**Independent test:** With 10 and 45 of `ITM-1001` shipped in December 2026, the report for `2026-12` shows `ITM-1001: 55` on 2 orders  
**Acceptance scenarios:** see ### US-16.4 under Gherkin AC

### US-16.5: Twelve-month shipping trend
**As a** manager  
**I want to** see each item's shipped quantity for each of the last 12 months side by side  
**So that** I can spot seasonal demand and growing or shrinking items

**Priority:** P2  
**Independent test:** The trend ending `2026-12` shows 12 month columns from `2026-01` to `2026-12`, with 0 for months with no shipments  
**Acceptance scenarios:** see ### US-16.5 under Gherkin AC

### US-16.6: Export a report
**As a** manager  
**I want to** download any report as a CSV file  
**So that** I can share it or work with it in a spreadsheet

**Priority:** P3  
**Independent test:** Export the monthly shipped report and open a CSV with the same columns and rows as the screen  
**Acceptance scenarios:** see ### US-16.6 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Only managers MAY run or export reports (Feature 1 FR-010).
- **FR-002**: Every report MUST allow one warehouse or all warehouses. Date-range reports MUST require a start and end date with start on or before end; otherwise the system MUST respond `"Start date must be on or before end date."` Month reports MUST take a year and month (`YYYY-MM`).
- **FR-003**: A report with no matching data MUST show `"No data for the selected period."` and MUST NOT be an error.
- **FR-004**: **Out-of-stock report** MUST include each item that had a stock-out (Feature 8) overlapping the period in the selected warehouse(s), with: item number, description, warehouse, number of stock-outs, total days out within the period (open stock-outs counted up to the earlier of now or the period end, rounded to one decimal), whether it is out of stock now, and units short — the sum of (quantity ordered − quantity picked) on customer order lines with short reason `out_of_stock` whose picking finished in the period.
- **FR-005**: The out-of-stock report MUST be sorted by total days out, largest first, then item number.
- **FR-006**: **Supplier fulfillment report** MUST include each supplier with supplier orders whose order date is in the period, excluding `draft` and `cancelled` orders, with: orders, units ordered, units received good, units damaged, units short (ordered − received good on `closed` orders, so damaged units count as short), units still due (on `submitted` and `partially_received` orders), receipts, late receipts, and fill rate.
- **FR-007**: Fill rate MUST equal units received good ÷ units ordered on `received` and `closed` orders only, shown as a percentage to one decimal; a supplier with no `received` or `closed` orders MUST show fill rate `—`.
- **FR-008**: The supplier fulfillment report MUST be sorted by fill rate, lowest first, and each supplier row MUST open a list of the order lines with damage, a shortfall, or a late receipt.
- **FR-009**: **Delivery mismatch report** MUST list each delivery line (Feature 15) whose delivery time is in the period and whose quantity delivered differs from quantity shipped, with: delivery date, order number, customer, route, driver, item, quantity shipped, quantity delivered, difference (delivered − shipped), reason, and note; sorted by delivery date, then order number.
- **FR-010**: The delivery mismatch report MUST also show a summary of total deliveries, mismatched deliveries, mismatch percentage (one decimal), and total units short by reason, and MUST be filterable by route and driver.
- **FR-011**: **Monthly shipped report** MUST list each item shipped in the selected month in the selected warehouse(s), with: item number, description, unit of measure, total quantity shipped (sum of quantity shipped on orders whose shipped time is in that month), and number of orders; sorted by quantity shipped, largest first, then item number.
- **FR-012**: **Twelve-month trend** MUST show, for each item shipped in the 12 months ending with the selected month, one column per month with that month's quantity shipped (0 when none) and a 12-month total; sorted by total, largest first.
- **FR-013**: Report figures MUST be calculated from saved records at the time the report runs; reports MUST NOT change any data.
- **FR-014**: CSV export MUST contain a header row and the same columns and rows as the report on screen, and the file name MUST include the report name and period (e.g. `monthly-shipped-2026-12.csv`).

---

## Key Entities

- **Out-of-Stock Report Row**: an item and warehouse with stock-out count, days out, out-now flag, and units short for a period
- **Supplier Fulfillment Row**: a supplier with ordered, received, damaged, short, still-due, late, and fill-rate figures for a period
- **Delivery Mismatch Row**: one delivery line whose delivered quantity differed from shipped
- **Monthly Shipped Row**: an item with the quantity shipped and order count for a month
- Source records: **Stock-Out** (Feature 8), **Supplier Order**, **Supplier Receipt** (Features 9–10), **Customer Order Line** (Features 12–14), **Shipment** (Feature 14), **Delivery** (Feature 15)

---

## Initial Data Model

No new tables. Reports read existing tables only:

| Report | Reads |
|--------|-------|
| Out-of-stock items | `stock_outs`, `items`, `warehouses`, `customer_order_lines` (`quantityOrdered`, `quantityPicked`, `shortReason`), `customer_orders` (`pickCompletedAt`) |
| Supplier fulfillment | `suppliers`, `supplier_orders`, `supplier_order_lines` (`quantityOrdered`, `quantityReceived`, `quantityDamaged`), `supplier_receipts` (`isLate`) |
| Delivery mismatch | `deliveries`, `delivery_lines`, `customer_order_lines` (`quantityShipped`), `customer_orders`, `customers`, `shipments`, `routes`, `workers` |
| Monthly shipped / 12-month trend | `customer_order_lines` (`quantityShipped`), `customer_orders` (`shippedAt`, `warehouseId`), `items` |

Recommended indexes for report speed: `stock_outs (warehouseId, startedAt)`, `supplier_orders (orderDate)`, `deliveries (deliveredAt)`, `customer_orders (shippedAt)`.

---

## Gherkin AC

### US-16.1 — Out-of-stock items report

#### Scenario: Manager views out-of-stock items for a period
*   **Given** I am signed in as manager `mgarcia`
*   **And** `ITM-1002` in `OKC1` had a stock-out from `2026-12-01 08:00` to `2026-12-03 08:00` and another from `2026-12-10 08:00` to `2026-12-11 20:00`
*   **And** order `CO-000010` finished picking on `2026-12-10` with 4 of `ITM-1002` short for reason `out_of_stock`
*   **When** I run the out-of-stock report for `OKC1` from `2026-12-01` to `2026-12-31`
*   **Then** I see `ITM-1002` with 2 stock-outs, `3.5` days out, out now `No`, and 4 units short

#### Scenario: Open stock-out counts up to now and shows out now
*   **Given** now is `2026-12-20 08:00`
*   **And** `ITM-1003` in `OKC1` has an open stock-out that started `2026-12-18 08:00`
*   **When** I run the out-of-stock report for `OKC1` from `2026-12-01` to `2026-12-31`
*   **Then** `ITM-1003` shows `2.0` days out and out now `Yes`

#### Scenario: Items are sorted by days out
*   **Given** in the period `ITM-1002` was out `3.5` days and `ITM-1003` was out `2.0` days
*   **When** I run the out-of-stock report
*   **Then** `ITM-1002` is listed before `ITM-1003`

#### Scenario: Invalid date range is rejected
*   **Given** I am signed in as manager `mgarcia`
*   **When** I run the out-of-stock report from `2026-12-31` to `2026-12-01`
*   **Then** no report is shown
*   **And** I see the message `"Start date must be on or before end date."`

#### Scenario: Worker cannot run reports
*   **Given** I am signed in as worker `jmiller`
*   **When** I try to run the out-of-stock report
*   **Then** the system responds `403`

---

### US-16.2 — Supplier fulfillment report

#### Scenario: Manager sees supplier fill rate, damage, and shortfall
*   **Given** `PO-000001` to `SUP-100`, ordered `2026-12-09`, had 48 of `ITM-1001` ordered, 40 received good and 4 damaged, and was then `closed`
*   **And** one of its two receipts was late
*   **When** I run the supplier fulfillment report from `2026-12-01` to `2026-12-31`
*   **Then** `SUP-100` shows 1 order, 48 ordered, 40 good, 4 damaged, 8 short, 0 still due, 2 receipts, 1 late, and fill rate `83.3%`

#### Scenario: Open orders count as still due, not in fill rate
*   **Given** `PO-000006` to `SUP-200`, ordered `2026-12-09`, is `submitted` with 24 of `ITM-1002` ordered and nothing received
*   **When** I run the supplier fulfillment report from `2026-12-01` to `2026-12-31`
*   **Then** `SUP-200` shows 24 still due and fill rate `—`

#### Scenario: Draft and cancelled orders are excluded
*   **Given** `PO-000002` is `draft` and `PO-000004` is `cancelled`, both ordered in December 2026
*   **When** I run the supplier fulfillment report for December 2026
*   **Then** neither order is counted

#### Scenario: Manager drills into a supplier's problem lines
*   **Given** the supplier fulfillment report shows `SUP-100`
*   **When** I open `SUP-100`
*   **Then** I see `PO-000001`, `ITM-1001`, ordered 48, received 40, damaged 4, short 8, and late receipt `Yes`

---

### US-16.3 — Delivery mismatch report

#### Scenario: Manager sees mismatched delivery lines and a summary
*   **Given** in December 2026 `CO-000001` was delivered in full and `CO-000007` (route `R-NORTH`, driver Tom Baker) was delivered with 8 of 10 `ITM-1001`, reason `damaged`
*   **When** I run the delivery mismatch report from `2026-12-01` to `2026-12-31`
*   **Then** I see one row: `CO-000007`, `CUS-501`, `R-NORTH`, Tom Baker, `ITM-1001`, shipped 10, delivered 8, difference `-2`, reason `damaged`
*   **And** the summary shows 2 deliveries, 1 mismatched, `50.0%`, and `damaged: 2`

#### Scenario: Manager filters mismatches by driver
*   **Given** mismatched deliveries exist for drivers Tom Baker and Ana Ruiz
*   **When** I filter the delivery mismatch report by driver Ana Ruiz
*   **Then** I see only Ana Ruiz's mismatched lines

#### Scenario: No mismatches in the period
*   **Given** every delivery in November 2026 matched what was shipped
*   **When** I run the delivery mismatch report for November 2026
*   **Then** I see the message `"No data for the selected period."`

---

### US-16.4 — Monthly shipped quantities report

#### Scenario: Manager sees quantities shipped in a month
*   **Given** `CO-000001` shipped 10 of `ITM-1001` on `2026-12-14` and `CO-000006` shipped 45 of `ITM-1001` on `2026-12-16` from `OKC1`
*   **And** `CO-000010` shipped 6 of `ITM-1002` on `2026-12-16` from `OKC1`
*   **When** I run the monthly shipped report for `2026-12` and `OKC1`
*   **Then** I see `ITM-1001 Paper towels, 12-roll case, case, 55, 2 orders` then `ITM-1002 Bottled water, 24-pack, case, 6, 1 order`

#### Scenario: Shipments in other months are not counted
*   **Given** `CO-000020` shipped 30 of `ITM-1001` on `2026-11-30`
*   **When** I run the monthly shipped report for `2026-12`
*   **Then** the `ITM-1001` total does not include those 30

#### Scenario: Picked but unshipped orders are not counted
*   **Given** `CO-000012` has 20 of `ITM-1003` picked but is not shipped
*   **When** I run the monthly shipped report for `2026-12`
*   **Then** `ITM-1003` does not include those 20

---

### US-16.5 — Twelve-month shipping trend

#### Scenario: Manager views a twelve-month trend
*   **Given** `ITM-1001` shipped 30 in `2026-11` and 55 in `2026-12`, and none in other months of 2026
*   **When** I run the 12-month trend ending `2026-12`
*   **Then** I see columns `2026-01` through `2026-12`
*   **And** `ITM-1001` shows 0 for `2026-01` through `2026-10`, 30 for `2026-11`, 55 for `2026-12`, and total 85

---

### US-16.6 — Export a report

#### Scenario: Manager exports a report to CSV
*   **Given** the monthly shipped report for `2026-12` shows two rows
*   **When** I click **Export CSV**
*   **Then** a file named `monthly-shipped-2026-12.csv` downloads
*   **And** it has a header row and the same two rows as the screen
