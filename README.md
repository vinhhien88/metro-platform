# 🚇 Metro — Urban Rail Ticketing & Operations Platform

> A server-rendered web application for browsing metro schedules, purchasing tickets, and managing transit operations.

## Overview

Metro streamlines common urban-rail workflows in one application: passengers can search routes and schedules, choose a ticket type, complete a payment record, and track their tickets. Transit staff can manage trains, stations, schedules, ticket types, bus-route connections, members, blogs, feedback, and dashboard revenue data. The project is designed for both metro riders and administrative operators.

## Links

- Source code: https://github.com/Nhwngocne/metro

## 📸 Demo

[▶️ Watch video demo](https://youtu.be/7IVPL_zGKpY)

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

The application is a Spring Boot monolith following a layered **Controller → Service → Repository → JPA Entity** structure. Spring MVC controllers render Thymeleaf templates; services hold business rules for schedules, tickets, payments, and administration; repositories use Spring Data JPA to persist the domain model in SQL Server.

```text
Browser
   |
   v
Spring MVC Controllers + Thymeleaf views
   |
   v
Service layer (business rules)
   |
   v
Spring Data JPA Repositories
   |
   v
Microsoft SQL Server
```

## My Role

**Backend Developer — Train Scheduling, Search & Bus-Route Connections**

- Implemented the train, station, and schedule modules, including controllers, service implementations, repository integration, and the related Thymeleaf management views.
- Built the station-to-station schedule search flow, including directional validation, per-station time calculations, ticket-type lookup, and navigation from search results to ticket purchase.
- Implemented CRUD operations for bus-route destinations and connected destination bus-route information to schedule-search results.
- Refactored schedule-search business logic from the controller into the service layer and made follow-up fixes to schedule and payment-related flows.

## Project Scale

The current source contains:

- **13** MVC controller classes and **53** method-level request mappings
- **11** JPA entity classes and **11** Spring Data repository interfaces
- **12** service interfaces, including **11** `*ServiceImpl` implementation classes
- **29** Thymeleaf page templates across public, member, train, bus-route, and admin workflows
