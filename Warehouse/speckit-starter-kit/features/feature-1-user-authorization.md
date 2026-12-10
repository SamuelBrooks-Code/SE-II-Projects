# Feature: User Authorization

**Feature ID:** 1  
**Branch pattern:** `feature/1-user-authorization`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Control who can use the warehouse system by identity and role so managers can maintain data and view reports while warehouse workers perform day-to-day warehouse operations.  
**Depends on:** None  
**Related:** Warehouse Manager interview (SE II — Requirements Specs, Warehouse System Features and Functions)

---

## User Stories

### US-1.1: Sign in
**As a** manager or warehouse worker  
**I want to** sign in with my username and password  
**So that** I can use the warehouse functions allowed for my role

**Priority:** P1  
**Independent test:** Sign in with a seeded manager's credentials and receive a session that reports the `manager` role  
**Acceptance scenarios:** see ### US-1.1 under Gherkin AC

### US-1.2: Sign out
**As a** signed-in user  
**I want to** sign out  
**So that** no one else can use my account on a shared warehouse computer or scanner

**Priority:** P1  
**Independent test:** Sign in, sign out, then try to open a protected page and be sent back to sign in  
**Acceptance scenarios:** see ### US-1.2 under Gherkin AC

### US-1.3: Restrict functions by role
**As a** manager  
**I want** data maintenance, supplier ordering, and reports limited to managers  
**So that** workers cannot change master data or see management reports

**Priority:** P1  
**Independent test:** A worker session is refused a manager-only function; a manager session is allowed the same function  
**Acceptance scenarios:** see ### US-1.3 under Gherkin AC

### US-1.4: Block unauthenticated access
**As the** application  
**I want to** refuse every protected page and request when no one is signed in  
**So that** warehouse data is never visible or changeable anonymously

**Priority:** P1  
**Independent test:** Request the item list without a session and receive a sign-in redirect / `401`  
**Acceptance scenarios:** see ### US-1.4 under Gherkin AC

### US-1.5: Block inactive accounts
**As a** manager  
**I want** deactivated accounts to be unable to sign in  
**So that** people who no longer work at the warehouse lose access immediately

**Priority:** P2  
**Independent test:** Deactivate a user, then attempt to sign in with that user's correct password and be refused  
**Acceptance scenarios:** see ### US-1.5 under Gherkin AC

---

## Functional Requirements

- **FR-001**: System MUST authenticate users with a username and password.
- **FR-002**: Usernames MUST be trimmed and stored in lowercase; sign-in MUST match usernames case-insensitively.
- **FR-003**: Passwords MUST be stored only as a bcrypt hash; the hash MUST NOT be returned to the client.
- **FR-004**: A blank username or password MUST be rejected with `"Username and password are required."`
- **FR-005**: An unknown username or wrong password MUST be rejected with `"Invalid username or password."` without revealing which field was wrong.
- **FR-006**: Every user MUST have exactly one role: `manager` or `worker`.
- **FR-007**: A successful sign-in MUST create a session that expires 24 hours after sign-in.
- **FR-008**: Sign out MUST end the current session so its token can no longer be used.
- **FR-009**: Every protected page and request MUST require a valid, unexpired session; otherwise the system MUST respond `401` and the UI MUST return to the sign-in page.
- **FR-010**: Manager-only functions (company, warehouse, item, worker, supplier, customer, route maintenance; supplier orders; customer order entry; reports) MUST be refused for the `worker` role with `"You do not have permission to perform this action."` (`403`).
- **FR-011**: The role used for permission checks MUST be read from the stored user record, never from data sent by the client.
- **FR-012**: An inactive user MUST NOT be able to sign in, and MUST be rejected with `"This account is inactive."`
- **FR-013**: An initial manager account MUST be created by a seed script so the warehouse can sign in before any workers exist.

---

## Key Entities

- **User**: a person who can sign in; has a username, a hashed password, a role (`manager` or `worker`), and an active flag; a worker user links to one Worker record (Feature 4)
- **Session**: a sign-in record that ties a token to one user until it expires or the user signs out

---

## Initial Data Model

