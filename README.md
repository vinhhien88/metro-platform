# 🚇 Metro — Train Schedules and Ticketing

> A web application where passengers look up metro times, find connecting buses and buy tickets, and where operators manage stations, trains and revenue.

![Demo](images/demo.gif)

## Overview

Passengers want train times, connecting buses and tickets in one place. They can search between two stations, buy a ticket straight from the results and keep track of their tickets. Operators manage trains, stations, schedules, ticket types, bus connections, members and news, and follow revenue on a dashboard.

Team project, June–July 2025.

## Links

- Source code: https://github.com/Nhwngocne/metro

## 📸 Demo

[▶️ Short demo (31 seconds)](demo/demo.mp4) · [Full demo on YouTube](https://youtu.be/7IVPL_zGKpY)

| About the metro | News |
| --- | --- |
| ![About the metro](images/about.webp) | ![News](images/news.webp) |
| **Line map** | **Buying tickets** |
| ![Line map](images/line-map.webp) | ![Buying tickets](images/tickets.webp) |

Screens were recorded locally with sample data.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Backend | Java 17, Spring Boot 3.5.3, Spring MVC, Spring Data JPA, Spring JDBC |
| Frontend | Thymeleaf, HTML, CSS |
| Database | Microsoft SQL Server |
| Build / testing | Maven, Spring Boot Test |

## Highlights

- **Schedule search with calculated journey times:** finds eligible train schedules between selected stations, derives departure and arrival times from station positions, and applies a **3-minute-per-station** travel-time rule.
- **Validated schedule management:** restricts configured schedules to the two terminal-station directions, calculates the **39-minute** end-to-end arrival time, and validates the selected train and departure time before persistence.
- **Ticket lifecycle and payment records:** supports ticket selection by station pair or duration, computes validity windows (including a **3-hour** single-trip expiry), creates payment records, and updates ticket states when used or expired.
- **Integrated last-mile route information:** schedule-search results include bus routes available at the destination station; administrators can create, edit, and remove bus-route destinations.
- **Role-aware customer and admin workflows:** includes registration, session-based login/logout, profile updates, member role/status management, personal ticket history, and a dashboard with ticket, member, route, station, blog, and revenue metrics.
- **Content and service-feedback operations:** provides blog and ticket-type management plus customer feedback submission and aggregate rating display.

## Architecture

```mermaid
flowchart LR
    B[Browser] --> C[Spring MVC controllers]
    C --> S[Services]
    S --> R[Spring Data JPA repositories]
    R --> DB[(SQL Server)]
    C --> V[Thymeleaf views]
    V --> B
```

The application is a Spring Boot monolith. Controllers render Thymeleaf pages, and services hold the rules for schedules, tickets and payments.

### Life of a ticket

```mermaid
stateDiagram-v2
    state "Not paid" as A
    state "Not used" as B
    state "In use" as C
    state "Expired" as D
    [*] --> A: ticket chosen
    A --> B: payment recorded
    B --> C: first use
    C --> D: validity ends
    D --> [*]
```

## My Role

**Backend Developer — Train Scheduling, Search & Bus-Route Connections**

- Implemented the train, station, and schedule modules, including controllers, service implementations, repository integration, and the related Thymeleaf management views.
- Built the station-to-station schedule search flow, including directional validation, per-station time calculations, ticket-type lookup, and navigation from search results to ticket purchase.
- Implemented CRUD operations for bus-route destinations and connected destination bus-route information to schedule-search results.
- Refactored schedule-search business logic from the controller into the service layer and made follow-up fixes to schedule and payment-related flows.

**The hardest part** was working out when a train reaches each station in the right direction. I changed how times were stored, redid the calculation, then moved the logic out of the controller.

## Project Scale

The current source contains:

- **13** MVC controller classes and **53** method-level request mappings
- **11** JPA entity classes and **11** Spring Data repository interfaces
- **12** service interfaces, including **11** `*ServiceImpl` implementation classes
- **29** Thymeleaf page templates across public, member, train, bus-route, and admin workflows
