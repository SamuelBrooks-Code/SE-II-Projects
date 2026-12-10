# Feature: Supplier Orders

**Feature ID:** 9  
**Branch pattern:** `feature/9-supplier-orders`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let the manager create, change, submit, cancel, and close orders to suppliers for the items a warehouse needs, so incoming stock is planned and later receipts can be checked against what was ordered.  
**Depends on:** [Feature 2 — Company and Warehouse Maintenance](feature-2-company-and-warehouse-maintenance.md), [Feature 3 — Item Maintenance](feature-3-item-maintenance.md), [Feature 5 — Supplier Maintenance](feature-5-supplier-maintenance.md)  
**Related:** Warehouse Manager interview — Manage data: Supplier Orders; Supplier: Create Orders to Suppliers

---

## User Stories

### US-9.1: Create a supplier order
**As a** manager  
**I want to** start an order to a supplier for a warehouse and add item lines with quantities  
**So that** I can plan what stock to buy

**Priority:** P1  
**Independent test:** Create a draft order to `SUP-100` for `OKC1` with 48 cases of `ITM-1001`; it is saved as `PO-000001` in status `draft`  
**Acceptance scenarios:** see ### US-9.1 under Gherkin AC

### US-9.2: Change or delete a draft order
**As a** manager  
**I want to** change the lines, quantities, or expected date of a draft order, or delete it  
**So that** I can fix the order before the supplier sees it

**Priority:** P1  
**Independent test:** Change a draft line from 48 to 60, then delete the draft; it no longer appears  
**Acceptance scenarios:** see ### US-9.2 under Gherkin AC

### US-9.3: Submit an order to the supplier
**As a** manager  
**I want to** submit a draft order and get a printable purchase order  
**So that** I can send the supplier exactly what we want and when we expect it

**Priority:** P1  
**Independent test:** Submit `PO-000001`; its status becomes `submitted`, its costs are locked, and the printable order shows company, supplier, ship-to warehouse, and lines  
**Acceptance scenarios:** see ### US-9.3 under Gherkin AC

### US-9.4: Cancel a submitted order
**As a** manager  
**I want to** cancel a submitted order that the supplier has not shipped  
**So that** receivers do not expect goods that are not coming

**Priority:** P2  
**Independent test:** Cancel a submitted order with nothing received; it shows status `cancelled` and cannot be received  
**Acceptance scenarios:** see ### US-9.4 under Gherkin AC

### US-9.5: Close a partially received order
**As a** manager  
**I want to** close an order when the supplier will not ship the rest  
**So that** the remaining quantity is no longer expected and the shortage counts against the supplier

**Priority:** P2  
**Independent test:** Close a `partially_received` order; status becomes `closed` and it no longer appears in the receiving list  
**Acceptance scenarios:** see ### US-9.5 under Gherkin AC

### US-9.6: Find supplier orders
**As a** manager  
**I want to** list supplier orders filtered by warehouse, supplier, and status  
**So that** I can follow up on orders that are still open

