# Feature: Signup, Guests, and ID Cards

**Feature ID:** 2  
**Branch pattern:** `feature/2-signup-guests-and-id-cards`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** A new person can be entered by the front desk or can set themselves up, guests can be recorded, and faculty and visitors receive ID cards used for attendance.  
**Depends on:** [Feature 1 — Member Profiles](feature-1-member-profiles.md)  
**Related:** Interview with Prof. North (church leadership), in class

---

## User Stories

### US-2.1: Sign up at the front desk or by myself
**As a** new person  
**I want** either the front desk or I myself to create my record and sign-in  
**So that** I can be in the system even if I arrive without an appointment

**Priority:** P1  
**Independent test:** Complete front-desk signup and self signup as two different people; both can sign in and see their own profile  
**Acceptance scenarios:** see ### US-2.1 under Gherkin AC

### US-2.2: Add a guest
**As a** front-desk worker  
**I want to** add a guest's name and phone, plus any optional contact details we have  
**So that** visitors are recorded even when they are not members

**Priority:** P1  
**Independent test:** Add a guest with only name and phone; the guest appears in the people list marked as a guest  
**Acceptance scenarios:** see ### US-2.2 under Gherkin AC

### US-2.3: Issue faculty and visitor ID cards
**As a** front-desk worker  
**I want to** issue an ID card to a faculty member or a visitor  
**So that** attendance can be recorded from the card later

**Priority:** P1  
**Independent test:** Issue one faculty card and one visitor card; each card shows the person's name, card type, and card number  
**Acceptance scenarios:** see ### US-2.3 under Gherkin AC

### US-2.4: Open the church Google Form from the system
**As a** church leader  
**I want** the website to store and open our Google Form  
**So that** people can use the form we already have and the response can be tied to a person

**Priority:** P2  
**Independent test:** Save a Google Form link, open it from the site, and attach a response reference to an existing person  
**Acceptance scenarios:** see ### US-2.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Initial signup MUST be possible in two ways: a front-desk worker enters the person, or the person completes self setup.
- **FR-002**: Both signup paths MUST create a `people` row using Feature 1 rules and a sign-in account for that person.
- **FR-003**: Self setup MUST require first name, last name, phone, and a password of at least 8 characters.
- **FR-004**: The system MUST store only a password hash, never the password itself.
- **FR-005**: Two accounts MUST NOT use the same sign-in name. The sign-in name MUST be the email when an email is given, otherwise the phone number.
- **FR-006**: A front-desk worker MUST be able to add a guest with required first name, last name, and phone.
- **FR-007**: A guest MUST be stored as a person with `person_kind` `guest` and MUST NOT be given a member account unless they later complete signup.
- **FR-008**: Faculty and visitor ID cards MUST be issuable only for people whose kind is `faculty` or `visitor`.
- **FR-009**: Each active card MUST have a unique card number, the person, the card type (`faculty` or `visitor`), and the issue date.
- **FR-010**: A person MUST have at most one active card. Issuing a new card MUST mark the previous card inactive.
- **FR-011**: Front desk MUST be able to look up a person by card number.
- **FR-012**: A church leader MUST be able to save one Google Form URL for the church.
- **FR-013**: The saved URL MUST start with `https://docs.google.com/forms/` or `https://forms.gle/`. Any other address MUST be rejected.
- **FR-014**: A front-desk worker MUST be able to open the saved form from the website.
- **FR-015**: A front-desk worker MUST be able to attach one form response reference (the response id or a short note, max 200 characters) to a person.
- **FR-016**: Members MUST NOT issue ID cards, change the Google Form URL, or create accounts for other people.

---

## Initial Data Model

### `accounts` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `person_id` | INTEGER FK | Required; unique; references `people.id` |
| `sign_in_name` | STRING | Required; unique; email or phone |
| `password_hash` | STRING | Required; hash only |
| `created_at` | DATETIME | Set when the account is created |

### `people` additions
| Field | Type | Rules |
|-------|------|-------|
| `person_kind` | STRING | Required; `member`, `faculty`, `visitor`, or `guest`; default `member` |

### `id_cards` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `person_id` | INTEGER FK | Required; references `people.id` |
| `card_number` | STRING | Required; unique; max 32 |
| `card_type` | STRING | Required; `faculty` or `visitor` |
| `issued_on` | DATE | Required |
| `active` | BOOLEAN | Required; default `true`; only one `true` per person |

