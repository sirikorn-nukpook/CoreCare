# CoreCare — Healthcare Web Application UI/UX Design

**Academic team project | Human–Computer Interaction (HCI) | SIIT, Thammasat University**

CoreCare is a collaborative healthcare web application design prototype that explores how physicians can access patient information, manage daily appointments, and navigate clinical workflows from a unified interface.

**My role:** UI/UX Design & User Research — Sirikorn Nukpook  
**Tools and methods:** Figma, physician interviews, paper prototyping, peer feedback

[View Figma design](https://www.figma.com/design/dqlWIdO8TfXiZHU786eBXt/HCI-CoreCare?node-id=0-1) · [Explore interactive prototype](https://www.figma.com/proto/dqlWIdO8TfXiZHU786eBXt/HCI-CoreCare?node-id=0-1)

## Project overview

The project explores a physician-facing interface that brings patient information and clinical tasks together. The goal was to design a clear, navigable experience for finding relevant information and moving between daily workflows, including patient management, medical records, laboratory requests, prescriptions, and appointments.

CoreCare is a **design prototype**, not a deployed hospital system or production healthcare application.

## My contributions

- Designed the **Home Dashboard** and **Patient List** interfaces in Figma.
- Collaborated with a teammate to create paper prototypes and gathered feedback from classmates.
- Participated in online physician interviews to understand healthcare workflow challenges and user requirements.
- Edited the interview videos for the team's academic project.

## Design process

| Stage | Activities |
| --- | --- |
| User research | Participated in physician interviews to understand workflow needs and challenges. |
| Low-fidelity prototyping | Collaborated on paper prototypes to explore interface layouts. |
| Feedback | Gathered feedback from classmates on the paper prototype. |
| High-fidelity design | Designed the Home Dashboard and Patient List screens in Figma. |
| Interactive prototype | The team connected screens and component states to demonstrate navigation and selected interactions. |

## My design showcase

### 1. Home Dashboard

[View Home Dashboard in Figma](https://www.figma.com/design/dqlWIdO8TfXiZHU786eBXt/HCI-CoreCare?node-id=3-2)

The dashboard brings together information relevant to a physician's daily workflow:

- Calendar and appointment overview.
- Patient record summary, including active cases, patients for the day, treatment status, and follow-ups.
- Monthly patient count visualization.
- Important updates and a preview of patient information.
- Navigation to the patient list and individual medical record screens.

The design groups related information so physicians can scan key information without first opening several separate screens.

### 2. Patient List

[View Patient List in Figma](https://www.figma.com/design/dqlWIdO8TfXiZHU786eBXt/HCI-CoreCare?node-id=10-24)

The patient list organizes patient information in a table with:

- Search field for finding patient information.
- Patient names, contact details, last consultation, upcoming appointment, and treatment status.
- Status indicators with interactive component states in the prototype.
- Navigation to the medical record screen and back to the dashboard.

The search field represents a proposed interface; this Figma prototype does not implement a searchable patient database.

## Interactive navigation

```mermaid
flowchart LR
    Home["Home Dashboard"] <-->|"Navigation"| List["Patient List"]
    Home -->|"View medical record"| Record["Medical Record"]
    List -->|"Select patient"| Record
```

This diagram describes the prototype navigation observed in the two screens I designed, rather than a backend system architecture.

## Broader team design

The complete CoreCare design also includes the following screens and workflows developed collaboratively by the team:

- Medical records
- Laboratory ordering and results
- Prescription ordering and purchase
- Appointment scheduling

These are features of the overall team prototype, not claims of my individual ownership.

## What I learned

- Translating user needs into interface layouts and navigation.
- Organizing information for a physician-facing dashboard and patient list.
- Moving from paper prototypes to high-fidelity Figma screens.
- Collaborating with teammates and gathering feedback during design.

## Team credits and project scope

CoreCare was developed as an academic HCI team project at SIIT, Thammasat University. This portfolio case study highlights my assigned design and research contributions while acknowledging the team's work on the overall prototype, other clinical screens, and shared components.

No clinical effectiveness, usability metrics, or production implementation are claimed.

## Privacy and sharing

The Figma prototype includes sample-style patient and clinical content. Before publishing this repository or its design links, verify that all patient-related information is fictional or appropriately anonymized, remove identifying details where needed, confirm the team's permission to share, and use view-only access. Interview recordings are not included in this repository.
