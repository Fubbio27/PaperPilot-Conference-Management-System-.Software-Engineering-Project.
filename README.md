# PaperPilot — Conference Management System (CMS)

**PaperPilot** is a Conference Management System designed to manage and automate the entire workflow of scientific and academic conferences, from event creation and paper submission to peer review and final publication.

*Note: All technical documentation files (`RAD`, `SDD`, and `ODD`) included in this repository are written in **Italian** and cover the software analysis and design phases (without code implementation).*

## Main Functionalities

- **Account Management:** User registration, authentication (login), credential recovery, and password updates.
- **Event Organization (Chair):** Creation and configuration of conference events, invitation and management of Program Committee (PC) members (including importing lists from previous editions), setup of symmetric rating scales (3 or 5), definition of reviewer workload limits, and scheduling of all phase deadlines.
- **Paper Submission (Authors):** Upload of scientific papers with metadata and competence domains, submission status tracking, and automated delivery confirmations.
- **Reviewer Assignment (Chair, Reviewers, Sub-Reviewers):** Automatic assignment of reviewers to submitted papers based on expertise and quotas, manual overrides by the Chair, acceptance or rejection of assignments by reviewers, and delegation of specialist reviews to sub-reviewers.
- **Peer Review & Ranking (Reviewers, Chair):** Submission of textual reviews and numerical ratings within deadlines, automatic generation of paper rankings based on average scores, and final acceptance or rejection decisions by the Chair.
- **Final Versions & Publishing (Authors, Editors):** Collection of camera-ready final versions for accepted papers, automated deadline reminders, and automatic delivery of final manuscripts to the Editor/Publisher.
- **Automated Notifications:** Event-driven email alerts for PC invitations, paper submissions, review assignments, upcoming deadlines, and acceptance/rejection outcomes.

## Documentation Included

- **RAD (Requirements Analysis Document):** Functional and non-functional requirements, security specifications, Use Case models, and domain object identification.
- **SDD (System Design Document):** Repository-based system architecture, subsystem decomposition, deployment mapping, Entity-Relationship (E-R) model, and Relational database schema.
- **ODD (Object Design Document):** Architectural trade-offs, technology guidelines, Java package structure, and detailed UML Class Diagrams.

## Architecture & Target Stack

- **Architecture & Modeling:** Repository Architecture, Boundary–Control–Entity (BCE) pattern, UML.
- **Target Technologies:** Java, JavaFX (FXML), MariaDB with JDBC, Google Apps Script (email notifications), and iTextPDF.

## Author

- **Flavio Giarrusso** — B.Sc. in Computer Engineering, University of Palermo (*Università degli Studi di Palermo*)
