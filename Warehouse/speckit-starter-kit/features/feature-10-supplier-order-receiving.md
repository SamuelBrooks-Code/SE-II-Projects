# Feature: Supplier Order Receiving

**Feature ID:** 10  
**Branch pattern:** `feature/10-supplier-order-receiving`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let warehouse workers check in deliveries from suppliers against the supplier order — counting good and damaged units — so received stock enters inventory at the receiving dock and shortages, damage, and late deliveries are on record.  
**Depends on:** [Feature 8 — Inventory Management](feature-8-inventory-management.md), [Feature 9 — Supplier Orders](feature-9-supplier-orders.md)  
**Related:** Warehouse Manager interview — Supplier: Receive Orders from Suppliers; Reporting: What suppliers don't ship what we order

---

## User Stories

### US-10.1: See deliveries expected at my warehouse
**As a** warehouse worker  
**I want to** see the open supplier orders for my warehouse, soonest expected date first  
**So that** I know which delivery a truck is bringing and what should be on it

**Priority:** P1  
**Independent test:** As a worker at `OKC1`, see `PO-000001` (expected `2026-12-16`) and not orders for `TUL1`  
**Acceptance scenarios:** see ### US-10.1 under Gherkin AC

### US-10.2: Receive a supplier delivery
**As a** warehouse worker  
**I want to** record how many good units of each line arrived  
**So that** the stock is added to inventory at the receiving dock and the order shows what is still due

**Priority:** P1  
**Independent test:** Receive 48 of 48 `ITM-1001` on `PO-000001`; `RECEIVING` in `OKC1` gains 48 and the order becomes `received`  
**Acceptance scenarios:** see ### US-10.2 under Gherkin AC

### US-10.3: Receive a partial delivery
**As a** warehouse worker  
**I want to** receive less than was ordered and receive the rest later  
**So that** a short shipment does not block us from using what arrived

**Priority:** P1  
**Independent test:** Receive 40 of 48; the order becomes `partially_received` with 8 still due; a second receipt of 8 makes it `received`  
**Acceptance scenarios:** see ### US-10.3 under Gherkin AC

### US-10.4: Record damaged units
**As a** warehouse worker  
**I want to** record units that arrived damaged with a note  
**So that** damaged goods are refused, are not added to inventory, and count against the supplier

**Priority:** P1  
**Independent test:** Receive 44 good and 4 damaged of `ITM-1001`; inventory gains 44, the line shows 4 damaged, and 4 are still due  
**Acceptance scenarios:** see ### US-10.4 under Gherkin AC

### US-10.5: Review the receipts for an order
**As a** manager  
**I want to** see every receipt for a supplier order with who received it, when, and the good and damaged counts  
**So that** I can settle questions with the supplier

**Priority:** P3  
**Independent test:** Open `PO-000001` and see two receipts with their dates, receivers, and counts  
**Acceptance scenarios:** see ### US-10.5 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Managers and active workers MAY receive supplier orders; a worker MAY only receive orders whose ship-to warehouse is the worker's home warehouse. Job role MUST NOT restrict receiving.
- **FR-002**: Only orders with status `submitted` or `partially_received` MAY be received; other statuses MUST be rejected with `"This order is not open for receiving."`
- **FR-003**: A receipt MUST record the order, the receiving user, the date and time received, and, for each line received, the good quantity and damaged quantity (whole numbers, 0 or more). An optional note MAY be recorded per receipt and per damaged line.
- **FR-004**: A receipt MUST include at least one line with a good or damaged quantity greater than 0; otherwise the system MUST respond `"Enter a quantity for at least one line."`
- **FR-005**: **Quantity still due** for a line MUST equal quantity ordered − total good quantity received on all receipts. Damaged units MUST NOT reduce quantity still due.
- **FR-006**: A good quantity MUST NOT exceed the line's quantity still due; otherwise the system MUST respond `"Received quantity is more than is still due."` and nothing on the receipt MUST be saved.
- **FR-007**: Good units MUST be added to the warehouse's `RECEIVING` location and MUST write a `receipt` inventory transaction with source `supplier_receipt` (Feature 8).
- **FR-008**: Damaged units MUST NOT be added to inventory.
- **FR-009**: After a receipt, the order status MUST be `received` when every line has 0 still due, otherwise `partially_received`.
- **FR-010**: The receipt, the order line totals, the inventory change, and the status change MUST be saved together or not at all.
- **FR-011**: A receipt MUST be recorded as **late** when its received date is after the order's expected date.
- **FR-012**: Receipts MUST NOT be edited or deleted once saved; mistakes MUST be corrected with an inventory adjustment (Feature 8).
- **FR-013**: The expected-deliveries list MUST show order number, supplier, expected date, and the number of lines still due, sorted by expected date, then order number.

---

## Key Entities

- **Supplier Receipt**: one check-in of goods against a supplier order — who received it, when, and whether it was late
- **Supplier Receipt Line**: the good and damaged quantity received for one order line on one receipt
- **Supplier Order** and **Supplier Order Line** (Feature 9): the order being received; lines now track total good and damaged units received
- **Inventory Record** and **Inventory Transaction** (Feature 8): good units added at `RECEIVING`

---

## Initial Data Model

### `supplier_receipts` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `supplierOrderId` | INTEGER FK | Required; references `supplier_orders.id` |
| `receivedByUserId` | INTEGER FK | Required; references `users.id` |
| `receivedAt` | DATETIME | Required; set on save |
| `isLate` | BOOLEAN | Required; true when the received date is after the order's `expectedDate` |
| `note` | STRING(500) | Optional |

