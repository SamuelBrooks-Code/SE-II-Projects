# Feature: Classes

**Feature ID:** 3  
**Branch pattern:** `feature/3-classes`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Church leadership groups people into classes, sees who is going to each class, and can change those classes when plans change.  
**Depends on:** [Feature 1 — Member Profiles](feature-1-member-profiles.md)  
**Related:** Interview with Prof. North (church leadership), in class

---

## User Stories

### US-3.1: Create and change classes
**As a** church leader  
**I want to** add, rename, and remove classes  
**So that** the class list matches what the church is actually teaching

**Priority:** P1  
**Independent test:** Create a class, rename it, and remove an empty class; the class list shows only the remaining current name  
**Acceptance scenarios:** see ### US-3.1 under Gherkin AC

### US-3.2: Group people into a class
**As a** church leader  
**I want to** place people in a class and name the teacher  
**So that** each class has a clear group and a teacher

**Priority:** P1  
**Independent test:** Add two students and one teacher to a class; the class page lists all three with the correct role  
**Acceptance scenarios:** see ### US-3.2 under Gherkin AC

### US-3.3: See which classes a person attends
**As a** church leader or teacher  
**I want to** see the classes a person is in  
**So that** I know where that person is supposed to go

**Priority:** P1  
**Independent test:** Open a person who is in two classes and see both class names on the profile  
**Acceptance scenarios:** see ### US-3.3 under Gherkin AC

### US-3.4: Move someone to a different class
**As a** church leader  
**I want to** move a person from one class to another  
**So that** a schedule change does not leave them on the old roster

**Priority:** P1  
**Independent test:** Move a student from one class to another; the old roster no longer lists them and the new roster does  
**Acceptance scenarios:** see ### US-3.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A church leader MUST be able to create a class with a required name, max 80 characters.
- **FR-002**: Class names MUST be trimmed. An empty name MUST be rejected. Two classes MUST NOT share the same name when compared without regard to case.
- **FR-003**: A church leader MUST be able to rename a class and change its optional description and usual meeting time.
- **FR-004**: A church leader MUST be able to delete a class only when nobody is assigned to it. Otherwise the system MUST ask the leader to move or remove those people first.
- **FR-005**: A class assignment MUST connect one person to one class in exactly one role: `student` or `teacher`.
- **FR-006**: A person MUST NOT be both student and teacher in the same class at the same time.
- **FR-007**: A class MUST allow more than one student and MAY have more than one teacher.
- **FR-008**: A person MAY belong to more than one class.
- **FR-009**: The class page MUST list every assigned person, showing name and role, ordered by role (teachers first) then last name.
- **FR-010**: A person's profile MUST list every class they are assigned to.
- **FR-011**: A teacher MUST be able to view the roster of a class they teach. A teacher MUST NOT change rosters for a class they do not teach.
- **FR-012**: A church leader MUST be able to add a person, remove a person, or move a person between classes.
- **FR-013**: Moving a person MUST remove the old assignment and create the new one in the same action. If the new assignment fails, the old assignment MUST stay.
- **FR-014**: Students and guests MUST be able to see their own class list. They MUST NOT edit class rosters.

---

## Initial Data Model

### `classes` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `name` | STRING | Required; unique ignoring case; max 80 |
| `description` | STRING | Optional; max 500 |
| `usual_meeting_time` | STRING | Optional; max 80; plain text such as `Sunday 9:30 AM` |
| `created_at` | DATETIME | Set when the class is created |
| `updated_at` | DATETIME | Set when the class changes |

### `class_assignments` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `class_id` | INTEGER FK | Required; references `classes.id` |
| `person_id` | INTEGER FK | Required; references `people.id` |
| `role` | STRING | Required; `student` or `teacher` |

### Associations
- A class has many assignments.
- A person has many class assignments.
- Unique pair of `class_id` and `person_id`.

---

## Gherkin AC

### US-3.1 — Create and change classes

#### Scenario: Leader creates and renames a class
*   **Given** I am signed in as a church leader
*   **When** I create a class named `Bible Basics`
*   **And** I rename it to `Bible Basics 1`
*   **Then** the class list shows `Bible Basics 1`
*   **And** the class list does not show `Bible Basics`

#### Scenario: Duplicate class name is rejected
*   **Given** a class named `Bible Basics 1` exists
*   **When** I try to create `bible basics 1`
*   **Then** the new class is not created
*   **And** I see a message that the class name is already used

#### Scenario: A class with people cannot be deleted
*   **Given** `Mia Okoye` is a student in `Bible Basics 1`
*   **When** I try to delete `Bible Basics 1`
*   **Then** the class still exists
*   **And** I see a message to move or remove people before deleting the class

---

### US-3.2 — Group people into a class

#### Scenario: Leader assigns students and a teacher
*   **Given** `Mia Okoye`, `Ben Carter`, and `Ruth Hale` exist
*   **And** class `Bible Basics 1` exists
*   **When** I assign Mia and Ben as students and Ruth as teacher
*   **Then** the class roster lists Ruth first as teacher
*   **And** the roster lists Mia and Ben as students

#### Scenario: The same person cannot be student and teacher in one class
*   **Given** Ruth Hale is the teacher of `Bible Basics 1`
*   **When** I try to add Ruth Hale as a student in `Bible Basics 1`
*   **Then** the student assignment is not created
*   **And** Ruth remains the teacher

---

### US-3.3 — See which classes a person attends

#### Scenario: A person's classes are listed on the profile
*   **Given** Mia Okoye is a student in `Bible Basics 1` and `Kids Music`
*   **When** I open Mia Okoye's profile
*   **Then** I see both `Bible Basics 1` and `Kids Music`

#### Scenario: A teacher sees only the roster they teach
*   **Given** I am signed in as teacher Ruth Hale for `Bible Basics 1`
*   **And** I do not teach `Kids Music`
*   **When** I open `Bible Basics 1`
*   **Then** I see that class roster
*   **When** I try to change the `Kids Music` roster
*   **Then** the `Kids Music` roster is unchanged

---

### US-3.4 — Move someone to a different class

#### Scenario: Leader moves a student to another class
*   **Given** Mia Okoye is a student in `Bible Basics 1`
*   **And** class `Kids Music` exists
*   **When** I move Mia from `Bible Basics 1` to `Kids Music` as a student
*   **Then** `Kids Music` lists Mia as a student
*   **And** `Bible Basics 1` does not list Mia

#### Scenario: A failed move keeps the original class
*   **Given** Mia Okoye is a student in `Bible Basics 1`
*   **When** I try to move Mia to a class that does not exist
*   **Then** Mia is still a student in `Bible Basics 1`
*   **And** I see a message that the class was not found
