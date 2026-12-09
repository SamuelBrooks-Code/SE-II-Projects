# Feature: Substitutes

**Feature ID:** 6  
**Branch pattern:** `feature/6-substitutes`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Church leadership assigns a substitute bus driver or a substitute teacher for a specific date when the usual person cannot serve.  
**Depends on:** [Feature 3 — Classes](feature-3-classes.md), [Feature 5 — Bus Routes](feature-5-bus-routes.md)  
**Related:** Interview with Prof. North (church leadership), in class

---

## User Stories

### US-6.1: Assign a substitute driver
**As a** church leader  
**I want to** name a substitute driver for a route on a date  
**So that** the route still has a driver when the usual driver is unavailable

**Priority:** P1  
**Independent test:** Assign a substitute for one date; that person can see the rider list on that date, and the usual driver is shown as covered  
**Acceptance scenarios:** see ### US-6.1 under Gherkin AC

### US-6.2: Assign a substitute teacher
**As a** church leader  
**I want to** name a substitute teacher for a class on a date  
**So that** the class still has a teacher and that person can take class attendance

**Priority:** P1  
**Independent test:** Assign a substitute teacher for one class date; that person can open the class roster and record attendance for that date only  
**Acceptance scenarios:** see ### US-6.2 under Gherkin AC

### US-6.3: Remove a substitute assignment
**As a** church leader  
**I want to** cancel a substitute assignment  
**So that** the usual driver or teacher stays responsible when the absence is called off

**Priority:** P2  
**Independent test:** Cancel a substitute for a future date; the substitute no longer sees that route or class, and the usual person still does  
**Acceptance scenarios:** see ### US-6.3 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A church leader MUST be able to create a substitute assignment of type `driver` or `teacher`.
- **FR-002**: A driver substitute MUST name a route, the usual driver, the substitute person, and the date covered.
- **FR-003**: A teacher substitute MUST name a class, the usual teacher, the substitute person, and the date covered.
- **FR-004**: The usual person MUST already be the driver of that route or a teacher of that class.
- **FR-005**: The substitute MUST be a different person from the usual person.
- **FR-006**: A route MUST have at most one driver substitute on a given date. A class MUST have at most one teacher substitute on a given date.
- **FR-007**: On the covered date, the substitute driver MUST be able to view that route's distance, time, and rider names and addresses, using the same rules as the usual driver.
- **FR-008**: On dates that are not covered, the substitute driver MUST NOT gain access to that route.
- **FR-009**: On the covered date, the substitute teacher MUST be able to view that class roster and record class attendance for that date.
- **FR-010**: The substitute teacher MUST NOT edit the class roster and MUST NOT record attendance for other dates.
- **FR-011**: The usual driver or teacher MUST still be able to view their route or class. The page MUST show the substitute's name and the covered date.
- **FR-012**: A church leader MUST be able to cancel a substitute assignment that has not already been used to save attendance. If attendance was saved by that substitute, the assignment MUST stay, with a note that it was used.
- **FR-013**: Members who are not the substitute or the usual person MUST NOT create or view substitute assignments, except a rider may see the driver name for their own route on that date.

---

## Initial Data Model

### `substitutes` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `coverage_type` | STRING | Required; `driver` or `teacher` |
| `route_id` | INTEGER FK | Required for `driver`; empty for `teacher`; references `bus_routes.id` |
| `class_id` | INTEGER FK | Required for `teacher`; empty for `driver`; references `classes.id` |
| `usual_person_id` | INTEGER FK | Required; references `people.id` |
| `substitute_person_id` | INTEGER FK | Required; references `people.id`; different from `usual_person_id` |
| `covers_on` | DATE | Required |
| `status` | STRING | Required; `scheduled` or `used`; default `scheduled` |
| `created_at` | DATETIME | Set when the assignment is created |

### Associations
- A substitute assignment belongs to either one route or one class.
- It belongs to a usual person and a substitute person.
- Unique combination of `route_id` and `covers_on` when the route is set.
- Unique combination of `class_id` and `covers_on` when the class is set.

---

## Gherkin AC

### US-6.1 — Assign a substitute driver

#### Scenario: Substitute driver can see the route on the covered date
*   **Given** Jon Hale drives `North Loop` and Ada Okoye is a rider at `10 Oak St, Edmond`
*   **And** `Pat Nguyen` exists
*   **When** a leader assigns Pat Nguyen as substitute driver of `North Loop` on `2026-12-13`
*   **Then** Pat Nguyen can open `North Loop` on `2026-12-13` and see `10 Oak St, Edmond`
*   **And** the route shows Jon Hale as the usual driver and Pat Nguyen as the substitute

#### Scenario: Substitute driver has no access on another date
*   **Given** Pat Nguyen is the substitute driver of `North Loop` only on `2026-12-13`
*   **When** Pat Nguyen opens the route for `2026-12-20`
*   **Then** Pat does not see the rider addresses
*   **And** I see a message that Pat is not the driver on that date

#### Scenario: The usual driver cannot be their own substitute
*   **Given** Jon Hale drives `North Loop`
*   **When** a leader tries to assign Jon Hale as the substitute driver on `2026-12-13`
*   **Then** the assignment is not saved
*   **And** I see a message that the substitute must be a different person

---

### US-6.2 — Assign a substitute teacher

#### Scenario: Substitute teacher records class attendance for that date
*   **Given** Ruth Hale teaches `Bible Basics 1`
*   **And** Ben Carter is a student in that class
*   **And** `Nora Bennett` is the substitute teacher on `2026-12-13`
*   **When** Nora Bennett marks Ben present for `Bible Basics 1` on `2026-12-13`
*   **Then** the class attendance for `2026-12-13` shows Ben present
*   **And** the substitute assignment status is `used`

#### Scenario: Substitute teacher cannot record a different date
*   **Given** Nora Bennett is the substitute teacher only on `2026-12-13`
*   **When** Nora tries to save class attendance for `2026-12-20`
*   **Then** that attendance is not saved
*   **And** I see a message that Nora is not the teacher on that date

---

### US-6.3 — Remove a substitute assignment

#### Scenario: Leader cancels a scheduled substitute
*   **Given** Pat Nguyen is a scheduled substitute driver for `North Loop` on `2026-12-13`
*   **And** Pat has not saved attendance
*   **When** a leader cancels that assignment
*   **Then** Pat Nguyen can no longer open `North Loop`
*   **And** Jon Hale remains the driver

#### Scenario: A used substitute assignment stays on record
*   **Given** Nora Bennett's teacher substitute assignment is `used` because attendance was saved
*   **When** a leader tries to cancel it
*   **Then** the assignment remains
*   **And** I see a message that the substitute assignment was already used
