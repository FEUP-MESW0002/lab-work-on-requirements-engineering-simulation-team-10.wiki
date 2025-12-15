# Use Cases

This page presents the **use-case model** of the Neighborhood Safety / Incident Reporting application, aligned with our Lean Requirements approach (Goals → Requirements → Scenarios).

---

## Actors

- **Resident**
- **Community Moderator**
- **Caretaker**
- **Authority** (Police / Firefighters / Civil Protection)

Supporting/external services (optional in diagrams):
- **Map service** (maps / geocoding)
- **Notification service** (push notifications)

---

## Use-case diagrams

The diagrams are placed first to provide a quick “big picture”, followed by the detailed use-case catalogue and traceability.

### Diagram 1 — Resident (core usage)

```mermaid
flowchart LR
  Resident[Resident]
  Authority[Authority]

  subgraph System["Neighborhood Safety Platform"]
    UC_Register((Register account))
    UC_Login((Log in))
    UC_Join((Join neighborhood))
    UC_ViewNeighborhood((View neighborhood info))

    UC_Profile((Manage resident profile\n(personal/health)))
    UC_Report((Report incident))
    UC_Map((View incidents map))
    UC_Details((View incident details))

    UC_AuthList((Browse authorities))
    UC_AuthInfo((View authority info))
    UC_Chat((Chat with authority))
    UC_Help((Request help\n(non-emergency)))
    UC_SOS((SOS emergency request))

    UC_Broadcast((Receive broadcast / alerts))
  end

  Resident --> UC_Register
  Resident --> UC_Login
  Resident --> UC_Join
  Resident --> UC_ViewNeighborhood
  Resident --> UC_Profile
  Resident --> UC_Report
  Resident --> UC_Map
  Resident --> UC_Details
  Resident --> UC_AuthList
  Resident --> UC_AuthInfo
  Resident --> UC_Chat
  Resident --> UC_Help
  Resident --> UC_SOS
  Resident --> UC_Broadcast

  Authority --> UC_Chat
  Authority --> UC_Help
  Authority --> UC_SOS

  UC_Details -. "<<extend>>" .-> UC_Map
  UC_Help -. "<<include>>" .-> UC_Chat
  UC_SOS -. "<<include>>" .-> UC_Profile
  UC_Help -. "<<include>>" .-> UC_Profile
```

---

### Diagram 2 — Community Moderator (neighborhood operations)

```mermaid
flowchart LR
  Moderator[Community Moderator]

  subgraph System["Neighborhood Safety Platform"]
    UC_Login((Log in))
    UC_CreateNeighborhood((Create neighborhood))
    UC_JoinCode((View neighborhood join code))
    UC_EditNeighborhood((Edit neighborhood information))

    UC_Verify((Verify or remove incident))
    UC_Broadcast((Send broadcast message))
    UC_EditAuthority((Edit authority information\n(in neighborhood)))
    UC_Roles((Promote / demote moderators))
  end

  Moderator --> UC_Login
  Moderator --> UC_CreateNeighborhood
  Moderator --> UC_JoinCode
  Moderator --> UC_EditNeighborhood
  Moderator --> UC_Verify
  Moderator --> UC_Broadcast
  Moderator --> UC_EditAuthority
  Moderator --> UC_Roles
```

---

### Diagram 3 — Authority (monitoring + communication)

```mermaid
flowchart LR
  Authority[Authority]
  Resident[Resident]

  subgraph System["Neighborhood Safety Platform"]
    UC_Register((Register authority account))
    UC_Login((Log in))

    UC_Map((View incidents map\n(filters, distance)))
    UC_Chat((Chat with resident))

    UC_Help((Handle help request))
    UC_SOS((Handle SOS request))
    UC_ResidentInfo((View resident info\n(for SOS/help)))

    UC_EditProfile((Edit authority public profile))
  end

  Authority --> UC_Register
  Authority --> UC_Login
  Authority --> UC_Map
  Authority --> UC_Chat
  Authority --> UC_Help
  Authority --> UC_SOS
  Authority --> UC_EditProfile

  Resident --> UC_Chat
  Resident --> UC_Help
  Resident --> UC_SOS

  UC_Help -. "<<include>>" .-> UC_ResidentInfo
  UC_SOS -. "<<include>>" .-> UC_ResidentInfo
```