**Priority:** P2  
**Independent test:** Filter by supplier `SUP-100` and status `submitted` and see only matching orders  
**Acceptance scenarios:** see ### US-9.6 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Only managers MAY create, change, submit, cancel, close, or delete supplier orders.
- **FR-002**: A supplier order MUST have one active supplier, one active ship-to warehouse, and a status of `draft`, `submitted`, `partially_received`, `received`, `closed`, or `cancelled`. New orders MUST start as `draft`.
- **FR-003**: The system MUST assign each order a unique order number in the form `PO-` followed by six digits, in sequence (`PO-000001`, `PO-000002`, …).
- **FR-004**: An order line MUST have an item that the order's supplier sells (Feature 5) and a whole-number quantity ordered of 1 or more; otherwise the system MUST respond `"This supplier does not sell this item."` or `"Quantity must be at least 1."`
- **FR-005**: An item MUST appear on at most one line per order; adding it again MUST be rejected with `"Item is already on this order."`
- **FR-006**: Each line's unit cost MUST default to the supplier item's unit cost and MUST be greater than 0.
- **FR-007**: Lines, quantities, unit costs, supplier, warehouse, and expected date MAY be changed, and the order MAY be deleted, only while the order is `draft`; otherwise the system MUST respond `"Only draft orders can be changed."`
- **FR-008**: Submitting MUST require at least one line and an expected delivery date on or after today; the system MUST respond `"Add at least one line and an expected date before submitting."` when either is missing.
- **FR-009**: Submitting MUST set the status to `submitted`, set the order date to today, and lock each line's unit cost.
- **FR-010**: The system MUST provide a printable purchase order showing company name and address, supplier name and address, ship-to warehouse address, order number, order date, expected date, and each line's item number, supplier item number, description, quantity, unit cost, and line total, plus the order total.
- **FR-011**: A `submitted` order with nothing received MAY be cancelled; cancelling any other status MUST be rejected with `"Only submitted orders with nothing received can be cancelled."`
- **FR-012**: A `partially_received` order MAY be closed, which MUST set status `closed` and stop it from being received; orders in other statuses MUST NOT be closed.
- **FR-013**: Line total MUST equal quantity ordered × unit cost; order total MUST equal the sum of line totals, rounded to cents.
- **FR-014**: The order list MUST be sorted by order number descending and filterable by warehouse, supplier, status, and order date range.

---

## Key Entities

- **Supplier Order**: a purchase order from the company to one supplier for delivery to one warehouse; has a number, status, order date, expected date, and lines
- **Supplier Order Line**: one item on a supplier order with the quantity ordered and locked unit cost
- **Supplier** and **Supplier Item** (Feature 5), **Warehouse** (Feature 2), **Item** (Feature 3): referenced records

---

## Initial Data Model

### `supplier_orders` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `orderNumber` | STRING(12) | Required, unique; `PO-NNNNNN` |
| `supplierId` | INTEGER FK | Required; references `suppliers.id` |
| `warehouseId` | INTEGER FK | Required; references `warehouses.id` (ship-to) |
| `status` | ENUM | Required; `draft`, `submitted`, `partially_received`, `received`, `closed`, `cancelled`; default `draft` |
| `orderDate` | DATE | Null while draft; set to submit date |
| `expectedDate` | DATE | Required to submit; on or after `orderDate` |
| `createdByUserId` | INTEGER FK | Required; references `users.id` |
| `submittedAt` | DATETIME | Set on submit |
| `closedAt` | DATETIME | Set when closed or cancelled |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

### `supplier_order_lines` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `supplierOrderId` | INTEGER FK | Required; references `supplier_orders.id` |
| `itemId` | INTEGER FK | Required; references `items.id`; unique with `supplierOrderId`; must be sold by the order's supplier |
| `quantityOrdered` | INTEGER | Required; 1 or more |
| `unitCost` | DECIMAL(10,2) | Required; greater than 0; locked on submit |

### Associations
- A supplier has many supplier orders; a warehouse has many supplier orders.
- A supplier order has many lines; a line belongs to one order and one item.

---

## Gherkin AC

### US-9.1 — Create a supplier order

#### Scenario: Manager creates a draft supplier order
*   **Given** I am signed in as manager `mgarcia`
*   **And** supplier `SUP-100` sells `ITM-1001` at unit cost `21.50`
*   **When** I start an order to `SUP-100` for warehouse `OKC1` and add 48 of `ITM-1001`
*   **Then** order `PO-000001` is saved with status `draft`
*   **And** its line shows `ITM-1001`, quantity 48, unit cost `21.50`, and line total `1032.00`

#### Scenario: Item not sold by the supplier is rejected
*   **Given** supplier `SUP-100` does not sell `ITM-1002`
*   **When** I add `ITM-1002` to draft order `PO-000001`
*   **Then** the line is not saved
*   **And** I see the message `"This supplier does not sell this item."`

