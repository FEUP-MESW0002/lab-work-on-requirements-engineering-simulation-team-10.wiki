# User Stories

_Generated from the current GitHub Issues backlog (REQ-STK*) on **2025-12-16**._

This page summarizes the **core user stories** for the Smart Grocery Shopping Assistant, grouped by priority and linked to the canonical requirement issues. It also includes lightweight diagrams and traceability to goals and scenarios for grading-ready documentation.

## Scope and personas

Personas covered in the stakeholder requirements (REQ-STK):

- **Resident** — reports incidents, views neighborhood activity, receives alerts, manages their own profile.
- **Moderator** — reviews/validates reports, manages duplicates and misinformation, supports community trust.
- **Authority** — monitors verified incidents, publishes official guidance, and uses resident-shared information in emergencies.
- **Caretaker** — monitors vulnerable residents (with consent) and can intervene when needed.

## Core user stories

Stories labelled **priority:critical** or **priority:high** in GitHub Issues.

| ID | User story | Priority | Stakeholders | Supports (Goals) | Verified by (Scenarios) |
|---|---|---|---|---|---|
| [REQ-STK-001 (#5)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/5) | As a Resident, I want the system to a resident can submit an incident on a single screen with type, location, photo/video, and a short note. so that fewer steps = faster reporting. | high | Resident | #4 | — |
| [REQ-STK-002 (#10)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/10) | As a Resident, I want the system to residents can have a form with their personal and health information. so that residents' information can be completed automatically later in emergency cases, for example. | high | Resident | #51 | #75 |
| [REQ-STK-003 (#11)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/11) | As a Resident, I want the system to residents should have access to a easy and fast way to contact emergency authorities through a SOS feature. so that when the SOS button is pressed, a call inside the application must be made to the emergency authorities (like 112). | high | Resident | #52 | #69 |
| [REQ-STK-007 (#17)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/17) | As a Resident, I want the system to authorities should be able to visualize information about the resident they are talking to. so that with these information, SOS contacts are much more efficient leading to a faster rescue. | critical | Resident, Authority | #52 | #70, #71 |
| [REQ-STK-008 (#15)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/15) | As a Caretaker, I want the system to caretakers should be able to create an account in the application. so that caretakers need access to the system. | critical | Caretaker | #51 | #75 |
| [REQ-STK-010 (#18)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/18) | As a Authority, I want the system to authorities should be able to visualize information about the resident they are communicating with. so that with these information, help requests are much more efficient leading to a faster rescue. | critical | Authority | — | — |
| [REQ-STK-015 (#25)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/25) | As a Resident, I want the system to residents can access a page with a map displaying the incidents reported by other residents of the area so that residents can easily visualize what is happening around them. | critical | Resident | #4, #63 | #64 |
| [REQ-STK-016 (#26)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/26) | As a Resident, I want the system to residents should be able to access the information for an incident. so that it is important for residents to be able to visualize details about incidents that can affect them. | critical | Resident | #4, #63 | #64 |
| [REQ-STK-017 (#28)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/28) | As a Moderator, I want the system to moderators should have the ability to send broadcast messages to the neighborhood. so that it is important for the Moderators of the community to send quick and short messages to everyone without having the necessity to group everyone in a meeting. | critical | Moderator | #46 | — |
| [REQ-STK-018 (#27)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/27) | As a Resident, I want the system to residents should be able to access their unique code. so that residents can use the unique code so caretakers can relate to them. | critical | Resident | #48 | — |
| [REQ-STK-020 (#30)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/30) | As a Moderator, I want the system to user can create a group for their neighborhood. so that the user can only access the main functionalities if they are in a neighborhood. | critical | Moderator | #46 | — |
| [REQ-STK-021 (#32)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/32) | As a Resident, I want the system to a User should be able to create a new account in order to use the application. so that in order to use the application, a user should be able to create an account to save their information for future uses. | critical | Resident | #51 | #75 |
| [REQ-STK-022 (#35)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/35) | As a Resident, I want the system to all users should be able to log in into the app regarding their type (caretaker, resident, authority). so that all users should be able to have their information saved and able to reuse it, so that they do not need to create an account every time they open the application. | critical | Resident, Caretaker, Authority | #51 | #76 |
| [REQ-STK-023 (#33)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/33) | As a Resident, I want the system to a user should be able to join an existing neighborhood. so that the user can only access the main functionalities if they are in a neighborhood. | critical | Resident | #48 | #72 |
| [REQ-STK-025 (#36)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/36) | As a Authority, I want the system to authorities should be able to register into the app. so that the police should be able to register to the app so that they can reach residents in a more effective way. | critical | Authority | #51 | #77 |
| [REQ-STK-027 (#38)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/38) | As a Moderator, I want the system to moderators can view and edit the details of the neighborhood they are assigned to. so that as both residents and non-residents will be able to view each neighborhood's detailed information, it is also required to have someone responsible for eliciting and maintaining this information. | high | Moderator | #46 | — |
| [REQ-STK-028 (#39)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/39) | As a Resident, I want the system to residents can access a list of authorities located in their neighborhood through the application. so that residents at some point might need to interact with an authority for a non-emergency reason, and for that reason, it is important to have a means of passively getting information regarding those authorities whenever it is required. | high | Resident | #50 | — |
| [REQ-STK-030 (#41)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/41) | As a Resident, I want the system to residents can chat with an authority of their choice through the application. so that sometimes, residents will require non-emergency interactions with an authority, where it is not critical for them to respond immediately. | high | Resident, Authority | #50 | — |
| [REQ-STK-031 (#42)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/42) | As a Authority, I want the system to authorities with an account should be able to login into the application. so that authorities should be able to access the system and its functionalities. | critical | Authority | #51 | #76 |
| [REQ-STK-033 (#44)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/44) | As a Moderator, I want the system to moderators should have the option to "verify" an incident in the application. so that it is important for moderators to verify if incidents uploaded are real. | high | Moderator | #4, #67 | — |
| [REQ-STK-035 (#53)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/53) | As a Authority, I want the system to authorities can edit their public-facing authority information that will be displayed on the neighborhood's application page. so that residents need to have an accessible way to learn more about the authorities available in their neighborhood. | high | Authority | #50 | — |

### Core journey overview

```mermaid
flowchart LR
  subgraph Resident
    R1["Report incident"]
    R2["View incidents"]
    R3["Track status"]
    R4["Receive alerts"]
  end
  subgraph Moderator
    M1["Review report"]
    M2["Verify and publish"]
    M3["Reject or merge"]
  end
  subgraph Authority
    A1["Monitor verified incidents"]
    A2["Access SOS info"]
    A3["Send guidance update"]
  end
  subgraph Caretaker
    C1["Monitor vulnerable resident"]
    C2["Contact if needed"]
  end

  R1 --> M1 --> M2 --> A1 --> A3 --> R4
  A3 --> R3
  R2 --> A1
  M3 --> R3
  R4 --> C1 --> C2
```

## Additional user stories

Stories labelled **priority:medium** or **priority:low** in GitHub Issues.

| ID | User story | Priority | Stakeholders | Supports (Goals) | Verified by (Scenarios) |
|---|---|---|---|---|---|
| [REQ-STK-004 (#12)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/12) | As a Resident, I want the system to residents should have access to a simple way to contact authorities to request non-emergency help. so that residents need to have access to a chat inside the application where they can contact the desired authority to report incidents or ask questions. | medium | Resident | #52 | #68 |
| [REQ-STK-005 (#13)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/13) | As a Resident, I want the system to residents can edit their personal information. so that residents can change some information such as their address or medication, so they must have the ability to change it in their profile. | medium | Resident | #51 | — |
| [REQ-STK-006 (#14)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/14) | As a Caretaker, I want the system to caretakers should be able to access the information of the vulnerable resident they are related to. so that caretakers need to verify the information sent by vulnerable residents. | medium | Caretaker | #47 | — |
| [REQ-STK-009 (#16)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/16) | As a Caretaker, I want the system to caretakers should be able to relate themselves to a existing resident. so that resident will send a unique code to caretaker, the last will input this value into the system when relating to find the correct resident. | medium | Caretaker | #47 | #78 |
| [REQ-STK-011 (#20)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/20) | As a Resident, I want the system to caretakers should be able to locate vulnerable residents they're related to instantly and precisely on demand. so that caretakers who are responsible for vulnerable residents must have a quick and precise way of finding out where the vulnerable residents are when they don't appear to be contactable. | medium | Resident, Caretaker | #47 | — |
| [REQ-STK-012 (#21)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/21) | As a Caretaker, I want the system to caretakers should be able to alert vulnerable residents they're related to instantly on demand. so that caretakers who are responsible for vulnerable residents must have a quick way of alerting vulnerable residents when they don't appear to be contactable. | low | Caretaker | #47 | — |
| [REQ-STK-014 (#24)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/24) | As a Resident, I want the system to each resident must be able to set the person that they want to be contacted when they are not available. so that it is important to delegate important tasks or help requests to someone we trust when we are not available. | medium | Resident | #51 | #75 |
| [REQ-STK-019 (#29)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/29) | As a Resident, I want the system to moderators should be able to upgrade residents to moderators and also downgrade moderators to simple residents. so that having only one moderator per neighborhood can lead to overwhelm, so they have the necessity to have more people helping them. | medium | Resident, Moderator | #46 | — |
| [REQ-STK-024 (#34)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/34) | As a Moderator, I want the system to moderators should be able to access a unique code from their neighborhood so they can share it with other users that are still not in the app's neighborhood so that this is how users can join the neighborhoods later. | medium | Moderator | #48 | — |
| [REQ-STK-026 (#37)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/37) | As a Resident, I want the system to users can access a neighborhood's information within the application so that is it important for users to be able to view the core information regarding the neighborhoods they're gonna be interacting with, whether it's their area of residence, a neighborhood they're gonna be passing through, or simply out of curiosity. | medium | Resident | #48, #74 | #73 |
| [REQ-STK-029 (#40)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/40) | As a Moderator, I want the system to moderators can edit authorities' public-facing authority information that is gonna be presented on the neighborhood's application page. so that it's important for the residents to have an accessible means of finding out more about each of the authorities available in their neighborhood. | low | Moderator | #50 | — |
| [REQ-STK-032 (#43)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/43) | As a Resident, I want the system to residents should be able to access the information for a specific authority. so that a user needs to be able to see the complete information for authorities around them. | medium | Resident, Authority | #50 | — |
| [REQ-STK-034 (#45)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/45) | As a Authority, I want the system to authorities should be able to access map of incidents of near neighborhoods so that the possibility to view incidents would make it easier for authorities to monitor areas. | medium | Authority | #4, #63 | #65 |
| [REQ-STK-036 (#66)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/66) | As a Authority, I want the system to authorities should be able to access the information for an incident. so that it is important for authorities to be able to visualize details about incidents so they can decided to act upon them or not. | medium | Authority | #63 | #65 |

## Traceability snapshot

This diagram shows a small subset of core stakeholder requirements and the scenarios that verify them (based on the **SCN** issues’ `Verifies` sections).

```mermaid
flowchart LR
  REQ007["REQ-STK-007 Authorities access to"]
  REQ008["REQ-STK-008 Caretaker's registration"]
  REQ015["REQ-STK-015 Residents can access"]
  REQ016["REQ-STK-016 Residents can access"]
  REQ021["REQ-STK-021 User's registration"]
  REQ022["REQ-STK-022 User log in"]
  REQ023["REQ-STK-023 User can join a"]
  REQ025["REQ-STK-025 Authorities'"]
  SCN007["SCN-007 Resident fast, easy"]
  SCN011["SCN-011 Authority receives help"]
  SCN012["SCN-012 Authority receives SOS"]
  SCN013["SCN-013 Resident enrolls in a"]
  SCN015["SCN-015 Resident/Moderator/Caret"]
  SCN016["SCN-016 Resident/Moderator/Caret"]
  SCN017["SCN-017 Authority registration"]
  REQ007 --> SCN011
  REQ007 --> SCN012
  REQ008 --> SCN015
  REQ015 --> SCN007
  REQ016 --> SCN007
  REQ021 --> SCN015
  REQ022 --> SCN016
  REQ023 --> SCN013
  REQ025 --> SCN017
```

## Deprecations and closed items

The following stakeholder requirements exist in the issue history but are **closed** (kept here to avoid mismatches with “all REQ-STK” claims):

- [REQ-STK-013 (#22)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/22) — _closed_

## Notes for reviewers

- Each user story links to its canonical **REQ-STK** issue (single source of truth for details and acceptance criteria).
- Priority comes from the **priority:* labels** on those issues.
- “Verified by (Scenarios)” is derived from the **SCN** issues’ `Verifies` sections (this avoids traceability gaps if a requirement is missing the reciprocal backlink).
