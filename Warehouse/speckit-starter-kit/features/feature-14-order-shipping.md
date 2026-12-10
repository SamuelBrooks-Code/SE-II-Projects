# Feature: Order Shipping

**Feature ID:** 14  
**Branch pattern:** `feature/14-order-shipping`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let warehouse workers group picked customer orders onto a route shipment, print the route manifest, and confirm the truck has left — so shipped quantities are recorded and stock leaves inventory.  
**Depends on:** [Feature 7 — Route Maintenance](feature-7-route-maintenance.md), [Feature 8 — Inventory Management](feature-8-inventory-management.md), [Feature 13 — Order Picking](feature-13-order-picking.md)  
**Related:** Warehouse Manager interview — Customers: Ship Orders to Customers; Reporting: What quantities of items are we shipping out each month

---

## User Stories

### US-14.1: Create a route shipment
**As a** warehouse worker  
**I want to** start a shipment for a route on a ship date with a driver  
**So that** the orders going out on that truck are grouped together

**Priority:** P1  
**Independent test:** Create shipment `SH-000001` for `R-NORTH` on `2026-12-14`; it is `loading` with the route's driver Tom Baker  
**Acceptance scenarios:** see ### US-14.1 under Gherkin AC

### US-14.2: Load picked orders onto a shipment
**As a** warehouse worker  
**I want to** add picked orders for that route to the shipment, and remove one if it will not fit  
**So that** the truck carries the right orders in stop order

**Priority:** P1  
**Independent test:** Add picked orders `CO-000001` and `CO-000007` to `SH-000001`; they list in route stop order; removing `CO-000007` returns it to `picked`  
**Acceptance scenarios:** see ### US-14.2 under Gherkin AC

### US-14.3: Print the route manifest
**As a** warehouse worker  
**I want to** print a manifest listing each stop with the customer, address, delivery instructions, and items and quantities  
**So that** the loader and the driver can check what goes on and off the truck

**Priority:** P2  
**Independent test:** Print the manifest for `SH-000001` and see stop 1 `CUS-500` with 10 of `ITM-1001`  
**Acceptance scenarios:** see ### US-14.3 under Gherkin AC

### US-14.4: Confirm the shipment has left
**As a** warehouse worker  
**I want to** confirm the shipment when the truck leaves  
**So that** each order is marked shipped with its shipped quantities and the stock leaves the shipping dock

**Priority:** P1  
**Independent test:** Ship `SH-000001`; `CO-000001` becomes `shipped` with 10 shipped, and `SHIPPING` in `OKC1` drops by 10  
**Acceptance scenarios:** see ### US-14.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Managers and active workers MAY create, load, and ship shipments; a worker MAY only do so for shipments from their home warehouse. Job role MUST NOT restrict shipping.
- **FR-002**: A shipment MUST have one active route, the route's warehouse, a ship date, and a driver; its status MUST be `loading`, `shipped`, or `delivered`. New shipments MUST start as `loading`.
- **FR-003**: The system MUST assign each shipment a unique number in the form `SH-` followed by six digits, in sequence.
- **FR-004**: The ship date MUST be today or later and MUST fall on one of the route's delivery days; otherwise the system MUST respond `"Ship date must be a delivery day for route <code> (<days>)."`
- **FR-005**: The driver MUST default to the route's driver and MUST be an active worker with job role `driver` at the route's warehouse; a shipment without a valid driver MUST be rejected with `"Choose an active driver for this shipment."`
- **FR-006**: A route MUST have at most one `loading` shipment per ship date; a second MUST be rejected with `"Route <code> already has a shipment for <date>."`
- **FR-007**: Only orders with status `picked` whose route is the shipment's route MAY be added; otherwise the system MUST respond `"Only picked orders on this route can be added."` An order MUST be on at most one shipment.
- **FR-008**: Orders MAY be added to or removed from a shipment only while it is `loading`. Removing an order MUST leave it `picked` with no shipment.
- **FR-009**: Orders on a shipment MUST be listed by the customer's route stop number.
- **FR-010**: The manifest MUST show the shipment number, route, ship date, driver, and for each stop in order: stop number, customer number and name, delivery address, delivery instructions, order number, and each item number, description, and quantity picked.
- **FR-011**: Shipping MUST require at least one order on the shipment; otherwise the system MUST respond `"Add at least one order before shipping."`
- **FR-012**: Shipping MUST, for every order on the shipment: set each line's quantity shipped to its quantity picked; remove that quantity from the warehouse's `SHIPPING` location with a `ship` inventory transaction (source `shipment`); copy the customer's current delivery address onto the order; and set the order status to `shipped` with the shipped time.
- **FR-013**: Shipping MUST set the shipment status to `shipped` and record who shipped it and when. All changes in FR-012 and FR-013 MUST be saved together or not at all.
- **FR-014**: A shipment MUST NOT be changed or deleted after it is `shipped`; the system MUST respond `"Shipped shipments cannot be changed."` A `loading` shipment with no orders MAY be deleted.

