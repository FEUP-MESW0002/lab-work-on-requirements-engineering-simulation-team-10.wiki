# Scenarios

This page summarizes the key usage scenarios for the Neighborhood Safety & Support application.

- **Source of truth:** each scenario is maintained as a GitHub issue; this page is an index and a readable overview.
- **Traceability:** each scenario explicitly **verifies** one or more requirements via issue links.

## Scenario index

| ID | Scenario | Primary actor | Verifies (issues) | Issue |
| --- | --- | --- | --- | --- |
| SCN-001 | Submit a basic incident | Resident | [#5 — REQ-STK-001: One-screen incident report](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/5), [#6 — REQ-SYS-001: Incident form & create endpoint](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/6), [#7 — REQ-QLT-020: Fast & accessible reporting](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/7) | [#8](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/8) |
| SCN-002 | Moderator verifies reported incident | Moderator | [#44 — REQ-STK-033: Moderators can 'verify' a incident](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/44) | [#54](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/54) |
| SCN-003 | Moderators edit authority information | Moderator | [#40 — REQ-STK-029: Moderators can edit authority information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/40) | [#55](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/55) |
| SCN-004 | Moderator edits neighborhood information | Moderator | [#38 — REQ-STK-027: Moderators can edit the neighborhood information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/38) | [#56](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/56) |
| SCN-005 | Moderator accesses the neighborhood's unique code | Moderator | [#34 — REQ-STK-024: Moderators can access the neighborhood unique code](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/34) | [#57](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/57) |
| SCN-006 | Moderator sends broadcast message | Moderator | [#28 — REQ-STK-018: Moderators can send broadcast messages](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/28) | [#58](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/58) |
| SCN-007 | Resident fast, easy incident visualization | Resident | [#25 — REQ-STK-015: Residents can access map with incidents](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/25), [#26 — REQ-STK-016: Residents can access incident's information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/26), [#61 — REQ-SYS-006: System can display geographic information on a map](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/61) | [#64](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/64) |
| SCN-008 | Authority fast, easy incident visualization | Authority | [#45 — REQ-STK-034: Authorities can access map of incidents](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/45), [#61 — REQ-SYS-006: System can display geographic information on a map](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/61) | [#65](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/65) |
| SCN-009 | Resident help request | Resident | [#12 — REQ-STK-004: Residents can make help request](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/12), [#41 — REQ-STK-030: Residents can chat with a authority](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/41), [#62 — REQ-SYS-007: System allows exchange of messages](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/62) | [#68](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/68) |
| SCN-010 | Resident SOS request | Resident | [#11 — REQ-STK-003: Residents contact SOS emergency contact](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/11), [#17 — REQ-STK-007: Authorities access to resident's information in SOS contact](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/17) | [#69](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/69) |
| SCN-011 | Authority receives help request | Authority | [#12 — REQ-STK-004: Residents can make help request](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/12), [#18 — REQ-STK-010: Authorities access to resident's information in Help request](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/18), [#62 — REQ-SYS-007: System allows exchange of messages](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/62) | [#70](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/70) |
| SCN-012 | Authority receives SOS request | Authority | [#11 — REQ-STK-003: Residents contact SOS emergency contact](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/11), [#17 — REQ-STK-007: Authorities access to resident's information in SOS contact](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/17) | [#71](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/71) |
| SCN-013 | Resident enrolls in a neighborhood | Resident | [#33 — REQ-STK-023: User can join a neighborhood](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/33), [#48 — G-004: Enrolling in a neighborhood](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/48) | [#72](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/72) |
| SCN-014 | Resident access neighborhood information | Resident | [#37 — REQ-STK-026: Users can access the neighborhood information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/37) | [#73](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/73) |
| SCN-015 | Resident/Moderator/Caretaker registration | User Management | [#32 — REQ-STK-021: User's registration](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/32), [#15 — REQ-STK-008: Caretaker's registration](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/15) | [#75](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/75) |
| SCN-016 | Resident/Moderator/Caretaker/Authority log-in | User Management | [#35 — REQ-STK-022: User log in](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/35), [#42 — REQ-STK-031: Authorities' log in](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/42) | [#76](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/76) |
| SCN-017 | Authority registration | User Management | [#36 — REQ-STK-025: Authorities' registration](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/36) | [#77](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/77) |
| SCN-018 | Caretaker relates to resident | Caretaker | [#16 — REQ-STK-009: Caretaker relate to resident](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/16), [#27 — REQ-STK-018: Resident access to unique code](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/27) | [#78](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/78) |

## Verification coverage snapshot

Requirements that are currently verified by at least one scenario (based on each scenario’s **Verifies** section):

| Requirement | Verified by scenarios |
| --- | --- |
| [#5 — REQ-STK-001: One-screen incident report](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/5) | [SCN-001](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/8) |
| [#6 — REQ-SYS-001: Incident form & create endpoint](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/6) | [SCN-001](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/8) |
| [#7 — REQ-QLT-020: Fast & accessible reporting](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/7) | [SCN-001](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/8) |
| [#11 — REQ-STK-003: Residents contact SOS emergency contact](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/11) | [SCN-010](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/69), [SCN-012](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/71) |
| [#12 — REQ-STK-004: Residents can make help request](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/12) | [SCN-009](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/68), [SCN-011](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/70) |
| [#15 — REQ-STK-008: Caretaker's registration](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/15) | [SCN-015](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/75) |
| [#16 — REQ-STK-009: Caretaker relate to resident](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/16) | [SCN-018](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/78) |
| [#17 — REQ-STK-007: Authorities access to resident's information in SOS contact](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/17) | [SCN-010](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/69), [SCN-012](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/71) |
| [#18 — REQ-STK-010: Authorities access to resident's information in Help request](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/18) | [SCN-011](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/70) |
| [#25 — REQ-STK-015: Residents can access map with incidents](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/25) | [SCN-007](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/64) |
| [#26 — REQ-STK-016: Residents can access incident's information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/26) | [SCN-007](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/64) |
| [#27 — REQ-STK-018: Resident access to unique code](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/27) | [SCN-018](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/78) |
| [#28 — REQ-STK-018: Moderators can send broadcast messages](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/28) | [SCN-006](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/58) |
| [#32 — REQ-STK-021: User's registration](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/32) | [SCN-015](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/75) |
| [#33 — REQ-STK-023: User can join a neighborhood](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/33) | [SCN-013](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/72) |
| [#34 — REQ-STK-024: Moderators can access the neighborhood unique code](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/34) | [SCN-005](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/57) |
| [#35 — REQ-STK-022: User log in](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/35) | [SCN-016](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/76) |
| [#36 — REQ-STK-025: Authorities' registration](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/36) | [SCN-017](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/77) |
| [#37 — REQ-STK-026: Users can access the neighborhood information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/37) | [SCN-014](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/73) |
| [#38 — REQ-STK-027: Moderators can edit the neighborhood information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/38) | [SCN-004](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/56) |
| [#40 — REQ-STK-029: Moderators can edit authority information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/40) | [SCN-003](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/55) |
| [#41 — REQ-STK-030: Residents can chat with a authority](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/41) | [SCN-009](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/68) |
| [#42 — REQ-STK-031: Authorities' log in](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/42) | [SCN-016](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/76) |
| [#44 — REQ-STK-033: Moderators can 'verify' a incident](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/44) | [SCN-002](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/54) |
| [#45 — REQ-STK-034: Authorities can access map of incidents](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/45) | [SCN-008](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/65) |
| [#48 — G-004: Enrolling in a neighborhood](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/48) | [SCN-013](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/72) |
| [#61 — REQ-SYS-006: System can display geographic information on a map](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/61) | [SCN-007](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/64), [SCN-008](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/65) |
| [#62 — REQ-SYS-007: System allows exchange of messages](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/62) | [SCN-009](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/68), [SCN-011](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/70) |

## Scenario details

### Resident

## SCN-001: Submit a basic incident
**Issue:** [#8 — SCN-001: Submit a basic incident](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/8)
**Primary actor:** Resident

### Narrative
As a resident,
I want to submit a basic incident to my neighborhood
So that other residents and moderators are aware of the situation.

### Preconditions / Triggers
[ ] Resident is logged into the application.
[ ] Resident is enrolled in a neighborhood.

### Main Flow
1. Resident opens the incident report form.
2. Resident selects the incident type and adds a short description.
3. Resident optionally attaches a photo and/or shares a location.
4. Resident submits the report.
5. The incident is saved and becomes visible in the neighborhood incident feed/map.

### Alternate / Failure Flows
- If required fields are missing, the system shows validation errors and the resident can fix them.
- If location is not shared, the incident is posted without exact coordinates (depending on privacy settings).

### Verifies
- [#5 — REQ-STK-001: One-screen incident report](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/5)
- [#6 — REQ-SYS-001: Incident form & create endpoint](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/6)
- [#7 — REQ-QLT-020: Fast & accessible reporting](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/7)

## SCN-007: Resident fast, easy incident visualization
**Issue:** [#64 — SCN-007: Resident fast, easy incident visualization](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/64)
**Primary actor:** Resident

### Narrative
As a resident,
I want to quickly view incidents around me on a map and in a list
So that I can understand what is happening in my neighborhood.

### Preconditions / Triggers
[ ] Resident is logged into the application.
[ ] Resident is enrolled in a neighborhood.

### Main Flow
1. Resident opens the incidents map/list.
2. The system displays incidents for the neighborhood.
3. Resident filters incidents by type, severity, and/or status.
4. Resident selects an incident to view details.
5. The system shows the incident details (notes, media, type, and location as allowed).

### Alternate / Failure Flows
- If there are no incidents, the map/list shows an empty-state message.
- If media fails to load, the system shows a fallback and still displays text details.

### Verifies
- [#25 — REQ-STK-015: Residents can access map with incidents](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/25)
- [#26 — REQ-STK-016: Residents can access incident's information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/26)
- [#61 — REQ-SYS-006: System can display geographic information on a map](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/61)

## SCN-009: Resident help request
**Issue:** [#68 — SCN-009: Resident help request](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/68)
**Primary actor:** Resident

### Narrative
As a resident,
I want to request non-emergency help from an authority through the app
So that I can get assistance and share relevant information.

### Preconditions / Triggers
[ ] Resident is logged into the application.
[ ] Resident is enrolled in a neighborhood.

### Main Flow
1. Resident selects an authority from the authority list.
2. Resident opens a help request chat.
3. Resident describes the situation and optionally shares information (profile/health/location).
4. Resident sends the help request.
5. Authority receives the message and can respond in the same chat.

### Alternate / Failure Flows
- If the authority is unavailable, the system informs the resident and suggests alternatives (if available).
- If the resident chooses not to share sensitive info, the request still goes through with minimal details.

### Verifies
- [#12 — REQ-STK-004: Residents can make help request](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/12)
- [#41 — REQ-STK-030: Residents can chat with a authority](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/41)
- [#62 — REQ-SYS-007: System allows exchange of messages](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/62)

## SCN-010: Resident SOS request
**Issue:** [#69 — SCN-010: Resident SOS request](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/69)
**Primary actor:** Resident

### Narrative
As a resident,
I want to trigger an SOS request quickly
So that emergency authorities receive my request with the needed information.

### Preconditions / Triggers
[ ] Resident is logged into the application.
[ ] Resident is enrolled in a neighborhood.
[ ] Resident has SOS-capable contact method available (e.g., call integration).

### Main Flow
1. Resident presses the SOS button.
2. The system initiates the SOS contact to emergency services (e.g., 112).
3. The system shares the resident’s selected information and location (as configured).
4. The authority receives the SOS request and can act.

### Alternate / Failure Flows
- If location is unavailable, the SOS still proceeds but without coordinates.
- If the SOS contact cannot be initiated, the system shows an error and suggests alternative emergency steps.

### Verifies
- [#11 — REQ-STK-003: Residents contact SOS emergency contact](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/11)
- [#17 — REQ-STK-007: Authorities access to resident's information in SOS contact](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/17)

## SCN-013: Resident enrolls in a neighborhood
**Issue:** [#72 — SCN-013: Resident enrolls in a neighborhood](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/72)
**Primary actor:** Resident

### Narrative
As a resident,
I want to enroll in a neighborhood using a code
So that I can access neighborhood features.

### Preconditions / Triggers
[ ] Resident is registered and logged in.
[ ] Neighborhood exists and has a valid code.

### Main Flow
1. Resident opens the “Join neighborhood” screen.
2. Resident inputs the neighborhood code.
3. The system validates the code.
4. The resident is added to the neighborhood.
5. The resident gains access to neighborhood incidents, alerts, and authorities.

### Alternate / Failure Flows
- If the code is invalid, the system shows an error and the resident can retry.

### Verifies
- [#33 — REQ-STK-023: User can join a neighborhood](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/33)
- [#48 — G-004: Enrolling in a neighborhood](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/48)

## SCN-014: Resident access neighborhood information
**Issue:** [#73 — SCN-014: Resident access neighborhood information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/73)
**Primary actor:** Resident

### Narrative
As a resident,
I want to access neighborhood information
So that I can understand boundaries, contacts, and important facilities.

### Preconditions / Triggers
[ ] User opens a neighborhood information page (logged in or not, depending on access rules).

### Main Flow
1. User searches/selects a neighborhood.
2. The system displays the neighborhood’s public info (name, boundaries, contacts, facilities).
3. User can navigate to related pages (authorities list, facilities, etc.) if available.

### Alternate / Failure Flows
- If some info is missing, the system still shows what is available.

### Verifies
- [#37 — REQ-STK-026: Users can access the neighborhood information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/37)

### Moderator

## SCN-002: Moderator verifies reported incident
**Issue:** [#54 — SCN-002: Moderator verifies reported incident](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/54)
**Primary actor:** Moderator

### Narrative
As a moderator,
I want to verify an incident in the application
So that residents know it has been confirmed as real and accurate.

### Preconditions / Triggers
[ ] Moderator is logged into the application.
[ ] An incident has been reported by a resident.

### Main Flow
1. Moderator receives a pending verification notification.
2. Moderator selects the incident to review.
3. Moderator reviews the incident details.
4. Moderator clicks “Verify”.
5. The incident status changes to “Verified” and is visible to residents.

### Alternate / Failure Flows
- Moderator removes the incident if it is abusive/false; it disappears from map/list.

### Verifies
- [#44 — REQ-STK-033: Moderators can 'verify' a incident](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/44)

### References
- [#4 — G-001: Fast, easy incident reporting](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/4)

## SCN-003: Moderators edit authority information
**Issue:** [#55 — SCN-003: Moderators edit authority information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/55)
**Primary actor:** Moderator

### Narrative
As a moderator,
I want to edit an authority's information in my neighborhood
So that residents can see accurate and up-to-date details.

### Preconditions / Triggers
[ ] Moderator is logged into the application.
[ ] Target authority exists in the moderator’s neighborhood.

### Main Flow
1. Moderator opens the authority list.
2. Moderator selects an authority to edit.
3. Moderator updates details (type, location, hours, contacts).
4. Moderator saves changes.
5. Updates appear to residents.

### Alternate / Failure Flows
- Validation errors keep the moderator on the edit form until fixed.

### Verifies
- [#40 — REQ-STK-029: Moderators can edit authority information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/40)

### References
- [#50 — G-005: Means of interacting and communication between stakeholders are provided](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/50)

## SCN-004: Moderator edits neighborhood information
**Issue:** [#56 — SCN-004: Moderator edits neighborhood information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/56)
**Primary actor:** Moderator

### Narrative
As a moderator,
I want to edit the public neighborhood information
So that users see accurate and up-to-date neighborhood details.

### Preconditions / Triggers
[ ] Moderator is logged into the application.

### Main Flow
1. Moderator opens the neighborhood page.
2. Moderator edits public-facing details.
3. Moderator saves changes.
4. Changes are visible to users.

### Alternate / Failure Flows
- Validation errors prevent saving until corrected.

### Verifies
- [#38 — REQ-STK-027: Moderators can edit the neighborhood information](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/38)

### References
- [#46 — G-002: Neighborhood management](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/46)

## SCN-005: Moderator accesses the neighborhood's unique code
**Issue:** [#57 — SCN-005: Moderator accesses the neighborhood's unique code](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/57)
**Primary actor:** Moderator

### Narrative
As a moderator,
I want to access my neighborhood’s unique code
So that I can share it with users who want to join.

### Preconditions / Triggers
[ ] Moderator is logged into the application.

### Main Flow
1. Moderator opens neighborhood management.
2. Moderator selects “View neighborhood code”.
3. The system displays the code.
4. Moderator shares it.

### Verifies
- [#34 — REQ-STK-024: Moderators can access the neighborhood unique code](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/34)

### References
- [#48 — G-004: Enrolling in a neighborhood](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/48)

## SCN-006: Moderator sends broadcast message
**Issue:** [#58 — SCN-006: Moderator sends broadcast message](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/58)
**Primary actor:** Moderator

### Narrative
As a moderator,
I want to send broadcast messages to my neighborhood
So that all residents receive important information quickly.

### Preconditions / Triggers
[ ] Moderator is logged into the application.

### Main Flow
1. Moderator opens the broadcast messaging section.
2. Moderator enters message details (type, importance, content).
3. Moderator sends the message.
4. Residents receive the broadcast.

### Alternate / Failure Flows
- Validation errors keep the moderator on the form until fixed.

### Verifies
- [#28 — REQ-STK-018: Moderators can send broadcast messages](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/28)

### References
- [#46 — G-002: Neighborhood management](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/46)

### Authority

## SCN-008: Authority fast, easy incident visualization
**Issue:** [#65 — SCN-008: Authority fast, easy incident visualization](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/65)
**Primary actor:** Authority

### Narrative
As an authority,
I want to view incidents on a map with filters
So that I can monitor nearby neighborhoods and respond effectively.

### Preconditions / Triggers
[ ] Authority is logged in.

### Main Flow
1. Authority opens the incidents map.
2. System shows incidents in range.
3. Authority filters by type and distance.
4. Authority selects incident to view details.

### Verifies
- [#45 — REQ-STK-034: Authorities can access map of incidents](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/45)
- [#61 — REQ-SYS-006: System can display geographic information on a map](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/61)

## SCN-011: Authority receives help request
**Issue:** [#70 — SCN-011: Authority receives help request](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/70)
**Primary actor:** Authority

### Narrative
As an authority,
I want to receive resident help requests in the system
So that I can respond and see the necessary resident-provided info.

### Preconditions / Triggers
[ ] Authority is logged in.
[ ] A resident has sent a help request.

### Main Flow
1. Authority receives a help request notification.
2. Authority opens the conversation.
3. Authority reviews the resident’s shared info.
4. Authority replies / updates status.

### Verifies
- [#12 — REQ-STK-004: Residents can make help request](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/12)
- [#18 — REQ-STK-010: Authorities access to resident's information in Help request](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/18)
- [#62 — REQ-SYS-007: System allows exchange of messages](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/62)

## SCN-012: Authority receives SOS request
**Issue:** [#71 — SCN-012: Authority receives SOS request](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/71)
**Primary actor:** Authority

### Narrative
As an authority,
I want to receive SOS requests with resident info
So that emergency response is faster and safer.

### Preconditions / Triggers
[ ] Authority is reachable via SOS mechanism.
[ ] Resident triggered SOS.

### Main Flow
1. Authority receives SOS request.
2. Authority views resident shared info and location.
3. Authority proceeds with emergency handling.

### Verifies
- [#11 — REQ-STK-003: Residents contact SOS emergency contact](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/11)
- [#17 — REQ-STK-007: Authorities access to resident's information in SOS contact](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/17)

### Caretaker

## SCN-018: Caretaker relates to resident
**Issue:** [#78 — SCN-018: Caretaker relates to resident](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/78)
**Primary actor:** Caretaker

### Narrative
As a caretaker,
I want to relate my account to an existing resident using a code
So that I can receive alerts and support that resident.

### Preconditions / Triggers
[ ] Caretaker is registered and logged in.
[ ] Resident has a unique code.

### Main Flow
1. Resident shares their code with the caretaker.
2. Caretaker inputs the code in the “Relate to resident” flow.
3. System validates and links accounts.
4. Caretaker can access allowed resident info and receive relevant alerts.

### Verifies
- [#16 — REQ-STK-009: Caretaker relate to resident](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/16)
- [#27 — REQ-STK-018: Resident access to unique code](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/27)

### User Management

## SCN-015: Resident/Moderator/Caretaker registration
**Issue:** [#75 — SCN-015: Resident/Moderator/Caretaker registration](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/75)
**Primary actor:** User Management

### Narrative
As a new user,
I want to register an account
So that I can access the application features based on my role.

### Preconditions / Triggers
[ ] User opens the registration screen.

### Main Flow
1. User selects their role (resident/moderator/caretaker).
2. User fills registration fields (name, contact, password, optional documents).
3. System validates inputs.
4. System creates the account.

### Alternate / Failure Flows
- Validation errors prevent submission until corrected.

### Verifies
- [#32 — REQ-STK-021: User's registration](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/32)
- [#15 — REQ-STK-008: Caretaker's registration](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/15)

## SCN-016: Resident/Moderator/Caretaker/Authority log-in
**Issue:** [#76 — SCN-016: Resident/Moderator/Caretaker/Authority log-in](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/76)
**Primary actor:** User Management

### Narrative
As a user,
I want to log into the application
So that I can access my neighborhood and role-specific features.

### Preconditions / Triggers
[ ] User has a registered account.

### Main Flow
1. User opens the login screen.
2. User enters email/phone and password.
3. System validates credentials.
4. User is authenticated and redirected to the home page.

### Alternate / Failure Flows
- Invalid credentials show a warning and allow retry.

### Verifies
- [#35 — REQ-STK-022: User log in](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/35)
- [#42 — REQ-STK-031: Authorities' log in](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/42)

## SCN-017: Authority registration
**Issue:** [#77 — SCN-017: Authority registration](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/77)
**Primary actor:** User Management

### Narrative
As an authority,
I want to register in the application with institutional credentials
So that I can interact with residents in an official capacity.

### Preconditions / Triggers
[ ] Authority opens the registration screen.

### Main Flow
1. Authority enters registration fields (name, contacts, institutional email, password, ID file).
2. System validates inputs and stores the account.
3. Authority can then log in and access authority features.

### Alternate / Failure Flows
- Invalid fields show errors; missing ID prevents submission.

### Verifies
- [#36 — REQ-STK-025: Authorities' registration](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/36)
