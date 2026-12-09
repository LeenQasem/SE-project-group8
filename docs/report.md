# Event & Volunteer Management System — Project Report

**Software Engineer (13477)**  
**Group 8**  
**Instructor:** Samer ElKababji  
**Case study:** Event & Volunteer Management System

> This report distinguishes the system's intended scope, design artifacts, and implemented Increment 1 evidence. A diagram, plan, or requirement is not by itself evidence that a feature is implemented or deployed. The repository's current branch is `Inc2UML`; the only listed Git tag is `v0.1.0-design`. The development plan documents a `v0.1.0` working checkpoint, but no corresponding tag is listed.

## 1. Project Overview

### Problem and purpose

Community and institutional events often coordinate event details, volunteer sign-ups, assignments, attendance, and hours through separate spreadsheets, forms, and messaging channels. The project proposes a central web application for event organizers, volunteers, and administrators to manage these activities and their records.

### Objectives and expected outcome

The intended final outcome is a role-aware web system that supports the workflow from publishing events and receiving applications through decisions, task assignment, attendance recording, volunteer-hour totals, and participation reporting. The project objectives are to centralize records, enforce role and event-capacity rules, provide an auditable basis for volunteer participation, and develop the system in traceable increments.

### Scope

The planned scope covers user accounts and authentication; role management; event creation and discovery; volunteer applications; tasks; attendance and hours; and event/platform statistics. The current implementation evidence is narrower: Python backend modules and a browser demo for the Increment 1 account/authentication and user-management slice, plus MySQL schema and SQL operations for roles, users, and sessions. Later feature areas remain planned. Email, backup storage, and hosting are not configured integrations in this repository.

The intended stack documented in the project is HTML/CSS/JavaScript with a React frontend, Python backend, MySQL database, Git/GitHub, and PlantUML. The current `src/frontend/index.html` is a standalone HTML demo; a React application scaffold is not present.

## 2. Requirements Analysis