### `supplier_receipt_lines` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `supplierReceiptId` | INTEGER FK | Required; references `supplier_receipts.id` |
| `supplierOrderLineId` | INTEGER FK | Required; references `supplier_order_lines.id`; unique with `supplierReceiptId` |
| `quantityGood` | INTEGER | Required; 0 or more; not more than quantity still due |
| `quantityDamaged` | INTEGER | Required; 0 or more; default 0 |
| `damageNote` | STRING(255) | Optional |

### Changes to `supplier_order_lines` (Feature 9)
| Field | Type | Rules |
|-------|------|-------|
| `quantityReceived` | INTEGER | New; default 0; total good units received; never more than `quantityOrdered` |
| `quantityDamaged` | INTEGER | New; default 0; total damaged units received |

### Associations
- A supplier order has many receipts; a receipt belongs to one order.
- A receipt has many receipt lines; a receipt line belongs to one order line.

---

## Gherkin AC

### US-10.1 — See deliveries expected at my warehouse

#### Scenario: Worker sees open orders for their warehouse
*   **Given** I am signed in as worker `rdiaz` at `OKC1`
*   **And** `PO-000001` to `OKC1` is `submitted` with expected date `2026-12-16`
*   **And** `PO-000007` to `OKC1` is `partially_received` with expected date `2026-12-12`
*   **And** `PO-000008` to `TUL1` is `submitted`
*   **When** I open expected deliveries
*   **Then** I see `PO-000007` then `PO-000001`
*   **And** I do not see `PO-000008`

#### Scenario: Draft, closed, and cancelled orders are not listed
*   **Given** `PO-000002` to `OKC1` is `draft` and `PO-000004` to `OKC1` is `cancelled`
*   **When** I open expected deliveries as worker `rdiaz`
*   **Then** I do not see `PO-000002` or `PO-000004`

---

### US-10.2 — Receive a supplier delivery

#### Scenario: Worker receives a complete delivery
*   **Given** `PO-000001` to `OKC1` is `submitted` with 48 of `ITM-1001` ordered
*   **And** `RECEIVING` in `OKC1` has 0 of `ITM-1001`
*   **When** worker `rdiaz` receives 48 good and 0 damaged of `ITM-1001` on `PO-000001`
*   **Then** a receipt by `rdiaz` is saved for `PO-000001`
*   **And** `RECEIVING` in `OKC1` has 48 of `ITM-1001`
*   **And** a `receipt` inventory transaction of `+48` is recorded
*   **And** `PO-000001` has status `received`

#### Scenario: Worker cannot receive more than is due
*   **Given** `PO-000001` has 48 of `ITM-1001` ordered and 0 received
*   **When** worker `rdiaz` receives 50 good of `ITM-1001`
*   **Then** no receipt is saved and inventory is unchanged
*   **And** I see the message `"Received quantity is more than is still due."`

#### Scenario: Worker cannot receive for another warehouse
*   **Given** I am signed in as worker `rdiaz` at `OKC1`
*   **And** `PO-000008` ships to `TUL1`
*   **When** I try to receive `PO-000008`
*   **Then** the system responds `403`

#### Scenario: Cancelled order cannot be received
*   **Given** `PO-000004` is `cancelled`
*   **When** worker `rdiaz` tries to receive `PO-000004`
*   **Then** no receipt is saved
*   **And** I see the message `"This order is not open for receiving."`

#### Scenario: Late delivery is flagged
*   **Given** `PO-000001` has expected date `2026-12-16`
*   **When** worker `rdiaz` receives it on `2026-12-18`
*   **Then** the receipt is marked late

---

### US-10.3 — Receive a partial delivery

#### Scenario: Worker receives part of an order
*   **Given** `PO-000001` is `submitted` with 48 of `ITM-1001` ordered
*   **When** worker `rdiaz` receives 40 good of `ITM-1001`
*   **Then** `PO-000001` has status `partially_received`
*   **And** the `ITM-1001` line shows 40 received and 8 still due

#### Scenario: Remaining quantity completes the order
*   **Given** `PO-000001` is `partially_received` with 8 of `ITM-1001` still due
*   **When** worker `rdiaz` receives 8 good of `ITM-1001`
*   **Then** `PO-000001` has status `received`

#### Scenario: Receipt with no quantities is rejected
*   **Given** `PO-000001` is `submitted`
*   **When** worker `rdiaz` saves a receipt with 0 good and 0 damaged on every line
*   **Then** no receipt is saved
*   **And** I see the message `"Enter a quantity for at least one line."`

---

### US-10.4 — Record damaged units

#### Scenario: Worker records damaged units
*   **Given** `PO-000001` is `submitted` with 48 of `ITM-1001` ordered
*   **When** worker `rdiaz` receives 44 good and 4 damaged of `ITM-1001` with damage note `Crushed cases`
*   **Then** `RECEIVING` in `OKC1` gains 44 of `ITM-1001`, not 48
*   **And** the `ITM-1001` line shows 44 received, 4 damaged, and 4 still due
*   **And** `PO-000001` has status `partially_received`

---

### US-10.5 — Review the receipts for an order

#### Scenario: Manager reviews receipts for an order
*   **Given** `PO-000001` has a receipt by `rdiaz` on `2026-12-16` of 40 good and a receipt by `rdiaz` on `2026-12-18` of 8 good
*   **When** manager `mgarcia` opens `PO-000001`
*   **Then** both receipts are listed with date, receiver, good and damaged counts
*   **And** the `2026-12-18` receipt is marked late
