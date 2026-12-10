# Feature: Customer Maintenance

**Feature ID:** 6  
**Branch pattern:** `feature/6-customer-maintenance`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Let the manager keep a list of customers with their contact information and delivery address so customer orders can be taken and delivered to the right place.  
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md)  
**Related:** Warehouse Manager interview — Manage data: Customers

---

## User Stories

### US-6.1: Add a customer
**As a** manager  
**I want to** add a customer with a customer number, name, contact person, phone, email, and delivery address  
**So that** I can take orders from that customer and deliver to them

**Priority:** P1  
**Independent test:** Add customer `CUS-500 Edmond Corner Market` and see it in the customer list  
**Acceptance scenarios:** see ### US-6.1 under Gherkin AC

### US-6.2: Update a customer
**As a** manager  
**I want to** update a customer's contact information, delivery address, and delivery instructions  
**So that** drivers deliver to the right place and the right person

**Priority:** P1  
**Independent test:** Change the delivery street for `CUS-500` and see the new address when it is reopened  
**Acceptance scenarios:** see ### US-6.2 under Gherkin AC

### US-6.3: Delete or deactivate a customer
**As a** manager  
**I want to** delete a customer entered in error, or deactivate a customer we no longer serve  
**So that** only current customers can place new orders

**Priority:** P2  
**Independent test:** Delete an unused customer; deactivate a customer with order history and see it hidden on new orders  
**Acceptance scenarios:** see ### US-6.3 under Gherkin AC

### US-6.4: Find customers
**As a** manager  
**I want to** search customers by customer number, name, or city  
**So that** I can quickly pull up a customer when they call with an order

**Priority:** P2  
**Independent test:** Search `edmond` and see `CUS-500` in the results  
**Acceptance scenarios:** see ### US-6.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Only managers MAY add, update, deactivate, delete, or search customers.
- **FR-002**: A customer MUST have a customer number, name, phone, and a delivery address (street, city, state, ZIP). Contact name, email, and delivery instructions MUST be optional. Email MUST be valid when present.
- **FR-003**: Customer number MUST be trimmed, stored uppercase, and unique; a duplicate MUST be rejected with `"Customer number already exists."`
- **FR-004**: Customer number MUST NOT be changed after the customer is saved.
- **FR-005**: State MUST be a two-letter code and ZIP MUST be 5 digits or 5+4 digits (`73034` or `73034-1234`).
- **FR-006**: Changing a customer's delivery address MUST NOT change the address on orders that have already shipped (Feature 14).
- **FR-007**: A customer MUST NOT be deleted once it has any customer order or route stop; the system MUST respond `"Customer is in use. Deactivate it instead."`
- **FR-008**: A customer MUST NOT be deactivated while it has customer orders that are not `delivered` or `cancelled`; the system MUST respond `"Customer has open orders."`
- **FR-009**: Inactive customers MUST NOT be offered on new customer orders, but MUST remain in history and reports.
- **FR-010**: Customer search MUST match customer number, name, or city, case-insensitive, partial text; results MUST be sorted by name.

---

## Key Entities

- **Customer**: a business that orders items from the warehouse; has a unique customer number, name, contact details, delivery address, optional delivery instructions, and an active flag. A customer is placed on a delivery Route (Feature 7) and places Customer Orders (Feature 12)

---

## Initial Data Model

### `customers` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `customerNumber` | STRING(20) | Required, unique; uppercase; cannot change after create |
| `name` | STRING(100) | Required |
| `contactName` | STRING(100) | Optional |
| `phone` | STRING(20) | Required; 7+ digits |
| `email` | STRING(254) | Optional; valid email when present |
| `street` | STRING(100) | Required; delivery address |
| `city` | STRING(50) | Required |
| `state` | STRING(2) | Required; two-letter code |
| `zip` | STRING(10) | Required; `NNNNN` or `NNNNN-NNNN` |
| `deliveryInstructions` | STRING(500) | Optional (e.g. "Use back dock") |
| `isActive` | BOOLEAN | Required; default `true` |
| `createdAt` / `updatedAt` | DATETIME | Timestamps |

---

## Gherkin AC

### US-6.1 — Add a customer

#### Scenario: Manager adds a customer
*   **Given** I am signed in as manager `mgarcia`
*   **When** I add customer number `cus-500`, name `Edmond Corner Market`, phone `4055550500`, street `12 Main St`, city `Edmond`, state `OK`, and ZIP `73034`
*   **Then** customer `CUS-500` is saved and active
*   **And** it appears in the customer list

#### Scenario: Manager cannot add a duplicate customer number
*   **Given** customer `CUS-500` exists
*   **When** I add another customer with number `CUS-500`
*   **Then** the customer is not saved
*   **And** I see the message `"Customer number already exists."`

#### Scenario: Delivery address is required
*   **Given** I am signed in as manager `mgarcia`
*   **When** I try to add a customer without a street or ZIP
*   **Then** the customer is not saved
*   **And** I see the message `"Customer number, name, phone, and delivery address are required."`

#### Scenario: Invalid ZIP code is rejected
*   **Given** I am signed in as manager `mgarcia`
*   **When** I add a customer with ZIP `7303`
*   **Then** the customer is not saved
*   **And** I see the message `"Enter a valid ZIP code."`

#### Scenario: Worker cannot add a customer
*   **Given** I am signed in as worker `jmiller`
*   **When** I try to add a customer
*   **Then** the system responds `403`

---

### US-6.2 — Update a customer

#### Scenario: Manager updates a delivery address and instructions
*   **Given** customer `CUS-500` has street `12 Main St`
*   **When** I change the street to `40 Broadway` and the delivery instructions to `Use back dock` and click **Save**
*   **Then** reopening `CUS-500` shows `40 Broadway` and `Use back dock`

#### Scenario: Shipped orders keep the old address
*   **Given** order `CO-000001` for `CUS-500` shipped to `12 Main St`
*   **When** I change `CUS-500`'s street to `40 Broadway`
*   **Then** order `CO-000001` still shows delivery street `12 Main St`

---

### US-6.3 — Delete or deactivate a customer

#### Scenario: Manager deletes an unused customer
*   **Given** customer `CUS-999` has no orders and is on no route
*   **When** I delete `CUS-999`
*   **Then** `CUS-999` no longer appears in the customer list

#### Scenario: Manager cannot delete a customer with orders
*   **Given** customer `CUS-500` has order `CO-000001`
*   **When** I try to delete `CUS-500`
*   **Then** `CUS-500` is not deleted
*   **And** I see the message `"Customer is in use. Deactivate it instead."`

#### Scenario: Manager cannot deactivate a customer with open orders
*   **Given** customer `CUS-500` has order `CO-000002` in status `picking`
*   **When** I try to deactivate `CUS-500`
*   **Then** `CUS-500` stays active
*   **And** I see the message `"Customer has open orders."`

---

### US-6.4 — Find customers

#### Scenario: Manager searches customers by city
*   **Given** `CUS-500 Edmond Corner Market` in `Edmond` and `CUS-501 Norman Family Grocery` in `Norman` exist
*   **When** I search for `edmond`
*   **Then** I see `CUS-500`
*   **And** I do not see `CUS-501`
