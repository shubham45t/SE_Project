<div align="center">

# Smart Parking Management System (SPMS)

**A Modular System Design for Intelligent Parking Management**

![Domain](https://img.shields.io/badge/Domain-Software%20Engineering-blue?style=flat-square)
![Methodology](https://img.shields.io/badge/Methodology-Agile%20Scrum-009688?style=flat-square)
![Modeling](https://img.shields.io/badge/Modeling-UML-purple?style=flat-square)
![Documentation](https://img.shields.io/badge/Documentation-14%20Documents-success?style=flat-square)
![Status](https://img.shields.io/badge/Status-System%20Design-orange?style=flat-square)

</div>

---

## Overview

The **Smart Parking Management System (SPMS)** is a proposed
intelligent parking management platform designed to optimize
parking-space utilization, reduce congestion, and automate
parking operations.

The system integrates real-time occupancy monitoring, parking
reservations, digital payments, and IoT-based vehicle entry
and exit management within a centralized architecture.

This repository presents the software engineering documentation,
system architecture, UML models, testing strategies, and Agile
project planning for SPMS.

## Project Objectives

- Reduce parking search time and traffic congestion.
- Improve parking-space utilization.
- Automate reservations, payments, and vehicle access.
- Enable real-time occupancy monitoring.
- Provide centralized administration and reporting.
- Design a scalable, secure, and maintainable system.

## Key Features

| Feature | Description |
|---|---|
| Authentication | User authentication and role-based access control. |
| Smart Reservations | Search, reserve, modify, and cancel parking slots. |
| Occupancy Monitoring | Real-time parking availability through IoT devices. |
| Digital Payments | Automated tariff calculation and payment processing. |
| Access Management | QR-based vehicle entry and exit verification. |
| Administration | Facility, zone, slot, and user management. |
| Analytics | Parking utilization, operational reports, and audit logs. |
| Notifications | Booking confirmations and system alerts. |
| Enforcement | Parking violation and equipment maintenance management. |

## System Architecture

SPMS follows a modular, layered architecture with clearly
defined responsibilities and service interfaces.

```mermaid
flowchart TD
    U[Drivers / Operators / Administrators]
    UI[Web / Mobile Interface]
    API[Application Server]

    U --> UI
    UI -->|REST API| API

    API --> RS[Reservation Service]
    API --> PS[Payment Service]
    API --> GS[Gate Control Service]

    RS --> DB[(Database)]
    PS --> DB
    GS --> DB

    PS --> PG[Payment Gateway]
    GS --> IOT[IoT Sensors and Gates]
```

The architecture emphasizes separation of concerns,
low coupling, high cohesion, and maintainability.

## Development Methodology

The project proposes **Agile Scrum** for iterative development,
incremental delivery, and continuous feedback.

The initial release plan consists of nine user stories,
50 estimated story points, and three two-week sprints.

| Sprint | Duration | Planned Deliverables |
|---|---|---|
| Sprint 1 | 2 Weeks | Authentication, parking search, and reservations. |
| Sprint 2 | 2 Weeks | Payments, tariffs, and vehicle entry/exit. |
| Sprint 3 | 2 Weeks | Occupancy monitoring, administration, and reporting. |

The project follows a hybrid top-down and bottom-up
design strategy using Object-Oriented Design principles.

## UML Modeling

The system is represented using structural and behavioral
UML diagrams:

- Use Case Diagram
- Class Diagram
- Activity Diagram
- Sequence Diagram
- Collaboration Diagram
- State Transition Diagram
- Component Diagram

These models describe system functionality, object
relationships, workflows, state transitions, and
architectural dependencies.

## Software Testing and Quality Assurance

The project defines a structured testing strategy to
evaluate system functionality, reliability, and performance.

| Testing Type | Purpose |
|---|---|
| Unit Testing | Validate individual functions and modules. |
| Integration Testing | Verify interactions between system components. |
| Functional Testing | Validate system behavior against SRS requirements. |
| Performance Testing | Evaluate response time, throughput, and scalability. |

Software quality analysis covers modularity, coupling,
cohesion, structural complexity, and maintainability.

The documented performance targets include:

- Availability query response: p95 ≤ 1.5 seconds.
- Reservation confirmation: p95 ≤ 2 seconds, excluding external payment wait.
- Concurrent authenticated users: 10,000.
- Event throughput: 500 events per second.

> These are proposed performance requirements.
> Documented test results are illustrative, not verified
> execution results or production benchmarks.

## Project Documentation

All project documentation and design artifacts are available
in the `docs/` directory.

| Lab | Document |
|---|---|
| 01 | [Software Requirements Specification](docs/01-SRS.pdf) |
| 02 | [Use Case and Class Diagrams](docs/02-Use-Case-and-Class-Diagrams.pdf) |
| 03 | [UML Class Diagram](docs/03-Class-Diagram.pdf) |
| 04 | [UML Activity Diagram](docs/04-Activity-Diagram.pdf) |
| 05 | [UML Sequence Diagram](docs/05-Sequence-Diagram.pdf) |
| 07 | [UML Collaboration Diagram](docs/07-Collaboration-Diagram.pdf) |
| 08 | [UML State Transition Diagram](docs/08-State-Diagram.pdf) |
| 09 | [UML Component Diagram](docs/09-Component-Diagram.pdf) |
| 10 | [Software Design Analysis](docs/10-Design-Analysis.pdf) |
| 11 | [Software Metrics and Complexity Analysis](docs/11-Software-Metrics.pdf) |
| 12 | [Unit and Integration Testing](docs/12-Unit-and-Integration-Testing.pdf) |
| 13 | [Functional and Performance Testing](docs/13-Functional-and-Performance-Testing.pdf) |
| 14 | [Agile Workflow and Project Management](docs/14-Agile-Workflow-and-Project-Management.pdf) |

### Project Presentation

A consolidated presentation covering the project overview,
feasibility study, SDLC methodology, UML models, and
system architecture.

[![View Presentation](https://img.shields.io/badge/View-Project%20Presentation-B31B1B?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](docs/SPMS-Project-Presentation.pdf)

## Repository Structure

```text
Smart-Parking-Management-System/
├── README.md
└── docs/
    ├── Requirements and UML Diagrams
    ├── Software Design and Metrics
    ├── Testing Documentation
    ├── Agile Project Management
    └── Project Presentation
```

The above structure represents the logical organization
of the PDF documents within the `docs/` directory.

## Future Enhancements

- AI-based parking occupancy prediction.
- Automatic Number Plate Recognition (ANPR).
- Intelligent parking recommendations.
- Cloud-based deployment and monitoring.
- Smart city and EV charging infrastructure integration.

## Project Status

Requirements engineering, system design, UML modeling,
software quality analysis, test-case preparation, and
Agile project planning are documented.

> [!NOTE]
> This repository focuses on software engineering and
> system design documentation. An executable implementation
> and verified test execution are not included.

## Project Team

| Team Member | Proposed Responsibilities |
|---|---|
| Shubham Kumar | Database, parking search, and reservation services. |
| Ujjwal Chauhan | Scrum coordination, application server, and reservation logic. |
| Yash Kumar | Product backlog management and user interface. |
| Vipin Pratap Singh | Software testing, payment, and gate integration. |

**Institution:** KIET Group of Institutions  
**Program:** B.Tech – Computer Science and Engineering  
**Subject:** Software Engineering  

---

<div align="center">

**Designed for Smarter Parking. Engineered for Better Management.**

Software Engineering · System Design · Agile Development

</div>
