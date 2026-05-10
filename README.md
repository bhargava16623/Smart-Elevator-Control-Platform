# Smart Elevator Control Platform — Database Design (ER Diagram)

This repository contains the Entity-Relationship (ER) diagram for LiftGrid Systems, an intelligent elevator control platform built for large commercial buildings across India. The database supports multi-building management, elevator shaft and floor configuration, real-time ride request handling, elevator assignment, maintenance tracking, operational alerts, and ride analytics.

---

## Problem Overview

LiftGrid Systems operates across corporate towers, malls, airports, hospitals and high-rise residential complexes where dozens of elevators run simultaneously across many floors. As the platform scaled, a structured backend was needed to:

* Register and manage multiple buildings and their floor configurations
* Model elevator shafts and the elevators installed inside them
* Track which elevators serve which floors across each building
* Capture ride requests generated from floors and assign them to suitable elevators
* Monitor real-time elevator status separately from static configuration data
* Log completed ride trips for performance analytics and energy tracking
* Record full maintenance history per elevator without overwriting operational data
* Capture and resolve operational alerts such as overloads, stuck cabins, and door faults

---

## Entities

* `BUILDING` — Top-level entity representing a connected property; stores name, address, city, building type (mall/hospital/corporate/residential/airport), and total floor count
* `FLOOR` — Belongs to a building; stores floor number, floor label (Ground/Basement/1F), floor type, and active status
* `ELEVATOR_SHAFT` — Physical shaft structure inside a building; stores shaft code, location wing (north/south/east/west), and the min and max floor range it covers
* `ELEVATOR` — One elevator installed per shaft; stores elevator code, person and weight capacity, manufacturer, installation date, and active flag
* `ELEVATOR_FLOOR_MAP` — Junction table resolving the many-to-many relationship between elevators and the floors they serve; includes door availability and express stop flags
* `ELEVATOR_STATUS` — Separate live-state table tracking current operational status (idle/moving/maintenance/out-of-service), current floor position, and direction of travel; updated in real time
* `FLOOR_REQUEST` — A ride request raised from a specific floor; stores direction requested, destination floor, request timestamp, and status (pending/assigned/completed)
* `RIDE_ASSIGNMENT` — Links a floor request to a specific elevator; stores pickup floor, destination floor, priority level, assigned timestamp, and assignment status
* `RIDE_LOG` — Immutable trip record created after a ride completes; stores start and end floors, start and completion timestamps, duration in seconds, passenger count, and energy consumed in kWh
* `MAINTENANCE` — Full maintenance history per elevator; stores maintenance type (routine/emergency/inspection), scheduled and actual timestamps, technician name, notes, and status
* `ALERT_LOG` — Captures operational alerts triggered by an elevator; stores alert type (overload/stuck/door fault/fire), severity level, trigger timestamp, and resolution timestamp

---

## Relationships & Cardinality

| Relationship | Cardinality | Description |
|---|---|---|
| BUILDING → FLOOR | 1 to Many | One building contains many floors |
| BUILDING → ELEVATOR_SHAFT | 1 to Many | One building contains many elevator shafts |
| ELEVATOR_SHAFT → ELEVATOR | 1 to 1 | Each shaft houses exactly one elevator |
| ELEVATOR → ELEVATOR_FLOOR_MAP | 1 to Many | One elevator is mapped to many floors it serves |
| FLOOR → ELEVATOR_FLOOR_MAP | 1 to Many | One floor can be served by many elevators |
| ELEVATOR → ELEVATOR_STATUS | 1 to 1 | Each elevator has exactly one live status record |
| FLOOR → FLOOR_REQUEST | 1 to Many | One floor can generate many ride requests over time |
| FLOOR_REQUEST → RIDE_ASSIGNMENT | 1 to 1 | Each request results in exactly one ride assignment |
| ELEVATOR → RIDE_ASSIGNMENT | 1 to Many | One elevator handles many assignments over time |
| RIDE_ASSIGNMENT → RIDE_LOG | 1 to 1 | Each completed assignment produces one ride log record |
| ELEVATOR → MAINTENANCE | 1 to Many | One elevator has many maintenance records over its lifetime |
| ELEVATOR → ALERT_LOG | 1 to Many | One elevator can trigger many alerts over time |

---

## Key Design Decisions

* **Shaft sits between building and elevator** — the shaft entity separates physical infrastructure (location wing, floor range) from the operational elevator unit, reflecting how real buildings are structured
* **ELEVATOR_FLOOR_MAP is a junction table** — because one elevator serves many floors and one floor can be served by multiple elevators, this many-to-many relationship is resolved through a dedicated mapping table with additional attributes like express stop and door availability
* **Elevator status is a separate table** — live dynamic state (current floor, direction, operational status) is never mixed into the elevator configuration table, keeping static config clean and status updates fast
* **Requests and assignments are decoupled** — a floor request captures what was asked for and when; a ride assignment is the system's decision of which elevator handles it, keeping the two concerns independently queryable
* **Ride logs are append-only records** — produced after an assignment completes, they serve as the permanent analytics and audit trail covering duration, energy, and passenger count without modifying any upstream entity
* **Maintenance history never overwrites elevator data** — each maintenance event is a separate record linked by foreign key, preserving full history and allowing the elevator entity to remain a stable configuration reference
* **Alert log is independent** — operational alerts are stored separately from maintenance and status so they can be queried, escalated, and resolved on their own lifecycle without polluting other tables
