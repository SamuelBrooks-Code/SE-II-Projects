# Feature: Customer Orders

**Feature ID:** 12  
**Branch pattern:** `feature/12-customer-orders`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let the manager take orders from customers — which items, how many, and when they want delivery — and keep them up to date until the warehouse starts picking them.  
**Depends on:** [Feature 3 — Item Maintenance](feature-3-item-maintenance.md), [Feature 6 — Customer Maintenance](feature-6-customer-maintenance.md), [Feature 7 — Route Maintenance](feature-7-route-maintenance.md), [Feature 8 — Inventory Management](feature-8-inventory-management.md)  
**Related:** Warehouse Manager interview — Manage data: Customer Orders; Customers: Receive Orders from Customers

---

## User Stories

### US-12.1: Enter a customer order
**As a** manager  
**I want to** enter a customer's order with the items, quantities, and requested delivery date  
**So that** the warehouse knows what to pick and ship to that customer

**Priority:** P1  
**Independent test:** Enter an order for `CUS-500` with 10 of `ITM-1001` for delivery `2026-12-14`; it is saved as `CO-000001` in status `received`  
**Acceptance scenarios:** see ### US-12.1 under Gherkin AC

### US-12.2: See available stock while ordering
**As a** manager  
**I want to** see how many of each item are available while I enter the order  
**So that** I can tell the customer right away if we are short

**Priority:** P2  
**Independent test:** Add 60 of `ITM-1001` when 50 are available; the line shows available 50 and a short warning, and the order still saves  
**Acceptance scenarios:** see ### US-12.2 under Gherkin AC

### US-12.3: Change or delete an order before picking
**As a** manager  
**I want to** change the lines, quantities, or delivery date of an order, or delete an order entered in error, before picking starts  
**So that** the warehouse picks what the customer actually wants

**Priority:** P1  
**Independent test:** Change a `received` order's quantity; then try the same on a `picking` order and be refused  
**Acceptance scenarios:** see ### US-12.3 under Gherkin AC

### US-12.4: Cancel an order
**As a** manager  
**I want to** cancel an order the customer no longer wants, before picking starts  
**So that** it is not picked or shipped, but the record of the order is kept

**Priority:** P2  
**Independent test:** Cancel a `received` order; it shows `cancelled` and does not appear in the pick list  
**Acceptance scenarios:** see ### US-12.4 under Gherkin AC

### US-12.5: Follow customer orders by status
**As a** manager  
**I want to** list customer orders filtered by warehouse, customer, status, and requested delivery date  
**So that** I can answer customers' questions and see what is late

**Priority:** P2  
**Independent test:** Filter by status `received` and requested date `2026-12-14` and see only matching orders  
**Acceptance scenarios:** see ### US-12.5 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Only managers MAY enter, change, cancel, or delete customer orders; workers MAY view orders for their home warehouse.
- **FR-002**: A customer order MUST have an active customer, at least one line, a requested delivery date, and a status of `received`, `picking`, `picked`, `shipped`, `delivered`, or `cancelled`. New orders MUST start as `received`.
- **FR-003**: The customer MUST be a stop on an active route; otherwise the system MUST respond `"Customer is not on a delivery route."` The order's route and warehouse MUST be set from that route.
- **FR-004**: The system MUST assign each order a unique order number in the form `CO-` followed by six digits, in sequence.
- **FR-005**: The order date MUST be set to today. The requested delivery date MUST be after today and MUST fall on one of the route's delivery days; otherwise the system MUST respond `"Requested date must be a delivery day for route <code> (<days>)."`
- **FR-006**: An order line MUST have an active item and a whole-number quantity of 1 or more; an item MUST appear on at most one line per order (`"Item is already on this order."`).
- **FR-007**: The customer's own purchase-order number MUST be optional, up to 30 characters.
- **FR-008**: While entering lines, the system MUST show each item's available quantity in the order's warehouse (Feature 8 FR-005) and MUST warn `"Only <n> available."` when the quantity ordered is greater. The warning MUST NOT block saving.
- **FR-009**: Lines, quantities, requested date, and customer PO number MAY be changed, and the order MAY be deleted or cancelled, only while the order is `received`; otherwise the system MUST respond `"Only orders that have not started picking can be changed."`
- **FR-010**: Deleting MUST remove the order and its lines; cancelling MUST keep them with status `cancelled`.
- **FR-011**: Entering or changing an order MUST NOT change inventory; inventory changes only when the order is picked (Feature 13).
- **FR-012**: The order list MUST be sorted by requested delivery date, then order number, and filterable by warehouse, customer, route, status, and requested date range.

---

## Key Entities

- **Customer Order**: a request from one customer for items to be delivered on a date; filled from the warehouse and delivered on the route the customer is on
- **Customer Order Line**: one item and quantity on a customer order
- **Customer** (Feature 6), **Route** (Feature 7), **Warehouse** (Feature 2), **Item** (Feature 3): referenced records

---

## Initial Data Model

