# Smart Parking Management System (SPMS)

![Project](https://img.shields.io/badge/Project-Smart%20Parking-blue)
![Domain](https://img.shields.io/badge/Domain-Software%20Engineering-0078D4)
![Design](https://img.shields.io/badge/Design-Object%20Oriented-orange)
![Modeling](https://img.shields.io/badge/Modeling-UML-purple)
![Documentation](https://img.shields.io/badge/Documentation-Available-success)
![Status](https://img.shields.io/badge/Status-System%20Design-yellow)

## Overview

The **Smart Parking Management System (SPMS)** is a proposed
intelligent parking management platform designed to streamline
parking operations through real-time occupancy monitoring,
automated slot allocation, online reservations, digital payments,
and controlled vehicle entry and exit.

The system aims to address challenges associated with traditional
parking systems, including inefficient space utilization,
traffic congestion, manual payment processing, and limited
visibility of parking availability.

This repository presents the software engineering lifecycle of
SPMS, covering requirements specification, UML modeling,
architectural design, software quality analysis, and testing.

## Table of Contents

- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [System Actors](#system-actors)
- [System Architecture](#system-architecture)
- [System Modules](#system-modules)
- [System Workflow](#system-workflow)
- [Parking Slot Lifecycle](#parking-slot-lifecycle)
- [Software Design Methodology](#software-design-methodology)
- [Project Documentation](#project-documentation)
- [Software Metrics and Quality Analysis](#software-metrics-and-quality-analysis)
- [Testing Strategy](#testing-strategy)
- [Security and Reliability](#security-and-reliability)
- [Repository Structure](#repository-structure)
- [Project Status](#project-status)
- [Future Enhancements](#future-enhancements)
- [Project Team](#project-team)

## Problem Statement

Traditional parking management systems often rely on manual
operations, resulting in:

- Difficulty in locating available parking spaces.
- Increased traffic congestion and waiting time.
- Inefficient utilization of parking facilities.
- Manual and error-prone payment processing.
- Lack of real-time occupancy information.
- Difficulty in monitoring parking violations.
- Limited operational insights for facility administrators.

SPMS proposes a centralized and automated solution to address
these challenges through software-driven parking management
and integration with intelligent devices.

## Project Objectives

- Provide real-time parking availability information.
- Enable advance parking-slot reservations.
- Optimize parking-space allocation and utilization.
- Automate vehicle entry and exit management.
- Facilitate secure digital payment processing.
- Support IoT-based occupancy monitoring.
- Provide centralized administration and reporting.
- Design a scalable, maintainable, and modular system.
- Apply systematic software engineering principles throughout
  the system development lifecycle.

## Key Features

| Feature | Description |
|---|---|
| User Authentication | User registration, login, and role-based access. |
| Real-Time Availability | Monitor parking-slot occupancy and availability. |
| Parking Reservation | Search, reserve, modify, and cancel parking bookings. |
| Dynamic Allocation | Allocate parking spaces based on availability and eligibility. |
| Digital Payments | Process parking charges and maintain payment records. |
| Entry and Exit Management | Verify reservations and control vehicle access. |
| QR-Based Verification | Validate parking reservations using QR codes. |
| IoT Integration | Integrate occupancy sensors, cameras, and gate-control devices. |
| Tariff Management | Configure pricing rules and calculate parking charges. |
| Notifications | Deliver booking confirmations and relevant alerts. |
| Parking Enforcement | Record and manage parking violations. |
| Analytics and Reporting | Provide operational insights and management reports. |
| Audit Management | Maintain records of important system activities. |
| Equipment Monitoring | Monitor device health and maintenance records. |

## System Actors

| Actor | Responsibilities |
|---|---|
| Driver / Visitor | Search parking, reserve slots, make payments, and view booking history. |
| Parking Operator | Manage slots, occupancy, reservations, and vehicle movement. |
| Facility Manager | Configure facilities, pricing, violations, and operational reports. |
| System Administrator | Manage users, permissions, system settings, devices, and audit logs. |
| Payment Gateway | Process and verify digital transactions. |
| IoT Devices | Provide occupancy information and support gate operations. |
| Notification Service | Deliver system-generated notifications. |

## System Architecture

SPMS follows a modular, layered architecture that separates
the presentation layer, application coordination, business
services, and data integration.

```mermaid
flowchart TD
    U[Driver / Operator / Administrator]
    UI[Web / Mobile Application]
    AS[Application Server]

    U --> UI
    UI -->|HTTPS / REST API| AS

    AS --> RS[Reservation Service]
    AS --> PS[Payment Service]
    AS --> GS[Gate Control Service]

    RS --> DB[(Database)]
    PS --> DB
    GS --> DB

    PS --> PG[Payment Gateway]
    GS --> IOT[IoT Sensors and Gates]
```

### Architectural Components

- **Presentation Layer:** Provides interfaces for drivers,
  parking operators, and administrators.

- **Application Layer:** Validates requests and coordinates
  interactions between system services.

- **Business Services Layer:** Handles reservations, parking
  sessions, tariffs, payments, and access management.

- **Data and Integration Layer:** Manages persistent records
  and communication with external systems and devices.

## System Modules

The system is decomposed into four primary logical modules.

| Module ID | Module | Responsibility |
|---|---|---|
| M1 | User Interface | Authentication, parking search, slot selection, and booking interface. |
| M2 | Application Server | Request validation, processing, and service coordination. |
| M3 | Core Services | Reservations, parking sessions, tariffs, and payment workflows. |
| M4 | Data and Integration | Database operations, payment gateway, and gate-control integration. |

### Core Domain Entities

The object-oriented system design includes the following
major entities:

- User
- Role
- Vehicle
- Facility
- Zone
- Slot
- Reservation
- ParkingSession
- Tariff
- Payment
- Equipment
- OccupancyEvent
- MaintenanceRecord
- Violation
- Notification
- AuditEvent

## System Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Register / Login]
    B --> C[Search Parking Facility]
    C --> D{Slot Available?}

    D -->|No| C
    D -->|Yes| E[Select Parking Slot]
    E --> F[Create Reservation and Hold Slot]
    F --> G[Process Payment]

    G --> H{Payment Successful?}
    H -->|No| I[Release Slot Hold]
    I --> C

    H -->|Yes| J[Confirm Booking and Generate QR Code]
    J --> K[Verify Vehicle Entry]
    K --> L[Start Parking Session]
    L --> M[Record Exit and Calculate Fee]
    M --> N[Process Final Payment if Required]
    N --> O[Close Session and Release Slot]
    O --> P([End])
```

The proposed workflow covers the complete parking lifecycle,
from user authentication and slot discovery to reservation,
payment, vehicle entry, and session completion.

## Parking Slot Lifecycle

Each parking slot maintains a defined state based on booking
status, vehicle occupancy, maintenance, and sensor information.

```mermaid
stateDiagram-v2
    [*] --> FREE

    FREE --> RESERVED: Reservation confirmed
    RESERVED --> OCCUPIED: Vehicle enters
    RESERVED --> FREE: Booking cancelled or expired
    OCCUPIED --> FREE: Vehicle exits

    FREE --> BLOCKED: Maintenance or admin block
    BLOCKED --> FREE: Maintenance completed

    OCCUPIED --> UNKNOWN_STALE: Sensor heartbeat lost
    UNKNOWN_STALE --> OCCUPIED: Occupancy confirmed
```

| State | Description |
|---|---|
| FREE | Slot is available for parking. |
| RESERVED | Slot is held by a confirmed reservation. |
| OCCUPIED | A vehicle is currently parked. |
| BLOCKED | Slot is unavailable due to maintenance or administrative restrictions. |
| UNKNOWN / STALE | Current occupancy information is uncertain. |

## Software Design Methodology

### Requirements Engineering

The Software Requirements Specification (SRS) follows an
IEEE-style structure and defines:

- Functional requirements.
- Non-functional requirements.
- External interface requirements.
- Security and safety requirements.
- Database and business requirements.
- Requirements traceability.
- Verification and acceptance criteria.

### Design Approach

**Object-Oriented Design (OOD)**

The system models real-world parking entities as objects
with defined attributes, operations, relationships, and states.

This approach supports modularity, encapsulation,
maintainability, and future extensibility.

### Design Strategy

**Hybrid Design Strategy**

The proposed design combines:

- **Top-Down Decomposition:** Dividing the complete system
  into smaller, responsibility-driven modules.
- **Bottom-Up Integration:** Integrating reusable services
  and external interfaces into the overall system.

### UML Modeling

The project uses Unified Modeling Language (UML) to represent
both the structural and behavioral aspects of the system.

The UML models describe system actors, domain entities,
object interactions, workflows, state transitions, and
software component dependencies.

## Project Documentation

All software engineering documents and design artifacts
are available in the `docs/` directory.

| Document | Description |
|---|---|
| [Software Requirements Specification](docs/01-SRS.pdf) | Complete functional, non-functional, interface, and business requirements. |
| [Use Case and Class Diagrams](docs/02-Use-Case-and-Class-Diagrams.pdf) | System actors, use cases, and domain relationships. |
| [UML Class Diagram](docs/03-Class-Diagram.pdf) | Detailed classes, attributes, methods, and relationships. |
| [UML Activity Diagram](docs/04-Activity-Diagram.pdf) | End-to-end parking workflow and decision points. |
| [UML Sequence Diagram](docs/05-Sequence-Diagram.pdf) | Time-ordered interactions between system components. |
| [UML Collaboration Diagram](docs/07-Collaboration-Diagram.pdf) | Object communication and numbered messages. |
| [UML State Transition Diagram](docs/08-State-Diagram.pdf) | Parking-slot states and event-driven transitions. |
| [UML Component Diagram](docs/09-Component-Diagram.pdf) | Software components, interfaces, and dependencies. |
| [Software Design Analysis](docs/10-Design-Analysis.pdf) | Modularization, design strategy, coupling, and cohesion. |
| [Software Metrics and Complexity Analysis](docs/11-Software-Metrics.pdf) | Structural complexity and software quality assessment. |
| [Unit and Integration Testing](docs/12-Unit-and-Integration-Testing.pdf) | Test cases, expected outcomes, and illustrative results. |

## Software Metrics and Quality Analysis

The system design emphasizes software quality through
modularization, separation of responsibilities, and
well-defined service interfaces.

| Quality Metric | Design Assessment |
|---|---|
| Number of Logical Modules | 4 |
| Coupling | Low — Data Coupling |
| Cohesion | High — Functional Cohesion |
| Structural Complexity | Moderate — Qualitative Assessment |
| Maintainability | Supported by modular design |
| Extensibility | Supported by defined service boundaries |
| Testability | Supported by independent module testing |

### Quantitative Metrics

The following metrics are identified for future
implementation-level evaluation:

- Lines of Code (LOC).
- Cyclomatic Complexity.
- Module Dependency Count.
- Cohesion and Coupling Analysis.

Cyclomatic complexity can be calculated using:

**V(G) = E - N + 2P**

Where:

- E = Number of edges.
- N = Number of nodes.
- P = Number of connected components.

Actual code-level metric values require implementation
source code and are not claimed in the current documentation.

## Testing Strategy

The project defines a structured testing strategy to
evaluate individual modules and their interactions.

### Unit Testing

Unit test cases focus on individual functions, including:

- User authentication.
- Invalid credential handling.
- Parking-slot availability.
- Reservation interval validation.
- Overlapping reservation detection.
- Reservation cancellation.
- Parking-duration calculation.
- Parking-charge calculation.

### Integration Testing

Integration test cases focus on communication between
multiple system components, including:

- Application server and reservation service.
- Reservation and payment services.
- Core services and database.
- Booking verification and gate control.
- Complete parking reservation workflow.

### Test Environment

The documented test strategy uses controlled test accounts,
mock repositories, test databases, a payment sandbox,
and a gate simulator.

The testing documentation contains illustrative execution
results. Actual implementation-level test execution and
verification remain outside the current repository scope.

## Security and Reliability

The proposed system incorporates security and reliability
requirements covering:

- User authentication and authorization.
- Role-based access control (RBAC).
- Secure communication between system components.
- Input validation and request verification.
- Prevention of conflicting parking reservations.
- Secure payment verification.
- Audit logging and incident management.
- Data privacy and retention.
- Backup and disaster recovery.
- Equipment health and occupancy monitoring.

These requirements are intended to guide secure and
reliable system implementation.

## Repository Structure

```text
Smart-Parking-Management-System/
│
├── README.md
│
└── docs/
    ├── 01-SRS.pdf
    ├── 02-Use-Case-and-Class-Diagrams.pdf
    ├── 03-Class-Diagram.pdf
    ├── 04-Activity-Diagram.pdf
    ├── 05-Sequence-Diagram.pdf
    ├── 07-Collaboration-Diagram.pdf
    ├── 08-State-Diagram.pdf
    ├── 09-Component-Diagram.pdf
    ├── 10-Design-Analysis.pdf
    ├── 11-Software-Metrics.pdf
    └── 12-Unit-and-Integration-Testing.pdf
```

## Project Status

| Development Phase | Status |
|---|---|
| Requirements Specification | Documented |
| Use Case Modeling | Documented |
| Structural UML Modeling | Documented |
| Behavioral UML Modeling | Documented |
| System Architecture | Designed |
| Software Design Analysis | Documented |
| Software Metrics Analysis | Documented |
| Unit and Integration Test Cases | Prepared |
| Software Implementation | Not included in this repository |
| Production Deployment | Not included in this repository |

## Future Enhancements

Potential extensions of the proposed system include:

- AI-based parking occupancy prediction.
- Automatic Number Plate Recognition (ANPR).
- Intelligent parking recommendations.
- GPS-based parking navigation.
- Dedicated mobile applications.
- EV charging station integration.
- Demand-based dynamic pricing.
- Cloud-based deployment and monitoring.
- Predictive maintenance of parking equipment.
- Smart city infrastructure integration.

## Project Team

| Team Member |
|---|
| Shubham Kumar |
| Ujjwal Chauhan |
| Yash Kumar |
| Vipin Pratap Singh |

### Academic Information

- **Institution:** KIET Group of Institutions
- **Program:** Bachelor of Technology (B.Tech)
- **Branch:** Computer Science and Engineering
- **Semester:** V
- **Subject:** Software Engineering
- **Project:** Smart Parking Management System (SPMS)

## Acknowledgements

This project was developed as part of the Software
Engineering academic curriculum at KIET Group of
Institutions.

It demonstrates the practical application of requirements
engineering, object-oriented design, UML modeling,
software architecture, quality analysis, and testing
methodologies to a real-world parking management problem.

---

<p align="center">
  <b>Smart Parking Management System (SPMS)</b><br>
  Software Engineering | System Design | Smart Infrastructure
</p>
