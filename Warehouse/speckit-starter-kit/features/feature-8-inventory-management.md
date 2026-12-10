# Feature: Inventory Management

**Feature ID:** 8  
**Branch pattern:** `feature/8-inventory-management`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Keep an accurate count of how many of each item are at each location in each warehouse, record every change to that count, and notice when an item runs out of stock.  
**Depends on:** [Feature 2 — Company and Warehouse Maintenance](feature-2-company-and-warehouse-maintenance.md), [Feature 3 — Item Maintenance](feature-3-item-maintenance.md), [Feature 4 — Worker Maintenance](feature-4-worker-maintenance.md)  
**Related:** Warehouse Manager interview — Manage data: Inventory (how many items are where in the warehouse); Reporting: What items have been out of stock

---

## User Stories

### US-8.1: See where items are and how many
**As a** manager or warehouse worker  
**I want to** look up an item and see the quantity on hand at each location in a warehouse  
**So that** I know where to find it and how much we have

**Priority:** P1  
**Independent test:** Look up `ITM-1001` in `OKC1` and see `A-01-01: 40`, `A-01-02: 10`, total available `50`  
**Acceptance scenarios:** see ### US-8.1 under Gherkin AC

### US-8.2: Adjust inventory after a count
**As a** manager  
**I want to** correct the quantity at a location with a reason (count correction, damaged, lost, or found)  
**So that** the system matches what is physically on the shelf

**Priority:** P1  
**Independent test:** Adjust `ITM-1001` at `A-01-01` from 40 to 38 with reason `damaged`; on-hand shows 38 and the history shows −2  
**Acceptance scenarios:** see ### US-8.2 under Gherkin AC

### US-8.3: Move stock between storage locations
**As a** warehouse worker  
**I want to** move a quantity of an item from one storage location to another in my warehouse  
**So that** stock can be reorganized without losing track of it

**Priority:** P2  
**Independent test:** Move 10 of `ITM-1001` from `A-01-01` to `B-02-01`; the two locations change by −10 and +10 and the total stays the same  
**Acceptance scenarios:** see ### US-8.3 under Gherkin AC

### US-8.4: Record stock-outs automatically
**As the** application  
**I want to** record when an item's available quantity in a warehouse drops to zero and when it is restocked  
**So that** the manager can report on what items have been out of stock and for how long

**Priority:** P1  
**Independent test:** Reduce `ITM-1002` in `OKC1` to 0 and see an open stock-out; put stock back and see the stock-out closed  
**Acceptance scenarios:** see ### US-8.4 under Gherkin AC

### US-8.5: See items at or below the reorder point
**As a** manager  
**I want to** list the items whose available quantity in a warehouse is at or below their reorder point  
**So that** I know what to order from suppliers before it runs out

**Priority:** P2  
**Independent test:** With `ITM-1001` reorder point 20 and 15 available, the low-stock list for `OKC1` includes `ITM-1001`  
**Acceptance scenarios:** see ### US-8.5 under Gherkin AC

### US-8.6: View an item's inventory history
**As a** manager  
**I want to** see every change to an item's quantity, with who made it, when, and why  
**So that** I can explain differences between the system and the shelf

**Priority:** P3  
**Independent test:** Open the history for `ITM-1001` and see receipt, put-away, pick, and adjustment entries newest first  
**Acceptance scenarios:** see ### US-8.6 under Gherkin AC

---

## Functional Requirements