### `customer_orders` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `orderNumber` | STRING(12) | Required, unique; `CO-NNNNNN` |
| `customerId` | INTEGER FK | Required; references `customers.id` |
| `routeId` | INTEGER FK | Required; references `routes.id`; the customer's route at entry |
| `warehouseId` | INTEGER FK | Required; references `warehouses.id`; the route's warehouse |
| `customerPoNumber` | STRING(30) | Optional |
| `orderDate` | DATE | Required; set to today on create |
| `requestedDeliveryDate` | DATE | Required; after `orderDate`; one of the route's delivery days |
| `status` | ENUM | Required; `received`, `picking`, `picked`, `shipped`, `delivered`, `cancelled`; default `received` |
| `note` | STRING(500) | Optional |
| `createdByUserId` | INTEGER FK | Required; references `users.id` |
| `cancelledAt` | DATETIME | Set when cancelled |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

### `customer_order_lines` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `customerOrderId` | INTEGER FK | Required; references `customer_orders.id` |
| `itemId` | INTEGER FK | Required; references `items.id`; unique with `customerOrderId` |
| `quantityOrdered` | INTEGER | Required; 1 or more |

### Associations
- A customer has many customer orders; a route has many customer orders; a warehouse has many customer orders.
- A customer order has many lines; a line belongs to one order and one item.

---

## Gherkin AC

### US-12.1 — Enter a customer order

#### Scenario: Manager enters a customer order
*   **Given** I am signed in as manager `mgarcia`
*   **And** today is `2026-12-09` (Wednesday)
*   **And** customer `CUS-500` is a stop on route `R-NORTH` from `OKC1`, which runs `Mon,Wed,Fri`
*   **When** I enter an order for `CUS-500` with 10 of `ITM-1001` and requested delivery date `2026-12-14` (Monday)
*   **Then** order `CO-000001` is saved with status `received`, route `R-NORTH`, and warehouse `OKC1`
*   **And** inventory for `ITM-1001` is unchanged

#### Scenario: Customer must be on a route
*   **Given** customer `CUS-503` is not a stop on any route
*   **When** I enter an order for `CUS-503`
*   **Then** the order is not saved
*   **And** I see the message `"Customer is not on a delivery route."`

#### Scenario: Requested date must be a route delivery day
*   **Given** customer `CUS-500` is on route `R-NORTH` (`Mon,Wed,Fri`)
*   **When** I enter an order for `CUS-500` with requested delivery date `2026-12-15` (Tuesday)
*   **Then** the order is not saved
*   **And** I see the message `"Requested date must be a delivery day for route R-NORTH (Mon, Wed, Fri)."`

#### Scenario: Order must have at least one line
*   **Given** I am entering an order for `CUS-500`
*   **When** I save without adding any lines
*   **Then** the order is not saved
*   **And** I see the message `"Add at least one item to the order."`

#### Scenario: Inactive item cannot be ordered
*   **Given** item `ITM-1002` is inactive
*   **When** I add `ITM-1002` to an order
*   **Then** the line is not saved
*   **And** I see the message `"Choose an active item."`

---

### US-12.2 — See available stock while ordering

#### Scenario: Manager is warned about a short item but can still save
*   **Given** `ITM-1001` has 50 available in `OKC1`
*   **When** I add 60 of `ITM-1001` to an order for `CUS-500`
*   **Then** the line shows available `50` and the warning `"Only 50 available."`
*   **And** I can still save the order

---

### US-12.3 — Change or delete an order before picking

#### Scenario: Manager changes a received order
*   **Given** order `CO-000001` is `received` with 10 of `ITM-1001`
*   **When** I change the quantity to 12 and click **Save**
*   **Then** `CO-000001` shows 12 of `ITM-1001`

#### Scenario: Manager deletes an order entered in error
*   **Given** order `CO-000003` is `received`
*   **When** I delete `CO-000003`
*   **Then** `CO-000003` and its lines no longer appear

#### Scenario: Order cannot be changed after picking starts
*   **Given** order `CO-000002` is `picking`
*   **When** I try to change a quantity on `CO-000002`
*   **Then** the order is unchanged
*   **And** I see the message `"Only orders that have not started picking can be changed."`

---

### US-12.4 — Cancel an order

#### Scenario: Manager cancels a received order
*   **Given** order `CO-000004` is `received`
*   **When** I cancel `CO-000004`
*   **Then** `CO-000004` has status `cancelled` and its lines are kept
*   **And** `CO-000004` is not in the pick list

#### Scenario: Shipped order cannot be cancelled
*   **Given** order `CO-000005` is `shipped`
*   **When** I try to cancel `CO-000005`
*   **Then** `CO-000005` stays `shipped`
*   **And** I see the message `"Only orders that have not started picking can be changed."`

---

### US-12.5 — Follow customer orders by status

#### Scenario: Manager filters orders by status and date
*   **Given** `CO-000001` is `received` for `2026-12-14`, `CO-000002` is `picking` for `2026-12-14`, and `CO-000006` is `received` for `2026-12-16`
*   **When** I filter by status `received` and requested date `2026-12-14`
*   **Then** I see only `CO-000001`

#### Scenario: Worker cannot enter an order
*   **Given** I am signed in as worker `jmiller`
*   **When** I try to enter a customer order
*   **Then** the system responds `403`