### `users` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `username` | STRING(50) | Required, unique; trimmed; stored lowercase |
| `password` | STRING(255) | Required; bcrypt hash only |
| `role` | ENUM | Required; `manager` or `worker` |
| `workerId` | INTEGER FK | Nullable; references `workers.id` (set in Feature 4); null for managers without a worker record |
| `isActive` | BOOLEAN | Required; default `true` |
| `createdAt` | DATETIME | Set on create |
| `updatedAt` | DATETIME | Set on update |

### `sessions` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `token` | STRING(255) | Required, unique |
| `userId` | INTEGER FK | Required; references `users.id` |
| `expirationDate` | DATETIME | Required; sign-in time + 24 hours |
| `createdAt` | DATETIME | Set on create |

### Associations
- A user has many sessions; a session belongs to one user.
- A user optionally belongs to one worker (Feature 4).

---

## Gherkin AC

### US-1.1 — Sign in

#### Scenario: Manager signs in with valid credentials
*   **Given** a user exists with username `mgarcia`, a known password, and role `manager`
*   **When** I enter username `mgarcia` and the correct password and click **Sign in**
*   **Then** a session is created for `mgarcia`
*   **And** the response includes `userId`, `username`, `role` `manager`, and a session token
*   **And** the response does not include the password hash

#### Scenario: Username is matched without regard to case
*   **Given** a user exists with username `mgarcia`
*   **When** I sign in with username `  MGarcia ` and the correct password
*   **Then** I am signed in as `mgarcia`

#### Scenario: User signs in with an incorrect password
*   **Given** a user exists with username `mgarcia`
*   **When** I sign in with username `mgarcia` and an incorrect password
*   **Then** no session is created
*   **And** I see the message `"Invalid username or password."`

#### Scenario: User signs in with an unknown username
*   **Given** no user exists with username `nobody`
*   **When** I sign in with username `nobody` and any password
*   **Then** no session is created
*   **And** I see the message `"Invalid username or password."`

#### Scenario: User submits blank credentials
*   **Given** I am on the sign-in page
*   **When** I leave the username or password blank and click **Sign in**
*   **Then** no session is created
*   **And** I see the message `"Username and password are required."`

---

### US-1.2 — Sign out

#### Scenario: Signed-in user signs out
*   **Given** I am signed in as `mgarcia`
*   **When** I click **Sign out**
*   **Then** my session is ended
*   **And** I am returned to the sign-in page

#### Scenario: Ended session cannot be reused
*   **Given** I signed in as `mgarcia` and then signed out
*   **When** a request is sent with my old session token
*   **Then** the system responds `401`

---

### US-1.3 — Restrict functions by role

#### Scenario: Manager opens a manager-only function
*   **Given** I am signed in as manager `mgarcia`
*   **When** I open item maintenance
*   **Then** I see the item list

#### Scenario: Worker is refused a manager-only function
*   **Given** I am signed in as worker `jmiller`
*   **When** I try to add an item
*   **Then** the system responds `403`
*   **And** I see the message `"You do not have permission to perform this action."`
*   **And** no item is saved

#### Scenario: Role sent by the client is ignored
*   **Given** I am signed in as worker `jmiller`
*   **When** I send a request to a manager-only function that includes `role: "manager"` in the body
*   **Then** the system responds `403`

---

### US-1.4 — Block unauthenticated access

#### Scenario: Anonymous request is refused
*   **Given** I am not signed in
*   **When** I request the item list
*   **Then** the system responds `401`

#### Scenario: Anonymous visitor is sent to sign in
*   **Given** I am not signed in
*   **When** I open the inventory page in the browser
*   **Then** I am redirected to the sign-in page

#### Scenario: Expired session is refused
*   **Given** my session was created more than 24 hours ago
*   **When** I request the item list with that session token
*   **Then** the system responds `401`

---

### US-1.5 — Block inactive accounts

#### Scenario: Inactive user cannot sign in
*   **Given** user `rdiaz` exists and is inactive
*   **When** I sign in as `rdiaz` with the correct password
*   **Then** no session is created
*   **And** I see the message `"This account is inactive."`