- **FR-001**: The system MUST keep one inventory record per item per location holding the whole-number quantity on hand.
- **FR-002**: Quantity on hand MUST NOT go below 0; any change that would make it negative MUST be rejected with `"Not enough stock at this location."`
- **FR-003**: Every change to quantity on hand MUST write an inventory transaction with the item, location, signed quantity change, type, user, and timestamp, in the same database transaction as the change.
- **FR-004**: Transaction type MUST be one of `receipt`, `put_away`, `move`, `adjustment`, `pick`, or `ship`. A move between two locations MUST write two transactions (one negative, one positive).
- **FR-005**: **Available quantity** for an item in a warehouse MUST be the sum of quantity on hand in that warehouse's active `storage` locations; quantities at `RECEIVING` and `SHIPPING` MUST NOT count as available.
- **FR-006**: Inventory MUST only be changed through the operations in Features 8, 10, 11, 13, and 14 — never edited directly.
- **FR-007**: Only managers MAY adjust inventory. An adjustment MUST have a non-zero quantity change and a reason of `count_correction`, `damaged`, `lost`, or `found`.
- **FR-008**: Managers and workers MAY move stock between two different active `storage` locations in the same warehouse; workers MAY only move stock in their home warehouse.
- **FR-009**: When an item's available quantity in a warehouse changes from more than 0 to 0, the system MUST open a stock-out for that item and warehouse with the current time as its start.
- **FR-010**: When an item's available quantity in a warehouse changes from 0 to more than 0, the system MUST close the open stock-out for that item and warehouse with the current time as its end.
- **FR-011**: An item and warehouse MUST have at most one open stock-out at a time.
- **FR-012**: A customer order line that cannot be fully picked because the item has no available quantity (Feature 13) MUST open a stock-out if one is not already open.
- **FR-013**: The low-stock list MUST include each active item whose available quantity in the selected warehouse is at or below its reorder point, sorted by item number.
- **FR-014**: Workers MAY view inventory only for their home warehouse; managers MAY view all warehouses.
- **FR-015**: Inventory history MUST list transactions for an item newest first and MUST be filterable by warehouse and date range.

---

## Key Entities

- **Inventory Record**: the quantity of one item at one location
- **Inventory Transaction**: a permanent log entry for every change to an inventory record — what changed, by how much, why, by whom, and when; may point to the receipt, order, or shipment that caused it
- **Stock-Out**: a period during which an item had no available quantity in a warehouse; open until restocked
- **Item** (Feature 3), **Location** and **Warehouse** (Feature 2), **User** (Feature 1): referenced records

---

## Initial Data Model

### `inventory` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `itemId` | INTEGER FK | Required; references `items.id` |
| `locationId` | INTEGER FK | Required; references `locations.id`; unique with `itemId` |
| `quantityOnHand` | INTEGER | Required; 0 or more; default 0 |
| `updatedAt` | DATETIME | Set on every change |

### `inventory_transactions` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `itemId` | INTEGER FK | Required; references `items.id` |
| `locationId` | INTEGER FK | Required; references `locations.id` |
| `quantityChange` | INTEGER | Required; non-zero; negative for removals |
| `type` | ENUM | Required; `receipt`, `put_away`, `move`, `adjustment`, `pick`, or `ship` |
| `reason` | ENUM | Required for `adjustment`: `count_correction`, `damaged`, `lost`, `found`; otherwise null |
| `note` | STRING(255) | Optional |
| `sourceType` | STRING(30) | Optional; `supplier_receipt`, `customer_order`, or `shipment` |
| `sourceId` | INTEGER | Optional; id of the source record |
| `userId` | INTEGER FK | Required; references `users.id` |
| `createdAt` | DATETIME | Required; set on create; never updated |

### `stock_outs` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `itemId` | INTEGER FK | Required; references `items.id` |
| `warehouseId` | INTEGER FK | Required; references `warehouses.id` |
| `startedAt` | DATETIME | Required |
| `endedAt` | DATETIME | Null while open; after `startedAt` when set |

### Associations
- An item has many inventory records, transactions, and stock-outs.
- A location has many inventory records and transactions.
- A warehouse has many stock-outs.
- A user has many inventory transactions.

---

## Gherkin AC

### US-8.1 — See where items are and how many

#### Scenario: Worker looks up an item's locations
*   **Given** I am signed in as worker `jmiller` at `OKC1`
*   **And** `ITM-1001` has 40 at `A-01-01`, 10 at `A-01-02`, and 12 at `RECEIVING` in `OKC1`
*   **When** I look up `ITM-1001`
*   **Then** I see `A-01-01: 40`, `A-01-02: 10`, and `RECEIVING: 12`
*   **And** I see total available `50`

#### Scenario: Worker cannot view another warehouse's inventory
*   **Given** I am signed in as worker `jmiller` at `OKC1`
*   **When** I request inventory for warehouse `TUL1`
*   **Then** the system responds `403`

---

### US-8.2 — Adjust inventory after a count

#### Scenario: Manager adjusts inventory for damaged goods
*   **Given** `ITM-1001` has 40 at `A-01-01` in `OKC1`
*   **And** I am signed in as manager `mgarcia`
*   **When** I adjust `ITM-1001` at `A-01-01` by `-2` with reason `damaged`
*   **Then** `A-01-01` shows 38 of `ITM-1001`
*   **And** an `adjustment` transaction of `-2` with reason `damaged` by `mgarcia` is recorded

