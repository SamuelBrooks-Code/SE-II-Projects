# Feature: Supplier Maintenance

**Feature ID:** 5  
**Branch pattern:** `feature/5-supplier-maintenance`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let the manager keep a list of suppliers, their contact information, and which items each supplier sells to us at what cost, so supplier orders can be placed with the right vendor.  
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md), [Feature 3 — Item Maintenance](feature-3-item-maintenance.md)  
**Related:** Warehouse Manager interview — Manage data: Suppliers

---

## User Stories

### US-5.1: Add a supplier
**As a** manager  
**I want to** add a supplier with a supplier number, name, contact person, phone, email, and address  
**So that** I can place orders with that supplier

**Priority:** P1  
**Independent test:** Add supplier `SUP-100 Prairie Paper Products` and see it in the supplier list  
**Acceptance scenarios:** see ### US-5.1 under Gherkin AC

### US-5.2: Update a supplier
**As a** manager  
**I want to** update a supplier's contact information and address  
**So that** orders and calls reach the right person

**Priority:** P1  
**Independent test:** Change the contact person for `SUP-100` and see the new name when it is reopened  
**Acceptance scenarios:** see ### US-5.2 under Gherkin AC

### US-5.3: Delete or deactivate a supplier
**As a** manager  
**I want to** delete a supplier entered in error, or deactivate a supplier we no longer buy from  
**So that** only current suppliers are offered for new orders

**Priority:** P2  
**Independent test:** Delete an unused supplier; deactivate a supplier with order history and see it hidden on new orders  
**Acceptance scenarios:** see ### US-5.3 under Gherkin AC

### US-5.4: Maintain the items a supplier sells
**As a** manager  
**I want to** record which items a supplier sells us, with the supplier's own item number and our unit cost  
**So that** supplier orders only include items that supplier carries, at the right cost

**Priority:** P1  
**Independent test:** Add `ITM-1001` to `SUP-100` at cost `21.50`; it appears in `SUP-100`'s item list  
**Acceptance scenarios:** see ### US-5.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Only managers MAY add, update, deactivate, or delete suppliers and supplier items.
- **FR-002**: A supplier MUST have a supplier number, name, and phone; contact name, email, and address MUST be optional. Email MUST be valid when present.
- **FR-003**: Supplier number MUST be trimmed, stored uppercase, and unique; a duplicate MUST be rejected with `"Supplier number already exists."`
- **FR-004**: Supplier number MUST NOT be changed after the supplier is saved.
- **FR-005**: A supplier item MUST link one supplier to one active item (Feature 3) and MUST include a unit cost greater than 0; the supplier's item number MUST be optional.
- **FR-006**: The same item MUST NOT be listed twice for the same supplier; a duplicate MUST be rejected with `"This supplier already sells this item."`
- **FR-007**: The same item MAY be sold by more than one supplier.
- **FR-008**: Changing a supplier item's unit cost MUST NOT change the cost on supplier orders that were already submitted (Feature 9).
- **FR-009**: A supplier MUST NOT be deleted once it has any supplier order; the system MUST respond `"Supplier has orders. Deactivate it instead."` Deleting an unused supplier MUST also delete its supplier items.
- **FR-010**: A supplier MUST NOT be deactivated while it has supplier orders in status `submitted` or `partially_received`; the system MUST respond `"Supplier has open orders."`
- **FR-011**: Inactive suppliers MUST NOT be offered on new supplier orders, but MUST remain in history and reports.
- **FR-012**: The supplier list MUST be sorted by name and searchable by supplier number or name.

---

## Key Entities

- **Supplier**: a vendor the company buys items from; has a unique supplier number, name, contact details, address, and an active flag
- **Supplier Item**: an item a particular supplier sells to us, with that supplier's item number and our unit cost
- **Item** (Feature 3): the warehouse catalog item being supplied

---

## Initial Data Model

### `suppliers` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `supplierNumber` | STRING(20) | Required, unique; uppercase; cannot change after create |
| `name` | STRING(100) | Required |
| `contactName` | STRING(100) | Optional |
| `phone` | STRING(20) | Required; 7+ digits |
| `email` | STRING(254) | Optional; valid email when present |
| `street` | STRING(100) | Optional |
| `city` | STRING(50) | Optional |
| `state` | STRING(2) | Optional |
| `zip` | STRING(10) | Optional |
| `isActive` | BOOLEAN | Required; default `true` |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

