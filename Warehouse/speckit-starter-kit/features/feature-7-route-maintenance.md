# Feature: Route Maintenance

**Feature ID:** 7  
**Branch pattern:** `feature/7-route-maintenance`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let the manager set up delivery routes out of each warehouse — which days the route runs, who drives it, and the customers it stops at in order — so customer orders can be shipped and delivered on a schedule.  
**Depends on:** [Feature 2 — Company and Warehouse Maintenance](feature-2-company-and-warehouse-maintenance.md), [Feature 4 — Worker Maintenance](feature-4-worker-maintenance.md), [Feature 6 — Customer Maintenance](feature-6-customer-maintenance.md)  
**Related:** Warehouse Manager interview — Manage data: Routes; Deliver Orders to Customers

---

## User Stories

### US-7.1: Add a route
**As a** manager  
**I want to** add a delivery route with a code, name, home warehouse, delivery days, and assigned driver  
**So that** orders can be grouped onto trucks that leave on known days

**Priority:** P1  
**Independent test:** Add route `R-NORTH` from `OKC1` running Mon/Wed/Fri with driver Tom Baker; it appears in the route list  
**Acceptance scenarios:** see ### US-7.1 under Gherkin AC

### US-7.2: Update a route
**As a** manager  
**I want to** change a route's name, delivery days, or driver  
**So that** the schedule matches how we actually deliver

**Priority:** P1  
**Independent test:** Change `R-NORTH`'s driver to another driver and see the new driver on the route  
**Acceptance scenarios:** see ### US-7.2 under Gherkin AC

### US-7.3: Assign customers to route stops
**As a** manager  
**I want to** add customers to a route as numbered stops and reorder them  
**So that** the driver visits customers in an efficient order

**Priority:** P1  
**Independent test:** Add `CUS-500` as stop 1 and `CUS-501` as stop 2 on `R-NORTH`, then swap them  
**Acceptance scenarios:** see ### US-7.3 under Gherkin AC

### US-7.4: Delete or deactivate a route
**As a** manager  
**I want to** delete a route entered in error, or deactivate a route we no longer run  
**So that** only current routes are used for new shipments

**Priority:** P2  
**Independent test:** Delete an unused route; deactivate a route with shipment history and see it hidden on new shipments  
**Acceptance scenarios:** see ### US-7.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Only managers MAY add, update, deactivate, or delete routes and route stops; workers MAY view routes.
- **FR-002**: A route MUST have a route code, name, active home warehouse, and at least one delivery day.
- **FR-003**: Route code MUST be trimmed, stored uppercase, and unique; a duplicate MUST be rejected with `"Route code already exists."`
- **FR-004**: Delivery days MUST be one or more of `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`, `Sun`, with no duplicates.
- **FR-005**: A route's driver MUST be optional; when set, the driver MUST be an active worker with job role `driver` whose home warehouse is the route's warehouse. Otherwise the system MUST respond `"Driver must be an active driver at this route's warehouse."`
- **FR-006**: A route stop MUST link one active customer to one route with a stop number of 1 or more.
- **FR-007**: A customer MUST be on at most one route; adding a customer already on another route MUST be rejected with `"Customer is already on route <code>."`
- **FR-008**: Stop numbers MUST be unique within a route; adding or moving a stop to a taken number MUST shift the later stops down by one so the sequence stays 1, 2, 3, … with no gaps.
- **FR-009**: Removing a stop MUST renumber the remaining stops to close the gap.
- **FR-010**: A route MUST NOT be deactivated while it has shipments that are not `delivered` (Feature 14); the system MUST respond `"Route has open shipments."`
- **FR-011**: A route MUST NOT be deleted once it has any shipment; the system MUST respond `"Route has shipments. Deactivate it instead."` Deleting an unused route MUST also delete its stops.
- **FR-012**: Routes MUST be listed by route code; stops MUST be listed by stop number.

---

## Key Entities

- **Route**: a recurring delivery run out of one warehouse on set days of the week, optionally assigned to one driver; has an ordered list of stops
- **Route Stop**: one customer's position in a route's delivery order
- **Worker** (Feature 4): the driver assigned to the route
- **Customer** (Feature 6): the business delivered to at a stop

---

## Initial Data Model

### `routes` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `warehouseId` | INTEGER FK | Required; references `warehouses.id` |
| `routeCode` | STRING(20) | Required, unique; uppercase |
| `name` | STRING(100) | Required |
| `deliveryDays` | STRING(27) | Required; comma-separated subset of `Mon,Tue,Wed,Thu,Fri,Sat,Sun` |
| `driverWorkerId` | INTEGER FK | Optional; references `workers.id`; job role `driver`; same warehouse |
| `isActive` | BOOLEAN | Required; default `true` |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

