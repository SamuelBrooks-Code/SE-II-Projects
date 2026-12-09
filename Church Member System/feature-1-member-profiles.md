# Feature: Member Profiles

**Feature ID:** 1  
**Branch pattern:** `feature/1-member-profiles`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Church leadership keeps one online record for each person so names, contact details, family ties, birthdays, and gender are easy to look up and correct.  
**Depends on:** None  
**Related:** Interview with Prof. North (church leadership), in class

---

## User Stories

### US-1.1: Record a person's details
**As a** church leader or front-desk worker  
**I want to** save a person's first name, last name, phone number, optional email, optional school, first arrival date, birthday, and gender  
**So that** the church can find and contact people without hunting through paper notes

**Priority:** P1  
**Independent test:** Create a person with the required fields and one with only the required fields; both records can be opened and show the saved values  
**Acceptance scenarios:** see ### US-1.1 under Gherkin AC

### US-1.2: Link family members
**As a** church leader or front-desk worker  
**I want to** record how two people are related  
**So that** the church can see households and family connections

**Priority:** P1  
**Independent test:** Link two saved people as parent and child; each profile shows the other person and the relationship  
**Acceptance scenarios:** see ### US-1.2 under Gherkin AC

### US-1.3: Correct my own information
**As a** church member  
**I want to** update my own contact details  
**So that** the church still has a working phone number or email when something changes

**Priority:** P1  
**Independent test:** A member changes their own phone number and sees the new number on their profile; another member's profile is unchanged  
**Acceptance scenarios:** see ### US-1.3 under Gherkin AC

### US-1.4: Use the system on the church laptop
**As a** church leader  
**I want** the records available in a web browser on an older Windows laptop, with the same pages usable on a phone  
**So that** about 20 people can use a free online system without buying software or a new computer

**Priority:** P1  
**Independent test:** Open the people list in a desktop browser and in a phone-width browser; both can search a person and read the same saved profile  
**Acceptance scenarios:** see ### US-1.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: The system MUST store each person once, with first name, last name, and phone number required.
- **FR-002**: Email and school MUST be optional. A blank email or school MUST be saved as empty, not rejected.
- **FR-003**: The system MUST store the date the person first arrived at the church, a birthday, and a gender when those values are provided.
- **FR-004**: Gender MUST be one of `female`, `male`, `unspecified`, or `prefer_not_to_say`.
- **FR-005**: First name, last name, and phone MUST be trimmed. An empty first name, last name, or phone MUST be rejected.
- **FR-006**: Phone numbers MUST keep digits and a leading `+` if entered. A phone with fewer than 7 digits MUST be rejected.
- **FR-007**: When an email is entered, it MUST contain a local part, `@`, and a domain. Otherwise it MUST be rejected.
- **FR-008**: A user MUST be able to search people by first name, last name, or phone number.
- **FR-009**: A family link MUST connect two different people and MUST record the relationship as `parent`, `child`, `spouse`, `sibling`, `guardian`, or `other`.
- **FR-010**: Saving "A is parent of B" MUST also show "B is child of A" without a second manual entry. Spouse and sibling links MUST show on both profiles.
- **FR-011**: A member MUST be able to change their own phone, email, school, birthday, and gender.
- **FR-012**: A member MUST NOT be able to change another person's profile, first arrival date, or family links.
- **FR-013**: A church leader and a front-desk worker MUST be able to create people, edit any profile field in this feature, and add or remove family links.
- **FR-014**: The system MUST run as an online website that works in a current browser on an older Windows laptop.
- **FR-015**: The same website MUST remain usable at a phone screen width. A separate installable app is not required for this feature.
- **FR-016**: The system MUST NOT depend on a paid subscription. It MUST remain usable for about 20 people at the same time.
- **FR-017**: Profile data MUST still be there after the user closes the browser and signs in again.

---

## Initial Data Model

