# Project Overview

## The Application

**Statement:** A neighborhood safety app where residents can **report incidents**, **receive relevant alerts**, and **communicate with local authorities and neighbors**.

Users can **create or join a neighborhood**. Inside a neighborhood, they can **report incidents/alerts** (with optional photo and location), **see what is happening nearby** (list + map), and **contact the right people** (moderators or authorities) depending on the situation.

### Core capabilities
- **Neighborhood membership:** create a neighborhood (moderator flow) or join an existing one (code flow).
- **Incident reporting:** quick report with category/type, short description, optional photo, and location.
- **Incident visibility:** residents can view incidents in their neighborhood (feed + map) and filter by distance/category/severity/status.
- **Communication:** residents can contact authorities for emergencies (SOS) and for non-emergency help.
- **Moderation:** moderators can review and verify incidents, reduce duplicates, and handle abuse.
- **Alerts/notifications:** residents receive important updates quickly (push notifications, and alternative channels for vulnerable users/caregivers when applicable).

---

## Stakeholders and Needs

### 1) Residents (people living in the area)
- Fast incident reporting (type, photo, location, short text)
- Only relevant alerts (by distance + category)
- Privacy controls (share exact / approximate / no location)

### 2) Vulnerable users & caregivers (elderly, disabled, kids)
- Very simple screens (big buttons, clear words)
- SMS/email option (not only the app)
- Caregiver can receive alerts too

### 3) Community moderators (trusted locals)
- Inbox to review new reports
- Verify incidents and reduce duplicates
- Hide abuse and escalate important cases to authorities
- Keep neighborhood information up to date

### 4) Local authorities (police / firefighters / civil protection)
- A clean feed of incidents (ideally deduplicated/verified)
- Clear evidence (photos, time, map)
- Easy updates back to residents (“received”, “in progress”, “resolved”)

### 5) City services (roads, lights, utilities)
- Filter by category (e.g., streetlight out)
- Batch similar reports
- Simple export or link to their ticket system (conceptually)

### 6) Platform admins (project team)
- Roles & permissions (resident / mod / authority / admin)
- Abuse controls, logs, and basic analytics
- GDPR basics (consent, delete data on request)

---

## Scope Boundaries (for this project)

To keep the project focused on Requirements Engineering, these items are considered **out of scope unless explicitly required**:
- Real-time dispatch/operations systems for authorities
- Full e-government identity verification integrations
- Advanced ML-based fake report detection (moderation is the main control)
- Payments/subscriptions

---

## Requirements Management Approach (Lean GitHub)

We manage requirements using **GitHub Issues** as the main artifacts, with consistent IDs and labels:

- **Goals:** `G-XXX`
- **Stakeholder requirements:** `REQ-STK-XXX`
- **System requirements:** `REQ-SYS-XXX`
- **Quality requirements:** `REQ-QLT-XXX`
- **Scenarios (textual use cases):** `SCN-XXX`
- **Tasks:** `TASK-XXX`

Each issue follows a common structure (statement, rationale, acceptance criteria, dependencies/related) and uses labels for:
- **Type** (goal/req/scenario/task)
- **Status** (proposed/analyzed/approved/in-progress/in-validation/done/rejected)
- **Priority** (critical/high/medium/low)

### Traceability
We maintain lightweight traceability by linking issues:
- **Goals → Requirements → Scenarios/Use Cases → Tasks**
- Scenarios **verify** requirements
- Tasks **implement** requirements

The Wiki stores the more stable documentation (overview, use cases, diagrams), while issues remain the living source of truth for decisions and evolution.

---

# Wiki Navigation

To further explore our project's Wiki, you may navigate to the following pages:

- [**Home**](Home.md) — welcome page project contextualization
- (you are here) *[**Project Overview**](Project-Overview.md) — scope, stakeholders, and how the system works at a high level*
- [**Goals**](Goals.md) — business goals (`G-XXX`)
- [**Requirements**](Requirements.md) — stakeholder/system/quality requirements (`REQ-STK-XXX`, `REQ-SYS-XXX`, `REQ-QLT-XXX`)
- [**Use Cases**](Use-Cases.md) — use case catalog + core diagrams (linked to scenarios)
- [**Scenarios**](Scenarios.md) — textual use cases (`SCN-XXX`) and verification links
- [**Software Requirements Specification**](Software-Requirements-Specification.md) — SRS document in markdown format

or use the sidebar to navigate between pages.

---

## Glossary

- **Neighborhood:** a community space users join to see and report incidents relevant to an area.
- **Incident:** a reported situation (safety, infrastructure, warning, event) with optional evidence and location.
- **Alert / Broadcast:** a message sent to residents (often by moderators) about something important.
- **Authority:** official entities (police, firefighters, civil protection) that can be contacted and can update status.
- **Moderator:** a trusted resident who manages neighborhood information and moderates reports.
