# Feature: Order Picking

**Feature ID:** 13  
**Branch pattern:** `feature/13-order-picking`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let warehouse workers pick customer orders — take each item from its storage location and bring it to the shipping dock — while the system records exactly what was picked, from where, and anything that could not be found.  
**Depends on:** [Feature 8 — Inventory Management](feature-8-inventory-management.md), [Feature 12 — Customer Orders](feature-12-customer-orders.md)  
**Related:** Warehouse Manager interview — Customers: Pick Orders from Customers; Reporting: What items have been out of stock

---

## User Stories

### US-13.1: See orders ready to pick
**As a** warehouse worker  
**I want to** see the customer orders in my warehouse that are waiting to be picked, earliest delivery date first  
**So that** I pick the most urgent orders first

**Priority:** P1  
**Independent test:** As a worker at `OKC1`, see `received` orders for `OKC1` sorted by requested date, and no orders for `TUL1`  
**Acceptance scenarios:** see ### US-13.1 under Gherkin AC

### US-13.2: Start picking an order
**As a** warehouse worker  
**I want to** claim an order and get a pick list that shows where each item is stored  
**So that** no one else picks the same order and I can walk straight to the stock

**Priority:** P1  
**Independent test:** Start picking `CO-000001`; it becomes `picking` assigned to `jmiller` and the pick list shows `ITM-1001` at `A-01-01`  
**Acceptance scenarios:** see ### US-13.2 under Gherkin AC

### US-13.3: Record picked items
**As a** warehouse worker  
**I want to** record the quantity of each item I take from each location  
**So that** inventory moves from the shelf to the shipping dock and the order shows what is picked

**Priority:** P1  
**Independent test:** Pick 10 of `ITM-1001` from `A-01-01`; `A-01-01` drops by 10, `SHIPPING` rises by 10, and the line shows 10 picked  
**Acceptance scenarios:** see ### US-13.3 under Gherkin AC

### US-13.4: Record a short pick
**As a** warehouse worker  
**I want to** mark a line as short with a reason when I cannot find enough good stock  
**So that** the order can still ship what we have and the shortage is on record

**Priority:** P1  
**Independent test:** Pick 6 of 10 and mark the line short with reason `out_of_stock`; the line shows 6 picked, short 4, and a stock-out opens when none is available  
**Acceptance scenarios:** see ### US-13.4 under Gherkin AC

### US-13.5: Finish picking an order
**As a** warehouse worker  
**I want to** mark an order as picked when every line is fully picked or marked short  
**So that** the shipper knows it is ready to load

**Priority:** P1  
**Independent test:** Finish `CO-000001` with all lines picked; its status becomes `picked`  
**Acceptance scenarios:** see ### US-13.5 under Gherkin AC

### US-13.6: Release an order back to the queue
**As a** manager  
**I want to** release a picking order with nothing picked yet back to the queue  
**So that** another worker can pick it, or I can still change or cancel it

**Priority:** P3  
**Independent test:** Release `CO-000002` (picking, nothing picked); it returns to `received` with no picker  
**Acceptance scenarios:** see ### US-13.6 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Managers and active workers MAY pick; a worker MAY only pick orders whose warehouse is the worker's home warehouse. Job role MUST NOT restrict picking.
- **FR-002**: The ready-to-pick list MUST show orders with status `received` in the warehouse, with order number, customer, route, requested date, and number of lines, sorted by requested delivery date, then route code, then order number.
- **FR-003**: Starting to pick MUST set the order status to `picking`, record the picker and start time, and MUST be allowed only for `received` orders; otherwise the system MUST respond `"This order is not ready to pick."`
- **FR-004**: Once an order is `picking`, only its assigned picker or a manager MAY record picks or finish it; others MUST be refused with `"This order is being picked by <username>."`
- **FR-005**: The pick list MUST show each line's item, quantity ordered, quantity picked, quantity remaining, and the active storage locations holding the item with their quantities, ordered by location code.
- **FR-006**: A pick MUST move a whole-number quantity of 1 or more of a line's item from one active storage location in the order's warehouse to that warehouse's `SHIPPING` location.
- **FR-007**: A pick MUST NOT exceed the quantity at the location (`"Not enough stock at this location."`) or the line's remaining quantity (`"Picked quantity is more than the order needs."`).
- **FR-008**: Each pick MUST write two `pick` inventory transactions (negative at the storage location, positive at `SHIPPING`) with source `customer_order` and the order id, and MUST increase the line's quantity picked, all together or not at all.
- **FR-009**: A line MAY be marked short when its quantity picked is less than ordered; a short line MUST have a reason of `out_of_stock` or `damaged`, otherwise the system MUST respond `"Choose a reason for the short pick."`
- **FR-010**: Marking a line short with reason `out_of_stock` when the item's available quantity in the warehouse is 0 MUST open a stock-out if none is open (Feature 8 FR-012). A pick that brings available quantity to 0 MUST open a stock-out (Feature 8 FR-009).
- **FR-011**: Finishing MUST be allowed only when every line is fully picked or marked short, and at least one unit is picked on the order; otherwise the system MUST respond `"Pick or mark short every line before finishing."` or `"Nothing has been picked."`
- **FR-012**: Finishing MUST set the status to `picked` and record the finish time.
- **FR-013**: A manager MAY release a `picking` order with nothing picked; releasing MUST set the status back to `received` and clear the picker and start time. Releasing an order with any units picked MUST be rejected with `"Orders with picked items cannot be released."`