### `church_forms` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `title` | STRING | Required; max 100 |
| `form_url` | STRING | Required; Google Forms URL |
| `updated_at` | DATETIME | Set when the URL changes |

### `form_responses` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `person_id` | INTEGER FK | Required; references `people.id` |
| `church_form_id` | INTEGER FK | Required; references `church_forms.id` |
| `response_ref` | STRING | Required; max 200 |
| `recorded_at` | DATETIME | Set when the link is saved |

### Associations
- An account belongs to one person.
- A person may have many ID cards and at most one active card.
- A person may have many form response links.
- The church has one current Google Form row used by the site.

---

## Gherkin AC

### US-2.1 — Sign up at the front desk or by myself

#### Scenario: Front desk creates a member account
*   **Given** I am signed in as a front-desk worker
*   **When** I sign up `Luis` `Ramirez` with phone `4055550101`, email `luis@example.com`, and a temporary password
*   **Then** a member profile and an account exist for Luis
*   **And** Luis can sign in with `luis@example.com`

#### Scenario: A person sets themselves up
*   **Given** I am not signed in
*   **When** I choose self setup and enter `Nora` `Bennett`, phone `4055550102`, and password `welcome123`
*   **Then** a member profile and an account exist
*   **And** I am signed in as Nora Bennett

#### Scenario: Self setup rejects a short password
*   **Given** I am on self setup
*   **When** I enter a password shorter than 8 characters
*   **Then** no account is created
*   **And** I see a message that the password must be at least 8 characters

#### Scenario: Sign-in name is already used
*   **Given** an account already uses `luis@example.com`
*   **When** front desk tries to create another account with `luis@example.com`
*   **Then** the new account is not created
*   **And** I see a message that the sign-in name is already in use

---

### US-2.2 — Add a guest

#### Scenario: Front desk adds a guest
*   **Given** I am signed in as a front-desk worker
*   **When** I add guest `Sam` `Lee` with phone `4055550133` and no email
*   **Then** Sam Lee is saved with kind `guest`
*   **And** Sam Lee appears in the people list as a guest
*   **And** Sam Lee has no sign-in account

#### Scenario: Guest is missing a phone number
*   **Given** I am signed in as a front-desk worker
*   **When** I try to add a guest with a blank phone
*   **Then** the guest is not saved
*   **And** I see a message that phone is required

---

### US-2.3 — Issue faculty and visitor ID cards

#### Scenario: Front desk issues a faculty card and a visitor card
*   **Given** faculty member `Ruth Hale` and visitor `Sam Lee` exist
*   **And** I am signed in as a front-desk worker
*   **When** I issue card `FAC-1001` to Ruth Hale and card `VIS-2001` to Sam Lee
*   **Then** each person has one active card
*   **And** each card shows the person's name, card type, and card number

#### Scenario: A second card replaces the active card
*   **Given** Ruth Hale has active card `FAC-1001`
*   **When** I issue card `FAC-1002` to Ruth Hale
*   **Then** `FAC-1002` is active
*   **And** `FAC-1001` is inactive

#### Scenario: A member cannot receive a faculty or visitor card
*   **Given** `Luis Ramirez` is a member and not faculty or a visitor
*   **When** I try to issue a faculty card to Luis
*   **Then** no card is created
*   **And** I see a message that cards are only for faculty or visitors

---

### US-2.4 — Open the church Google Form from the system

#### Scenario: Leader saves the Google Form and front desk opens it
*   **Given** I am signed in as a church leader
*   **When** I save the form URL `https://docs.google.com/forms/d/e/abc/viewform`
*   **Then** a front-desk worker can open that form from the website

#### Scenario: A non-Google address is rejected
*   **Given** I am signed in as a church leader
*   **When** I try to save `https://example.com/form`
*   **Then** the form URL is not changed
*   **And** I see a message that the link must be a Google Form

#### Scenario: Front desk ties a form response to a person
*   **Given** a Google Form is saved
*   **And** guest `Sam Lee` exists
*   **When** I attach response reference `response-8841` to Sam Lee
*   **Then** Sam Lee's profile shows response reference `response-8841`
