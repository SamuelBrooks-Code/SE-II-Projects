# Feature: Company and Warehouse Maintenance

**Feature ID:** 2  
**Branch pattern:** `feature/2-company-and-warehouse-maintenance`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let the manager keep the company's information and its warehouses up to date, including the storage locations inside each warehouse where inventory is kept.  
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md)  
**Related:** Warehouse Manager interview — Manage data: Company, Warehouse

---

## User Stories

### US-2.1: Update company information
**As a** manager  
**I want to** update the company name, address, phone, and email  
**So that** documents such as supplier orders and packing lists show the correct company identity

**Priority:** P1  
**Independent test:** Change the company name and phone, reload the company page, and see the new values  
**Acceptance scenarios:** see ### US-2.1 under Gherkin AC

### US-2.2: Add a warehouse
**As a** manager  
**I want to** add a warehouse with a code, name, and address  
**So that** inventory, workers, orders, and routes can be tied to the building they belong to

**Priority:** P1  
**Independent test:** Add warehouse `OKC1` and see it in the warehouse list with its `RECEIVING` and `SHIPPING` locations  
**Acceptance scenarios:** see ### US-2.2 under Gherkin AC

### US-2.3: Update or deactivate a warehouse
**As a** manager  
**I want to** correct a warehouse's details or mark it inactive  
**So that** the list stays accurate when a building changes or closes

**Priority:** P2  
**Independent test:** Rename warehouse `OKC1`, then deactivate it, and see it removed from the choices for new orders  
**Acceptance scenarios:** see ### US-2.3 under Gherkin AC

### US-2.4: Maintain storage locations
**As a** manager  
**I want to** add, rename, and deactivate the storage locations (aisle-rack-shelf bins) inside a warehouse  
**So that** workers know exactly where each item is stored

**Priority:** P1  
**Independent test:** Add location `A-01-01` to `OKC1`, rename it, then deactivate it when it holds no stock  
**Acceptance scenarios:** see ### US-2.4 under Gherkin AC

### US-2.5: Delete a warehouse or location entered in error
**As a** manager  
**I want to** delete a warehouse or location that was entered by mistake  
**So that** invalid entries do not clutter the lists

**Priority:** P3  
**Independent test:** Delete an unused location; attempt to delete a location holding stock and be refused  
**Acceptance scenarios:** see ### US-2.5 under Gherkin AC

---

## Functional Requirements

- **FR-001**: The system MUST store exactly one company record; it MUST be seeded on first run so it can be edited.
- **FR-002**: Company name MUST be required; address, phone, and email MUST be optional. An email, when present, MUST be a valid email format.
- **FR-003**: A warehouse MUST have a code, name, street, city, state, and ZIP code.
- **FR-004**: Warehouse code MUST be trimmed, stored uppercase, 2–10 letters or digits, and unique; a duplicate MUST be rejected with `"Warehouse code already exists."`
- **FR-005**: When a warehouse is added, the system MUST automatically create one `RECEIVING` location (type `receiving`) and one `SHIPPING` location (type `shipping`) for it.
- **FR-006**: A storage location MUST belong to exactly one warehouse and MUST have a code and a type of `receiving`, `storage`, or `shipping`. Locations added by a manager MUST be type `storage`.
- **FR-007**: Location code MUST be trimmed, stored uppercase, and unique within its warehouse; a duplicate MUST be rejected with `"Location code already exists in this warehouse."`
- **FR-008**: A location MUST NOT be deactivated or deleted while it holds any inventory; the system MUST respond `"Location still holds inventory."` A location that has inventory history MUST NOT be deleted; managers MUST deactivate it instead.
- **FR-009**: The automatic `RECEIVING` and `SHIPPING` locations MUST NOT be deleted, deactivated, or retyped.
- **FR-010**: A warehouse MUST NOT be deactivated while any of its locations hold inventory or while it has open supplier or customer orders; the system MUST respond `"Warehouse still has inventory or open orders."`
- **FR-011**: A warehouse MUST NOT be deleted once any location, worker, order, or route references it beyond its automatic locations; managers MUST deactivate it instead.
- **FR-012**: Inactive warehouses and locations MUST NOT be offered for new orders, put-away, workers, or routes, but MUST remain visible in history and reports.
- **FR-013**: Warehouses MUST be listed by code; locations MUST be listed by code within a warehouse.
- **FR-014**: Only managers MAY add, update, deactivate, or delete company, warehouse, and location data (Feature 1 FR-010). Workers MAY view warehouses and locations.

---

## Key Entities

- **Company**: the business that owns the warehouses; one record per deployment
- **Warehouse**: a building owned by the company; has a code, name, and address; has many locations, workers, orders, and routes
- **Location**: a place inside one warehouse where inventory sits — a `RECEIVING` dock, a `SHIPPING` dock, or a `storage` bin identified by an aisle-rack-shelf code

---

## Initial Data Model

### `companies` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment; single row expected |
| `name` | STRING(100) | Required |
| `street` | STRING(100) | Optional |
| `city` | STRING(50) | Optional |
| `state` | STRING(2) | Optional; two-letter state code |
| `zip` | STRING(10) | Optional |
| `phone` | STRING(20) | Optional |
| `email` | STRING(254) | Optional; valid email when present |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

