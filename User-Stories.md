# User Stories

This page lists the user stories for the **Neighborhood Safety & Incident Reporting App**. In this project, user stories are captured as **Stakeholder Requirements** (`REQ-STK-*`) and maintained as GitHub issues.

There are **35 active user stories** in the current scope.

## Quick navigation

- [Home](Home)
- [Project Overview](Project-Overview)
- [Goals](Goals)
- [Requirements](Requirements)
- [Scenarios](Scenarios)
- [Use Cases](Use-Cases)

## Conventions

- **User story IDs:** `REQ-STK-###` (Stakeholder Requirements).
- The source of truth for each user story is its GitHub issue (statement, acceptance criteria, priority, and rationale are kept there).
- Traceability is maintained through links between **Goals** (`G-*`), **User Stories** (`REQ-STK-*`), and **Scenarios** (`SCN-*`).

## Traceability overview

```mermaid
flowchart LR
  G[Goals - G-*] --> STK[User Stories - REQ-STK-*]
  STK --> SCN[Scenarios - SCN-*]
  STK --> SYS[System Requirements - REQ-SYS-*]
  STK --> QLT[Quality Requirements - REQ-QLT-*]
  SYS --> TASK[Implementation Tasks - TASK-*]
  SCN --> TASK
```

## Personas

- **Resident:** reports incidents, requests help, and stays informed about neighborhood safety.
- **Community Moderator:** manages neighborhoods, communicates with residents, and verifies incidents.
- **Caretaker:** supports a vulnerable resident and can receive emergency-related information.
- **Local Authority:** responds to incidents, receives SOS information, and manages authority contact information.

## Core user story map

```mermaid
flowchart LR
  subgraph Onboarding_and_neighborhood
    US21[REQ-STK-021 Register account]
    US22[REQ-STK-022 Log in]
    US23[REQ-STK-023 Join neighborhood]
    US20[REQ-STK-020 Create neighborhood]
    US24[REQ-STK-024 Share access code]
  end

  subgraph Incident_reporting_and_visibility
    US01[REQ-STK-001 Report incident]
    US15[REQ-STK-015 View incident map]
    US16[REQ-STK-016 View incident details]
  end

  subgraph Help_and_emergency
    US04[REQ-STK-004 Send help request]
    US03[REQ-STK-003 SOS to authority]
    US07[REQ-STK-007 Authority sees SOS details]
  end

  subgraph Moderation_and_governance
    US33[REQ-STK-033 Verify incidents]
    US17[REQ-STK-017 Broadcast message]
  end

  subgraph Care_network
    US08[REQ-STK-008 Caretaker registration]
    US09[REQ-STK-009 Link caretaker to resident]
    US10[REQ-STK-010 Locate vulnerable resident]
    US14[REQ-STK-014 Alternative resident contact]
  end

  subgraph Authority_tools
    US34[REQ-STK-034 Authority incident map]
    US36[REQ-STK-036 Authority incident details]
  end

  US21 --> US22 --> US23
  US20 --> US24 --> US23
  US23 --> US01 --> US15 --> US16
  US04 --> US03 --> US07
  US16 --> US33
  US01 --> US34 --> US36
  US08 --> US09 --> US10
```

## Core user stories

### Onboarding and neighborhood access