---

## Key Entities

- **Pick**: taking a quantity of one item from one storage location for a customer order; recorded as a pair of `pick` inventory transactions
- **Short Pick**: a customer order line that could not be fully picked, with a reason
- **Customer Order** and **Customer Order Line** (Feature 12): now track the picker, pick times, quantity picked, and short reason
- **Inventory Record**, **Inventory Transaction**, **Stock-Out** (Feature 8): updated by each pick

---

## Initial Data Model

### Changes to `customer_orders` (Feature 12)
| Field | Type | Rules |
|-------|------|-------|
| `pickerUserId` | INTEGER FK | New; nullable; references `users.id`; set when picking starts; cleared on release |
| `pickStartedAt` | DATETIME | New; nullable |
| `pickCompletedAt` | DATETIME | New; nullable; set when status becomes `picked` |

### Changes to `customer_order_lines` (Feature 12)
| Field | Type | Rules |
|-------|------|-------|
| `quantityPicked` | INTEGER | New; default 0; 0 to `quantityOrdered` |
| `shortReason` | ENUM | New; nullable; `out_of_stock` or `damaged`; only when `quantityPicked` < `quantityOrdered` |

Picks are stored as `inventory_transactions` (Feature 8) with `type` = `pick`, `sourceType` = `customer_order`, and `sourceId` = the order id.

### Associations
- A customer order optionally belongs to one picker (user).

---

## Gherkin AC

### US-13.1 — See orders ready to pick

#### Scenario: Worker sees received orders for their warehouse by date
*   **Given** I am signed in as worker `jmiller` at `OKC1`
*   **And** `CO-000006` (`OKC1`, `received`, requested `2026-12-16`) and `CO-000001` (`OKC1`, `received`, requested `2026-12-14`) exist
*   **And** `CO-000009` (`TUL1`, `received`) exists
*   **When** I open the ready-to-pick list
*   **Then** I see `CO-000001` then `CO-000006`
*   **And** I do not see `CO-000009`

#### Scenario: Cancelled and picking orders are not listed
*   **Given** `CO-000004` is `cancelled` and `CO-000002` is `picking` in `OKC1`
*   **When** I open the ready-to-pick list as worker `jmiller`
*   **Then** I do not see `CO-000004` or `CO-000002`

---

### US-13.2 — Start picking an order

#### Scenario: Worker starts picking an order
*   **Given** `CO-000001` in `OKC1` is `received` with 10 of `ITM-1001`
*   **And** `ITM-1001` has 40 at `A-01-01` and 10 at `A-01-02`
*   **When** worker `jmiller` starts picking `CO-000001`
*   **Then** `CO-000001` has status `picking` and picker `jmiller`
*   **And** the pick list shows `ITM-1001`, ordered 10, remaining 10, at `A-01-01: 40` and `A-01-02: 10`

#### Scenario: Another worker cannot pick a claimed order
*   **Given** `CO-000001` is `picking` by `jmiller`
*   **When** worker `kpatel` tries to record a pick on `CO-000001`
*   **Then** no pick is recorded
*   **And** I see the message `"This order is being picked by jmiller."`

#### Scenario: Cancelled order cannot be picked
*   **Given** `CO-000004` is `cancelled`
*   **When** worker `jmiller` tries to start picking `CO-000004`
*   **Then** `CO-000004` stays `cancelled`
*   **And** I see the message `"This order is not ready to pick."`

---

### US-13.3 — Record picked items