#### Scenario: Quantity must be at least one
*   **Given** draft order `PO-000001` exists
*   **When** I add `ITM-1001` with quantity `0`
*   **Then** the line is not saved
*   **And** I see the message `"Quantity must be at least 1."`

#### Scenario: Same item cannot be added twice
*   **Given** draft order `PO-000001` has a line for `ITM-1001`
*   **When** I add another line for `ITM-1001`
*   **Then** the line is not saved
*   **And** I see the message `"Item is already on this order."`

#### Scenario: Worker cannot create a supplier order
*   **Given** I am signed in as worker `rdiaz`
*   **When** I try to create a supplier order
*   **Then** the system responds `403`

---

### US-9.2 — Change or delete a draft order

#### Scenario: Manager changes a draft line quantity
*   **Given** draft order `PO-000001` has 48 of `ITM-1001`
*   **When** I change the quantity to 60 and click **Save**
*   **Then** the line shows quantity 60 and line total `1290.00`

#### Scenario: Manager deletes a draft order
*   **Given** draft order `PO-000002` exists
*   **When** I delete `PO-000002`
*   **Then** `PO-000002` and its lines no longer appear

#### Scenario: Submitted order cannot be changed
*   **Given** order `PO-000001` is `submitted`
*   **When** I try to change its `ITM-1001` quantity
*   **Then** the line is unchanged
*   **And** I see the message `"Only draft orders can be changed."`

---

### US-9.3 — Submit an order to the supplier

#### Scenario: Manager submits a draft order
*   **Given** draft order `PO-000001` has one line and expected date `2026-12-16`
*   **And** today is `2026-12-09`
*   **When** I click **Submit**
*   **Then** `PO-000001` has status `submitted` and order date `2026-12-09`
*   **And** the printable purchase order shows the company, supplier `SUP-100`, ship-to `OKC1`, the `ITM-1001` line, and order total

#### Scenario: Locked cost does not follow later supplier price changes
*   **Given** `PO-000001` was submitted with `ITM-1001` at `21.50`
*   **When** the manager changes `SUP-100`'s cost for `ITM-1001` to `23.00`
*   **Then** `PO-000001` still shows unit cost `21.50`

#### Scenario: Order without lines cannot be submitted
*   **Given** draft order `PO-000003` has no lines
*   **When** I click **Submit**
*   **Then** `PO-000003` stays `draft`
*   **And** I see the message `"Add at least one line and an expected date before submitting."`

---

### US-9.4 — Cancel a submitted order

#### Scenario: Manager cancels a submitted order with nothing received
*   **Given** order `PO-000004` is `submitted` and nothing has been received
*   **When** I cancel `PO-000004`
*   **Then** `PO-000004` has status `cancelled`
*   **And** `PO-000004` is not offered for receiving

#### Scenario: Partially received order cannot be cancelled
*   **Given** order `PO-000001` is `partially_received`
*   **When** I try to cancel `PO-000001`
*   **Then** `PO-000001` stays `partially_received`
*   **And** I see the message `"Only submitted orders with nothing received can be cancelled."`

---

### US-9.5 — Close a partially received order

#### Scenario: Manager closes a partially received order
*   **Given** order `PO-000001` is `partially_received` with 40 of 48 received
*   **When** I close `PO-000001`
*   **Then** `PO-000001` has status `closed`
*   **And** `PO-000001` is not offered for receiving

---

### US-9.6 — Find supplier orders

#### Scenario: Manager filters orders by supplier and status
*   **Given** `PO-000001` to `SUP-100` is `submitted`, `PO-000005` to `SUP-100` is `received`, and `PO-000006` to `SUP-200` is `submitted`
*   **When** I filter by supplier `SUP-100` and status `submitted`
*   **Then** I see only `PO-000001`
