# Feature: Spanish Translation

**Feature ID:** 9  
**Branch pattern:** `feature/9-spanish-translation`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** People can use the church system in Spanish, including the screens they need for profiles, attendance, buses, announcements, and the meal menu.  
**Depends on:** [Feature 1 — Member Profiles](feature-1-member-profiles.md), [Feature 7 — Announcements and Meal Menu](feature-7-announcements-and-meal-menu.md)  
**Related:** Interview with Prof. North (church leadership), in class

---

## User Stories

### US-9.1: Use the site in Spanish
**As a** church member  
**I want to** switch the site to Spanish  
**So that** I can read and enter information in the language I use

**Priority:** P1  
**Independent test:** Choose Spanish and see the people, attendance, bus, announcement, and menu screens labeled in Spanish; choosing English returns the English labels  
**Acceptance scenarios:** see ### US-9.1 under Gherkin AC

### US-9.2: Publish announcements and menu items in Spanish
**As a** church leader  
**I want to** write a Spanish version of an announcement or menu item  
**So that** Spanish-speaking people see the news and the meal in Spanish

**Priority:** P1  
**Independent test:** Save English and Spanish text for one announcement; a Spanish user sees the Spanish text and an English user sees the English text  
**Acceptance scenarios:** see ### US-9.2 under Gherkin AC

### US-9.3: Keep my language choice
**As a** signed-in person  
**I want** the site to remember Spanish or English  
**So that** I do not have to switch language every time I come back

**Priority:** P2  
**Independent test:** Choose Spanish, sign out, and sign in again; the site opens in Spanish  
**Acceptance scenarios:** see ### US-9.3 under Gherkin AC

---

## Functional Requirements

- **FR-001**: The system MUST offer English and Spanish. English MUST be the default for a new account.
- **FR-002**: A signed-in person MUST be able to switch between English and Spanish from any page.
- **FR-003**: Switching language MUST translate the navigation and the labels, buttons, and validation messages for profiles, signup, classes, attendance, bus routes, substitutes, announcements, the meal menu, and volunteers.
- **FR-004**: Names, phone numbers, addresses, and other data entered by users MUST stay exactly as entered when the language changes.
- **FR-005**: A weekly announcement, a cancellation, and a menu item MUST be enterable in English, Spanish, or both.
- **FR-006**: A leader MUST enter at least one language for each announcement and menu item. A missing title or message in a language they chose to fill in MUST be rejected.
- **FR-007**: When the reader's language is Spanish and Spanish text exists, the page MUST show the Spanish title and message or food name. Otherwise it MUST show the English text and mark it as English.
- **FR-008**: When the reader's language is English and English text exists, the page MUST show the English text. Otherwise it MUST show the Spanish text and mark it as Spanish.
- **FR-009**: The chosen language MUST be saved on the person's account and MUST be applied on the next sign-in.
- **FR-010**: The Google Form link MUST remain the URL the leader saved. The link label MUST follow the reader's language.

---

## Initial Data Model

### `accounts` additions
| Field | Type | Rules |
|-------|------|-------|
| `preferred_language` | STRING | Required; `en` or `es`; default `en` |

### `announcement_texts` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `announcement_id` | INTEGER FK | Required; references `announcements.id`; removed when the announcement is removed |
| `language` | STRING | Required; `en` or `es` |
| `title` | STRING | Required; max 120 |
| `message` | STRING | Required; max 2000 |

### `menu_item_texts` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `menu_item_id` | INTEGER FK | Required; references `menu_items.id`; removed when the menu item is removed |
| `language` | STRING | Required; `en` or `es` |
| `name` | STRING | Required; max 80 |
| `description` | STRING | Optional; max 300 |

### Associations
- An account has one preferred language.
- An announcement has one or two texts, unique per language.
- A menu item has one or two texts, unique per language.
- Feature 7 title and message columns are replaced by these text rows for announcements and menu items.

---

## Gherkin AC

### US-9.1 — Use the site in Spanish

#### Scenario: Member switches the site to Spanish
*   **Given** I am signed in and the site is in English
*   **When** I choose Spanish
*   **Then** the people, attendance, bus, announcements, and menu pages show Spanish labels
*   **And** a saved person named `Ada Okoye` is still shown as `Ada Okoye`

#### Scenario: Member switches back to English
*   **Given** the site is in Spanish
*   **When** I choose English
*   **Then** those same pages show English labels

---

### US-9.2 — Publish announcements and menu items in Spanish

#### Scenario: Spanish readers see the Spanish announcement
*   **Given** a leader saved an announcement in English as `Potluck` / `Bring a side dish.`
*   **And** the Spanish text is `Comida compartida` / `Traiga un acompañamiento.`
*   **When** a member whose language is Spanish opens announcements
*   **Then** they see `Comida compartida` and `Traiga un acompañamiento.`
*   **And** they do not see `Bring a side dish.` as the message

#### Scenario: English is used when Spanish text was not entered
*   **Given** a menu item has English name `Soup` and no Spanish name
*   **When** a Spanish reader views that date
*   **Then** they see `Soup`
*   **And** the item is marked as English

#### Scenario: An announcement needs text in at least one language
*   **Given** I am signed in as a church leader
*   **When** I try to post an announcement with no English text and no Spanish text
*   **Then** the announcement is not saved
*   **And** I see a message that English or Spanish text is required

---

### US-9.3 — Keep my language choice

#### Scenario: Language is still Spanish after signing in again
*   **Given** I am signed in
*   **When** I choose Spanish
*   **And** I sign out
*   **And** I sign in again
*   **Then** the site opens in Spanish

#### Scenario: A new account starts in English
*   **Given** I complete self setup for a new member
*   **When** I land on the home page
*   **Then** the site is in English
*   **And** I can switch to Spanish
