# Goals

Goals describe *why* the system exists and what outcomes we want to achieve. They drive the requirements and provide a basis for prioritization and validation.

All goals are tracked as GitHub issues with the `G-xxx` identifier and the `type:goal` label (see each goal’s canonical issue reference below).

## Goal model

```mermaid
graph TD
  V["Vision: safer neighborhoods through trusted reporting, relevant alerts, and coordinated response"]
  V --> G001["G-001 Fast easy incident reporting"]
  V --> G002["G-002 Neighborhood management"]
  V --> G003["G-003 Special care for vulnerable residents"]
  V --> G004["G-004 Enrolling in a neighborhood"]
  V --> G005["G-005 Means of interacting and communication between stakeholders are provided"]
  V --> G006["G-006 Users can manage their account"]
  V --> G007["G-007 SOS and Help Requests"]
  V --> G008["G-008 Reporting and visualization of incidents"]
  V --> G009["G-009 Incident verification"]
  V --> G010["G-010 Access to neighborhood information"]
```

## Goals overview

| Goal | Title | Issue | Priority | Status | Main stakeholders | Key supporting issues |
|---|---|---|---|---|---|---|
| G-001 | Fast, easy incident reporting | #4 | critical | proposed | Residents | #5, #6, #7, #8 |
| G-002 | Neighborhood management | #46 | high | proposed | Community moderators, Residents | #28, #29 |
| G-003 | Special care for vulnerable residents | #47 | high | proposed | Caretakers, Residents | #20, #21, #22 |
| G-004 | Enrolling in a neighborhood | #48 | critical | proposed | Community moderators, Residents | #23, #24 |
| G-005 | Means of interacting and communication between stakeholders are provided | #50 | high | proposed | Authority, Community moderators, Residents | #30, #31, #32 |
| G-006 | Users can manage their account | #51 | high | proposed | Authority, Caretakers, Community moderators, Residents | #33, #34, #35 |
| G-007 | SOS and Help Requests | #52 | critical | proposed | Authority, Caretakers, Residents | #37 |
| G-008 | Reporting and visualization of incidents | #63 | high | proposed | Community moderators, Residents | #25, #26, #45 |
| G-009 | Incident verification | #67 | high | proposed | Community moderators | #44 |
| G-010 | Access to neighborhood information | #74 | medium | proposed | Community moderators, Residents | #49, #50 |

## Goal details

## G-001 — Fast, easy incident reporting
**Canonical issue:** #4  
**Status:** Proposed • **Priority:** Critical  
**Primary stakeholders:** Residents

### Goal statement
Residents can quickly and easily report local safety incidents with accurate location and category.

### Success criteria / KPIs
- Time to create an incident report is under 2 minutes for 80 percent of users.
- At least 90 percent of submitted reports include a valid location and category.
- New incidents are visible to relevant residents within 30 seconds.

### Traceability
**Supported by stakeholder requirements:**
- #5 — REQ-STK-001: Residents can report a basic incident quickly
- #7 — REQ-QLT-020: The application should be fast and accessible for reporting incidents

**Supported by system requirements:**
- #6 — REQ-SYS-001: Incident creation endpoint

**Validated by scenarios:**
- #8 — SCN-001: Resident submits a basic incident report


## G-002 — Neighborhood management
**Canonical issue:** #46  
**Status:** Proposed • **Priority:** High  
**Primary stakeholders:** Community moderators, Residents

### Goal statement
Neighborhoods should remain reliable, safe, and organized through clear membership management and moderation capabilities.

### Success criteria / KPIs
- A moderator can remove a reported incident post within 60 seconds of review.
- Less than 5 percent of neighborhoods have unresolved abusive content after 24 hours.

### Traceability
**Supported by stakeholder requirements:**
- #28 — REQ-STK-024: Moderators can manage a neighborhood
- #29 — REQ-STK-025: Residents can see who the neighborhood moderators are


## G-003 — Special care for vulnerable residents
**Canonical issue:** #47  
**Status:** Proposed • **Priority:** High  
**Primary stakeholders:** Caretakers, Residents

### Goal statement
Provide tools for vulnerable residents and their caretakers to receive the right alerts and coordinate assistance when needed.

### Success criteria / KPIs
- Caretakers receive at least 95 percent of critical alerts related to their linked residents within 1 minute.
- The number of missed relevant alerts for vulnerable residents is below 5 percent.

### Traceability
**Supported by stakeholder requirements:**
- #20 — REQ-STK-016: Residents can opt into vulnerable resident support
- #21 — REQ-STK-017: Caretakers are notified for critical incidents
- #22 — REQ-STK-018: Caretakers can manage the linked resident profile


## G-004 — Enrolling in a neighborhood
**Canonical issue:** #48  
**Status:** Proposed • **Priority:** Critical  
**Primary stakeholders:** Community moderators, Residents