### `people` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `first_name` | STRING | Required; trimmed; max 50 |
| `last_name` | STRING | Required; trimmed; max 50 |
| `phone` | STRING | Required; trimmed; 7–20 characters; digits with optional leading `+` |
| `email` | STRING | Optional; max 254; valid email when present |
| `school` | STRING | Optional; max 100 |
| `first_arrived_on` | DATE | Optional |
| `birth_date` | DATE | Optional; not in the future |
| `gender` | STRING | Optional; `female`, `male`, `unspecified`, or `prefer_not_to_say` |
| `created_at` | DATETIME | Set when the row is created |
| `updated_at` | DATETIME | Set when the row changes |

### `family_links` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `person_id` | INTEGER FK | Required; references `people.id` |
| `related_person_id` | INTEGER FK | Required; references `people.id`; must differ from `person_id` |
| `relationship` | STRING | Required; `parent`, `child`, `spouse`, `sibling`, `guardian`, or `other` |

### Associations
- A person has many family links.
- A family link belongs to two people: the person and the related person.
- A parent link from A to B implies a child link from B to A.
- Spouse and sibling links are symmetric.

---

## Gherkin AC

### US-1.1 — Record a person's details

#### Scenario: Front desk saves a person with optional details
*   **Given** I am signed in as a front-desk worker
*   **When** I add a person named `Ada` `Okoye` with phone `4055550142`, email `ada@example.com`, school `OC`, first arrival `2024-08-18`, birthday `2004-03-02`, and gender `female`
*   **Then** the person is saved
*   **And** opening the profile shows those same values

#### Scenario: Front desk saves a person without optional details
*   **Given** I am signed in as a front-desk worker
*   **When** I add `Ben` `Carter` with phone `4055550199` and leave email, school, arrival date, birthday, and gender empty
*   **Then** the person is saved
*   **And** the optional fields are blank

#### Scenario: Required name or phone is missing
*   **Given** I am signed in as a front-desk worker
*   **When** I try to save a person with a blank last name or a blank phone
*   **Then** the person is not saved
*   **And** I see a message that first name, last name, and phone are required

#### Scenario: Email or phone is not usable
*   **Given** I am signed in as a front-desk worker
*   **When** I enter the email `not-an-email` or the phone `123`
*   **Then** the person is not saved
*   **And** I see a message that the email or phone is not valid

---

### US-1.2 — Link family members

#### Scenario: Leader records a parent and child
*   **Given** I am signed in as a church leader
*   **And** `Ada Okoye` and `Mia Okoye` already exist
*   **When** I record that `Ada Okoye` is the parent of `Mia Okoye`
*   **Then** Ada's profile lists Mia as her child
*   **And** Mia's profile lists Ada as her parent

#### Scenario: A person cannot be related to themselves
*   **Given** I am signed in as a church leader
*   **And** `Ben Carter` exists
*   **When** I try to link `Ben Carter` to `Ben Carter`
*   **Then** the family link is not saved
*   **And** I see a message that a person cannot be related to themselves

---

### US-1.3 — Correct my own information

#### Scenario: Member updates their own phone number
*   **Given** I am signed in as member `Ada Okoye`
*   **And** my phone number is `4055550142`
*   **When** I change my phone number to `4055550177`
*   **Then** my profile shows `4055550177`
*   **And** the new number is still there after I sign in again

#### Scenario: Member cannot edit someone else
*   **Given** I am signed in as member `Ada Okoye`
*   **And** `Ben Carter` has phone `4055550199`
*   **When** I try to change Ben's phone number
*   **Then** Ben's phone number stays `4055550199`
*   **And** I see a message that I can edit only my own profile

---

### US-1.4 — Use the system on the church laptop

#### Scenario: Leader finds a person on the Windows laptop
*   **Given** I am using a desktop browser on a Windows laptop
*   **And** `Ada Okoye` is saved
*   **When** I search for `Okoye`
*   **Then** I see Ada's name and phone number
*   **And** I can open her full profile

#### Scenario: The same profile is readable on a phone
*   **Given** Ada's profile is saved
*   **When** I open her profile in a phone-width browser
*   **Then** I can read her name, phone, email, school, arrival date, birthday, and gender without a separate app
