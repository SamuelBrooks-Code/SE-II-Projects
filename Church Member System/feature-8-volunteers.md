# Feature: Volunteers

**Feature ID:** 8  
**Branch pattern:** `feature/8-volunteers`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Church leadership tracks who volunteers and when they are available so the church can ask the right people to help.  
**Depends on:** [Feature 1 — Member Profiles](feature-1-member-profiles.md)  
**Related:** Interview with Prof. North (church leadership), in class

---

## User Stories

### US-8.1: Record a volunteer
**As a** church leader  
**I want to** mark a person as a volunteer and note how they help  
**So that** the church has a list of people who serve

**Priority:** P1  
**Independent test:** Mark a member as a volunteer with a help note; the volunteer list shows that person and note  
**Acceptance scenarios:** see ### US-8.1 under Gherkin AC

### US-8.2: Record when a volunteer is available
**As a** volunteer  
**I want to** enter the days and times I can help  
**So that** leaders do not schedule me when I am unavailable

**Priority:** P1  
**Independent test:** Add two availability blocks for one volunteer; the volunteer page shows both day and time ranges  
**Acceptance scenarios:** see ### US-8.2 under Gherkin AC

### US-8.3: Find volunteers who can help at a time
**As a** church leader  
**I want to** see which volunteers are available on a chosen day and time  
**So that** I can fill a need without calling everyone

**Priority:** P1  
**Independent test:** Search Sunday at 9:00 AM and see only volunteers whose saved availability covers that time  
**Acceptance scenarios:** see ### US-8.3 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A church leader MUST be able to mark an existing person as a volunteer and remove that mark.
- **FR-002**: A volunteer record MUST include an optional note, max 300 characters, describing how the person helps.
- **FR-003**: A person MUST have at most one volunteer record.
- **FR-004**: A volunteer MUST be able to add, edit, and remove their own availability blocks.
- **FR-005**: A church leader MUST be able to add, edit, and remove availability for any volunteer.
- **FR-006**: An availability block MUST have a day (`Sunday` through `Saturday`), a start time, and an end time.
- **FR-007**: The end time MUST be later than the start time on the same day. Overnight blocks MUST be entered as two days.
- **FR-008**: Availability blocks for the same volunteer MUST NOT overlap on the same day.
- **FR-009**: A leader MUST be able to search by day and time and see volunteers whose block covers that time, including a block that starts at that time.
- **FR-010**: The search result MUST show the volunteer's name, phone, help note, and the matching time block.
- **FR-011**: A volunteer MUST be able to see their own record and availability. A volunteer MUST NOT see other volunteers' phone numbers in the search results.
- **FR-012**: Removing a volunteer MUST also remove that person's availability blocks.

---

## Initial Data Model

### `volunteers` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `person_id` | INTEGER FK | Required; unique; references `people.id` |
| `help_note` | STRING | Optional; max 300 |
| `created_at` | DATETIME | Set when the person is marked as a volunteer |

### `volunteer_availability` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `volunteer_id` | INTEGER FK | Required; references `volunteers.id`; removed when the volunteer is removed |
| `day_of_week` | STRING | Required; `Sunday`, `Monday`, `Tuesday`, `Wednesday`, `Thursday`, `Friday`, or `Saturday` |
| `starts_at` | TIME | Required |
| `ends_at` | TIME | Required; later than `starts_at` |

### Associations
- A person has at most one volunteer record.
- A volunteer has many availability blocks.
- Overlapping blocks for the same volunteer and day are rejected.

---

## Gherkin AC

### US-8.1 — Record a volunteer

#### Scenario: Leader adds a volunteer and a help note
*   **Given** I am signed in as a church leader
*   **And** `Ada Okoye` exists
*   **When** I mark Ada as a volunteer with note `Greeter and coffee`
*   **Then** the volunteer list shows Ada Okoye and `Greeter and coffee`

#### Scenario: The same person is not added twice
*   **Given** Ada Okoye is already a volunteer
*   **When** I try to mark Ada as a volunteer again
*   **Then** a second volunteer record is not created
*   **And** I see a message that Ada is already a volunteer

---

### US-8.2 — Record when a volunteer is available

#### Scenario: Volunteer adds two times they can help
*   **Given** I am signed in as volunteer Ada Okoye
*   **When** I add Sunday from `8:30 AM` to `12:00 PM`
*   **And** I add Wednesday from `6:00 PM` to `8:00 PM`
*   **Then** my volunteer page shows both Sunday and Wednesday blocks

#### Scenario: Overlapping times are rejected
*   **Given** Ada is available Sunday from `8:30 AM` to `12:00 PM`
*   **When** I try to add Sunday from `11:00 AM` to `1:00 PM`
*   **Then** the new block is not saved
*   **And** I see a message that the times overlap

#### Scenario: End time must be after start time
*   **Given** I am signed in as volunteer Ada Okoye
*   **When** I try to add Monday from `5:00 PM` to `4:00 PM`
*   **Then** the block is not saved
*   **And** I see a message that the end time must be later than the start time

---

### US-8.3 — Find volunteers who can help at a time

#### Scenario: Leader finds volunteers available at a chosen time
*   **Given** Ada Okoye is available Sunday `8:30 AM` to `12:00 PM` and helps as `Greeter and coffee`
*   **And** Ben Carter is available Sunday `1:00 PM` to `3:00 PM`
*   **When** I search Sunday at `9:00 AM`
*   **Then** I see Ada Okoye, her phone, `Greeter and coffee`, and `8:30 AM` to `12:00 PM`
*   **And** I do not see Ben Carter

#### Scenario: A volunteer does not see another volunteer's phone in search
*   **Given** I am signed in as volunteer Ada Okoye
*   **When** I search Sunday at `1:00 PM`
*   **Then** I do not see Ben Carter's phone number