---

## Key Entities

- **Shipment**: one truck run on one route on one date with one driver, carrying one or more picked customer orders
- **Route Manifest**: the printed list of stops, addresses, and items for a shipment
- **Customer Order** and **Customer Order Line** (Feature 12): now record their shipment, shipped quantity, shipped time, and the delivery address used
- **Route** (Feature 7), **Worker** (Feature 4), **Inventory Transaction** (Feature 8): referenced records

---

## Initial Data Model

### `shipments` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `shipmentNumber` | STRING(12) | Required, unique; `SH-NNNNNN` |
| `routeId` | INTEGER FK | Required; references `routes.id` |
| `warehouseId` | INTEGER FK | Required; references `warehouses.id`; the route's warehouse |
| `driverWorkerId` | INTEGER FK | Required; references `workers.id`; active `driver` at the warehouse |
| `shipDate` | DATE | Required; a route delivery day; unique with `routeId` while `loading` |
| `status` | ENUM | Required; `loading`, `shipped`, or `delivered`; default `loading` |
| `createdByUserId` | INTEGER FK | Required; references `users.id` |
| `shippedByUserId` | INTEGER FK | Nullable; references `users.id` |
| `shippedAt` | DATETIME | Nullable; set when shipped |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

### Changes to `customer_orders` (Feature 12)
| Field | Type | Rules |
|-------|------|-------|
| `shipmentId` | INTEGER FK | New; nullable; references `shipments.id` |
| `shippedAt` | DATETIME | New; nullable |
| `deliveryStreet` / `deliveryCity` / `deliveryState` / `deliveryZip` | STRING | New; nullable; copied from the customer when shipped; never changed afterwards |

### Changes to `customer_order_lines` (Feature 12)
| Field | Type | Rules |
|-------|------|-------|
| `quantityShipped` | INTEGER | New; default 0; set to `quantityPicked` when shipped |

### Associations
- A route has many shipments; a shipment belongs to one route, one warehouse, and one driver.
- A shipment has many customer orders; a customer order belongs to at most one shipment.

---

## Gherkin AC

### US-14.1 — Create a route shipment

#### Scenario: Worker creates a shipment for a route
*   **Given** I am signed in as worker `kpatel` at `OKC1`
*   **And** route `R-NORTH` from `OKC1` runs `Mon,Wed,Fri` with driver Tom Baker
*   **When** I create a shipment for `R-NORTH` with ship date `2026-12-14`
*   **Then** shipment `SH-000001` is saved with status `loading` and driver Tom Baker

#### Scenario: Ship date must be a route delivery day
*   **Given** route `R-NORTH` runs `Mon,Wed,Fri`
*   **When** I create a shipment for `R-NORTH` with ship date `2026-12-15`
*   **Then** no shipment is saved
*   **And** I see the message `"Ship date must be a delivery day for route R-NORTH (Mon, Wed, Fri)."`

#### Scenario: Only one loading shipment per route and date
*   **Given** `SH-000001` for `R-NORTH` on `2026-12-14` is `loading`
*   **When** I create another shipment for `R-NORTH` on `2026-12-14`
*   **Then** no shipment is saved
*   **And** I see the message `"Route R-NORTH already has a shipment for 2026-12-14."`

