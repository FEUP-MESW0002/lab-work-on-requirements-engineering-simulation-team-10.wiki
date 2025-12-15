# Use Cases (Wiki)

This page consolidates the **core use cases** of our Neighborhood Safety / Incident Reporting application.
It is designed to be **traceable to our GitHub issues** (Goals, Requirements, Scenarios) following the Lean Requirements approach.

> Note: In our repo, **Scenario issues (`SCN-*`) are our textual use cases** (narrative + flows + “Verifies” links).
> This wiki page gives the **full use-case model** and points to the relevant issues for details.

---

## System boundary

**Neighborhood Safety Platform**: residents join a neighborhood, report incidents, receive alerts, and communicate with moderators and authorities. Caretakers support vulnerable residents.

---

## Actors

**Primary**
- **Resident**
- **Community Moderator**
- **Caretaker**
- **Authority** (Police / Firefighters / Civil Protection)

**Supporting / external (optional in diagrams)**
- **Notification service** (push notifications / SMS/email gateway)
- **Map service** (maps + geocoding)

---

## Use-case diagram breakdown (recommended)

To keep diagrams readable, we suggest **3 diagrams**:

1) **Resident (core product value)**
2) **Moderator (community safety operations)**
3) **Authority + Caretaker (special roles)**

---

## Use-case catalogue (core-focused, aligned with current issues)

Each use case includes:
- **Primary actor**
- **Goal**
- **Traceability** (links to issues, using `#<number>`)

### Account & Identity

#### UC-01 — Register Resident
- **Actor:** Resident
- **Goal:** Create a resident account to access the platform.
- **Traceability:** #32 (REQ-STK-021)

#### UC-02 — Register Caretaker
- **Actor:** Caretaker
- **Goal:** Create a caretaker account to manage linked residents.
- **Traceability:** #15 (REQ-STK-008)

#### UC-03 — Register Authority
- **Actor:** Authority
- **Goal:** Create an authority account to access authority features.
- **Traceability:** #36 (REQ-STK-025)

#### UC-04 — Log in
- **Actor:** Resident / Caretaker / Moderator / Authority
- **Goal:** Authenticate and access role-based features.
- **Traceability:** #35 (REQ-STK-022), #42 (REQ-STK-031)

#### UC-05 — Manage resident profile (personal + health info)
- **Actor:** Resident
- **Goal:** Save and update personal/health data for safer SOS/help handling.
- **Traceability:** #10 (REQ-STK-002), #13 (REQ-STK-005), #59 (REQ-SYS-004)

---

### Neighborhood Membership & Management

#### UC-06 — Create neighborhood
- **Actor:** Community Moderator
- **Goal:** Create a neighborhood space and become its moderator.
- **Traceability:** #30 (REQ-STK-020), #60 (REQ-SYS-005), #31 (REQ-SYS-003)

#### UC-07 — View neighborhood information
- **Actor:** Visitor / Resident / Caretaker / Authority
- **Goal:** View public information about a neighborhood.
- **Traceability:** #37 (REQ-STK-026)

#### UC-08 — Edit neighborhood information
- **Actor:** Community Moderator
- **Goal:** Keep neighborhood public-facing info accurate and up to date.
- **Traceability:** #38 (REQ-STK-027), SCN: #56 (SCN-004)

#### UC-09 — Get neighborhood join code
- **Actor:** Community Moderator
- **Goal:** Obtain the neighborhood’s invite code to share with residents.
- **Traceability:** #34 (REQ-STK-024), SCN: #57 (SCN-005)

#### UC-10 — Join neighborhood using code
- **Actor:** Resident
- **Goal:** Join an existing neighborhood to access its main features.
- **Traceability:** #33 (REQ-STK-023)

#### UC-11 — Promote / demote moderators
- **Actor:** Community Moderator
- **Goal:** Adjust roles to distribute moderation responsibilities.
- **Traceability:** #29 (REQ-STK-019)

---

### Incident Reporting & Situational Awareness

#### UC-12 — Report an incident
- **Actor:** Resident
- **Goal:** Quickly create an incident report (type, description, location, optional media).
- **Traceability:** #5 (REQ-STK-001), #6 (REQ-SYS-001), #7 (REQ-QLT-020), SCN: #8 (SCN-001)

#### UC-13 — View incidents map
- **Actor:** Resident
- **Goal:** See incidents near the user on a map; understand what’s happening.
- **Traceability:** #25 (REQ-STK-015), #61 (REQ-SYS-006)

#### UC-14 — View incident details
- **Actor:** Resident
- **Goal:** Open an incident and see its detailed information (notes/media/type/etc.).
- **Traceability:** #26 (REQ-STK-016)

---

### Moderation & Community Operations

#### UC-15 — Verify (or remove) an incident
- **Actor:** Community Moderator
- **Goal:** Confirm incidents as real (or remove abusive/false reports).
- **Traceability:** #44 (REQ-STK-033), SCN: #54 (SCN-002)

