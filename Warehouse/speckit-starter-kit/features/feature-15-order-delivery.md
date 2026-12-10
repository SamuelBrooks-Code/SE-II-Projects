# Feature: Order Delivery

**Feature ID:** 15  
**Branch pattern:** `feature/15-order-delivery`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let drivers record what each customer actually received at each stop — who signed for it, and any missing, damaged, or refused items — so the company knows every order was delivered and which deliveries did not match what was shipped.  
**Depends on:** [Feature 4 — Worker Maintenance](feature-4-worker-maintenance.md), [Feature 14 — Order Shipping](feature-14-order-shipping.md)  
**Related:** Warehouse Manager interview — Customers: Deliver Orders to Customers; Reporting: What deliveries don't match what we ship

---

## User Stories

### US-15.1: See my route stops
**As a** driver  
**I want to** see my shipped shipments with each stop in order, the customer's address, instructions, and what to drop off  
**So that** I can run the route without a paper list

**Priority:** P1  
**Independent test:** Signed in as `tbaker`, open `SH-000001` and see stop 1 `CUS-500` with 10 of `ITM-1001`, then stop 2  
**Acceptance scenarios:** see ### US-15.1 under Gherkin AC

### US-15.2: Record a complete delivery
**As a** driver  
**I want to** confirm an order was delivered in full and enter the name of the person who received it  
**So that** the order is closed out and we have proof of delivery

**Priority:** P1  
**Independent test:** Deliver `CO-000001` in full to `Pat Lee`; the order becomes `delivered` with 10 delivered of 10 shipped  
**Acceptance scenarios:** see ### US-15.2 under Gherkin AC

### US-15.3: Record a delivery that does not match
**As a** driver  
**I want to** enter a lower delivered quantity with a reason (missing, damaged, refused, or customer closed) for any line that did not arrive as shipped  
**So that** the manager can see deliveries that do not match what we shipped

**Priority:** P1  
**Independent test:** Deliver 8 of 10 `ITM-1001` with reason `damaged`; the line shows 8 delivered, a difference of 2, and reason `damaged`  
**Acceptance scenarios:** see ### US-15.3 under Gherkin AC

### US-15.4: Finish the route
**As the** application  
**I want to** mark a shipment delivered when every order on it has a delivery recorded  
**So that** the manager can see which routes are done

**Priority:** P2  
**Independent test:** Record deliveries for both orders on `SH-000001`; the shipment becomes `delivered`  
**Acceptance scenarios:** see ### US-15.4 under Gherkin AC

### US-15.5: Record a delivery for a driver
**As a** manager  
**I want to** record a delivery on a driver's behalf  
**So that** deliveries the driver phoned in are still recorded

**Priority:** P3  
**Independent test:** Manager records delivery of `CO-000007`; it shows recorded by `mgarcia` for driver Tom Baker  
**Acceptance scenarios:** see ### US-15.5 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A delivery MAY be recorded only by the user linked to the shipment's driver or by a manager; any other user MUST be refused with `"Only this shipment's driver or a manager can record deliveries."`
- **FR-002**: A driver's stop list MUST show their `shipped` shipments by ship date, and each shipment's orders in route stop order with customer number and name, delivery address copied at shipping (Feature 14), delivery instructions, and each item and quantity shipped.
- **FR-003**: A delivery MAY be recorded only for an order with status `shipped`; otherwise the system MUST respond `"This order is not out for delivery."` An order MUST have at most one delivery.
- **FR-004**: A delivery MUST record the delivery time, the user who recorded it, and the recipient name; recipient name MUST be required unless every line has reason `customer_closed`, otherwise the system MUST respond `"Enter the name of the person who received the order."`
- **FR-005**: A delivery MUST include every line of the order with a whole-number quantity delivered from 0 to the line's quantity shipped; the quantity delivered MUST default to the quantity shipped. A quantity above shipped MUST be rejected with `"Delivered quantity cannot be more than was shipped."`
- **FR-006**: When a line's quantity delivered is less than its quantity shipped, the line MUST have an exception reason of `missing`, `damaged`, `refused`, or `customer_closed`; otherwise the system MUST respond `"Choose a reason for each line that does not match."` An optional note MAY be added.
- **FR-007**: A delivery MUST be flagged **mismatched** when any line's quantity delivered differs from its quantity shipped.
- **FR-008**: Recording a delivery MUST set the order status to `delivered`.
- **FR-009**: When every order on a shipment has a delivery, the shipment status MUST become `delivered`.
- **FR-010**: Deliveries MUST NOT be edited or deleted once saved.
- **FR-011**: Recording a delivery MUST NOT change inventory. Goods brought back to the warehouse are returned to stock by a manager with an inventory adjustment (Feature 8, reason `found`).

---

## Key Entities

- **Delivery**: proof that one customer order was delivered — when, who received it, who recorded it, and whether it matched what was shipped
- **Delivery Line**: the quantity of one order line actually delivered, with an exception reason when it is less than shipped
- **Shipment** (Feature 14), **Customer Order** and **Customer Order Line** (Feature 12), **Worker** (Feature 4): referenced records

---

## Initial Data Model

### `deliveries` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `customerOrderId` | INTEGER FK | Required, unique; references `customer_orders.id` |
| `shipmentId` | INTEGER FK | Required; references `shipments.id` |
| `recordedByUserId` | INTEGER FK | Required; references `users.id` (driver or manager) |
| `deliveredAt` | DATETIME | Required |
| `recipientName` | STRING(100) | Required unless every line is `customer_closed` |
| `isMismatched` | BOOLEAN | Required; true when any line's delivered quantity differs from shipped |
| `note` | STRING(500) | Optional |