### `route_stops` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `routeId` | INTEGER FK | Required; references `routes.id` |
| `customerId` | INTEGER FK | Required, unique (one route per customer); references `customers.id` |
| `stopNumber` | INTEGER | Required; 1 or more; unique with `routeId` |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

### Associations
- A warehouse has many routes; a route belongs to one warehouse.
- A route optionally belongs to one driver (worker); a worker may drive many routes.
- A route has many route stops; a customer has at most one route stop.

---

## Gherkin AC

### US-7.1 — Add a route

#### Scenario: Manager adds a route
*   **Given** I am signed in as manager `mgarcia`
*   **And** Tom Baker is an active `driver` at `OKC1`
*   **When** I add route code `r-north`, name `North Metro`, warehouse `OKC1`, delivery days `Mon`, `Wed`, `Fri`, and driver Tom Baker
*   **Then** route `R-NORTH` is saved and active
*   **And** it shows delivery days `Mon,Wed,Fri` and driver Tom Baker

#### Scenario: Manager cannot add a duplicate route code
*   **Given** route `R-NORTH` exists
*   **When** I add another route with code `R-NORTH`
*   **Then** the route is not saved
*   **And** I see the message `"Route code already exists."`

#### Scenario: Route needs at least one delivery day
*   **Given** I am signed in as manager `mgarcia`
*   **When** I add route `R-SOUTH` without any delivery days
*   **Then** the route is not saved
*   **And** I see the message `"Choose at least one delivery day."`

#### Scenario: Driver must be a driver at the same warehouse
*   **Given** Jake Miller is a `picker` at `OKC1`
*   **When** I add route `R-SOUTH` at `OKC1` with driver Jake Miller
*   **Then** the route is not saved
*   **And** I see the message `"Driver must be an active driver at this route's warehouse."`

---

### US-7.2 — Update a route

#### Scenario: Manager changes a route's driver
*   **Given** route `R-NORTH` is driven by Tom Baker
*   **And** Ana Ruiz is an active `driver` at `OKC1`
*   **When** I change `R-NORTH`'s driver to Ana Ruiz and click **Save**
*   **Then** `R-NORTH` shows driver Ana Ruiz

#### Scenario: Manager changes delivery days
*   **Given** route `R-NORTH` runs `Mon,Wed,Fri`
*   **When** I change its delivery days to `Tue`, `Thu`
*   **Then** `R-NORTH` shows delivery days `Tue,Thu`

---

### US-7.3 — Assign customers to route stops

#### Scenario: Manager adds customers as stops
*   **Given** route `R-NORTH` has no stops
*   **When** I add `CUS-500` as stop 1 and `CUS-501` as stop 2
*   **Then** `R-NORTH` lists `1 — CUS-500`, `2 — CUS-501`

#### Scenario: Inserting a stop shifts later stops
*   **Given** `R-NORTH` has stops `1 — CUS-500` and `2 — CUS-501`
*   **When** I add `CUS-502` as stop 1
*   **Then** `R-NORTH` lists `1 — CUS-502`, `2 — CUS-500`, `3 — CUS-501`

#### Scenario: Removing a stop closes the gap
*   **Given** `R-NORTH` has stops `1 — CUS-502`, `2 — CUS-500`, `3 — CUS-501`
*   **When** I remove `CUS-500`
*   **Then** `R-NORTH` lists `1 — CUS-502`, `2 — CUS-501`

#### Scenario: Customer cannot be on two routes
*   **Given** `CUS-500` is a stop on `R-NORTH`
*   **When** I add `CUS-500` to route `R-SOUTH`
*   **Then** the stop is not saved
*   **And** I see the message `"Customer is already on route R-NORTH."`

---

### US-7.4 — Delete or deactivate a route

#### Scenario: Manager deletes an unused route
*   **Given** route `R-TEMP` has stops but no shipments
*   **When** I delete `R-TEMP`
*   **Then** `R-TEMP` and its stops no longer appear

#### Scenario: Manager cannot deactivate a route with open shipments
*   **Given** route `R-NORTH` has shipment `SH-000001` in status `shipped`
*   **When** I try to deactivate `R-NORTH`
*   **Then** `R-NORTH` stays active
*   **And** I see the message `"Route has open shipments."`