#### UC-16 — Send broadcast message to neighborhood
- **Actor:** Community Moderator
- **Goal:** Send a broadcast message with priority/type to all neighborhood members.
- **Traceability:** #28 (REQ-STK-017), SCN: #58 (SCN-006), #23 (REQ-SYS-002)

---

### Authorities Discovery & Communication

#### UC-17 — View authorities list
- **Actor:** Resident
- **Goal:** Browse available authorities relevant to the neighborhood.
- **Traceability:** #39 (REQ-STK-028)

#### UC-18 — View authority details
- **Actor:** Resident
- **Goal:** Open an authority profile (contacts, address, working hours, etc.).
- **Traceability:** #43 (REQ-STK-032)

#### UC-19 — Chat with authority (non-emergency)
- **Actor:** Resident ↔ Authority
- **Goal:** Start/continue a private conversation for non-emergency interactions.
- **Traceability:** #41 (REQ-STK-030), #62 (REQ-SYS-007)

#### UC-20 — SOS emergency request
- **Actor:** Resident ↔ Authority
- **Goal:** Trigger SOS and share critical information for emergency response.
- **Traceability:** #11 (REQ-STK-003), #17 (REQ-STK-007), #10 (REQ-STK-002)

#### UC-21 — Help request (non-emergency)
- **Actor:** Resident ↔ Authority
- **Goal:** Request help through the platform (often via chat), optionally sharing info.
- **Traceability:** #12 (REQ-STK-004), #18 (REQ-STK-010), #10 (REQ-STK-002)

#### UC-22 — Authority monitors incidents on map
- **Actor:** Authority
- **Goal:** View and filter incidents by type/distance to support response planning.
- **Traceability:** #45 (REQ-STK-034), #61 (REQ-SYS-006)

#### UC-23 — Authority edits own public profile
- **Actor:** Authority
- **Goal:** Maintain authority info shown to residents (hours, contacts, etc.).
- **Traceability:** #53 (REQ-STK-035)

#### UC-24 — Moderator edits authority info (in their neighborhood)
- **Actor:** Community Moderator
- **Goal:** Maintain authority information for residents’ visibility.
- **Traceability:** #40 (REQ-STK-029), SCN: #55 (SCN-003)

---

### Vulnerable Residents & Caretakers

#### UC-25 — Resident views their unique code
- **Actor:** Resident
- **Goal:** Access the unique code that can be shared with caretakers for linking.
- **Traceability:** #27 (REQ-STK-018)

#### UC-26 — Caretaker links to resident (using code)
- **Actor:** Caretaker (Resident provides code)
- **Goal:** Relate caretaker account to an existing resident.
- **Traceability:** #16 (REQ-STK-009)

#### UC-27 — Caretaker views linked resident info
- **Actor:** Caretaker
- **Goal:** View only the linked resident’s information.
- **Traceability:** #14 (REQ-STK-006)

#### UC-28 — Caretaker locates linked resident (on demand)
- **Actor:** Caretaker
- **Goal:** Locate the resident (consent-based service).
- **Traceability:** #20 (REQ-STK-011)

#### UC-29 — Caretaker alerts linked resident (on demand)
- **Actor:** Caretaker
- **Goal:** Trigger alert actions on the resident device (consent-based).
- **Traceability:** #21 (REQ-STK-012)

#### UC-30 — Set alternative resident contact
- **Actor:** Resident
- **Goal:** Assign a trusted person to be contacted when unavailable (with approval).
- **Traceability:** #24 (REQ-STK-014)

---

## Key include/extend relationships (for diagrams)

These are helpful to make UML use-case diagrams clean and “high-grade”:

- **UC-21 Help request** *includes* **UC-19 Chat with authority** (chat is the channel; help is the intent).
- **UC-20 SOS request** *includes* **UC-05 Manage resident profile** (info prepared in advance, used during SOS).
- **UC-12 Report incident** *includes* “capture location” and “attach media” (optional parts can be modeled as `<<extend>>`).
- **UC-15 Verify incident** *extends* “Remove incident” (alternate outcome of moderation).
- **UC-16 Broadcast message** *includes* **UC-31 Notify users** (if you model notification delivery explicitly).
- **UC-13 View incidents map** *includes* “filter incidents” (status/severity/type/radius).

> If we keep diagrams strict to current issues, we can avoid introducing new nodes like UC-31, and instead keep “notify” as internal behavior linked to #23 (REQ-SYS-002).

---

## Traceability summary (quick view)

The scenarios currently act as “textual use cases” for the most important flows:

- **SCN-001** Submit incident → #8
- **SCN-002** Verify incident → #54
- **SCN-003** Moderator edits authority info → #55
- **SCN-004** Moderator edits neighborhood info → #56
- **SCN-005** Moderator accesses join code → #57
- **SCN-006** Moderator sends broadcast → #58

---

## Out of scope / future use cases (not core for this iteration)

We intentionally do **not** model these as core use cases unless they appear in issues:
- City services integration (ticket export / integration)
- Platform admin analytics dashboards
- Full GDPR operational workflows beyond “basics” requirements

(If we add them later, they should be introduced as explicit issues and traced like the others.)