### `warehouses` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `companyId` | INTEGER FK | Required; references `companies.id` |
| `code` | STRING(10) | Required, unique; uppercase letters/digits |
| `name` | STRING(100) | Required |
| `street` | STRING(100) | Required |
| `city` | STRING(50) | Required |
| `state` | STRING(2) | Required |
| `zip` | STRING(10) | Required |
| `isActive` | BOOLEAN | Required; default `true` |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

### `locations` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `warehouseId` | INTEGER FK | Required; references `warehouses.id` |
| `code` | STRING(20) | Required; uppercase; unique with `warehouseId` |
| `type` | ENUM | Required; `receiving`, `storage`, or `shipping` |
| `isActive` | BOOLEAN | Required; default `true` |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

### Associations
- A company has many warehouses; a warehouse belongs to one company.
- A warehouse has many locations; a location belongs to one warehouse.
- Each warehouse has exactly one `receiving` and one `shipping` location.

---

## Gherkin AC

### US-2.1 — Update company information

#### Scenario: Manager updates company information
*   **Given** I am signed in as manager `mgarcia`
*   **When** I change the company name to `Sooner Supply Co.` and the phone to `4055550100` and click **Save**
*   **Then** the company record is updated
*   **And** reopening the company page shows `Sooner Supply Co.` and `4055550100`

#### Scenario: Company name is required
*   **Given** I am signed in as manager `mgarcia`
*   **When** I clear the company name and click **Save**
*   **Then** the company is not updated
*   **And** I see the message `"Company name is required."`

#### Scenario: Worker cannot update company information
*   **Given** I am signed in as worker `jmiller`
*   **When** I try to update the company name
*   **Then** the system responds `403`

---

### US-2.2 — Add a warehouse

#### Scenario: Manager adds a warehouse
*   **Given** I am signed in as manager `mgarcia`
*   **When** I add a warehouse with code `okc1`, name `Oklahoma City Main`, street `100 Industrial Blvd`, city `Oklahoma City`, state `OK`, and ZIP `73108`
*   **Then** the warehouse is saved with code `OKC1`
*   **And** warehouse `OKC1` has a `RECEIVING` location of type `receiving` and a `SHIPPING` location of type `shipping`

#### Scenario: Manager cannot add a duplicate warehouse code
*   **Given** warehouse `OKC1` exists
*   **When** I add another warehouse with code `OKC1`
*   **Then** the warehouse is not saved
*   **And** I see the message `"Warehouse code already exists."`

#### Scenario: Required warehouse fields are missing
*   **Given** I am signed in as manager `mgarcia`
*   **When** I try to add a warehouse without a name or ZIP code
*   **Then** the warehouse is not saved
*   **And** I see the message `"Code, name, street, city, state, and ZIP are required."`

---

### US-2.3 — Update or deactivate a warehouse

#### Scenario: Manager renames a warehouse
*   **Given** warehouse `OKC1` exists with name `Oklahoma City Main`
*   **When** I change its name to `OKC Distribution Center` and click **Save**
*   **Then** the warehouse list shows `OKC1 — OKC Distribution Center`

#### Scenario: Manager deactivates an empty warehouse
*   **Given** warehouse `TUL1` holds no inventory and has no open orders
*   **When** I deactivate `TUL1`
*   **Then** `TUL1` is marked inactive
*   **And** `TUL1` is not offered when creating a new supplier order

#### Scenario: Manager cannot deactivate a warehouse with inventory
*   **Given** warehouse `OKC1` has 40 cases of `ITM-1001` at location `A-01-01`
*   **When** I try to deactivate `OKC1`
*   **Then** `OKC1` stays active
*   **And** I see the message `"Warehouse still has inventory or open orders."`

---

### US-2.4 — Maintain storage locations

#### Scenario: Manager adds a storage location
*   **Given** warehouse `OKC1` exists
*   **When** I add location `a-01-01` to `OKC1`
*   **Then** location `A-01-01` is saved with type `storage` in `OKC1`

#### Scenario: Same location code is allowed in different warehouses
*   **Given** location `A-01-01` exists in `OKC1`
*   **When** I add location `A-01-01` to `TUL1`
*   **Then** location `A-01-01` is saved in `TUL1`

#### Scenario: Manager cannot add a duplicate location in one warehouse
*   **Given** location `A-01-01` exists in `OKC1`
*   **When** I add location `A-01-01` to `OKC1` again
*   **Then** the location is not saved
*   **And** I see the message `"Location code already exists in this warehouse."`

#### Scenario: Manager cannot deactivate a location holding stock
*   **Given** location `A-01-01` in `OKC1` holds 40 cases of `ITM-1001`
*   **When** I try to deactivate `A-01-01`
*   **Then** the location stays active
*   **And** I see the message `"Location still holds inventory."`

#### Scenario: Automatic dock locations cannot be deactivated
*   **Given** warehouse `OKC1` has its `RECEIVING` location
*   **When** I try to deactivate `RECEIVING`
*   **Then** the location stays active
*   **And** I see the message `"Receiving and shipping locations cannot be changed."`

---

### US-2.5 — Delete a warehouse or location entered in error

#### Scenario: Manager deletes an unused location
*   **Given** location `Z-99-99` in `OKC1` has never held inventory
*   **When** I delete `Z-99-99`
*   **Then** `Z-99-99` no longer appears in the location list

#### Scenario: Manager cannot delete a warehouse that is in use
*   **Given** warehouse `OKC1` has workers assigned to it
*   **When** I try to delete `OKC1`
*   **Then** `OKC1` is not deleted
*   **And** I see the message `"Warehouse is in use. Deactivate it instead."`
