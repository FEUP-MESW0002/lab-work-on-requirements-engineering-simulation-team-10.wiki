# Use Cases (Core-Focused)

This is a core-focused list of use cases for the Neighborhood Safety / Incident Reporting application.  
Actors: **Resident**, **Community Moderator**, **Caretaker**, **Authority**, **Visitor (Unauthenticated)**, **System**.

---

## 1) Account & Access

- **UC-01 Register resident account** (Resident)
- **UC-02 Register caretaker account** (Caretaker)
- **UC-03 Register authority account** (Authority)
- **UC-04 Log in** (Resident / Caretaker / Authority / Moderator)
- **UC-05 Manage account/profile (view/update basic account info)** (All authenticated users)

---

## 2) Neighborhood Membership & Information

- **UC-06 Create neighborhood** (Community Moderator)
- **UC-07 Join neighborhood using code** (Resident)
- **UC-08 View neighborhood public information** (Visitor / Resident / Caretaker / Authority)
- **UC-09 Edit neighborhood public information** (Community Moderator)
- **UC-10 View neighborhood join code** (Community Moderator)
- **UC-11 Promote/demote resident to/from moderator** (Community Moderator)

---

## 3) Incident Reporting & Awareness (Resident)

- **UC-12 Report an incident (quick one-screen report)** (Resident)
- **UC-13 View incident map** (Resident)
- **UC-14 Filter incidents (status / severity / type / distance)** (Resident)
- **UC-15 View incident details (notes/media/type/time/location)** (Resident)
- **UC-16 Receive alerts/notifications for relevant incidents** (Resident / System)

---

## 4) Moderation & Community Safety Controls

- **UC-17 Review incidents pending verification** (Community Moderator)
- **UC-18 Verify incident (mark as verified, visible to residents)** (Community Moderator)
- **UC-19 Remove incident (false report / abuse)** (Community Moderator)
- **UC-20 Send neighborhood broadcast message (type + priority)** (Community Moderator)

---

## 5) Authorities Discovery & Communication

- **UC-21 View list of authorities in neighborhood** (Resident)
- **UC-22 View authority details (profile page/modal)** (Resident)
- **UC-23 Start private chat with authority (non-emergency)** (Resident ↔ Authority)
- **UC-24 SOS emergency request (fast emergency contact)** (Resident ↔ Authority)
- **UC-25 Authority views incident map + filters + distance range** (Authority)
- **UC-26 Authority edits own public info** (Authority)
- **UC-27 Moderator edits authority info in their neighborhood** (Community Moderator)

---

## 6) Help Requests & Resident Information Sharing

- **UC-28 Resident creates/updates personal + health profile** (Resident)
- **UC-29 Resident chooses what information to share during SOS/help** (Resident)
- **UC-30 Authority views resident information during SOS/help (limited to what’s shared/allowed)** (Authority)

---

## 7) Vulnerable Residents & Caretakers

- **UC-31 Link caretaker to resident using resident code** (Caretaker ↔ Resident)
- **UC-32 Caretaker views linked resident information** (Caretaker)
- **UC-33 Caretaker locates resident (consent-based service)** (Caretaker ↔ Resident)
- **UC-34 Caretaker triggers “alert resident” (alarm/vibrate/flashlight, consent-based)** (Caretaker ↔ Resident)
- **UC-35 Set alternative emergency contact (requires acceptance/approval)** (Resident ↔ Resident/Caretaker)

---

## 8) System / Platform Capabilities (Supporting Use Cases)

- **UC-36 Persist user data securely** (System)
- **UC-37 Persist neighborhood data securely** (System)
- **UC-38 Display geographic info on map (incidents/neighborhoods/authorities)** (System)
- **UC-39 Exchange messages + show message status (sent/delivered/read)** (System / Users)
- **UC-40 Maintain high availability (reliability requirement as a system capability)** (System)