#### Scenario: Shipment needs a valid driver
*   **Given** route `R-SOUTH` has no driver
*   **When** I create a shipment for `R-SOUTH` without choosing a driver
*   **Then** no shipment is saved
*   **And** I see the message `"Choose an active driver for this shipment."`

---

### US-14.2 — Load picked orders onto a shipment

#### Scenario: Worker loads picked orders in stop order
*   **Given** `SH-000001` for `R-NORTH` is `loading`
*   **And** `CO-000007` for `CUS-501` (stop 2) and `CO-000001` for `CUS-500` (stop 1) are `picked` on `R-NORTH`
*   **When** I add `CO-000007` and then `CO-000001` to `SH-000001`
*   **Then** `SH-000001` lists `CO-000001` then `CO-000007`

#### Scenario: Unpicked order cannot be loaded
*   **Given** `CO-000006` on `R-NORTH` is `picking`
*   **When** I add `CO-000006` to `SH-000001`
*   **Then** `CO-000006` is not added
*   **And** I see the message `"Only picked orders on this route can be added."`

#### Scenario: Order for another route cannot be loaded
*   **Given** `CO-000012` on `R-SOUTH` is `picked`
*   **When** I add `CO-000012` to `SH-000001` for `R-NORTH`
*   **Then** `CO-000012` is not added
*   **And** I see the message `"Only picked orders on this route can be added."`

#### Scenario: Worker removes an order from a loading shipment
*   **Given** `CO-000007` is on `SH-000001`, which is `loading`
*   **When** I remove `CO-000007` from `SH-000001`
*   **Then** `CO-000007` is `picked` with no shipment

---

### US-14.3 — Print the route manifest

#### Scenario: Worker prints the route manifest
*   **Given** `SH-000001` has `CO-000001` for `CUS-500` (stop 1, `12 Main St`, `Use back dock`) with 10 of `ITM-1001` picked
*   **When** I print the manifest for `SH-000001`
*   **Then** it shows `SH-000001`, `R-NORTH`, `2026-12-14`, and driver Tom Baker
*   **And** stop 1 shows `CUS-500 Edmond Corner Market`, `12 Main St`, `Use back dock`, `CO-000001`, and `ITM-1001 Paper towels, 12-roll case — 10`

---

### US-14.4 — Confirm the shipment has left

#### Scenario: Worker ships a loaded shipment
*   **Given** `SH-000001` is `loading` with `CO-000001` (10 of `ITM-1001` picked)
*   **And** `SHIPPING` in `OKC1` has 10 of `ITM-1001`
*   **And** customer `CUS-500`'s delivery street is `12 Main St`
*   **When** I confirm shipment `SH-000001`
*   **Then** `SH-000001` has status `shipped` with my username and the shipped time
*   **And** `CO-000001` has status `shipped`, quantity shipped 10 on `ITM-1001`, and delivery street `12 Main St`
*   **And** `SHIPPING` in `OKC1` has 0 of `ITM-1001`
*   **And** a `ship` transaction of `-10` for `SH-000001` is recorded

#### Scenario: Short-picked line ships what was picked
*   **Given** `CO-000010` on `SH-000002` has 6 of 10 `ITM-1002` picked and marked short
*   **When** I confirm shipment `SH-000002`
*   **Then** the `ITM-1002` line on `CO-000010` shows quantity shipped 6

#### Scenario: Empty shipment cannot be shipped
*   **Given** `SH-000003` is `loading` with no orders
*   **When** I confirm shipment `SH-000003`
*   **Then** `SH-000003` stays `loading`
*   **And** I see the message `"Add at least one order before shipping."`

#### Scenario: Shipped shipment cannot be changed
*   **Given** `SH-000001` is `shipped`
*   **When** I try to remove `CO-000001` from `SH-000001`
*   **Then** `SH-000001` is unchanged
*   **And** I see the message `"Shipped shipments cannot be changed."`
