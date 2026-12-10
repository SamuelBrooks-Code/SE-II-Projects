# Feature: Put Away

**Feature ID:** 11  
**Branch pattern:** `feature/11-put-away`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let warehouse workers move received supplier stock from the receiving dock into storage locations, so it becomes available to pick for customer orders and the system knows exactly where it went.  
**Depends on:** [Feature 8 — Inventory Management](feature-8-inventory-management.md), [Feature 10 — Supplier Order Receiving](feature-10-supplier-order-receiving.md)  
**Related:** Warehouse Manager interview — Supplier: Put Away Orders from Suppliers

---

## User Stories

### US-11.1: See stock waiting to be put away
**As a** warehouse worker  
**I want to** see every item sitting at my warehouse's receiving dock and how many  
**So that** I know what needs to be put on the shelves

**Priority:** P1  
**Independent test:** After receiving 48 of `ITM-1001` at `OKC1`, the put-away list shows `ITM-1001: 48`  
**Acceptance scenarios:** see ### US-11.1 under Gherkin AC

### US-11.2: Put stock away to a storage location
**As a** warehouse worker  
**I want to** move a quantity of a received item from the receiving dock to a storage location  
**So that** the stock is on the shelf, recorded in the right place, and available for picking

**Priority:** P1  
**Independent test:** Put away 48 of `ITM-1001` to `A-01-01`; `RECEIVING` drops by 48, `A-01-01` rises by 48, and available quantity rises by 48  
**Acceptance scenarios:** see ### US-11.2 under Gherkin AC

### US-11.3: Split stock across several locations
**As a** warehouse worker  
**I want to** put part of a received quantity in one location and the rest in another  
**So that** I can use the space that is actually free on the shelves

**Priority:** P2  
**Independent test:** Put away 30 of 48 to `A-01-01` and 18 to `A-01-02`; the put-away list no longer shows the item  
**Acceptance scenarios:** see ### US-11.3 under Gherkin AC

### US-11.4: Get a suggested location
**As a** warehouse worker  
**I want** the system to suggest storage locations that already hold the item  
**So that** the same item stays together and is easier to pick

**Priority:** P2  
**Independent test:** With `ITM-1001` already at `A-01-01`, putting away `ITM-1001` suggests `A-01-01` first  
**Acceptance scenarios:** see ### US-11.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Managers and active workers MAY put away stock; a worker MAY only put away stock in their home warehouse. Job role MUST NOT restrict put-away.
- **FR-002**: The put-away list MUST show each item with quantity greater than 0 at the warehouse's `RECEIVING` location, with item number, description, and quantity, sorted by item number.
- **FR-003**: A put-away MUST move a whole-number quantity of 1 or more of one item from the warehouse's `RECEIVING` location to one destination location.
- **FR-004**: The quantity MUST NOT exceed the item's quantity at `RECEIVING`; otherwise the system MUST respond `"Not enough stock at the receiving dock."`
- **FR-005**: The destination MUST be an active `storage` location in the same warehouse; otherwise the system MUST respond `"Choose an active storage location in this warehouse."`
- **FR-006**: A put-away MUST write two `put_away` inventory transactions — a negative one at `RECEIVING` and a positive one at the destination — with the acting user, and MUST update both inventory records together or not at all.
- **FR-007**: A put-away that makes the item's available quantity go from 0 to more than 0 MUST close the open stock-out for that item and warehouse (Feature 8 FR-010).
- **FR-008**: Suggested locations MUST be the active storage locations in the warehouse that already hold the item, ordered by quantity on hand (largest first), then by location code. When none hold it, no location MUST be suggested.
- **FR-009**: The worker MAY choose any valid destination, not only a suggested one.

---

## Key Entities

- **Put-Away**: moving received stock from the receiving dock to a storage location; recorded as a pair of inventory transactions of type `put_away`
- **Inventory Record**, **Inventory Transaction**, and **Stock-Out** (Feature 8): updated by each put-away
- **Location** (Feature 2): the `RECEIVING` source and `storage` destination

---

## Initial Data Model

No new tables. Put-away reads and writes Feature 8 tables:

