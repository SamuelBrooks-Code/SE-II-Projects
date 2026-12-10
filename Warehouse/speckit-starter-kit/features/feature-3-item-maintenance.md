# Feature: Item Maintenance

**Feature ID:** 3  
**Branch pattern:** `feature/3-item-maintenance`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let the manager keep a catalog of the items the warehouse stocks — item number, description, unit of measure, weight, and reorder point — so every order and inventory record refers to a known item.  
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md)  
**Related:** Warehouse Manager interview — Manage data: Items

---

## User Stories

### US-3.1: Add an item
**As a** manager  
**I want to** add an item with an item number, description, unit of measure, unit weight, and reorder point  
**So that** it can be ordered from suppliers, stored, and sold to customers

**Priority:** P1  
**Independent test:** Add item `ITM-1001` and find it in the item list and by item number  
**Acceptance scenarios:** see ### US-3.1 under Gherkin AC

### US-3.2: Update an item
**As a** manager  
**I want to** correct an item's description, unit of measure, weight, or reorder point  
**So that** workers and reports see accurate item information

**Priority:** P1  
**Independent test:** Change the reorder point of `ITM-1001` and see the new value when the item is reopened  
**Acceptance scenarios:** see ### US-3.2 under Gherkin AC

### US-3.3: Delete or deactivate an item
**As a** manager  
**I want to** delete an item entered in error, or deactivate an item we no longer carry  
**So that** the catalog only offers items we actually handle

**Priority:** P1  
**Independent test:** Delete an unused item; deactivate an item with history and see it hidden from new orders  
**Acceptance scenarios:** see ### US-3.3 under Gherkin AC

### US-3.4: Find items
**As a** manager or warehouse worker  
**I want to** search the item catalog by item number or description  
**So that** I can quickly find the item I am handling

**Priority:** P2  
**Independent test:** Search `towel` and see `ITM-1001 Paper towels, 12-roll case` in the results  
**Acceptance scenarios:** see ### US-3.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Only managers MAY add, update, deactivate, or delete items; managers and workers MAY view and search items.
- **FR-002**: An item MUST have an item number, description, and unit of measure.
- **FR-003**: Item number MUST be trimmed, stored uppercase, at most 20 characters, and unique; a duplicate MUST be rejected with `"Item number already exists."`
- **FR-004**: Item number MUST NOT be changed after the item is saved.
- **FR-005**: Unit of measure MUST be one of `each`, `box`, `case`, or `pallet`.
- **FR-006**: Unit weight (pounds) MUST be optional; when present it MUST be greater than 0.
- **FR-007**: Reorder point MUST be a whole number of 0 or more; it MUST default to 0.
- **FR-008**: An item MUST NOT be deleted once it appears in inventory, a supplier's catalog, or any supplier or customer order; the system MUST respond `"Item is in use. Deactivate it instead."`
- **FR-009**: An item MUST NOT be deactivated while it has quantity on hand in any warehouse; the system MUST respond `"Item still has inventory on hand."`
- **FR-010**: Inactive items MUST NOT be offered on new supplier orders or customer orders, but MUST remain visible in history and reports.
- **FR-011**: Item search MUST match item number or description, case-insensitive, partial text; results MUST be sorted by item number.

---

## Key Entities

- **Item**: a product the warehouse stocks; identified by a unique item number; has a description, unit of measure, optional unit weight, reorder point, and an active flag. Items are stored in Inventory (Feature 8), supplied by Suppliers (Feature 5), and appear on supplier and customer order lines (Features 9 and 12)

---

## Initial Data Model

### `items` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `itemNumber` | STRING(20) | Required, unique; uppercase; cannot change after create |
| `description` | STRING(200) | Required; trimmed |
| `unitOfMeasure` | ENUM | Required; `each`, `box`, `case`, or `pallet` |
| `unitWeight` | DECIMAL(10,2) | Optional; pounds; greater than 0 when present |
| `reorderPoint` | INTEGER | Required; default 0; 0 or more |
| `isActive` | BOOLEAN | Required; default `true` |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

---

## Gherkin AC

### US-3.1 — Add an item

#### Scenario: Manager adds a new item
*   **Given** I am signed in as manager `mgarcia`
*   **When** I add item number `itm-1001`, description `Paper towels, 12-roll case`, unit `case`, weight `18.5`, and reorder point `20`
*   **Then** item `ITM-1001` is saved and active
*   **And** it appears in the item list

#### Scenario: Manager cannot add a duplicate item number
*   **Given** item `ITM-1001` exists
*   **When** I add another item with item number `ITM-1001`
*   **Then** the item is not saved
*   **And** I see the message `"Item number already exists."`

#### Scenario: Required item fields are missing
*   **Given** I am signed in as manager `mgarcia`
*   **When** I try to add an item without a description
*   **Then** the item is not saved
*   **And** I see the message `"Item number, description, and unit of measure are required."`

#### Scenario: Invalid weight or reorder point is rejected
*   **Given** I am signed in as manager `mgarcia`
*   **When** I add item `ITM-1009` with weight `0` or reorder point `-5`
*   **Then** the item is not saved
*   **And** I see the message `"Weight must be greater than 0 and reorder point cannot be negative."`

#### Scenario: Worker cannot add an item
*   **Given** I am signed in as worker `jmiller`
*   **When** I try to add item `ITM-1010`
*   **Then** the system responds `403`

---

### US-3.2 — Update an item

#### Scenario: Manager updates an item's reorder point
*   **Given** item `ITM-1001` has reorder point `20`
*   **When** I change its reorder point to `30` and click **Save**
*   **Then** reopening `ITM-1001` shows reorder point `30`

#### Scenario: Item number cannot be changed
*   **Given** item `ITM-1001` exists
*   **When** I try to change its item number to `ITM-2001`
*   **Then** the item number stays `ITM-1001`
*   **And** I see the message `"Item number cannot be changed."`

---

### US-3.3 — Delete or deactivate an item

#### Scenario: Manager deletes an unused item
*   **Given** item `ITM-1099` has no inventory, supplier catalog entries, or order lines
*   **When** I delete `ITM-1099`
*   **Then** `ITM-1099` no longer appears in the item list

#### Scenario: Manager cannot delete an item that is in use
*   **Given** item `ITM-1001` appears on supplier order `PO-000001`
*   **When** I try to delete `ITM-1001`
*   **Then** `ITM-1001` is not deleted
*   **And** I see the message `"Item is in use. Deactivate it instead."`

#### Scenario: Manager deactivates an item with no stock
*   **Given** item `ITM-1002` has order history and 0 quantity on hand
*   **When** I deactivate `ITM-1002`
*   **Then** `ITM-1002` is marked inactive
*   **And** `ITM-1002` is not offered when adding lines to a new customer order

#### Scenario: Manager cannot deactivate an item with stock on hand
*   **Given** item `ITM-1001` has 40 cases on hand in `OKC1`
*   **When** I try to deactivate `ITM-1001`
*   **Then** `ITM-1001` stays active
*   **And** I see the message `"Item still has inventory on hand."`

---

### US-3.4 — Find items

#### Scenario: Worker searches items by description
*   **Given** items `ITM-1001 Paper towels, 12-roll case` and `ITM-1002 Bottled water, 24-pack` exist
*   **And** I am signed in as worker `jmiller`
*   **When** I search for `towel`
*   **Then** I see `ITM-1001` in the results
*   **And** I do not see `ITM-1002`

#### Scenario: Search by partial item number
*   **Given** items `ITM-1001` and `ITM-1002` exist
*   **When** I search for `itm-100`
*   **Then** I see `ITM-1001` and `ITM-1002` sorted by item number