- **REQ-STK-021 — Users can register in the application** ([#72](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/72))
- **REQ-STK-022 — Users can authenticate and login** ([#73](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/73))
- **REQ-STK-020 — Moderators can create neighborhoods** ([#40](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/40))
- **REQ-STK-023 — Users can join a neighborhood** ([#58](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/58))
- **REQ-STK-024 — Moderator can provide neighborhood access code to user** ([#59](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/59))

### Incident reporting and visibility

- **REQ-STK-001 — Report local safety incidents easily** ([#5](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/5))
- **REQ-STK-015 — Residents can access and view incidents map** ([#31](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/31))
- **REQ-STK-016 — Residents can view incident details** ([#35](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/35))

### Help and emergency

- **REQ-STK-004 — Residents can send help request notifications to SOS contact** ([#12](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/12))
- **REQ-STK-003 — Residents can notify authorities about incident (SOS)** ([#11](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/11))
- **REQ-STK-007 — Authorities can access SOS request info** ([#13](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/13))

### Moderation and governance

- **REQ-STK-033 — Moderators can verify incidents** ([#62](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/62))
- **REQ-STK-017 — Moderators can send broadcast message** ([#39](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/39))

### Caretaker support

- **REQ-STK-008 — Caretakers can register in app** ([#15](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/15))
- **REQ-STK-009 — Caretakers can be linked to a vulnerable resident** ([#16](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/16))
- **REQ-STK-010 — Caretaker can locate vulnerable resident** ([#20](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/20))
- **REQ-STK-014 — Vulnerable resident can specify alternative contact details** ([#24](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/24))

### Authority tools

- **REQ-STK-034 — Authorities can access incident map** ([#64](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/64))
- **REQ-STK-036 — Authorities can access incident details** ([#66](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/66))

## Full user story catalog

| User story (REQ-STK) | User story summary | Primary actor(s) | Priority | Status | Supports (Goals) | Verified by (Scenarios) | Issue |
|---|---|---|---|---|---|---|---|
| REQ-STK-001 | Report local safety incidents easily | Resident | Must | Proposed | G-001 ([#4](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/4)) | SCN-001 ([#8](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/8)) | [#5](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/5) |
| REQ-STK-002 | Residents can save profile | Resident | Should | Proposed | G-002 ([#46](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/46)) | — | [#10](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/10) |
| REQ-STK-003 | Residents can notify authorities about incident (SOS) | Resident | Must | Proposed | G-003 ([#47](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/47)) | SCN-002 ([#9](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/9)) | [#11](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/11) |
| REQ-STK-004 | Residents can send help request notifications to SOS contact | Resident | Should | Proposed | G-003 ([#47](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/47)) | SCN-003 ([#14](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/14)) | [#12](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/12) |
| REQ-STK-005 | Residents can contact authorities or caretakers from app | Resident | Could | Proposed | G-003 ([#47](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/47)) | — | [#17](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/17) |
| REQ-STK-006 | Caretakers can access info about the resident | Caretaker | Should | Proposed | G-004 ([#48](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/48)) | — | [#18](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/18) |
| REQ-STK-007 | Authorities can access SOS request info | Local Authority | Must | Proposed | G-003 ([#47](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/47)) | SCN-004 ([#19](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/19)) | [#13](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/13) |
| REQ-STK-008 | Caretakers can register in app | Caretaker | Must | Proposed | G-004 ([#48](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/48)) | SCN-015 ([#75](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/75)) | [#15](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/15) |
| REQ-STK-009 | Caretakers can be linked to a vulnerable resident | Caretaker | Must | Proposed | G-004 ([#48](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/48)) | SCN-005 ([#21](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/21)) | [#16](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/16) |
| REQ-STK-010 | Caretaker can locate vulnerable resident | Caretaker | Should | Proposed | G-004 ([#48](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/48)) | — | [#20](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/20) |
| REQ-STK-011 | Residents can view incident report history | Resident | Could | Proposed | G-001 ([#4](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/4)) | — | [#25](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/25) |
| REQ-STK-012 | Caretakers can receive safety updates | Caretaker | Could | Proposed | G-004 ([#48](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/48)) | — | [#26](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/26) |
| REQ-STK-014 | Vulnerable resident can specify alternative contact details | Resident | Should | Proposed | G-004 ([#48](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/48)) | — | [#24](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/24) |
| REQ-STK-015 | Residents can access and view incidents map | Resident | Must | Proposed | G-005 ([#50](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/50)) | SCN-006 ([#27](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/27)) | [#31](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/31) |
| REQ-STK-016 | Residents can view incident details | Resident | Must | Proposed | G-005 ([#50](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/50)) | SCN-007 ([#34](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/34)) | [#35](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/35) |
| REQ-STK-017 | Moderators can send broadcast message | Community Moderator | Could | Proposed | G-006 ([#51](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/51)) | SCN-008 ([#37](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/37)) | [#39](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/39) |
| REQ-STK-018 | Moderators can delete incidents | Community Moderator | Could | Proposed | G-006 ([#51](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/51)) | — | [#41](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/41) |
| REQ-STK-019 | Moderators can moderate users | Community Moderator | Could | Proposed | G-006 ([#51](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/51)) | — | [#42](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/42) |
| REQ-STK-020 | Moderators can create neighborhoods | Community Moderator | Must | Proposed | G-006 ([#51](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/51)) | SCN-013 ([#58](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/58)) | [#40](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/40) |
| REQ-STK-021 | Users can register in the application | Resident, Community Moderator, Caretaker, Local Authority | Must | Proposed | G-007 ([#52](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/52)) | SCN-015 ([#75](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/75)) | [#72](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/72) |
| REQ-STK-022 | Users can authenticate and login | Resident, Community Moderator, Caretaker, Local Authority | Must | Proposed | G-007 ([#52](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/52)) | SCN-014 ([#73](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/73)) | [#73](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/73) |
| REQ-STK-023 | Users can join a neighborhood | Resident, Community Moderator, Caretaker, Local Authority | Must | Proposed | G-007 ([#52](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/52)) | SCN-013 ([#58](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/58)) | [#58](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/58) |
| REQ-STK-024 | Moderator can provide neighborhood access code to user | Community Moderator | Should | Proposed | G-007 ([#52](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/52)) | — | [#59](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/59) |
| REQ-STK-025 | Authorities can register in app | Local Authority | Must | Proposed | G-008 ([#63](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/63)) | — | [#36](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/36) |
| REQ-STK-026 | Moderators can approve authorities | Community Moderator | Should | Proposed | G-008 ([#63](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/63)) | — | [#43](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/43) |
| REQ-STK-027 | Authorities can update their profiles | Local Authority | Should | Proposed | G-008 ([#63](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/63)) | — | [#45](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/45) |
| REQ-STK-028 | Moderators can remove authority | Community Moderator | Could | Proposed | G-008 ([#63](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/63)) | — | [#47](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/47) |
| REQ-STK-029 | Moderators can manage authority information | Community Moderator | Could | Proposed | G-008 ([#63](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/63)) | SCN-011 ([#60](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/60)) | [#48](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/48) |
| REQ-STK-030 | Moderators can manage resident profile information | Community Moderator | Could | Proposed | G-009 ([#67](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/67)) | — | [#49](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/49) |
| REQ-STK-031 | Moderators can view neighborhood reports | Community Moderator | Should | Proposed | G-009 ([#67](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/67)) | — | [#50](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/50) |
| REQ-STK-032 | Moderators can view incident report history | Community Moderator | Could | Proposed | G-009 ([#67](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/67)) | — | [#51](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/51) |
| REQ-STK-033 | Moderators can verify incidents | Community Moderator | Should | Proposed | G-010 ([#74](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/74)) | SCN-010 ([#62](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/62)) | [#62](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/62) |
| REQ-STK-034 | Authorities can access incident map | Local Authority | Must | Proposed | G-010 ([#74](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/74)) | SCN-012 ([#64](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/64)) | [#64](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/64) |
| REQ-STK-035 | Authorities can set their roster details | Local Authority | Could | Proposed | G-010 ([#74](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/74)) | — | [#65](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/65) |
| REQ-STK-036 | Authorities can access incident details | Local Authority | Must | Proposed | G-012 ([#63](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/63)) | SCN-008 ([#65](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/65)) | [#66](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/66) |

## Closed or deprecated user stories

The following stakeholder requirements are **CLOSED** and are not part of the active user story set:

- [#1](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/1) — Deprecated stakeholder requirement (legacy ID: REQ-STK-01).
- [#22](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/22) — REQ-STK-013 (Caretakers contact vulnerable resident using SMS/phone).