### Goal statement
Residents can easily join or create a neighborhood with appropriate verification to maintain trust and relevance.

### Success criteria / KPIs
- 80 percent of users can join or create a neighborhood in under 3 minutes.
- Less than 2 percent of neighborhoods report fake or invalid members.

### Traceability
**Supported by stakeholder requirements:**
- #23 — REQ-STK-019: Residents can create a neighborhood
- #24 — REQ-STK-020: Residents can request to join a neighborhood


## G-005 — Means of interacting and communication between stakeholders are provided
**Canonical issue:** #50  
**Status:** Proposed • **Priority:** High  
**Primary stakeholders:** Authority, Community moderators, Residents

### Goal statement
Enable timely and structured communication between residents, moderators, and authorities so incidents can be understood, coordinated, and resolved.

### Success criteria / KPIs
- Residents can contact an authority and get an acknowledgement within 10 minutes.
- At least 90 percent of authority notifications include incident summary and location.

### Traceability
**Supported by stakeholder requirements:**
- #30 — REQ-STK-026: Residents can communicate with other residents
- #31 — REQ-STK-027: Residents can notify authorities
- #32 — REQ-STK-028: Authorities can respond to incidents


## G-006 — Users can manage their account
**Canonical issue:** #51  
**Status:** Proposed • **Priority:** High  
**Primary stakeholders:** Authority, Caretakers, Community moderators, Residents

### Goal statement
Allow users to create, update, and secure their account so the system can provide trusted identity and personalized experiences.

### Success criteria / KPIs
- Users can reset their password successfully within 2 minutes.
- Login success rate is above 98 percent.
- Account information changes are reflected across the app within 30 seconds.

### Traceability
**Supported by stakeholder requirements:**
- #33 — REQ-STK-029: Residents can manage their profile
- #34 — REQ-STK-030: Residents can manage notification preferences
- #35 — REQ-STK-031: Users can delete their account


## G-007 — SOS and Help Requests
**Canonical issue:** #52  
**Status:** Proposed • **Priority:** Critical  
**Primary stakeholders:** Authority, Caretakers, Residents

### Goal statement
Residents can create SOS or help requests to quickly reach the appropriate responders (authorities and/or caretakers) with enough context to act.

### Success criteria / KPIs
- An SOS request reaches the intended recipients within 15 seconds.
- At least 95 percent of SOS requests include a valid location.
- The user receives feedback (acknowledgement or next steps) within 2 minutes.

### Traceability
**Supported by stakeholder requirements:**
- #37 — REQ-STK-033: Residents can request help


## G-008 — Reporting and visualization of incidents
**Canonical issue:** #63  
**Status:** Proposed • **Priority:** High  
**Primary stakeholders:** Community moderators, Residents

### Goal statement
Residents and moderators can view incidents clearly (by location, type, and time) to understand what is happening in their neighborhood.

### Success criteria / KPIs
- Incident list and map load in under 2 seconds on a typical mobile connection.
- Users can find a specific incident by filters in under 30 seconds.

### Traceability
**Supported by stakeholder requirements:**
- #25 — REQ-STK-021: Residents can view a list of recent incidents
- #26 — REQ-STK-022: Residents can view incidents on a map
- #45 — REQ-STK-041: Residents can view incident details


## G-009 — Incident verification
**Canonical issue:** #67  
**Status:** Proposed • **Priority:** High  
**Primary stakeholders:** Community moderators

### Goal statement
Incidents can be verified to improve trust and reduce misinformation within the neighborhood.

### Success criteria / KPIs
- 80 percent of high-severity incidents are verified or rejected within 30 minutes.
- Verified incidents have a lower duplicate report rate than unverified ones.

### Traceability
**Supported by stakeholder requirements:**
- #44 — REQ-STK-040: Moderators can mark incidents as verified or unverified


## G-010 — Access to neighborhood information
**Canonical issue:** #74  
**Status:** Proposed • **Priority:** Medium  
**Primary stakeholders:** Community moderators, Residents

### Goal statement
Residents can access key neighborhood information (rules, contacts, emergency info, and moderators) to understand how the community operates and what to do in urgent situations.

### Success criteria / KPIs
- 90 percent of users can find neighborhood emergency info in under 30 seconds.
- Neighborhood rules and contacts are visible to all approved members.

### Traceability
**Supported by stakeholder requirements:**
- #49 — DEPRECATED: Reporting and visualization of incidents (duplicate of #48)
- #50 — G-005: Means of interacting and communication between stakeholders are provided




## Notes on traceability

- **Supported by** links point from a goal to the requirements that operationalize it.
- **Validated by** links point to scenarios that demonstrate the goal in realistic usage.
- Not every goal is fully validated yet; gaps are visible through missing scenarios or missing links.
