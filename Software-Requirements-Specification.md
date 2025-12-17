# Software Requirements Specification

## Table of Contents
<!-- TOC -->
- [Software Requirements Specification](#software-requirements-specification)
  - [Table of Contents](#table-of-contents)
  - [1. Introduction](#1-introduction)
    - [1.1 Purpose](#11-purpose)
    - [1.2 Scope](#12-scope)
    - [1.3 Definitions, Acronyms, and Abbreviations](#13-definitions-acronyms-and-abbreviations)
    - [1.4 References](#14-references)
    - [1.5 Overview](#15-overview)
  - [2. Overall description](#2-overall-description)
    - [2.1 Product Perspective](#21-product-perspective)
    - [2.2 Product Functions](#22-product-functions)
    - [2.3 User Characteristics](#23-user-characteristics)
    - [2.4 Constraints](#24-constraints)
    - [2.5 Assumptions and Dependencies](#25-assumptions-and-dependencies)
  - [3. Specific Requirements](#3-specific-requirements)
    - [3.1 External Interfaces](#31-external-interfaces)
    - [3.1.1 User Interfaces](#311-user-interfaces)
    - [3.1.2 Hardware Interfaces](#312-hardware-interfaces)
    - [3.1.3 Software Interfaces](#313-software-interfaces)
    - [3.2 Functions](#32-functions)
    - [3.3 Performance Requirements](#33-performance-requirements)
    - [3.4 Logical database requirements](#34-logical-database-requirements)
    - [3.5 Design Constraints](#35-design-constraints)
    - [3.6 Software System Attributes](#36-software-system-attributes)
    - [3.7 Other Requirements](#37-other-requirements)
  - [4. Verification](#4-verification)
  - [5. Appendixes](#5-appendixes)
<!-- TOC -->

## 1. Introduction

### 1.1 Purpose
This Software Requirements Specification (SRS) provides a comprehensive description of the intended purpose and functionality of the **Neighborhood Safety & Incident Reporting App**. It serves as the single source of truth for the project's requirements, ensuring that all stakeholders have a common understanding of the system to be built. The primary audience for this document includes product managers, software developers, and quality assurance testers.

This specification defines *what* the system will do, without explicitly describing *how* it will be implemented. Implementation details will be left to the design and development phases of the project.

### 1.2 Scope
This document defines the requirements for the **Neighborhood Safety & Incident Reporting App** in its initial version. 

The key capabilities and primary purposes of the app include:
-   **Neighborhood Membership:** Users can create or join a neighborhood.
-   **Incident Reporting:** Users can report incidents with details such as type, location, photos, and notes.
-   **Incident Visibility:** Residents can view incidents in their neighborhood on a map and in a feed.
-   **Communication:** Residents can contact authorities for emergencies (SOS) and non-emergency help.
-   **Moderation:** Moderators can verify incidents and manage neighborhood information.
-   **Alerts:** Residents receive important updates and broadcast messages.

The following items are considered **out of scope** for this project:
-   Real-time dispatch systems for authorities.
-   Full e-government identity verification integrations.
-   Advanced machine learning for fake report detection.
-   Payments or subscriptions.

### 1.3 Definitions, Acronyms, and Abbreviations

| Term | Definition |
|---|---|
| API | Application Programming Interface - A set of definitions and protocols for building and integrating application software |
| SRS | Software Requirements Specification - A document that describes the intended purpose, requirements, and nature of a software |
| UI | User Interface - The visual part of computer application through which a user interacts with a software |
| Neighborhood | A community space, usually corresponding to a geographic area, that users can join to see and report relevant incidents. |
| Incident | A reported situation (safety, infrastructure, warning, event) with optional evidence and location. |
| Alert / Broadcast | A message sent to residents (often by moderators) about something important. |
| Authority | Official entities (police, firefighters, civil protection) that can be contacted and can update status. |
| Moderator | A trusted resident who manages a specific neighborhood's information and moderates reports. |

### 1.4 References
The present SRS is based on the information provided in the following documents:

| Document | Description |
|---|---|
| [Project Overview](Project-Overview.md) | Provides a high-level overview of the project, including its scope, stakeholders, and core capabilities. |
| [Goals](Goals.md) | Lists the core goals of the Neighborhood Safety application. |
| [Use Cases](Use-Cases.md) | Presents the use-case model of the application. |
| [User Stories](User-Stories.md) | Lists the user stories for the application. |
| [Requirements (Wiki)](Requirements.md) | Consolidates the stakeholder, system, and quality requirements. |
| [Requirements (GitHub Issues)](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues) | GitHub Issues tracking the requirements mentioned above, in the Wiki. |

### 1.5 Overview
This SRS is organized into the following sections:

-   **Section 1: Introduction** - Provides an overview of the SRS, including its purpose, scope, definitions, and references.
-   **Section 2: Overall Description** - Describes the product perspective, product functions, user characteristics, constraints, and assumptions.
-   **Section 3: Specific Requirements** - Details the specific requirements of the system, including external interfaces, functions, and performance requirements.
-   **Section 4: Verification** - Describes how the requirements will be verified.
-   **Section 5: Appendixes** - Includes any additional information that supports the SRS.

## 2. Overall description

### 2.1 Product Perspective
The **Neighborhood Safety & Incident Reporting App** is a new, self-contained product designed to improve safety and communication within local communities. It is intended as a mobile-first application that provides a dedicated platform for residents to report incidents, receive alerts, and connect with neighbors and local authorities.

The app is not a replacement for existing emergency services (such as 112/991), but rather a supplementary tool that empowers communities to manage and respond to non-emergency situations more effectively. It is a standalone product that does not have any dependencies on other systems, although it may be extended in the future to integrate with other platforms.

The product is owned by the **2025 ERMS group project team - Neighborhood Safety & Incident Reporting App -** and will possibly be maintained and enhanced by them or other collaborators in the future.

### 2.2 Product Functions
The major functions of the **Neighborhood Safety & Incident Reporting App** are summarized below:

-   **User Management:**
    -   Users can register for a new account as a resident, caretaker, or authority.
    -   Users can log in to their account.
    -   Users can manage their profile information.
-   **Neighborhood Management:**
    -   Moderators can create and manage neighborhoods.
    -   Residents can join a neighborhood using a unique code.
-   **Incident Management:**
    -   Residents can report incidents with details such as type, location, photos, and notes.
    -   Residents and authorities can view incidents on a map and in a feed.
    -   Moderators can verify incidents.
-   **Communication:**
    -   Residents can send SOS requests to emergency contacts.
    -   Residents can send help requests to authorities.
    -   Residents can chat with authorities.
    -   Moderators can send broadcast messages to residents.
-   **Caretaker Functions:**
    -   Caretakers can be linked to a vulnerable resident's account.
    -   Caretakers can receive alerts and notifications on behalf of the resident.

### 2.3 User Characteristics
The users of the **Neighborhood Safety & Incident Reporting App** can be categorized into the following groups:

-   **Residents:** People living in the area who are the primary users of the app. They can report incidents, receive alerts, and communicate with neighbors and authorities.
-   **Vulnerable Users (& Caregivers):** Elderly, disabled, or other residents who may require special assistance from **Caregivers**. The app provides features to support them, such as simplified interfaces and the ability for **Caregivers** to receive alerts on their behalf.
-   **Community Moderators:** Trusted locals who are responsible for managing their neighborhood within the app. They can verify incidents, remove inappropriate content, and send broadcast messages to residents.
-   **Local Authorities:** Police, firefighters, and other emergency services who can receive incident reports and communicate with residents through the app.

### 2.4 Constraints
The following constraints have been identified for the **Neighborhood Safety & Incident Reporting App**:

-   The application must be a mobile-first application, whose usage is primarily intended for smartphones (iOS and Android).
-   The application will rely on a persistent internet connection for full functionality.
-   Push notifications will be the primary mechanism for sending alerts to users.
-   The system will not include real-time dispatching capabilities for authorities.
-   The system must be designed to be scalable to support a growing number of users and neighborhoods.
-   All user data must be handled in accordance with GDPR and other relevant privacy regulations.

### 2.5 Assumptions and Dependencies
The following assumptions and dependencies have been identified for the **Neighborhood Safety & Incident Reporting App**:

-   **Assumptions:**
    -   Users will have access to a modern smartphone with GPS capabilities.
    -   Users will have a stable internet connection.
    -   Users will be willing to share their location and other relevant information for incident reporting.
    -   Local authorities will be willing to participate in the platform.
-   **Dependencies:**
    -   The app will depend on third-party mapping services (e.g., Google Maps, Apple Maps) for displaying maps and geocoding addresses.

## 3. Specific Requirements

### 3.1 External Interfaces

### 3.1.1 User Interfaces
The user interface of the **Neighborhood Safety & Incident Reporting App** will be designed to be intuitive, user-friendly, and accessible. The following key screens and UI elements will be included:

-   **Registration and Login:** Screens for users to create a new account and log in to their existing account.
-   **Incident Reporting Form:** A single-screen form for users to report incidents, including fields for incident type, description, location, and photo/video upload.
-   **Incident Map and Feed:** A map-based view and a chronological feed for users to visualize and browse incidents in their neighborhood.
-   **Incident Details:** A screen that displays the details of a specific incident, including its type, description, location, and any associated media.
-   **Communication Interface:** A chat-based interface for users to communicate with authorities and a notification center for receiving alerts and broadcast messages.
-   **Neighborhood Management:** Screens for moderators to create and manage neighborhoods, including the ability to access a unique join code.
-   **User Profile:** A screen for users to manage their profile information.

### 3.1.2 Hardware Interfaces
The **Neighborhood Safety & Incident Reporting App** will be designed to run on modern smartphones (iOS and Android) and will utilize their built-in hardware capabilities. The following hardware interfaces will be used:

-   **GPS:** The app will use the device's GPS to determine the user's location for incident reporting and for displaying incidents on a map.
-   **Camera:** The app will use the device's camera to allow users to take and upload photos and videos as part of an incident report.
-   **Network:** The app will require a persistent internet connection (Wi-Fi or cellular) to communicate with the information server and to send and receive data.

### 3.1.3 Software Interfaces
The **Neighborhood Safety & Incident Reporting App** will interact with the following software interfaces:

-   **Information Server:** The mobile app will communicate with an internal information server over HTTPS. The sever will be used to send and receive all data, including user information, incident reports, and messages.
-   **Mapping Services:** The app will use third-party mapping services (e.g., Google Maps, Apple Maps) to display maps, geocode addresses, and provide location-based services.

### 3.2 Functions

Refer to [our GitHub Issues page](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues?q=is%3Aissue%20state%3Aopen%20label%3Atype%3Areq-stakeholder) for detailed and up-to-date stakeholder requirements.

### 3.3 Performance Requirements

Refer to [our GitHub Issues page](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues?q=is%3Aissue%20state%3Aopen%20label%3Atype%3Areq-quality) for detailed and up-to-date quality requirements.

### 3.4 Logical database requirements
This section specifies the logical requirements for the database that will be used to store the application's data.

- The system shall store user information, including user profiles, roles, and credentials.
- The system shall store neighborhood information, including neighborhood name, boundaries, and members.
- The system shall store incident reports, including incident type, location, description, media and other types of data.
- The system shall store communication logs, including messages and alerts.
- All data shall be stored securely and in compliance with GDPR and other relevant privacy regulations.


### 3.5 Design Constraints
This section specifies the design constraints for the software.

-   **Cross-Platform Compatibility**: The application shall be developed as a cross-platform application, supporting both iOS and Android.
-   **GDPR Compliance**: The application shall be designed to be compliant with the General Data Protection Regulation (GDPR).

### 3.6 Software System Attributes
This section specifies the non-functional requirements of the software.

-   **Reliability**: The system shall be highly reliable, to ensure that the system is available when any user can possibly need it (refer to [REQ-QLT-002](https://github.com/FEUP-MESW0002/lab-work-on-requirements-engineering-simulation-team-10/issues/19)).
-   **Security**: The system shall be secure, to protect user data and to prevent unauthorized access to the system.
-   **Usability**: The system shall be easy to use, to ensure that the system is accessible to all users, regardless of their technical knowledge or skills.
-   **Maintainability**: The system shall be easy to maintain, to reduce the cost and effort of future development and maintenance.


### 3.7 Other Requirements
There are no other requirements at this time.

## 4. Verification

For details on verification of requirements, please refer to **Acceptance Criteria** specified in each requirement mentioned in the document.

## 5. Appendixes
There are no appendixes at this time.

> This document was written with the assistance of artificial intelligence for organizing ideas and improving grammar/style.