| Table | Use |
|-------|-----|
| `inventory` | Decrease at the warehouse's `RECEIVING` location; increase at the destination `storage` location |
| `inventory_transactions` | Two rows per put-away with `type` = `put_away`; `userId` = the worker or manager |
| `stock_outs` | Close the open stock-out when available quantity rises above 0 |

---

## Gherkin AC

### US-11.1 — See stock waiting to be put away

#### Scenario: Worker sees items at the receiving dock
*   **Given** I am signed in as worker `lchen` at `OKC1`
*   **And** `RECEIVING` in `OKC1` has 48 of `ITM-1001` and 0 of `ITM-1002`
*   **When** I open the put-away list
*   **Then** I see `ITM-1001 Paper towels, 12-roll case: 48`
*   **And** I do not see `ITM-1002`

#### Scenario: Worker sees only their own warehouse
*   **Given** I am signed in as worker `lchen` at `OKC1`
*   **And** `RECEIVING` in `TUL1` has 20 of `ITM-1003`
*   **When** I open the put-away list
*   **Then** I do not see `ITM-1003`

---

### US-11.2 — Put stock away to a storage location

#### Scenario: Worker puts away received stock
*   **Given** `RECEIVING` in `OKC1` has 48 of `ITM-1001` and `A-01-01` has 0
*   **When** worker `lchen` puts away 48 of `ITM-1001` to `A-01-01`
*   **Then** `RECEIVING` has 0 and `A-01-01` has 48 of `ITM-1001`
*   **And** two `put_away` transactions of `-48` and `+48` by `lchen` are recorded
*   **And** available quantity of `ITM-1001` in `OKC1` rises by 48

#### Scenario: Put-away closes a stock-out
*   **Given** `ITM-1002` has an open stock-out in `OKC1`
*   **And** `RECEIVING` in `OKC1` has 24 of `ITM-1002`
*   **When** worker `lchen` puts away 24 of `ITM-1002` to `A-02-01`
*   **Then** the `ITM-1002` stock-out in `OKC1` is closed

#### Scenario: Worker cannot put away more than was received
*   **Given** `RECEIVING` in `OKC1` has 48 of `ITM-1001`
*   **When** worker `lchen` puts away 50 of `ITM-1001` to `A-01-01`
*   **Then** inventory is unchanged
*   **And** I see the message `"Not enough stock at the receiving dock."`

#### Scenario: Worker cannot put away to the shipping dock
*   **Given** `RECEIVING` in `OKC1` has 48 of `ITM-1001`
*   **When** worker `lchen` puts away 10 of `ITM-1001` to `SHIPPING`
*   **Then** inventory is unchanged
*   **And** I see the message `"Choose an active storage location in this warehouse."`

#### Scenario: Worker cannot put away to another warehouse's location
*   **Given** `RECEIVING` in `OKC1` has 48 of `ITM-1001`
*   **When** worker `lchen` puts away 10 of `ITM-1001` to `A-01-01` in `TUL1`
*   **Then** inventory is unchanged
*   **And** I see the message `"Choose an active storage location in this warehouse."`

---

### US-11.3 — Split stock across several locations

#### Scenario: Worker splits a put-away across two locations
*   **Given** `RECEIVING` in `OKC1` has 48 of `ITM-1001`
*   **When** worker `lchen` puts away 30 of `ITM-1001` to `A-01-01`
*   **And** puts away 18 of `ITM-1001` to `A-01-02`
*   **Then** `A-01-01` gains 30 and `A-01-02` gains 18
*   **And** the put-away list no longer shows `ITM-1001`

---

### US-11.4 — Get a suggested location

#### Scenario: Locations already holding the item are suggested first
*   **Given** `ITM-1001` has 10 at `A-01-02` and 40 at `A-01-01` in `OKC1`
*   **And** `RECEIVING` in `OKC1` has 12 of `ITM-1001`
*   **When** worker `lchen` starts a put-away of `ITM-1001`
*   **Then** the suggested locations are `A-01-01` then `A-01-02`

#### Scenario: No suggestion for an item not yet stored
*   **Given** `ITM-1003` is not stored in any storage location in `OKC1`
*   **And** `RECEIVING` in `OKC1` has 20 of `ITM-1003`
*   **When** worker `lchen` starts a put-away of `ITM-1003`
*   **Then** no location is suggested
*   **And** I can choose any active storage location