### `supplier_items` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `supplierId` | INTEGER FK | Required; references `suppliers.id` |
| `itemId` | INTEGER FK | Required; references `items.id`; unique with `supplierId` |
| `supplierItemNumber` | STRING(30) | Optional |
| `unitCost` | DECIMAL(10,2) | Required; greater than 0 |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

### Associations
- A supplier has many supplier items; a supplier item belongs to one supplier and one item.
- An item has many supplier items (it may be sold by several suppliers).

---

## Gherkin AC

### US-5.1 — Add a supplier

#### Scenario: Manager adds a supplier
*   **Given** I am signed in as manager `mgarcia`
*   **When** I add supplier number `sup-100`, name `Prairie Paper Products`, contact `Dana Price`, phone `4055550300`, and email `orders@prairiepaper.example`
*   **Then** supplier `SUP-100` is saved and active
*   **And** it appears in the supplier list

#### Scenario: Manager cannot add a duplicate supplier number
*   **Given** supplier `SUP-100` exists
*   **When** I add another supplier with number `SUP-100`
*   **Then** the supplier is not saved
*   **And** I see the message `"Supplier number already exists."`

#### Scenario: Required supplier fields are missing
*   **Given** I am signed in as manager `mgarcia`
*   **When** I try to add a supplier without a name or phone
*   **Then** the supplier is not saved
*   **And** I see the message `"Supplier number, name, and phone are required."`

#### Scenario: Invalid supplier email is rejected
*   **Given** I am signed in as manager `mgarcia`
*   **When** I add a supplier with email `orders-at-prairie`
*   **Then** the supplier is not saved
*   **And** I see the message `"Enter a valid email address."`

---

### US-5.2 — Update a supplier

#### Scenario: Manager updates a supplier's contact
*   **Given** supplier `SUP-100` has contact `Dana Price`
*   **When** I change the contact to `Luis Romero` and click **Save**
*   **Then** reopening `SUP-100` shows contact `Luis Romero`

#### Scenario: Supplier number cannot be changed
*   **Given** supplier `SUP-100` exists
*   **When** I try to change its supplier number to `SUP-900`
*   **Then** the supplier number stays `SUP-100`
*   **And** I see the message `"Supplier number cannot be changed."`

---

### US-5.3 — Delete or deactivate a supplier

#### Scenario: Manager deletes an unused supplier
*   **Given** supplier `SUP-999` has no supplier orders
*   **When** I delete `SUP-999`
*   **Then** `SUP-999` and its supplier items no longer appear

#### Scenario: Manager cannot delete a supplier with orders
*   **Given** supplier `SUP-100` has supplier order `PO-000001`
*   **When** I try to delete `SUP-100`
*   **Then** `SUP-100` is not deleted
*   **And** I see the message `"Supplier has orders. Deactivate it instead."`

#### Scenario: Manager cannot deactivate a supplier with open orders
*   **Given** supplier `SUP-100` has order `PO-000001` in status `submitted`
*   **When** I try to deactivate `SUP-100`
*   **Then** `SUP-100` stays active
*   **And** I see the message `"Supplier has open orders."`

#### Scenario: Inactive supplier is hidden on new orders
*   **Given** supplier `SUP-200` is inactive
*   **When** I start a new supplier order
*   **Then** `SUP-200` is not in the supplier choices

---

### US-5.4 — Maintain the items a supplier sells

#### Scenario: Manager adds an item to a supplier
*   **Given** supplier `SUP-100` and active item `ITM-1001` exist
*   **When** I add `ITM-1001` to `SUP-100` with supplier item number `PP-12R` and unit cost `21.50`
*   **Then** `SUP-100`'s item list shows `ITM-1001`, `PP-12R`, and `21.50`

#### Scenario: Manager cannot list the same item twice for a supplier
*   **Given** `SUP-100` already sells `ITM-1001`
*   **When** I add `ITM-1001` to `SUP-100` again
*   **Then** the supplier item is not saved
*   **And** I see the message `"This supplier already sells this item."`

#### Scenario: Unit cost must be greater than zero
*   **Given** supplier `SUP-100` exists
*   **When** I add `ITM-1003` to `SUP-100` with unit cost `0`
*   **Then** the supplier item is not saved
*   **And** I see the message `"Unit cost must be greater than 0."`

#### Scenario: Two suppliers can sell the same item
*   **Given** `SUP-100` sells `ITM-1001`
*   **When** I add `ITM-1001` to supplier `SUP-300` with unit cost `22.75`
*   **Then** both `SUP-100` and `SUP-300` list `ITM-1001`
