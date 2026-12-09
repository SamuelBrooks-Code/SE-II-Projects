# Feature: Announcements and Meal Menu

**Feature ID:** 7  
**Branch pattern:** `feature/7-announcements-and-meal-menu`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Church leadership publishes weekly announcements, cancellation announcements, and the meal menu so people can see what is happening and what is being served.  
**Depends on:** [Feature 1 — Member Profiles](feature-1-member-profiles.md)  
**Related:** Interview with Prof. North (church leadership), in class

---

## User Stories

### US-7.1: Post a weekly announcement
**As a** church leader  
**I want to** post a weekly announcement with a title and message  
**So that** members see the news for that week in one place

**Priority:** P1  
**Independent test:** Post a weekly announcement; a signed-in member sees the title and message on the announcements page  
**Acceptance scenarios:** see ### US-7.1 under Gherkin AC

### US-7.2: Post a cancellation
**As a** church leader  
**I want to** post a cancellation for a service, class, or event on a date  
**So that** people do not show up when something is called off

**Priority:** P1  
**Independent test:** Post a cancellation for a named gathering and date; members see it labeled as a cancellation above the weekly news  
**Acceptance scenarios:** see ### US-7.2 under Gherkin AC

### US-7.3: Publish the meal menu
**As a** church leader  
**I want to** enter what is being served on a date  
**So that** people know the meal before they arrive

**Priority:** P2  
**Independent test:** Add two menu items for a date; a member sees both items under that date and does not see another date's items  
**Acceptance scenarios:** see ### US-7.3 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A church leader MUST be able to create, edit, and remove announcements.
- **FR-002**: An announcement MUST be either `weekly` or `cancellation`.
- **FR-003**: Every announcement MUST have a title (max 120) and a message (max 2000). Both MUST be trimmed and MUST NOT be empty.
- **FR-004**: A weekly announcement MUST have the week start date, which MUST be a Sunday.
- **FR-005**: A cancellation MUST name what is cancelled (max 120) and the date it was scheduled.
- **FR-006**: The announcements page MUST list cancellations for today and future dates first, then weekly announcements for the current week.
- **FR-007**: Past cancellations MUST remain readable when a member chooses to view earlier announcements.
- **FR-008**: A church leader MUST be able to add, edit, and remove menu items.
- **FR-009**: A menu item MUST have the date served, a food name (max 80), and an optional description (max 300).
- **FR-010**: The menu page MUST group items by date, soonest date first, and MUST show the current week by default.
- **FR-011**: Signed-in members, guests with accounts, teachers, and drivers MUST be able to read announcements and the menu.
- **FR-012**: Only a church leader MUST be able to publish or edit announcements and menu items.
- **FR-013**: A leader MUST be able to correct a cancellation or menu item after it is posted, and the page MUST show the updated text.

---

## Initial Data Model

### `announcements` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `kind` | STRING | Required; `weekly` or `cancellation` |
| `title` | STRING | Required; trimmed; max 120 |
| `message` | STRING | Required; trimmed; max 2000 |
| `week_start_on` | DATE | Required for `weekly`; must be a Sunday; empty for `cancellation` |
| `cancelled_item` | STRING | Required for `cancellation`; max 120; empty for `weekly` |
| `scheduled_on` | DATE | Required for `cancellation`; empty for `weekly` |
| `created_at` | DATETIME | Set when posted |
| `updated_at` | DATETIME | Set when edited |

### `menu_items` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `served_on` | DATE | Required |
| `name` | STRING | Required; trimmed; max 80 |
| `description` | STRING | Optional; max 300 |

### Associations
- Announcements stand alone and are read by any signed-in person.
- Menu items stand alone and are grouped by `served_on`.
- No link to a person is required to read them.

---

## Gherkin AC

### US-7.1 — Post a weekly announcement

#### Scenario: Member sees this week's announcement
*   **Given** I am signed in as a church leader
*   **When** I post a weekly announcement titled `Potluck` with message `Bring a side dish.` for the week of `2026-12-06`
*   **Then** a signed-in member who opens announcements during that week sees `Potluck` and `Bring a side dish.`

#### Scenario: A blank announcement is rejected
*   **Given** I am signed in as a church leader
*   **When** I try to post a weekly announcement with an empty message
*   **Then** the announcement is not saved
*   **And** I see a message that the title and message are required

#### Scenario: A member cannot post news
*   **Given** I am signed in as a member
*   **When** I try to post a weekly announcement
*   **Then** the announcement is not saved
*   **And** I see a message that only a leader can post announcements

---

### US-7.2 — Post a cancellation

#### Scenario: A cancellation is shown ahead of weekly news
*   **Given** a weekly announcement `Potluck` exists for this week
*   **When** a leader posts a cancellation titled `No kids service` for `Kids service` on `2026-12-13`
*   **Then** a member sees `No kids service` labeled as a cancellation
*   **And** that cancellation is listed before `Potluck`

#### Scenario: Leader corrects a cancellation
*   **Given** a cancellation says `Kids service` is cancelled on `2026-12-13`
*   **When** a leader changes the cancelled item to `Kids music class`
*   **Then** members see `Kids music class` as the cancelled item
*   **And** they no longer see the old item as the cancelled name

---

### US-7.3 — Publish the meal menu

#### Scenario: Member sees the meals for one date
*   **Given** I am signed in as a church leader
*   **When** I add `Spaghetti` and `Salad` for `2026-12-13`
*   **And** I add `Soup` for `2026-12-20`
*   **Then** a member viewing `2026-12-13` sees `Spaghetti` and `Salad`
*   **And** that date does not list `Soup`

#### Scenario: A menu item needs a name
*   **Given** I am signed in as a church leader
*   **When** I try to add a menu item for `2026-12-13` with a blank name
*   **Then** the item is not saved
*   **And** I see a message that the food name is required