The requirements source of truth is [`requirements.md`](requirements.md), which defines FR-01 through FR-21 and NFR-01 through NFR-25 (with the source's scalability labels `NFR-6` and `NFR-7`). The four-increment mapping and implementation status are maintained in the [traceability matrix](traceability_matrix.md).

### Functional requirements

| Area | Requirement IDs | Required capability | Current status |
|---|---|---|---|
| Accounts and access | FR-01–FR-04, FR-20 | Register, log in/out, manage roles and accounts, enforce role-based access | Increment 1 implemented in source; test outcomes recorded in the AI log and test modules |
| Events and exploration | FR-05–FR-10 | Create/edit/cancel, browse/search/view, apply | Planned, Increment 2 |
| Applications | FR-11–FR-13 | View applications, approve/reject, check status | Planned, Increment 3 |
| Tasks and participation | FR-14–FR-18 | Assign/view tasks, record attendance, calculate/view hours | Planned, Increment 3 |
| Statistics | FR-19, FR-21 | Event-level and platform-level statistics | Planned, Increment 4 |

### Non-functional requirements

The source specifies the following constraints; these are requirements, not verified deployment properties:

| Requirement IDs | Concern |
|---|---|
| NFR-01 | 95% of specified requests complete within 3 seconds, excluding external-service waits |
| NFR-02 / NFR-03 | Daily backup with at least 30-day retention / recovery within 4 hours after declared incident |
| NFR-04 / NFR-05 | Concurrent data integrity / safe user-facing errors |
| NFR-6 / NFR-7 / NFR-8 / NFR-9 | Concurrent and data capacity / horizontal scaling / event capacity enforcement |
| NFR-10–NFR-15 | Password hashing, TLS and protection at rest, authorization, input security, audit, data minimization |
| NFR-16–NFR-18 | Responsive interface from 320px, consistency, field-level validation guidance |
| NFR-19–NFR-22 | Modular separation, operational logging, critical workflow tests, technical documentation |
| NFR-23–NFR-25 | Modern browser support, deployment/data portability, consistent time-zone handling |

The source's external-interface section also contains stale NFR references; this report uses the individual requirement statements above. In particular, backup maps to NFR-02, recovery to NFR-03, horizontal scaling to NFR-08, TLS to NFR-11, responsiveness to NFR-16, browser compatibility to NFR-23, and portability to NFR-24.

### Actors and responsibilities

- **Volunteer:** register, authenticate, discover events, apply, view application decisions and assigned tasks, and review attendance and hours.
- **Event Organizer:** manage owned events, process applications, assign tasks to approved volunteers, record attendance/hours, and view statistics for owned events.
- **Administrator:** manage user accounts and roles, oversee activity, and view platform statistics.
- **External services / operations:** an Email Service and offsite backup storage appear in requirements/design material. Provider, configuration, operational owner, and deployed integration are not documented as implemented. No initiating human actor is specified for backup/recovery.

### Business rules

Public registration assigns the Volunteer role server-side; the request cannot grant privileged roles. The first administrator is provisioned through guarded manual setup, and later role assignment is administrator-only. Users have one role. Event applications and approvals must respect capacity; duplicate and status rules are specified for later increments. Tasks require an approved volunteer for the relevant event. Organizers act only on their own events; users can see their own applications, tasks, attendance, and hours. Recorded hours are non-negative. Details and implementation for later-increment rules remain pending.

## 3. System Architecture

### Approach and responsibilities

The intended architecture is a three-tier browser client, Python application/backend, and MySQL relational database. Increment 1 design separates presentation/boundary, controllers, domain entities, and persistence. The intended React client presents role-specific workflows and sends JSON API requests. Python handles validation, authentication, authorization, business rules, and data access. MySQL stores persistent records; access is intended to be restricted to the backend.

In the current repository, `src/backend/app.py` exposes a WSGI application and can compose services/controllers around an injected DB-API connection. It does not supply a configured connection factory or database driver. The frontend file is `src/frontend/index.html`. Database assets are in `src/database/`, including schema, seed, operations, smoke-check SQL, and a scope/limitations README. Thus the architecture is partly implemented in code and partly a target design.

### External integrations and deployment view

Email over SMTP/HTTPS and cloud backup storage over HTTPS are shown in architecture material as intended integrations; no selected provider or deployment configuration is present. The C4 deployment diagram is a logical deployment view: its nodes, network, TLS links, replicas, and external services describe an intended arrangement. It does not prove that servers, TLS, horizontal scaling, backups, or a live deployment exist. Correct requirement mappings are NFR-11 for TLS, NFR-08 for horizontal scaling, NFR-02 for backup, NFR-03 for recovery, NFR-23 for browser support, and NFR-24 for portability. The existing deployment source includes outdated NFR labels and should be synchronized with the requirements document.

### C4 diagrams

The repository contains rendered C1 System Context, C2 Container, and C3 Component PNGs under [`uml/C4 diagrams/rendered/`](../uml/C4%20diagrams/rendered/), plus a logical deployment image at [`deployment.png`](../uml/deployment%20diagram/rendered/deployment.png). C1 shows user and external-system context; C2 decomposes browser, application, and data containers; C3 gives a component-level view; deployment places logical elements on nodes. Their increment/scope details are in [architecture.md](architecture.md). The C4 sources use remote PlantUML includes; rendering depends on those references being available.

![C1 System Context — Increment 1](../uml/C4%20diagrams/rendered/C1%20Increment%201.png)

![C2 Container — Increment 1](../uml/C4%20diagrams/rendered/C2%20Increment%201.png)

![C3 Component — Increment 1](../uml/C4%20diagrams/rendered/C3%20Increment%201.png)

![Logical deployment view](../uml/deployment%20diagram/rendered/deployment.png)

### Architectural decisions and open issues

- The Increment 1 ERD and SQL use separate `Role` and persisted `UserSession` entities. The docs identify an unresolved conflict with other architecture/traceability descriptions of a role enum and stateless JWT. The SQL follows the ERD; the team must settle the session/authentication model and synchronize artifacts.
- Session token format, digest selection/lifecycle, operational retention, framework, email provider, production deployment, and database connection configuration are not fully selected/documented.
- The current schema is explicitly limited to Increment 1; no full-system ERD or later entities are implemented.

## 4. System Design and UML

PlantUML editable sources and their PNG renders are under `uml/`. Diagrams communicate design intent and support implementation by defining actors, workflows, responsibilities, and persisted relationships.

### Use cases and descriptions

[`docs/use_case_descriptions.md`](use_case_descriptions.md) provides textual scenarios, preconditions, outcomes, alternate/exception flows, and requirement links for UC01–UC07 and the operational backup/recovery scenarios OPS-01/OPS-02. Rendered Increment 1 and Increment 2 use-case diagrams are in `uml/use case diagrams/rendered/`; `UCD Overall Increment 2.puml` is also present as a source. UC01/UC02 cover accounts and access; UC03/UC04 cover event management/exploration; UC05/UC06 cover applications and participation; UC07 covers statistics. Increment 2 diagrams are design artifacts, not proof of implementation.

![Increment 1 Use Case Diagram](../uml/use%20case%20diagrams/rendered/UCD%20Increment%201.png)

![Increment 2 Use Case Diagram](../uml/use%20case%20diagrams/rendered/UCD%20Increment%202.png)

### Activity diagrams

The Increment 1 activity diagram at [`AD Increment 1.png`](../uml/activity%20diagrams/rendered/AD%20Increment%201.png) and its `.puml` source show authentication and role-management actions across user/system steps. It clarifies decisions and control flow for registration/login/logout and privileged account management.

![Increment 1 Activity Diagram](../uml/activity%20diagrams/rendered/AD%20Increment%201.png)

### Sequence diagrams

Four Increment 1 diagrams in `uml/sequence diagrams/` cover high-level and low-level authentication and user-management interactions. The high-level views show participants and message order; the low-level views make controller/service/entity interactions more concrete. They inform boundaries and test scenarios. They remain design evidence and should be kept synchronized with current implementation and persisted-session choices.

![Authentication sequence — high level](../uml/sequence%20diagrams/rendered/SD%20Increment%201%20%28Auth%29%20HL.png)

![Authentication sequence — low level](../uml/sequence%20diagrams/rendered/SD%20Increment%201%20%28Auth%29%20LL.png)

![User management sequence — high level](../uml/sequence%20diagrams/rendered/SD%20Increment%201%20%28UserManagement%29%20HL.png)

![User management sequence — low level](../uml/sequence%20diagrams/rendered/SD%20Increment%201%20%28UserManagement%29%20LL.png)

### Class diagram

The rendered [`CD Increment 1.png`](../uml/class%20diagrams/rendered/CD%20Increment%201.png) and source model `User`, `UserRole`, `AuthController`, and `AdminUserController`, including their operations and associations. Current Python code additionally contains service, persistence, and session concepts, so this simplified design diagram is not a complete code structure diagram.

![Increment 1 Class Diagram](../uml/class%20diagrams/rendered/CD%20Increment%201.png)

### ERD and other diagrams

The rendered [`ERD Increment 1.png`](../uml/entity%20relationship%20diagrams/rendered/ERD%20Increment%201.png) models `Role` to `User` and `User` to `UserSession`, primary/foreign keys, and role cardinality. The implementation schema adds constraints/indexes described in Section 7. Increment 2 ERD is planned but not present. C4 and deployment views are described in Section 3.

![Increment 1 Entity Relationship Diagram](../uml/entity%20relationship%20diagrams/rendered/ERD%20Increment%201.png)

## 5. Incremental Development

The plan separates **design checkpoints** (`-design`) from **working releases**. A design checkpoint delivers reviewed diagrams/traceability; a working release is expected to add executable capability, tests, and a demo. The roadmap has four increments:

| Increment | Design checkpoint | Planned working capability and deliverables | Evidence/status in this checkout |
|---|---|---|---|
| 1 | `v0.1.0-design`: UC01/UC02, account/authentication/RBAC design | `v0.1.0`: registration, login/logout, role/access control and user management; working code, tests, demo | Backend Python modules, HTML demo, tests, MySQL Increment 1 SQL exist. Git tag `v0.1.0-design` exists. No `v0.1.0` tag is listed. |
| 2 | `v0.2.0-design`: UC03/UC04, event management and exploration UML/ERD | `v0.2.0`: event create/edit/cancel, browse/search/details/apply, tests/demo | Use-case diagram and descriptions exist. Event backend, event schema, working release, and planned complete UML set are not present. |
| 3 | `v0.3.0-design`: UC05/UC06, application/task/attendance UML and ERD | `v0.3.0`: decisions, assignments, attendance/hours, tests/demo | Planned; implementation/design deliverables not present. |
| 4 | `v0.4.0-design`: UC07 metrics design | `v0.4.0`: event and platform reporting, tests/demo | Planned; implementation/design deliverables not present. |

The plan additionally specifies `v1.0.0` final integration of all four increments, full testing, demo, deployment/configuration documentation, and reviewed traceability. Repository evidence includes the `v0.1.0-design` tag and design/code/test artifacts; the `v0.1.0` working capability is documented and represented by source but has no listed tag. Current Git history has no later working-release tag. The plan's acceptance criteria are targets, not all verified outcomes.

## 6. Implementation

### Implemented structure

`src/backend/` contains `models.py`, `registration_service.py`, `login_service.py`, `user_management_service.py`, `rbac.py`, `bootstrap_admin.py`, `controllers.py`, and `app.py`. These implement account/domain validation and password/session helpers, registration and login, role-based authorization, guarded administrator provisioning, account management, HTTP/WSGI routing, and composition around injected services/DB-API connection. `src/frontend/index.html` provides an Increment 1 demo interface. `src/database/` contains Increment 1 schema and SQL.

The code follows the intended separation between request/controller, service/business logic, domain model, and persistence operations, while persistence connection setup remains external/injected. The class and sequence diagrams describe a simplified design; `UserSession` in the ERD/schema and the mismatch in session/auth descriptions need reconciliation.

### Implemented versus planned

The available source covers Increment 1 registration, login/logout/session handling, roles/RBAC, account administration, and initial-admin bootstrap. The traceability matrix associates FR-01–FR-04 and FR-20 with implementation modules and test files. No event, explore, application, task, attendance, hours, or analytics implementation appears under `src/`; these remain Increment 2–4 plans. Requirements such as TLS, responsive behavior, deployed backup/recovery, audit coverage, scalability, and browser compatibility need dedicated evidence and are not established by the presence of design/code files alone.

## 7. Database Design and Implementation

The Increment 1 MySQL schema in [`schema.sql`](../src/database/schema.sql) creates `event_volunteer_management` with three tables:

| Entity/table | Purpose and relationships | Key constraints |
|---|---|---|
| `roles` | Allowed system roles; one role can be assigned to multiple users | Primary key, unique name, check limited to Administrator, Event Organizer, Volunteer |
| `users` | Account identity, password hash, role, timestamps | Primary key, unique email, required role FK, non-empty checks; role deletion restricted |
| `user_sessions` | Persisted session digest and lifecycle timestamps; each session belongs to a user | Primary key, unique 64-character token hash, expiry/revocation checks, indexed lookups; deleting user cascades to sessions |

InnoDB and `utf8mb4` are used. Schema comments specify MySQL 8.0.16+ for enforced CHECK constraints. [`seed.sql`](../src/database/seed.sql) inserts the three role values. [`operations.sql`](../src/database/operations.sql) documents parameterized registration, lookup, account update, role assignment, deletion, session validation/revocation, and cleanup queries. Password hashing belongs to the application, not SQL. `models.py` uses salted scrypt password hashing and constant-time comparison and stores only a session token digest in the model/schema path.

The database README documents the schema scope and an unresolved persisted-session versus stateless-token conflict with other documentation. [`increment_1_smoke.sql`](../src/database/increment_1_smoke.sql) contains transactional checks for role lookup, account create/read/update, duplicate email rejection, role assignment, and session creation/revocation, with rollback. The README says these SQL smoke checks were not executed because a local MySQL client/server was not found. The database has no event/application/task/attendance/report tables or migration framework; their future design and migration work is outstanding.

## 8. Testing and Validation

### Test categories and coverage

- **Unit/service tests:** `test_models.py`, `test_registration_service.py`, `test_login_service.py`, `test_user_management_service.py`, and `test_rbac.py` exercise model validation/hash/session helpers, registration/login, account operations, and authorization.
- **Controller/API tests:** `test_controllers.py` and `test_api_routes.py` cover controller behavior and WSGI routes/responses.
- **Database smoke checks:** SQL script exists for Increment 1 schema operations, but it has not been run in the documented environment.
- **Integration, browser, load, security, deployment, and end-to-end tests:** no evidence of completed suites or deployment validation is documented. Later increment test directories are roadmap placeholders, not present test suites.

The AI development log records 46 unit/service tests passing for one Increment 1 stage and a full backend suite of 54 tests passing at a later stage (`unittest discover -s src/backend -p "test_*.py" -v`, 3.402s, `OK`). These are reported historical outcomes, not rerun as part of this report task. The current test files provide implementation evidence; the database smoke script has not been executed. Failures/corrections documented in the AI log include refinement of Increment 1 scope to UC01/UC02, server-side Volunteer default, guarded administrator provisioning, and injected DB connection composition because no MySQL driver/connection factory is configured.

Test-to-requirement links are maintained in [traceability_matrix.md](traceability_matrix.md). Existing Increment 1 tests relate primarily to FR-01–FR-04 and FR-20, with authentication/RBAC and model behavior. Required critical workflow coverage under NFR-21 still includes unimplemented later-increment workflows. NFR-01 performance, NFR-02 backups, NFR-03 recovery, NFR-08 scaling, NFR-11 TLS, NFR-16 responsiveness, NFR-23 browser support, and NFR-24 portability require their relevant measured or operational evidence; they are not proven by current unit-test outcomes.

## 9. Agentic AI Development Process

[`ai_development_log.md`](ai_development_log.md) records Codex-assisted design and implementation activities, changed files, prompt references, test outcomes when recorded, and student review status. Detailed prompt records are stored in `prompts/`, including Increment 1 architecture/UML, registration, login, role/RBAC, database, and controller/API work. The documented process uses task prompts tied to roadmap requirements and artifacts, generates or updates focused modules/design files, and records the resulting changes and validation evidence.

The development process is a collaborative team effort. Responsibilities and tasks may overlap, and team members contribute across different areas.

The log describes corrections to keep the class model and scope aligned to UC01/UC02, apply Volunteer-default public registration, protect initial administrator provisioning, and use injected database connections where a configured connector is absent. It marks student review as pending. Students remain responsible for checking generated code and diagrams against requirements, reviewing security and business rules, running tests in the target environment, resolving documented design conflicts, and accepting the final work. AI-generated output and logged test outcomes are not a substitute for that review.

## 10. Requirements-to-Implementation Traceability

The traceability matrix links each functional requirement to a use case/design element, increment/version, implementation module, test, and status. The use-case descriptions connect scenarios to FR IDs; UML communicates actor flows, interaction order, model responsibilities, and persistence; code and SQL provide implementation evidence; tests verify selected behaviors. NFR entries associate requirements with design/test/deployment evidence still required.

The matrix currently identifies FR-01–FR-04 and FR-20 as implemented/tested in Increment 1, and maps FR-05–FR-19 and FR-21 to later planned increments. This report treats those labels as the matrix's recorded status; reported test counts are sourced from the AI log. Reconcile matrix/design files whose links point to old paths, and align the model and session descriptions. No NFR should be marked satisfied without corresponding verification.

The AI development log's student-review column remains pending.

## 11. Limitations and Future Work

- Complete and review Increment 2 design (event/class/ERD and interaction diagrams), then implement and test event management/exploration.
- Complete Increment 3 application, task, attendance, and hours design, schema, services, and authorization/capacity tests.
- Complete Increment 4 analytics design, scoped metrics, implementation, and tests; integrate all increments and demonstrate primary role journeys for `v1.0.0`.
- Resolve role/session model and token lifecycle discrepancies; synchronize architecture, UML, traceability, SQL, and actual code.
- Correct stale paths and requirement IDs in architecture/deployment/database/traceability/use-case documentation. Use NFR-02 (backup), NFR-03 (recovery), NFR-08 (horizontal scaling), NFR-11 (TLS), NFR-16 (responsiveness), NFR-23 (browser compatibility), and NFR-24 (portability) according to the requirements source.
- Select and configure database connectivity, email provider, deployment/hosting, TLS, logging/audit, backup/restore, and operational procedures. A logical deployment diagram does not fulfill these tasks.
- Verify UI framework/technology against the React target; test responsive behavior, browser support, accessibility/usability, and field-level feedback.
- Add integration, SQL smoke, security, performance/load, portability, recovery, and end-to-end validation. Record actual outcomes and any corrections.
- Obtain student review of AI-assisted changes and update the AI log.

## 12. Conclusion

The repository shows a structured software-engineering effort: requirements and use cases, a four-increment plan, architecture and UML, a requirements traceability matrix, prompt and AI activity records, Increment 1 source, MySQL schema, and automated backend tests. The current evidence supports an Increment 1 account/authentication and user-management implementation, while the project-wide event and volunteer workflows remain planned. Completing later increments, reconciling design discrepancies, and producing integration and operational verification will be necessary to support a final full-system claim.

## References

- [README and project identity](../README.md)
- [Project description](project_description.md)
- [Requirements specification](requirements.md)
- [Incremental development plan](incremental_development_plan.md)
- [Architecture](architecture.md)
- [Use case descriptions](use_case_descriptions.md)
- [Traceability matrix](traceability_matrix.md)
- [Testing plan](testing.md)
- [AI development log and prompt records](ai_development_log.md)
- [Database documentation and implementation](../src/database/README.md)