#### Scenario: Adjustment requires a reason
*   **Given** I am signed in as manager `mgarcia`
*   **When** I adjust `ITM-1001` at `A-01-01` by `-2` without a reason
*   **Then** the quantity is unchanged
*   **And** I see the message `"Choose a reason for the adjustment."`

#### Scenario: Adjustment cannot make stock negative
*   **Given** `ITM-1001` has 38 at `A-01-01`
*   **When** I adjust `ITM-1001` at `A-01-01` by `-50` with reason `lost`
*   **Then** the quantity stays 38
*   **And** I see the message `"Not enough stock at this location."`

#### Scenario: Worker cannot adjust inventory
*   **Given** I am signed in as worker `jmiller`
*   **When** I try to adjust `ITM-1001` at `A-01-01`
*   **Then** the system responds `403`

---

### US-8.3 — Move stock between storage locations

#### Scenario: Worker moves stock between storage locations
*   **Given** I am signed in as worker `lchen` at `OKC1`
*   **And** `ITM-1001` has 38 at `A-01-01` and 0 at `B-02-01`
*   **When** I move 10 of `ITM-1001` from `A-01-01` to `B-02-01`
*   **Then** `A-01-01` shows 28 and `B-02-01` shows 10
*   **And** two `move` transactions of `-10` and `+10` are recorded
*   **And** total available for `ITM-1001` is unchanged

#### Scenario: Worker cannot move more than is at the location
*   **Given** `ITM-1001` has 28 at `A-01-01`
*   **When** I move 30 of `ITM-1001` from `A-01-01` to `B-02-01`
*   **Then** neither location changes
*   **And** I see the message `"Not enough stock at this location."`

#### Scenario: Stock cannot be moved to a dock location
*   **Given** `ITM-1001` has 28 at `A-01-01`
*   **When** I move 5 of `ITM-1001` from `A-01-01` to `SHIPPING`
*   **Then** neither location changes
*   **And** I see the message `"Stock can only be moved between storage locations."`

---

### US-8.4 — Record stock-outs automatically

#### Scenario: Stock-out opens when available quantity reaches zero
*   **Given** `ITM-1002` has 5 available in `OKC1` and no open stock-out
*   **When** a manager adjusts `ITM-1002` by `-5` with reason `lost`
*   **Then** an open stock-out for `ITM-1002` in `OKC1` is recorded with the current time as its start

#### Scenario: Stock-out closes when stock is put away
*   **Given** `ITM-1002` has an open stock-out in `OKC1`
*   **When** 24 of `ITM-1002` are put away to `A-02-01` in `OKC1`
*   **Then** the stock-out is closed with the current time as its end

#### Scenario: Stock at the receiving dock does not end a stock-out
*   **Given** `ITM-1002` has an open stock-out in `OKC1`
*   **When** 24 of `ITM-1002` are received into `RECEIVING` in `OKC1`
*   **Then** the stock-out stays open

#### Scenario: Only one open stock-out per item and warehouse
*   **Given** `ITM-1002` has an open stock-out in `OKC1`
*   **When** a picker short-picks `ITM-1002` in `OKC1` because none is available
*   **Then** no second stock-out is opened for `ITM-1002` in `OKC1`

---

### US-8.5 — See items at or below the reorder point

#### Scenario: Manager sees low-stock items
*   **Given** `ITM-1001` has reorder point 20 and 15 available in `OKC1`
*   **And** `ITM-1003` has reorder point 10 and 50 available in `OKC1`
*   **When** I open the low-stock list for `OKC1`
*   **Then** I see `ITM-1001` with available 15 and reorder point 20
*   **And** I do not see `ITM-1003`

---

### US-8.6 — View an item's inventory history

#### Scenario: Manager views an item's history newest first
*   **Given** `ITM-1001` in `OKC1` had a `receipt` of `+48`, a `put_away`, a `pick` of `-8`, and an `adjustment` of `-2`
*   **When** I open the inventory history for `ITM-1001` in `OKC1`
*   **Then** I see the four entries newest first
*   **And** each entry shows the location, quantity change, type, reason (if any), user, and time
