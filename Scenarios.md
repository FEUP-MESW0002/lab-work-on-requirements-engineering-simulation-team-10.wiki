# Scenarios

This page summarizes our core **interaction scenarios** for the neighborhood safety application.

- The **source of truth** is the GitHub issue for each scenario.
- This wiki page provides an **organized snapshot**: index + traceability + clean readable scenario steps.

## Scenario format

Each scenario issue follows the same structure:

- **Narrative** (Given/When/Then)
- **Preconditions / Triggers**
- **Main flow**
- **Alternate / Failure flows** (when relevant)
- **Verifies**: requirement issues validated by the scenario
- **References**: related goals or other supporting artifacts

## Scenario index

| ID | Scenario | Primary actor | Verifies (requirements) | Issue |
|---|---|---|---|---|
| SCN-001 | Submit a basic incident (Resident) | Resident | #5, #6 | [#59](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/59) |
| SCN-002 | Moderator verifies reported incident | Moderator | #44 | [#60](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/60) |
| SCN-003 | Moderator adds authority information | Moderator | #38 | [#61](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/61) |
| SCN-004 | Moderator edits neighborhood information | Moderator | #39 | [#62](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/62) |
| SCN-005 | Moderator accesses neighborhood code | Moderator | #40 | [#63](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/63) |
| SCN-006 | Moderator broadcasts message to neighborhood | Moderator | #41 | [#64](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/64) |
| SCN-007 | Resident fast, easy incident visualization | Resident | #45, #66 | [#65](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/65) |
| SCN-008 | Authority fast, easy incident visualization | Authority | #45, #66 | [#66](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/66) |
| SCN-009 | Residents can access incident's information | Resident | #26 | [#67](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/67) |
| SCN-010 | Resident requests help and shares location | Resident | #30 | [#68](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/68) |
| SCN-011 | Authorities can locate incidents and residents | Authority | #34 | [#69](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/69) |
| SCN-012 | Authorities can access resident's information | Authority | #34 | [#70](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/70) |
| SCN-013 | Users can change profile information | User | #35 | [#71](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/71) |
| SCN-014 | Users can change sensitive information | User | #42 | [#72](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/72) |
| SCN-015 | User Registration (any role) | User | #29 | [#73](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/73) |
| SCN-016 | Login and authentication process | User | #28 | [#74](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/74) |
| SCN-017 | Authority chats with residents | Authority | #43 | [#75](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/75) |
| SCN-018 | Caretaker monitors resident safety | Caretaker | #31 | [#76](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/76) |

## Traceability snapshot

The table below shows which **requirement issues** are currently verified by at least one scenario.

| Requirement issue | Verified by scenarios |
|---|---|
| #5 | SCN-001 |
| #6 | SCN-001 |
| #26 | SCN-001, SCN-009 |
| #28 | SCN-016 |
| #29 | SCN-015 |
| #30 | SCN-010 |
| #31 | SCN-018 |
| #34 | SCN-011, SCN-012 |
| #35 | SCN-013 |
| #38 | SCN-003 |
| #39 | SCN-004 |
| #40 | SCN-005 |
| #41 | SCN-006 |
| #42 | SCN-014 |
| #43 | SCN-017 |
| #44 | SCN-002 |
| #45 | SCN-007, SCN-008 |
| #66 | SCN-007, SCN-008 |

## Coverage by stakeholder

- **Resident:** SCN-001, SCN-007, SCN-009, SCN-010
- **Moderator:** SCN-002, SCN-003, SCN-004, SCN-005, SCN-006
- **Authority:** SCN-008, SCN-011, SCN-012, SCN-017
- **Caretaker:** SCN-018
- **Cross-cutting:** SCN-013, SCN-014, SCN-015, SCN-016

## Resident scenarios

### SCN-001: Submit a basic incident (Resident)