---

### Diagram 4 — Caretaker (supporting vulnerable residents)

```mermaid
flowchart LR
  Caretaker[Caretaker]
  Resident[Resident]

  subgraph System["Neighborhood Safety Platform"]
    UC_Register((Register caretaker account))
    UC_Login((Log in))

    UC_ResidentCode((Resident views own unique code))
    UC_Link((Link caretaker to resident\n(using code)))

    UC_ViewInfo((View linked resident info))
    UC_Locate((Locate resident\n(consent-based)))
    UC_Alert((Alert resident\n(consent-based)))

    UC_AltContact((Set / accept alternative contact))
  end

  Caretaker --> UC_Register
  Caretaker --> UC_Login
  Caretaker --> UC_Link
  Caretaker --> UC_ViewInfo
  Caretaker --> UC_Locate
  Caretaker --> UC_Alert
  Caretaker --> UC_AltContact

  Resident --> UC_ResidentCode
  Resident --> UC_Link

  UC_Link -. "<<include>>" .-> UC_ResidentCode
```

---

## Use-case catalogue (core)

Each use case is linked to its most relevant issues using the **issue number** and **artifact ID** shown in the issue title.

### Account & identity

- **UC-01 Register resident**
  - Actor: Resident
  - Issues: **#32 REQ-STK-021**, **#59 REQ-SYS-004**

- **UC-02 Register caretaker**
  - Actor: Caretaker
  - Issues: **#15 REQ-STK-008**, **#59 REQ-SYS-004**

- **UC-03 Register authority**
  - Actor: Authority
  - Issues: **#36 REQ-STK-025**, **#59 REQ-SYS-004**

- **UC-04 Log in**
  - Actor: Resident / Caretaker / Moderator / Authority
  - Issues: **#35 REQ-STK-022**, **#42 REQ-STK-031**, **#59 REQ-SYS-004**

- **UC-05 Manage resident profile (personal/health)**
  - Actor: Resident
  - Issues: **#10 REQ-STK-002**, **#13 REQ-STK-005**, **#59 REQ-SYS-004**

---

### Neighborhood membership & management

- **UC-06 Create neighborhood**
  - Actor: Community Moderator
  - Issues: **#30 REQ-STK-020**, **#31 REQ-SYS-003**, **#60 REQ-SYS-005**

- **UC-07 Join neighborhood using code**
  - Actor: Resident
  - Issues: **#33 REQ-STK-023**

- **UC-08 View neighborhood information**
  - Actor: Visitor / Resident / Caretaker / Authority
  - Issues: **#37 REQ-STK-026**

- **UC-09 Edit neighborhood information**
  - Actor: Community Moderator
  - Issues: **#38 REQ-STK-027**, **#56 SCN-004**

- **UC-10 View neighborhood join code**
  - Actor: Community Moderator
  - Issues: **#34 REQ-STK-024**, **#57 SCN-005**

- **UC-11 Promote / demote moderators**
  - Actor: Community Moderator
  - Issues: **#29 REQ-STK-019**

---

### Incident reporting & awareness

- **UC-12 Report an incident**
  - Actor: Resident
  - Issues: **#5 REQ-STK-001**, **#6 REQ-SYS-001**, **#7 REQ-QLT-020**, **#8 SCN-001**, **#9 TASK-001**

- **UC-13 View incidents map**
  - Actor: Resident
  - Issues: **#25 REQ-STK-015**, **#61 REQ-SYS-006**

- **UC-14 View incident details**
  - Actor: Resident
  - Issues: **#26 REQ-STK-016**

---

### Moderation & community operations

- **UC-15 Verify or remove an incident**
  - Actor: Community Moderator
  - Issues: **#44 REQ-STK-033**, **#54 SCN-002**

