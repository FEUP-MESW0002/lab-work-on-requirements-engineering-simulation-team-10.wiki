# Goals

This page lists the **core goals** of the Neighborhood Safety application. Goals capture the main outcomes we want for stakeholders and drive the requirements and scenarios.

## Goal overview

| Goal | Title | Issue | Priority | Status |
|---|---|---:|---|---|
| G-001 | Fast, easy incident reporting | [#4](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/4) | critical | proposed |
| G-002 | Neighborhood management | [#46](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/46) | critical | proposed |
| G-003 | Vulnerable residents are given the special care they require | [#47](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/47) | low | proposed |
| G-004 | Enrolling in a neighborhood | [#48](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/48) | critical | proposed |
| G-005 | Means of interacting and communication between stakeholders are provided | [#50](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/50) | critical | proposed |
| G-006 | Account Management | [#51](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/51) | high | proposed |
| G-007 | Residents can make SOS/Help requests | [#52](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/52) | high | proposed |
| G-008 | Fast, easy incident visualization | [#63](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/63) | critical | proposed |
| G-009 | Fast, easy incident verification | [#67](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/67) | high | proposed |
| G-010 | Access to neighborhood information | [#74](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/74) | medium | proposed |

## Goal map

```mermaid
graph TD
  V["Vision: safer neighborhoods through trusted reporting, relevant alerts, and coordination"]
  V --> G001["G-001 Fast, easy incident reporting"]
  V --> G002["G-002 Neighborhood management"]
  V --> G003["G-003 Vulnerable residents are given the special care they require"]
  V --> G004["G-004 Enrolling in a neighborhood"]
  V --> G005["G-005 Means of interacting and communication between stakeholders are provided"]
  V --> G006["G-006 Account Management"]
  V --> G007["G-007 Residents can make SOS and Help requests"]
  V --> G008["G-008 Fast, easy incident visualization"]
  V --> G009["G-009 Fast, easy incident verification"]
  V --> G010["G-010 Access to neighborhood information"]
```

## Goal details

### G-001 — Fast, easy incident reporting
**Canonical issue:** #4  
**Priority:** critical • **Status:** proposed

**Goal statement**  
Residents can report an incident quickly with type, location, photo/video, and a short note.

**Success criteria / KPIs**
- P50 submit time ≤ 60s; P95 ≤ 120s
- Drop-off rate < 15%
- Form error rate < 2%

**Traceability (related issues)**
- **Stakeholder requirements:**
  - #5 — REQ-STK-001: One-screen incident report
- **System requirements:**
  - #6 — REQ-SYS-001: Incident form & create endpoint
- **Quality requirements:**
  - #7 — REQ-QLT-020: Fast & accessible reporting
- **Scenarios:**
  - #8 — SCN-001: Submit a basic incident


### G-002 — Neighborhood management
**Canonical issue:** #46  
**Priority:** critical • **Status:** proposed

**Goal statement**  
Neighborhood creation and management should be available for those who are responsible for it.

**Success criteria / KPIs**
- [ ] People in charge can easily create and manage neighborhoods.
- [ ] Changes to neighborhoods are saved and shown correctly in the system.
- [ ] Moderators can manage roles and communicate with residents smoothly.
- [ ] Only authorized users can manage neighborhoods.

**Traceability (related issues)**
- **Stakeholder requirements:**
  - #28 — REQ-STK-018: Moderators can send broadcast messages
  - #29 — REQ-STK-019: Moderators can promote and demote another resident from/to moderator
  - #30 — REQ-STK-020: Moderator can create a neighborhood
  - #38 — REQ-STK-027: Moderators can edit the neighborhood information


### G-003 — Vulnerable residents are given the special care they require
**Canonical issue:** #47  
**Priority:** low • **Status:** proposed

**Goal statement**  
Vulnerable residents (and caretakers) are given all the tools necessary to facilitate the interaction between them, being the caretaker the main responsible for the vulnerable residents they're associated with.

**Success criteria / KPIs**
- [ ] Caretakers have timely access to the information and tools needed to support residents in their daily needs.
- [ ] Vulnerable residents can reliably receive assistance, guidance, and alerts from their assigned caretakers.
- [ ] The system ensures that only authorized caretakers can view or manage a vulnerable resident’s data.
- [ ] The experience for both residents and caretakers promotes safety, trust, and ease of coordination.

**Traceability (related issues)**
- **Stakeholder requirements:**
  - #14 — REQ-STK-006: Caretakers access to resident's information
  - #16 — REQ-STK-009: Caretaker relate to resident
  - #20 — REQ-STK-011: Caretakers locate vulnerable resident
  - #21 — REQ-STK-012: Caretakers alert vulnerable resident


### G-004 — Enrolling in a neighborhood
**Canonical issue:** #48  
**Priority:** critical • **Status:** proposed

**Goal statement**  
Soon-to-be-resident users should have a means of enrolling in their neighborhood inside the application, while the responsibles for the neighborhood should have a means of providing them access to join it.

**Success criteria / KPIs**
- [ ] Users can easily enroll in their neighborhood through the app.
- [ ] Moderators can give access to new residents.
- [ ] Neighborhood information is available to users who are joining.
- [ ] Only authorized users can grant or receive access to a neighborhood.

**Traceability (related issues)**
- **Stakeholder requirements:**
  - #27 — REQ-STK-018: Resident access to unique code
  - #33 — REQ-STK-023: User can join a neighborhood
  - #34 — REQ-STK-024: Moderators can access the neighborhood unique code


### G-005 — Means of interacting and communication between stakeholders are provided
**Canonical issue:** #50  
**Priority:** critical • **Status:** proposed

**Goal statement**  
The different stakeholders should have a means of interacting with each other, based on their responsibilities and rights in the context of the neighborhood they're associated with.

**Success criteria / KPIs**
- [ ] Stakeholders can easily communicate with each other within the app, following their roles.
- [ ] Access to contact or information is based on each stakeholder’s role.
- [ ] Residents can view and interact with relevant authorities when needed.
- [ ] Information shared between stakeholders is accurate and up to date.

**Traceability (related issues)**
- **Stakeholder requirements:**
  - #39 — REQ-STK-028: Residents can access a list of authorities
  - #40 — REQ-STK-029: Moderators can edit authority information
  - #41 — REQ-STK-030: Residents can chat with a authority
  - #43 — REQ-STK-032: Residents can access a authority information
  - #53 — REQ-STK-035: Authorities can edit their own information


### G-006 — Account Management
**Canonical issue:** #51  
**Priority:** high • **Status:** proposed

**Goal statement**  
Users of all types shall have a means of creating, using, and managing the account associated with their role in the neighborhood. This can include differences in the process between the different stakeholders.

**Success criteria / KPIs**
- [ ] Users can create accounts that match their role in the neighborhood.
- [ ] Users can log in and access their accounts easily.
- [ ] Users can view and update their account information as needed.
- [ ] Account management supports differences between stakeholder roles.

**Traceability (related issues)**
- **Stakeholder requirements:**
  - #10 — REQ-STK-002: Save resident's information
  - #13 — REQ-STK-005: Edit resident's information
  - #15 — REQ-STK-008: Caretaker's registration
  - #24 — REQ-STK-014: Residents have an alternative resident contact
  - #32 — REQ-STK-021: User's registration
  - #35 — REQ-STK-022: User log in
  - #36 — REQ-STK-025: Authorities' registration
  - #42 — REQ-STK-031: Authorities' log in


### G-007 — Residents can make SOS/Help requests
**Canonical issue:** #52  
**Priority:** high • **Status:** proposed

**Goal statement**  
Given the nature of the application, it's crucial for residents to be able to make SOS (emergencies) or regular help requests to the respective authorities, depending on the help they require.

**Success criteria / KPIs**
- [ ] Residents can easily request help depending on the emergency type.
- [ ] Requests reach the appropriate authorities.
- [ ] Authorities have access to the information needed to respond effectively.

**Traceability (related issues)**
- **Stakeholder requirements:**
  - #11 — REQ-STK-003: Residents contact SOS emergency contact
  - #12 — REQ-STK-004: Residents can make help request
  - #17 — REQ-STK-007: Authorities access to resident's information in SOS contact


### G-008 — Fast, easy incident visualization
**Canonical issue:** #63  
**Priority:** critical • **Status:** proposed

**Goal statement**  
Residents and Authorities can visualize incidents and their information.

**Success criteria / KPIs**
- [ ] Residents can access a map with incidents.
- [ ] Authorities can access a map with incidents.

**Traceability (related issues)**
- **Stakeholder requirements:**
  - #25 — REQ-STK-015: Residents can access map with incidents
  - #26 — REQ-STK-016: Residents can access incident's information
  - #45 — REQ-STK-034: Authorities can access map of incidents


### G-009 — Fast, easy incident verification
**Canonical issue:** #67  
**Priority:** high • **Status:** proposed

**Goal statement**  
Community Moderators can verify incidents to prove they are real.

**Success criteria / KPIs**
- [ ] Moderators can verify incidents.

**Traceability (related issues)**
- **Stakeholder requirements:**
  - #44 — REQ-STK-033: Moderators can 'verify' a incident


### G-010 — Access to neighborhood information
**Canonical issue:** #74  
**Priority:** medium • **Status:** proposed

**Goal statement**  
Residents should be able to view informations of their neighborhoods.

**Success criteria / KPIs**
- [ ] Residents can see the information of the desired neighborhood

**Traceability (related issues)**
- **Stakeholder requirements:**
  - #37 — REQ-STK-026: Users can access the neighborhood information


## Deprecated / legacy items

These issues are kept for history and are not part of the active goal set.

- #49 — DEPRECATED: Reporting and visualization of incidents (duplicate of #48)

