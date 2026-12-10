# Feature: Worker Maintenance

**Feature ID:** 4  
**Branch pattern:** `feature/4-worker-maintenance`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let the manager keep a record of each warehouse worker — name, contact information, home warehouse, and job role — and give each worker a sign-in account for warehouse operations.  
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md), [Feature 2 — Company and Warehouse Maintenance](feature-2-company-and-warehouse-maintenance.md)  
**Related:** Warehouse Manager interview — Manage data: Workers

---

## User Stories

### US-4.1: Add a worker
**As a** manager  
**I want to** add a worker with their name, phone, home warehouse, job role, and hire date, plus a username and starting password  
**So that** the worker can sign in and perform warehouse operations

**Priority:** P1  
**Independent test:** Add worker Jake Miller with username `jmiller`; sign in as `jmiller` and receive role `worker`  
**Acceptance scenarios:** see ### US-4.1 under Gherkin AC

### US-4.2: Update a worker
**As a** manager  
**I want to** update a worker's contact information, home warehouse, or job role  
**So that** assignments and contact details stay accurate

**Priority:** P1  
**Independent test:** Change Jake Miller's job role from `picker` to `shipper` and see the new role on his record  
**Acceptance scenarios:** see ### US-4.2 under Gherkin AC

### US-4.3: Deactivate a worker
**As a** manager  
**I want to** deactivate a worker who has left the company  
**So that** they can no longer sign in, but their past work stays in the history

**Priority:** P1  
**Independent test:** Deactivate Rosa Diaz; sign-in as `rdiaz` is refused and her past receipts still show her name  
**Acceptance scenarios:** see ### US-4.3 under Gherkin AC

### US-4.4: Reset a worker's password
**As a** manager  
**I want to** set a new password for a worker who forgot theirs  
**So that** the worker can get back to work without a new account

**Priority:** P2  
**Independent test:** Reset `jmiller`'s password; the old password fails and the new password signs in  
**Acceptance scenarios:** see ### US-4.4 under Gherkin AC

### US-4.5: View workers by warehouse
**As a** manager  
**I want to** list workers filtered by warehouse and job role  
**So that** I can see who is available for each type of work

**Priority:** P2  
**Independent test:** Filter by warehouse `OKC1` and role `driver` and see only active drivers at `OKC1`  
**Acceptance scenarios:** see ### US-4.5 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Only managers MAY add, update, deactivate, or reset passwords for workers.
- **FR-002**: A worker MUST have a first name, last name, phone, home warehouse, job role, and hire date; email MUST be optional and valid when present.
- **FR-003**: Job role MUST be one of `receiver`, `stocker`, `picker`, `shipper`, or `driver`.
- **FR-004**: Home warehouse MUST be an active warehouse (Feature 2).
- **FR-005**: Hire date MUST NOT be in the future.
- **FR-006**: Adding a worker MUST also create a user account with role `worker` linked to that worker (Feature 1 `users.workerId`), in the same save.
- **FR-007**: The username MUST follow Feature 1 username rules and MUST be unique; a duplicate MUST be rejected with `"Username already exists."` and neither the worker nor the user MUST be saved.
- **FR-008**: The starting or reset password MUST be at least 8 characters and MUST be stored as a bcrypt hash.
- **FR-009**: A worker MUST NOT be deleted; workers MUST be deactivated so that history keeps the worker's name.
- **FR-010**: Deactivating a worker MUST also deactivate the linked user and end any open sessions for that user.
- **FR-011**: A deactivated worker MAY be reactivated by a manager, which MUST reactivate the linked user.
- **FR-012**: A worker MUST NOT be deactivated while assigned as the driver of an active route (Feature 7); the system MUST respond `"Reassign this worker's routes first."`
- **FR-013**: A worker MAY perform warehouse operations only for their home warehouse (enforced in Features 10, 11, 13, 14, and 15).
- **FR-014**: The worker list MUST be sorted by last name, then first name, and MUST be filterable by warehouse, job role, and active status.

---

## Key Entities

- **Worker**: an employee who works in one home warehouse with one job role; has contact details, hire date, and an active flag
- **User** (Feature 1): the sign-in account linked to a worker; role `worker`
- **Warehouse** (Feature 2): the worker's home warehouse

---

## Initial Data Model

