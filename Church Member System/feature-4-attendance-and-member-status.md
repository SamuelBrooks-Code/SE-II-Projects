# Feature: Attendance and Member Status

**Feature ID:** 4  
**Branch pattern:** `feature/4-attendance-and-member-status`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Teachers and front desk record attendance separately for the main service, the kids service, and classes, using faculty or visitor ID cards when a person has one, and leadership can mark members active or inactive from that attendance.  
**Depends on:** [Feature 2 — Signup, Guests, and ID Cards](feature-2-signup-guests-and-id-cards.md), [Feature 3 — Classes](feature-3-classes.md)  
**Related:** Interview with Prof. North (church leadership), in class

---

## User Stories

### US-4.1: Take attendance for a service or class
**As a** teacher or front-desk worker  
**I want to** mark who was present at the main service, the kids service, or a class  
**So that** the church has a separate record for each gathering

**Priority:** P1  
**Independent test:** Record main-service attendance and kids-service attendance on the same date; each list shows only the people marked for that gathering  
**Acceptance scenarios:** see ### US-4.1 under Gherkin AC

### US-4.2: Check someone in with an ID card
**As a** front-desk worker  
**I want to** mark a faculty member or visitor present by entering the ID card number  
**So that** attendance is faster and tied to the right person

**Priority:** P1  
**Independent test:** Enter an active card number on a service attendance page; that person is marked present and the card number is stored with the mark  
**Acceptance scenarios:** see ### US-4.2 under Gherkin AC

### US-4.3: See who is active or inactive
**As a** church leader  
**I want** members who stop attending the main service to be flagged inactive, and I want to toggle that status  
**So that** the directory shows who is still participating

**Priority:** P1  
**Independent test:** A member with four missed main services is flagged inactive; a leader toggles them back to active and the profile shows the manual change  
**Acceptance scenarios:** see ### US-4.3 under Gherkin AC

---

## Functional Requirements

- **FR-001**: An attendance session MUST be one of `main_service`, `kids_service`, or `class`.
- **FR-002**: A class session MUST name an existing class. Main service and kids service MUST NOT require a class.
- **FR-003**: A session MUST have a date. Two sessions of the same type, class, and date MUST NOT both exist. Main service and kids service on the same date MUST both be allowed.
- **FR-004**: A teacher MUST be able to record attendance for a class they teach. A teacher MUST NOT record main-service or kids-service attendance unless they are also a front-desk worker or leader.
- **FR-005**: A front-desk worker and a church leader MUST be able to record attendance for main service, kids service, and any class.
- **FR-006**: Each person MUST appear at most once in a session, as `present` or `absent`.
- **FR-007**: Main service and kids service MUST start with nobody marked present. A class session MUST start with that class roster, unmarked until the teacher sets present or absent.
- **FR-008**: A worker MUST be able to add any saved person to a main-service or kids-service session.
- **FR-009**: Entering an active ID card number during attendance MUST mark that card's person present and MUST store the card id on the attendance row.
- **FR-010**: An unknown or inactive card number MUST NOT mark anyone present.
- **FR-011**: Every person MUST have `participation_status` of `active` or `inactive`. New members, faculty, and visitors start as `active`. Guests start as `inactive`.
- **FR-012**: After each saved main-service session, the system MUST flag a member inactive when that member was absent for that session and for the three main services immediately before it (four missed main services in a row).
- **FR-013**: The automatic flag MUST set `status_source` to `attendance` and MUST NOT change someone the leader has manually set to `active` during the current date.
- **FR-014**: A church leader MUST be able to toggle a person between `active` and `inactive`. A manual toggle MUST set `status_source` to `manual` and record the time.
- **FR-015**: The people list MUST be filterable by active and inactive.
- **FR-016**: Members MUST be able to see their own attendance history. They MUST NOT change attendance or another person's status.

---

## Initial Data Model

### `attendance_sessions` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `session_type` | STRING | Required; `main_service`, `kids_service`, or `class` |
| `class_id` | INTEGER FK | Required when `session_type` is `class`; otherwise empty; references `classes.id` |
| `held_on` | DATE | Required |
| `recorded_by_person_id` | INTEGER FK | Required; references `people.id` |

### `attendance_marks` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `session_id` | INTEGER FK | Required; references `attendance_sessions.id` |
| `person_id` | INTEGER FK | Required; references `people.id` |
| `status` | STRING | Required; `present` or `absent` |
| `id_card_id` | INTEGER FK | Optional; references `id_cards.id` when checked in by card |

### `people` additions
| Field | Type | Rules |
|-------|------|-------|
| `participation_status` | STRING | Required; `active` or `inactive` |
| `status_source` | STRING | Required; `manual` or `attendance` |
| `status_changed_at` | DATETIME | Set whenever status changes |

### Associations
- A session has many marks.
- A mark belongs to one person and one session.
- Unique pair of `session_id` and `person_id`.
- Unique combination of `session_type`, `class_id`, and `held_on`, treating empty class as one value for service sessions.
- A mark may point at the ID card used for check-in.

---

## Gherkin AC

### US-4.1 — Take attendance for a service or class

#### Scenario: Main service and kids service are recorded separately
*   **Given** I am signed in as a front-desk worker
*   **And** `Ada Okoye` and `Mia Okoye` exist
*   **When** I mark Ada present for main service on `2026-12-06`
*   **And** I mark Mia present for kids service on `2026-12-06`
*   **Then** the main service list shows Ada present and does not show Mia as present
*   **And** the kids service list shows Mia present and does not show Ada as present

#### Scenario: Teacher records class attendance
*   **Given** I am signed in as Ruth Hale, teacher of `Bible Basics 1`
*   **And** Ben Carter is a student in that class
*   **When** I mark Ben present for class `Bible Basics 1` on `2026-12-06`
*   **Then** that class session shows Ben present

#### Scenario: Teacher cannot take main-service attendance
*   **Given** I am signed in as a teacher who is not front desk or a leader
*   **When** I try to save main-service attendance
*   **Then** the main-service session is not saved
*   **And** I see a message that I cannot record that attendance

---

### US-4.2 — Check someone in with an ID card

#### Scenario: Active visitor card marks the visitor present
*   **Given** Sam Lee has active visitor card `VIS-2001`
*   **And** I am recording main service for today
*   **When** I enter `VIS-2001`
*   **Then** Sam Lee is marked present
*   **And** the attendance row stores card `VIS-2001`

#### Scenario: Inactive card does not check anyone in
*   **Given** card `FAC-1001` is inactive
*   **When** I enter `FAC-1001` during attendance
*   **Then** nobody is marked present from that entry
*   **And** I see a message that the card is not active

---

### US-4.3 — See who is active or inactive

#### Scenario: Four missed main services flag a member inactive
*   **Given** member Ben Carter was absent for the last three main services
*   **When** a front-desk worker saves today's main service with Ben absent
*   **Then** Ben's participation status is `inactive`
*   **And** the status source is `attendance`

#### Scenario: Leader toggles a member back to active
*   **Given** Ben Carter is inactive because of attendance
*   **And** I am signed in as a church leader
*   **When** I toggle Ben to active
*   **Then** Ben's profile shows `active`
*   **And** the status source is `manual`

#### Scenario: A member cannot change status
*   **Given** I am signed in as member Ada Okoye
*   **When** I try to toggle my status to inactive
*   **Then** my status stays unchanged
*   **And** I see a message that only a leader can change active status