**Verifies:** #5, #6  
**Related goals / references:** #52  
**Issue:** [#59](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/59)

#### Narrative

As a resident,  
I want to quickly report a safety incident,  
So that others in my neighborhood are aware.

Given I’m logged in and inside a neighborhood,  
When I open the incident report flow, choose a category, add details and optionally a photo, and submit,  
Then the incident is stored and visible to residents (and authorities, if applicable).

#### Preconditions / Triggers

1. User is authenticated and a member of a neighborhood.
2. User has access to camera/gallery if attaching a photo.

#### Main flow

_Not specified yet._

#### Alternate / Failure flows

Alt: Location permission denied
- User submits with manual location selection or no location tag (depending on design).

---

### SCN-007: Resident fast, easy incident visualization

**Verifies:** #45, #66  
**Related goals / references:** #51  
**Issue:** [#65](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/65)

#### Narrative

As a resident,  
I want to quickly access the map of incidents,  
So that I can identify safety incidents in my area easily.

#### Preconditions / Triggers

1. Resident is authenticated and belongs to a neighborhood.
2. There are incidents reported in the neighborhood.

#### Main flow

1. Resident navigates to the “Map” section.
2. App displays a map with incidents pins based on the neighborhood location.
3. Resident zooms in/out to explore different areas.
4. Resident taps on an incident marker to view quick info.
5. Resident selects an incident to view full details.

---

### SCN-009: Residents can access incident's information

**Verifies:** #26  
**Related goals / references:** #48  
**Issue:** [#67](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/67)

#### Narrative

As a resident,  
I want to access the information about an incident,  
So that I can understand its details and respond appropriately.

#### Preconditions / Triggers

1. Resident is authenticated.
2. Resident belongs to a neighborhood with reported incidents.

#### Main flow

1. Resident accesses the incident list or map.
2. Resident selects an incident marker or entry.
3. Application displays incident details (description, category, location, timestamp, etc.).

---

### SCN-010: Resident requests help and shares location

**Verifies:** #30  
**Related goals / references:** #47  
**Issue:** [#68](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/68)

#### Narrative

As a resident,  
I want to request help and share my location,  
So that authorities and neighbors can assist me quickly.

#### Preconditions / Triggers

1. Resident is authenticated and belongs to a neighborhood.
2. Location services are enabled (or resident can provide location manually).

#### Main flow

1. Resident taps “Request Help / SOS”.
2. Application requests confirmation (to avoid accidental triggers).
3. Resident confirms and optionally adds a short message.
4. Application shares the resident’s location with the neighborhood/authorities (as defined by requirements).
5. Resident sees a confirmation that help request was sent.

---

## Moderator scenarios

### SCN-002: Moderator verifies reported incident

**Verifies:** #44  
**Related goals / references:** #49  
**Issue:** [#60](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/60)

#### Narrative

As a moderator,  
I want to verify reported incidents,  
So that false or inaccurate incidents are not shared with the neighborhood.

#### Preconditions / Triggers

1. Moderator is authenticated and belongs to the neighborhood.
2. There are unverified incident reports.

#### Main flow

1. Moderator opens the “Incidents” management screen.
2. Moderator views the list of unverified incidents.
3. Moderator selects an incident and reviews details.
4. Moderator marks the incident as “Verified”.
5. The incident becomes visible to residents.

#### Alternate / Failure flows

5. Moderator clicks the “Remove Incident” option.
6. The incident is deleted/archived and no longer visible to residents.

---

### SCN-003: Moderator adds authority information

**Verifies:** #38  
**Related goals / references:** #46  
**Issue:** [#61](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/61)

#### Narrative

As a moderator,  
I want to add or update authority information,  
So that residents can easily contact local authorities.

#### Preconditions / Triggers

1. Moderator is authenticated and belongs to a neighborhood.
2. Moderator has permission to manage authority information.

#### Main flow

1. Moderator navigates to the authority information management area.
2. Moderator enters authority details (name, phone/email, type, coverage).
3. Moderator saves the information.
4. Updated authority info becomes available to residents.

#### Alternate / Failure flows

3. Moderator updates relevant details.
4. If input is invalid, application displays validation errors and does not save.

---

### SCN-004: Moderator edits neighborhood information

**Verifies:** #39  
**Related goals / references:** #46  
**Issue:** [#62](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/62)

#### Narrative

As a moderator,  
I want to edit neighborhood information,  
So that residents have up-to-date neighborhood details.

#### Preconditions / Triggers

1. Moderator is authenticated and belongs to a neighborhood.
2. Moderator has permission to edit neighborhood information.

#### Main flow

1. Moderator navigates to neighborhood settings.
2. Moderator updates neighborhood fields (name, description, rules, etc.).
3. Moderator saves changes.
4. Updated information is visible to residents.

#### Alternate / Failure flows

3. Moderator updates relevant details.
4. If input is invalid, application displays validation errors and does not save.

---

### SCN-005: Moderator accesses neighborhood code

**Verifies:** #40  
**Related goals / references:** #46  
**Issue:** [#63](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/63)

#### Narrative

As a moderator,  
I want to access the neighborhood join code,  
So that I can invite residents to join.

#### Preconditions / Triggers

1. Moderator is authenticated and belongs to a neighborhood.
2. Moderator has permission to view the join code.

#### Main flow

1. Moderator opens neighborhood settings.
2. Moderator views the join code / invitation code.
3. Moderator shares the code with residents.

---

### SCN-006: Moderator broadcasts message to neighborhood

**Verifies:** #41  
**Related goals / references:** #46  
**Issue:** [#64](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/64)

#### Narrative

As a moderator,  
I want to broadcast a message to the neighborhood,  
So that I can quickly inform residents about important updates.

#### Preconditions / Triggers

1. Moderator is authenticated and belongs to a neighborhood.
2. Moderator has permission to send broadcasts.

#### Main flow

1. Moderator opens the broadcast feature.
2. Moderator writes a message and selects target audience (if applicable).
3. Moderator sends the broadcast.
4. Residents receive the message/notification.

---

## Authority scenarios

### SCN-008: Authority fast, easy incident visualization

**Verifies:** #45, #66  
**Related goals / references:** #51  
**Issue:** [#66](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/66)

#### Narrative

As a authority,  
I want to quickly access the incident list,  
So that I can monitor and respond to incidents efficiently.

#### Preconditions / Triggers

1. Authority is authenticated.
2. Authority has access to a neighborhood or assigned areas.
3. Incidents exist in the system.

#### Main flow

1. Authority navigates to the “Incidents” page.
2. Application shows a list of incidents (sorted by time/severity if available).
3. Authority filters incidents (e.g., by category, status, neighborhood).
4. Authority selects an incident to view details and location.
5. Authority takes action as needed (outside the scope of this scenario).

---

### SCN-011: Authorities can locate incidents and residents

**Verifies:** #34  
**Related goals / references:** #50  
**Issue:** [#69](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/69)

#### Narrative

As an authority,  
I want to locate incidents and residents,  
So that I can respond quickly and coordinate support.

#### Preconditions / Triggers

1. Authority is authenticated.
2. Incidents exist and include location (or location can be inferred).
3. Residents have opted-in to share location when requesting help (as defined by requirements).

#### Main flow

1. Authority opens the incidents map/list.
2. Authority selects an incident or help request.
3. Application displays the location on the map.
4. Authority uses location info to plan response.

---

### SCN-012: Authorities can access resident's information

**Verifies:** #34  
**Related goals / references:** #50  
**Issue:** [#70](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/70)

#### Narrative

As an authority,  
I want to access resident information when needed,  
So that I can provide appropriate assistance.

#### Preconditions / Triggers

1. Authority is authenticated.
2. Authority has permission to view resident information (as defined by requirements).
3. The resident profile exists.

#### Main flow

1. Authority selects a resident from an incident/help request context.
2. Application displays resident profile details (as allowed by permissions).
3. Authority uses the information to support response.

---

### SCN-017: Authority chats with residents

**Verifies:** #43  
**Related goals / references:** #53  
**Issue:** [#75](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/75)

#### Narrative

As an authority,  
I want to chat with residents,  
So that I can request details and provide guidance quickly.

#### Preconditions / Triggers

1. Authority is authenticated.
2. Resident is reachable through in-app communication.
3. A chat channel exists (incident-related or direct).

#### Main flow

1. Authority opens the chat interface.
2. Authority selects a resident or incident thread.
3. Authority sends a message requesting information or giving instructions.
4. Resident replies; the conversation is logged.

---

## Caretaker scenarios

### SCN-018: Caretaker monitors resident safety

**Verifies:** #31  
**Related goals / references:** #45  
**Issue:** [#76](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/76)

#### Narrative

As a caretaker,  
I want to monitor the safety of a resident under my care,  
So that I can be informed when incidents occur or help is needed.

#### Preconditions / Triggers

1. Caretaker is authenticated.
2. Caretaker is linked to a resident (relationship established).
3. Incidents/help requests for the resident can be shared with caretaker (as defined by permissions).

#### Main flow

1. Caretaker opens the monitored resident view.
2. Application shows recent incidents, alerts, and help requests relevant to that resident.
3. Caretaker receives notifications for critical events (as configured).
4. Caretaker can contact the resident/authorities (as allowed).

---

## Cross-cutting scenarios

### SCN-013: Users can change profile information

**Verifies:** #35  
**Related goals / references:** #52  
**Issue:** [#71](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/71)

#### Narrative

As a user,  
I want to edit my profile information,  
So that my personal details are accurate.

#### Preconditions / Triggers

1. User is authenticated.
2. User profile exists.

#### Main flow

1. User opens profile settings.
2. User edits profile fields (non-sensitive).
3. User saves changes.
4. Application confirms update.

---

### SCN-014: Users can change sensitive information

**Verifies:** #42  
**Related goals / references:** #52  
**Issue:** [#72](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/72)

#### Narrative

As a user,  
I want to change sensitive information,  
So that my account remains secure and up to date.

#### Preconditions / Triggers

1. User is authenticated.
2. Re-authentication may be required (as defined by security requirements).

#### Main flow

1. User opens security/account settings.
2. User requests a sensitive change (e.g., password).
3. Application asks for confirmation and/or re-authentication.
4. Application applies the change and confirms success.

---

### SCN-015: User Registration (any role)

**Verifies:** #29  
**Related goals / references:** #52  
**Issue:** [#73](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/73)

#### Narrative

As a new user,  
I want to register an account,  
So that I can access the application.

#### Preconditions / Triggers

1. User is not authenticated.
2. User has required details to register (as defined by requirements).

#### Main flow

1. User opens the registration form.
2. User provides required information and selects role (if applicable).
3. Application validates input and creates the account.
4. User is directed to onboarding (e.g., join/create neighborhood).

---

### SCN-016: Login and authentication process

**Verifies:** #28  
**Related goals / references:** #52  
**Issue:** [#74](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/74)

#### Narrative

As a user,  
I want to log in securely,  
So that only authorized users access the system.

#### Preconditions / Triggers

1. User has an existing account.

#### Main flow

1. User enters credentials (or uses supported auth method).
2. Application verifies credentials.
3. On success, user enters the application.
4. On failure, user sees an error and can retry.

---
