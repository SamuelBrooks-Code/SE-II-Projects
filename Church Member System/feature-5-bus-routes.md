# Feature: Bus Routes

**Feature ID:** 5  
**Branch pattern:** `feature/5-bus-routes`  
**Status:** Draft  
**Created:** 2026-12-09  
**Input:** Church leadership keeps bus routes with travel distance, travel time, the driver, and the riders with the addresses where they live, and drivers can see who lives where.  
**Depends on:** [Feature 1 — Member Profiles](feature-1-member-profiles.md)  
**Related:** Interview with Prof. North (church leadership), in class

---

## User Stories

### US-5.1: Define a bus route
**As a** church leader  
**I want to** save a route's name, travel distance, travel time, and driver  
**So that** transportation plans are in the system instead of on paper

**Priority:** P1  
**Independent test:** Create a route with distance, time, and a driver; the route page shows those three facts with the driver's name  
**Acceptance scenarios:** see ### US-5.1 under Gherkin AC

### US-5.2: Put people on a bus with their addresses
**As a** church leader  
**I want to** assign riders to a route and store each rider's address  
**So that** the driver knows who to pick up and where they live

**Priority:** P1  
**Independent test:** Add two riders with different addresses; the route lists both people, both addresses, and a pickup order  
**Acceptance scenarios:** see ### US-5.2 under Gherkin AC

### US-5.3: Let the driver see who lives where
**As a** bus driver  
**I want to** open my route and see each rider's name and address  
**So that** I can drive the route without calling the office

**Priority:** P1  
**Independent test:** Sign in as the assigned driver and read every rider address; a different driver cannot open that route  
**Acceptance scenarios:** see ### US-5.3 under Gherkin AC

### US-5.4: Change a route when plans change
**As a** church leader  
**I want to** change the driver, distance, time, and rider list  
**So that** the route stays correct from week to week

**Priority:** P1  
**Independent test:** Change the driver and remove one rider; the driver view updates and the removed person is no longer listed  
**Acceptance scenarios:** see ### US-5.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A church leader MUST be able to create, update, and delete bus routes.
- **FR-002**: A route MUST have a unique name (max 80), a travel distance in miles, a travel time in minutes, and one driver.
- **FR-003**: Distance MUST be a number greater than 0 and no more than 500. Time MUST be a whole number of minutes from 1 to 600.
- **FR-004**: The driver MUST be an existing person. The route MUST store that person's id as the bus driver id.
- **FR-005**: A rider assignment MUST include the person, a required street address (max 120), a required city (max 80), an optional postal code, and a pickup order.
- **FR-006**: Pickup order MUST start at 1 and MUST NOT repeat on the same route.
- **FR-007**: A person MUST NOT be assigned twice to the same route. A person MAY be assigned to more than one route.
- **FR-008**: The driver MUST NOT be listed as a rider on their own route.
- **FR-009**: The assigned driver MUST be able to view the route name, distance, time, and every rider's name, address, city, and pickup order.
- **FR-010**: A driver MUST NOT view a route assigned to a different driver.
- **FR-011**: A church leader MUST be able to view and edit every route.
- **FR-012**: Changing distance, time, driver, or riders MUST keep the previous values if the save is rejected.
- **FR-013**: Deleting a route MUST remove its rider assignments.
- **FR-014**: Riders MUST be able to see which route they are on and their own address. They MUST NOT see other riders' addresses.
- **FR-015**: Addresses shown to a driver MUST be the addresses saved on the route assignment, which are the places those people live.

---

## Initial Data Model

### `bus_routes` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `name` | STRING | Required; unique ignoring case; max 80 |
| `distance_miles` | DECIMAL | Required; greater than 0; max 500; up to one decimal place |
| `travel_minutes` | INTEGER | Required; 1–600 |
| `driver_person_id` | INTEGER FK | Required; references `people.id` |
| `updated_at` | DATETIME | Set when the route changes |

### `bus_riders` table
| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `route_id` | INTEGER FK | Required; references `bus_routes.id`; removed when the route is deleted |
| `person_id` | INTEGER FK | Required; references `people.id` |
| `street_address` | STRING | Required; max 120 |
| `city` | STRING | Required; max 80 |
| `postal_code` | STRING | Optional; max 12 |
| `pickup_order` | INTEGER | Required; 1 or greater; unique per route |

### Associations
- A route has one driver and many riders.
- A person may drive many routes and ride many routes.
- Unique pair of `route_id` and `person_id`.
- `driver_person_id` is the bus driver id for that route.

---

## Gherkin AC

### US-5.1 — Define a bus route

#### Scenario: Leader creates a route with distance, time, and driver
*   **Given** I am signed in as a church leader
*   **And** `Jon Hale` exists
*   **When** I create route `North Loop` with distance `12.5` miles, travel time `35` minutes, and driver Jon Hale
*   **Then** the route page shows `North Loop`, `12.5` miles, `35` minutes, and driver `Jon Hale`

#### Scenario: Distance or time outside the allowed range is rejected
*   **Given** I am signed in as a church leader
*   **When** I try to save a route with distance `0` or travel time `0`
*   **Then** the route is not saved
*   **And** I see a message that distance and time must be greater than zero

---

### US-5.2 — Put people on a bus with their addresses

#### Scenario: Leader adds riders and their home addresses
*   **Given** route `North Loop` exists
*   **And** `Ada Okoye` and `Ben Carter` exist
*   **When** I add Ada at `10 Oak St`, `Edmond`, pickup `1`
*   **And** I add Ben at `44 Pine St`, `Edmond`, pickup `2`
*   **Then** the route lists Ada first with `10 Oak St, Edmond`
*   **And** the route lists Ben second with `44 Pine St, Edmond`

#### Scenario: A rider address is missing
*   **Given** route `North Loop` exists
*   **When** I try to add Mia Okoye with a blank street address
*   **Then** Mia is not added to the route
*   **And** I see a message that the street address is required

#### Scenario: The driver is not also a rider
*   **Given** Jon Hale drives `North Loop`
*   **When** I try to add Jon Hale as a rider on `North Loop`
*   **Then** Jon is not added as a rider
*   **And** I see a message that the driver is not a rider on their own route

---

### US-5.3 — Let the driver see who lives where

#### Scenario: Assigned driver sees rider addresses
*   **Given** I am signed in as Jon Hale, driver of `North Loop`
*   **And** Ada and Ben are riders with saved addresses
*   **When** I open `North Loop`
*   **Then** I see Ada's address `10 Oak St, Edmond`
*   **And** I see Ben's address `44 Pine St, Edmond`

#### Scenario: Another driver cannot open the route
*   **Given** I am signed in as a driver who is not assigned to `North Loop`
*   **When** I try to open `North Loop`
*   **Then** I do not see the rider addresses
*   **And** I see a message that this route is assigned to another driver

---

### US-5.4 — Change a route when plans change

#### Scenario: Leader changes the driver and removes a rider
*   **Given** Jon Hale drives `North Loop`
*   **And** Ada and Ben are riders
*   **And** `Pat Nguyen` exists
*   **When** I change the driver to Pat Nguyen and remove Ben
*   **Then** the route driver is Pat Nguyen
*   **And** Ben is not on the rider list
*   **And** Pat Nguyen can see Ada's address

#### Scenario: A rejected change keeps the old route
*   **Given** `North Loop` takes `35` minutes
*   **When** I try to change the travel time to `900` minutes
*   **Then** the saved travel time is still `35` minutes
*   **And** I see a message that travel time must be 600 minutes or less