#### Scenario: Worker picks an item from a location
*   **Given** `CO-000001` is `picking` by `jmiller` with 10 of `ITM-1001` ordered
*   **And** `A-01-01` has 40 and `SHIPPING` has 0 of `ITM-1001` in `OKC1`
*   **When** `jmiller` picks 10 of `ITM-1001` from `A-01-01`
*   **Then** `A-01-01` has 30 and `SHIPPING` has 10 of `ITM-1001`
*   **And** two `pick` transactions of `-10` and `+10` for `CO-000001` are recorded
*   **And** the `ITM-1001` line shows 10 picked and 0 remaining

#### Scenario: Worker picks one line from two locations
*   **Given** `CO-000006` is `picking` by `jmiller` with 45 of `ITM-1001` ordered
*   **And** `A-01-01` has 30 and `A-01-02` has 20 of `ITM-1001`
*   **When** `jmiller` picks 30 from `A-01-01` and 15 from `A-01-02`
*   **Then** the `ITM-1001` line shows 45 picked
*   **And** `A-01-01` has 0 and `A-01-02` has 5

#### Scenario: Worker cannot pick more than the order needs
*   **Given** `CO-000001` has 10 of `ITM-1001` ordered and 0 picked
*   **When** `jmiller` picks 12 of `ITM-1001` from `A-01-01`
*   **Then** no pick is recorded
*   **And** I see the message `"Picked quantity is more than the order needs."`

#### Scenario: Worker cannot pick more than the location holds
*   **Given** `CO-000001` has 10 of `ITM-1001` ordered and 0 picked
*   **And** `A-01-02` has 5 of `ITM-1001`
*   **When** `jmiller` picks 8 of `ITM-1001` from `A-01-02` for `CO-000001`
*   **Then** no pick is recorded
*   **And** I see the message `"Not enough stock at this location."`

---

### US-13.4 — Record a short pick

#### Scenario: Worker marks a line short when stock runs out
*   **Given** `CO-000010` is `picking` by `jmiller` with 10 of `ITM-1002` ordered
*   **And** `ITM-1002` has only 6 available in `OKC1`, all at `A-02-01`
*   **When** `jmiller` picks 6 of `ITM-1002` from `A-02-01`
*   **And** marks the `ITM-1002` line short with reason `out_of_stock`
*   **Then** the line shows 6 picked and short reason `out_of_stock`
*   **And** an open stock-out for `ITM-1002` in `OKC1` exists

#### Scenario: Short line needs a reason
*   **Given** `CO-000010` has 6 of 10 `ITM-1002` picked
*   **When** `jmiller` marks the `ITM-1002` line short without a reason
*   **Then** the line is not marked short
*   **And** I see the message `"Choose a reason for the short pick."`

---

### US-13.5 — Finish picking an order

#### Scenario: Worker finishes a fully picked order
*   **Given** every line on `CO-000001` is fully picked
*   **When** `jmiller` finishes picking `CO-000001`
*   **Then** `CO-000001` has status `picked` and a pick completed time

#### Scenario: Worker finishes an order with a short line
*   **Given** `CO-000010` has one line fully picked and one line marked short
*   **When** `jmiller` finishes picking `CO-000010`
*   **Then** `CO-000010` has status `picked`

#### Scenario: Order with unfinished lines cannot be finished
*   **Given** `CO-000006` has a line with 5 of 45 remaining and not marked short
*   **When** `jmiller` finishes picking `CO-000006`
*   **Then** `CO-000006` stays `picking`
*   **And** I see the message `"Pick or mark short every line before finishing."`

#### Scenario: Order with nothing picked cannot be finished
*   **Given** `CO-000011` is `picking` and every line is marked short with 0 picked
*   **When** `jmiller` finishes picking `CO-000011`
*   **Then** `CO-000011` stays `picking`
*   **And** I see the message `"Nothing has been picked."`

---

### US-13.6 — Release an order back to the queue

#### Scenario: Manager releases an untouched picking order
*   **Given** `CO-000002` is `picking` by `jmiller` and nothing has been picked
*   **When** manager `mgarcia` releases `CO-000002`
*   **Then** `CO-000002` has status `received` and no picker

#### Scenario: Order with picks cannot be released
*   **Given** `CO-000006` is `picking` and 40 units have been picked
*   **When** manager `mgarcia` tries to release `CO-000006`
*   **Then** `CO-000006` stays `picking`
*   **And** I see the message `"Orders with picked items cannot be released."`