### `workers` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `warehouseId` | INTEGER FK | Required; references `warehouses.id`; must be active when assigned |
| `firstName` | STRING(50) | Required; trimmed |
| `lastName` | STRING(50) | Required; trimmed |
| `phone` | STRING(20) | Required; 7+ digits |
| `email` | STRING(254) | Optional; valid email when present |
| `jobRole` | ENUM | Required; `receiver`, `stocker`, `picker`, `shipper`, or `driver` |
| `hireDate` | DATE | Required; not in the future |
| `isActive` | BOOLEAN | Required; default `true` |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

### Changes to `users` (Feature 1)
| Field | Change |
|-------|--------|
| `workerId` | Now set when a worker is added; unique when not null |

### Associations
- A warehouse has many workers; a worker belongs to one warehouse.
- A worker has one user; a user optionally belongs to one worker.

---

## Gherkin AC

### US-4.1 — Add a worker

#### Scenario: Manager adds a worker with a sign-in account
*   **Given** I am signed in as manager `mgarcia`
*   **And** warehouse `OKC1` is active
*   **When** I add worker `Jake` `Miller`, phone `4055550123`, warehouse `OKC1`, job role `picker`, hire date `2026-06-01`, username `jmiller`, and password `Start1234`
*   **Then** worker Jake Miller is saved and active
*   **And** a user `jmiller` with role `worker` is linked to Jake Miller
*   **And** signing in as `jmiller` with `Start1234` succeeds

#### Scenario: Manager cannot reuse a username
*   **Given** user `jmiller` already exists
*   **When** I add worker `Jamie` `Miller` with username `jmiller`
*   **Then** neither the worker nor a user is saved
*   **And** I see the message `"Username already exists."`

#### Scenario: Starting password is too short
*   **Given** I am signed in as manager `mgarcia`
*   **When** I add a worker with password `abc123`
*   **Then** the worker is not saved
*   **And** I see the message `"Password must be at least 8 characters."`

#### Scenario: Required worker fields are missing
*   **Given** I am signed in as manager `mgarcia`
*   **When** I try to add a worker without a job role or warehouse
*   **Then** the worker is not saved
*   **And** I see the message `"Name, phone, warehouse, job role, and hire date are required."`

#### Scenario: Worker cannot add workers
*   **Given** I am signed in as worker `jmiller`
*   **When** I try to add a worker
*   **Then** the system responds `403`

---

### US-4.2 — Update a worker

#### Scenario: Manager changes a worker's job role
*   **Given** Jake Miller is a `picker` at `OKC1`
*   **When** I change his job role to `shipper` and click **Save**
*   **Then** Jake Miller's record shows job role `shipper`

#### Scenario: Worker cannot be moved to an inactive warehouse
*   **Given** warehouse `TUL1` is inactive
*   **When** I change Jake Miller's warehouse to `TUL1`
*   **Then** the change is not saved
*   **And** I see the message `"Choose an active warehouse."`

---

### US-4.3 — Deactivate a worker

#### Scenario: Manager deactivates a worker
*   **Given** Rosa Diaz is an active `receiver` with user `rdiaz`
*   **When** I deactivate Rosa Diaz
*   **Then** Rosa Diaz is marked inactive
*   **And** user `rdiaz` is inactive and any open `rdiaz` session is ended
*   **And** receipts Rosa recorded earlier still show `Rosa Diaz`

#### Scenario: Manager cannot deactivate a driver assigned to a route
*   **Given** Tom Baker is the driver of active route `R-NORTH`
*   **When** I try to deactivate Tom Baker
*   **Then** Tom Baker stays active
*   **And** I see the message `"Reassign this worker's routes first."`

#### Scenario: Workers cannot be deleted
*   **Given** Jake Miller exists
*   **When** I try to delete Jake Miller
*   **Then** the system refuses the delete
*   **And** I see the message `"Workers cannot be deleted. Deactivate the worker instead."`

---

### US-4.4 — Reset a worker's password

#### Scenario: Manager resets a worker's password
*   **Given** worker `jmiller` exists
*   **When** I set `jmiller`'s password to `NewStart99`
*   **Then** signing in as `jmiller` with the old password fails
*   **And** signing in as `jmiller` with `NewStart99` succeeds

---

### US-4.5 — View workers by warehouse

#### Scenario: Manager filters workers by warehouse and role
*   **Given** `OKC1` has active driver Tom Baker, active picker Jake Miller, and inactive driver Sam Ortiz
*   **When** I filter the worker list by warehouse `OKC1`, job role `driver`, and status active
*   **Then** I see only Tom Baker