- **UC-16 Send broadcast message**
  - Actor: Community Moderator
  - Issues: **#28 REQ-STK-017**, **#58 SCN-006**, **#23 REQ-SYS-002**

---

### Authorities discovery & communication

- **UC-17 Browse authorities list**
  - Actor: Resident
  - Issues: **#39 REQ-STK-028**

- **UC-18 View authority information**
  - Actor: Resident
  - Issues: **#43 REQ-STK-032**

- **UC-19 Chat with authority (non-emergency)**
  - Actor: Resident ↔ Authority
  - Issues: **#41 REQ-STK-030**, **#62 REQ-SYS-007**

- **UC-20 Request help (non-emergency)**
  - Actor: Resident ↔ Authority
  - Issues: **#12 REQ-STK-004**, **#18 REQ-STK-010**, **#41 REQ-STK-030**

- **UC-21 SOS emergency request**
  - Actor: Resident ↔ Authority
  - Issues: **#11 REQ-STK-003**, **#17 REQ-STK-007**, **#10 REQ-STK-002**

- **UC-22 Authority monitors incidents on a map**
  - Actor: Authority
  - Issues: **#45 REQ-STK-034**, **#61 REQ-SYS-006**

- **UC-23 Authority edits own public profile**
  - Actor: Authority
  - Issues: **#53 REQ-STK-035**

- **UC-24 Moderator edits authority information (in neighborhood)**
  - Actor: Community Moderator
  - Issues: **#40 REQ-STK-029**, **#55 SCN-003**

---

### Caretakers & vulnerable residents

- **UC-25 Resident views own unique code**
  - Actor: Resident
  - Issues: **#27 REQ-STK-018**

- **UC-26 Link caretaker to resident (using code)**
  - Actor: Caretaker (resident provides code)
  - Issues: **#16 REQ-STK-009**, **#27 REQ-STK-018**

- **UC-27 Caretaker views linked resident info**
  - Actor: Caretaker
  - Issues: **#14 REQ-STK-006**

- **UC-28 Caretaker locates resident (consent-based)**
  - Actor: Caretaker
  - Issues: **#20 REQ-STK-011**

- **UC-29 Caretaker alerts resident (consent-based)**
  - Actor: Caretaker
  - Issues: **#21 REQ-STK-012**

- **UC-30 Alternative resident contact**
  - Actor: Resident (and the selected alternative contact accepts)
  - Issues: **#24 REQ-STK-014**

---

## Textual use cases (Scenario issues)

The following scenario issues contain the detailed narratives and flows that operationalize core requirements:

- **#8 SCN-001** Submit a basic incident
- **#54 SCN-002** Moderator verifies reported incident
- **#55 SCN-003** Moderators edit authority information
- **#56 SCN-004** Moderator edits neighborhood information
- **#57 SCN-005** Moderator accesses the neighborhood’s unique code
- **#58 SCN-006** Moderator sends broadcast message

---

## Goal coverage (summary)

- **#4 G-001 Fast, easy incident reporting** → UC-12, UC-13, UC-14
- **#46 G-002 Neighborhood management** → UC-06, UC-08, UC-09, UC-10, UC-11
- **#47 G-003 Vulnerable residents care** → UC-25 to UC-30
- **#48 G-004 Enrolling in a neighborhood** → UC-07, UC-10
- **#50 G-005 Stakeholder communication** → UC-16, UC-19, UC-20, UC-21
- **#51 G-006 Account management** → UC-01 to UC-05
- **#52 G-007 SOS/Help requests** → UC-20, UC-21, UC-22

---

## Supporting system capabilities (not modeled as use cases)

These issues define internal capabilities and quality constraints that support many use cases:

- **#59 REQ-SYS-004** Persist user information
- **#60 REQ-SYS-005** Persist neighborhood information
- **#61 REQ-SYS-006** Display geographic information on a map
- **#62 REQ-SYS-007** Exchange messages (message statuses)
- **#23 REQ-SYS-002** Push notifications
- **#19 REQ-QLT-002** Availability / uptime
- **#7 REQ-QLT-020** Fast & accessible reporting