### `delivery_lines` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `deliveryId` | INTEGER FK | Required; references `deliveries.id` |
| `customerOrderLineId` | INTEGER FK | Required; references `customer_order_lines.id`; unique with `deliveryId` |
| `quantityDelivered` | INTEGER | Required; 0 to the line's `quantityShipped` |
| `exceptionReason` | ENUM | Nullable; `missing`, `damaged`, `refused`, or `customer_closed`; required when delivered < shipped |
| `exceptionNote` | STRING(255) | Optional |

### Associations
- A customer order has at most one delivery; a delivery belongs to one order and one shipment.
- A delivery has many delivery lines; a delivery line belongs to one customer order line.

---

## Gherkin AC

### US-15.1 — See my route stops

#### Scenario: Driver sees stops in route order
*   **Given** I am signed in as driver `tbaker`
*   **And** `SH-000001` is `shipped` with driver Tom Baker and orders `CO-000001` (`CUS-500`, stop 1) and `CO-000007` (`CUS-501`, stop 2)
*   **When** I open my deliveries
*   **Then** I see `SH-000001` with stop 1 `CUS-500 Edmond Corner Market, 12 Main St` then stop 2 `CUS-501 Norman Family Grocery`
*   **And** stop 1 shows `ITM-1001 — 10`

#### Scenario: Driver does not see other drivers' shipments
*   **Given** I am signed in as driver `tbaker`
*   **And** `SH-000004` is `shipped` with driver Ana Ruiz
*   **When** I open my deliveries
*   **Then** I do not see `SH-000004`

---

### US-15.2 — Record a complete delivery

#### Scenario: Driver records a full delivery
*   **Given** `CO-000001` on `SH-000001` is `shipped` with 10 of `ITM-1001` shipped
*   **And** I am signed in as driver `tbaker`
*   **When** I record delivery of `CO-000001` with recipient `Pat Lee` and leave the quantity at 10
*   **Then** a delivery for `CO-000001` is saved, recorded by `tbaker`, not mismatched
*   **And** `CO-000001` has status `delivered`

#### Scenario: Recipient name is required
*   **Given** `CO-000001` is `shipped`
*   **When** I record delivery of `CO-000001` without a recipient name
*   **Then** no delivery is saved
*   **And** I see the message `"Enter the name of the person who received the order."`

#### Scenario: Another worker cannot record the delivery
*   **Given** `SH-000001`'s driver is Tom Baker
*   **And** I am signed in as worker `jmiller`
*   **When** I try to record delivery of `CO-000001`
*   **Then** no delivery is saved
*   **And** I see the message `"Only this shipment's driver or a manager can record deliveries."`

#### Scenario: Order cannot be delivered twice
*   **Given** `CO-000001` is `delivered`
*   **When** I record delivery of `CO-000001` again
*   **Then** no delivery is saved
*   **And** I see the message `"This order is not out for delivery."`

---

### US-15.3 — Record a delivery that does not match

#### Scenario: Driver records damaged units
*   **Given** `CO-000007` is `shipped` with 10 of `ITM-1001` and 5 of `ITM-1003` shipped
*   **When** I record delivery of `CO-000007` to `Sam Fox` with 8 of `ITM-1001` (reason `damaged`, note `Two cases crushed`) and 5 of `ITM-1003`
*   **Then** the delivery is saved and flagged mismatched
*   **And** the `ITM-1001` delivery line shows 8 delivered of 10 shipped with reason `damaged`
*   **And** `CO-000007` has status `delivered`

#### Scenario: Short line needs a reason
*   **Given** `CO-000007` is `shipped` with 10 of `ITM-1001` shipped
*   **When** I record 8 of `ITM-1001` without a reason
*   **Then** no delivery is saved
*   **And** I see the message `"Choose a reason for each line that does not match."`

#### Scenario: Delivered quantity cannot exceed shipped
*   **Given** `CO-000007` is `shipped` with 10 of `ITM-1001` shipped
*   **When** I record 12 of `ITM-1001`
*   **Then** no delivery is saved
*   **And** I see the message `"Delivered quantity cannot be more than was shipped."`

#### Scenario: Customer closed at the time of delivery
*   **Given** `CO-000013` is `shipped` with 4 of `ITM-1002` shipped
*   **When** I record delivery of `CO-000013` with 0 of `ITM-1002`, reason `customer_closed`, and no recipient name
*   **Then** the delivery is saved and flagged mismatched
*   **And** inventory is unchanged

---

### US-15.4 — Finish the route

#### Scenario: Shipment is delivered after the last stop
*   **Given** `SH-000001` is `shipped` with `CO-000001` delivered and `CO-000007` still `shipped`
*   **When** I record delivery of `CO-000007`
*   **Then** `SH-000001` has status `delivered`

#### Scenario: Shipment stays shipped while stops remain
*   **Given** `SH-000001` is `shipped` with `CO-000001` and `CO-000007` both `shipped`
*   **When** I record delivery of `CO-000001`
*   **Then** `SH-000001` stays `shipped`

---

### US-15.5 — Record a delivery for a driver

#### Scenario: Manager records a delivery on a driver's behalf
*   **Given** `CO-000007` on `SH-000001` (driver Tom Baker) is `shipped`
*   **And** I am signed in as manager `mgarcia`
*   **When** I record delivery of `CO-000007` to `Sam Fox` in full
*   **Then** the delivery is saved, recorded by `mgarcia`, on shipment `SH-000001`
