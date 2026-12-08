# TeamConnect — A Unified Digital Workplace Platform

TeamConnect is a single deployable Java web application that combines **real-time team messaging** with an **employee management system (EMS)**. Both areas share the same accounts, sessions, notifications and project/department chat spaces: one identity, one data store, one deployment.

It is built with **Spring Boot 3.4 (Java 17)**, Spring MVC and REST controllers, JSP views, Spring Data JPA, **MySQL 8+**, Flyway migrations and a **WebSocket/SockJS/STOMP** channel for live collaboration.

> **Note:** This is not a standalone pure-JSP/Tomcat EMS. Chat and EMS are separate functional areas inside one application, not separate services or separate login systems.

## Contents

1. [Objectives and problem statement](#objectives-and-problem-statement)
2. [What the software does](#what-the-software-does)
3. [Unique features](#unique-features)
4. [Panels and roles](#panels-and-roles)
5. [End-to-end workflows](#end-to-end-workflows)
6. [Architecture](#architecture)
7. [Multi-tenant database architecture](#multi-tenant-database-architecture)
8. [Routes and API overview](#routes-and-api-overview)
9. [Data model](#data-model)
10. [Project structure](#project-structure)
11. [Run locally](#run-locally)
12. [Configuration](#configuration)
13. [Database migrations](#database-migrations)
14. [Deployment and operations](#deployment-and-operations)
15. [Testing](#testing)
16. [Security and current limitations](#security-and-current-limitations)
17. [Development model and schedule](#development-model-and-schedule)
18. [Future scope](#future-scope)
19. [Author](#author)

---

## Objectives and problem statement

Teams usually keep conversations in a messaging tool and people-operations records (who belongs to a project, who is on leave, who has been paid) in a separate HR system with its own login.

**Problem:** How can an organisation talk and manage its workforce inside one secure application, with a single identity, clear role boundaries and records that survive staff changes?

| Sub-problem | TeamConnect's response |
|---|---|
| Identity duplication (two logins, two user lists) | EMS signs in with the TeamConnect account and resolves it to an employee profile through `employees.team_connect_user_id` |
| Disconnected context (project channel, roster, leave calendar in three tools) | A chat group is created for each project or department (best effort) |
| Weak authorization (hiding a button is not security) | Session and role are validated by the server on every `/api/ems` call |
| Loss of history when staff leave | Soft deactivation keeps payroll, attendance and reviews |
| Fragile coupling | A chat failure never blocks saving a workforce record |
| Operational overhead | One container, one managed MySQL database, Flyway migrations, a `/health` endpoint |

**Objectives**

- One Java web application with real-time one-to-one and group messaging plus an employee management workspace.
- Employees sign in to the EMS with their existing TeamConnect account.
- Role-based workspaces for Employees, Managers, HR staff and administrators, enforced by the server.
- Digitised core HR operations: directory, departments, projects, attendance, leave, payroll, performance reviews, documents and reports.
- An administrator console for account administration, notification broadcasts, an activity log and CSV export.
- An optional AI assistant (OpenAI-compatible provider) that the core product never depends on.
- Easy deployment.

## What the software does

- TeamConnect login and session-based access, plus administrator-managed account creation. A registration page exists, but **public self-registration is disabled**.
- One-to-one messaging, group conversations, polls and message attachments.
- Live presence, typing and reaction events over WebSockets and STOMP.
- Administration of accounts, notifications and activity reports.
- Employee directory, role-aware dashboards, attendance, leave, payroll, projects, performance reviews, documents, reports and settings.
- An optional AI assistant, in-app notifications and optional e-mail.
- **Multi-tenant database architecture:** several organisations (tenants) can use one deployment, each with fully isolated data.

## Unique features

1. **One identity.** The whole platform uses a single TeamConnect account; no hardcoded credentials exist.
2. **Server-enforced authorization.** Session and role are validated on every API call.
3. **Decoupled records.** Chat-group creation never blocks a workforce record.
4. **History is preserved.** Soft deactivation keeps payroll, attendance and reviews.
5. **Live collaboration.** Presence, typing, reactions and polls run over SockJS/STOMP.
6. **Transparent payroll.** Net = base + bonus − deductions, never negative.
7. **One review per leave request.** A reviewed request cannot be reviewed again.
8. **Honest, optional AI.** The assistant needs a provider key and its limits are documented.
9. **Multi-tenant architecture.** One deployment serves many organisations; every record is scoped to a tenant and enforced on the server.

## Panels and roles

### TeamConnect member workspace — `/chat`
Logged-in users use the chat workspace. Employee, HR and manager accounts can have a linked EMS employee profile through `employees.team_connect_user_id`.

### Administrator console — `/admin`
Has its own login flow (`POST /admin/login`) and session. It supports account administration, notification broadcasts, the activity log, CSV exports, and is the entry point to the EMS operations console at `/ems/admin` (the **Employee operations** button).

The admin console uses the separate admin authentication; the EMS employee role is stored on the employee profile. The two are related but distinct.

### EMS employee workspace — `/ems/employee`
Employees sign in at `/ems/login` with their TeamConnect account. The account must be linked to an **active** employee profile. The workspace shows profile, leave, attendance, projects, payroll, documents, performance and announcements. Employees can submit leave, upload their own documents and edit selected profile fields.

### EMS HR workspace — `/ems/hr`
HR maintains employee records, departments, projects, attendance, leave, payroll, reviews, documents and reports. HR **cannot** assign EMS roles or administer system settings and organisation-wide announcements.

### EMS manager workspace — `/ems/manager`
Managers see their own dashboard. The access service permits selected employee-scoped API operations, but the management console is intended for HR and administrators.

### Role summary

| Capability | Employee | Manager | HR | EMS Admin |
|---|---|---|---|---|
| View own dashboard and profile | Yes | Yes | Yes | Via admin console |
| View own attendance, leave, payroll, projects, documents, reviews | Yes | Yes | Yes | Yes |
| Apply for leave, upload own documents | Yes | Yes | Yes | Yes |
| View / manage employee directory | No | Limited (per endpoint) | Yes | Yes |
| Create / update employee records | No | No | Yes | Yes |
| Assign EMS roles | No | No | No | Yes |
| Manage departments | No | No | Create / update | Full, incl. delete |
| Manage projects, assignments, attendance | No | No | Yes | Yes |
| Review leave, process payroll, add reviews | No | No | Yes | Yes |
| View reports and employee documents | Own records | Limited | Yes | Yes |
| Change system settings, publish announcements | No | No | No | Yes |

Authorization is enforced by the EMS API as well as by page routes. **Hiding a page control is never the authorization boundary.**

## End-to-end workflows

### Startup and first database setup
1. Spring Boot starts from `boot.OnlineChatApplication`.
2. Spring configures the MySQL datasource, JPA repositories/entities, MVC/JSP views and the WebSocket/STOMP broker.
3. Flyway applies migrations under `src/main/resources/db/migration`.
4. The application serves JSP pages and HTTP/JSON endpoints.

### Login and opening chat
1. A visitor opens the login UI at `/views/register.jsp`, selects a workspace role and submits credentials.
2. Credentials are validated through the existing account services and database; a session is created.
3. The user continues to `/chat`. Workforce users can also open their EMS dashboard. Administrators use the separate `/admin` login.
4. History and sends use HTTP endpoints and persisted records. Live presence and collaboration events use the WebSocket endpoint.
5. `POST /register` reports that registration is disabled; accounts are created by the administrator flow.

### Opening the EMS
1. Open `/ems/login` and authenticate with the TeamConnect account.
2. The account is resolved to its linked employee profile.
3. Profile status and EMS role decide access: HR → `/ems/hr`, employee/manager → `/ems/{role}`.
4. If the account is not linked, or the employee is inactive, an error is shown. No profile is created and no hardcoded credential exists.

### HR employee and department workflow
- HR creates or edits employees; new employees receive the `EMPLOYEE` role. Only administrators change EMS roles.
- Deactivation preserves historical payroll, attendance and reviews.
- HR creates/updates departments; only an administrator can delete one. Employee department references are then set to none by the foreign-key rule.
- The TeamConnect user ID is optional when creating an employee, but is required for EMS sign-in.

### Projects and team collaboration
- HR or an admin creates a project with dates and status and assigns employees through project membership.
- Creating a project or department attempts to create a related chat group and stores its ID. If that fails, the workforce record is still saved.

### Attendance and leave
- One attendance entry per employee and date; saving an existing pair **updates** it.
- Employees submit leave (type, dates, reason). HR/admin approves or rejects pending requests; a reviewed request cannot be reviewed again.
- Submission and review can create in-app notifications. E-mail is optional.
- Administrators can disable attendance and leave modules; a disabled module rejects its API operations.

### Payroll and performance
- HR enters employee, pay period, payment date, base salary, bonus and deductions.
- **Net = base + bonus − deductions**; deductions cannot produce a negative net. Legacy clients sending only a net amount remain supported.
- Employees see their own payroll; HR/admin see all.
- Performance reviews are rated **1 to 10** with date, comments, reviewer and publication status.

### Documents
- HR/admin upload for any employee; employees upload to their own profile.
- Files are stored on disk under the configured EMS directory using a generated storage key. MySQL stores only metadata.
- Downloads are authorized against the employee profile that owns the document.
- Upload limit: **20 MB** (subject to servlet multipart limits).

### Reports, announcements and settings
- HR/admin view workforce counts, salary statistics, department headcounts and top-paid employees.
- Administrators publish announcements to everyone, HR or managers (audience-filtered feed) and toggle attendance, payroll, leave and e-mail modules.
- E-mail needs both the module setting on **and** SMTP/e-mail configuration enabled.

### AI assistant (optional)
- The chat UI can call `/api/ai/chat` for replies, announcement drafts, review-comment drafts and read-only thread summaries. A valid provider API key and network access are required.
- The assistant can send a direct message from a command such as "Send a message to Alex good morning", and sends only when the username matches an active contact.
- Spring AI targets an OpenAI-compatible endpoint (default: a Groq-compatible base URL; URL, model and key are overridable).
- EMS agents (attendance reminders/anomalies, leave triage, payroll pre-checks, onboarding checklists) are advisory only: they never make HR decisions, performance drafts assign no ratings, and only administrators publish announcements. Their thresholds can be overridden with `ems.agents.*` properties. HR actions live under `/api/ems/agents/*`.
- Payment reconciliation stays inactive until a gateway integration supplies a read-only `PaymentGatewayAgentProvider`.
- Agent task and policy tables come from `V4__workspace_agent_features.sql`.

## Architecture

```
Browser
  ├─ JSP pages and static assets
  ├─ HTTP forms / JSON API requests
  └─ SockJS + STOMP connection (/ws)
          │
          ▼
Spring Boot 3.4 application (Java 17, boot.OnlineChatApplication)
  ├─ MVC controllers   (page routes, chat/admin operations)
  ├─ EMS REST controllers (/api/ems/**)
  ├─ Services          (authentication, chat, EMS access, notifications)
  ├─ JPA repositories + selected JDBC operations
  └─ WebSocket handlers + simple in-memory STOMP broker
          │
          ├─ MySQL 8+       accounts, messages, workforce records, metadata
          ├─ EMS file dir   uploaded employee documents
          └─ Optional: SMTP server, OpenAI-compatible AI provider
```

| Layer | Responsibility | Examples |
|---|---|---|
| JSP and static assets | Login, chat, admin, employee and operations UI | `src/main/webapp/views/`, `assets/` |
| MVC controllers | Render pages, browser-oriented operations | `ApplicationController`, `EmsWebController` |
| REST controllers | JSON and multipart endpoints | `EmsController` (`/api/ems`) |
| Services | Business rules, access checks, notifications, chat | `service/`, `ems.service/`, `EmsAccessService` |
| Repositories / DAOs | Persistence | `repository/`, `dao/`, `ems.repository/` |
| Models / entities / DTOs | Persisted rows and request data | `model/`, `ems.model/`, `ems.dto/` |
| WebSocket handlers | Live collaboration events | `chat.ChatSocketController` |
| Migrations | Schema evolution | `src/main/resources/db/migration/` |

### Per-request checks for `/api/ems`
Every request passes five checks before the service layer runs:

1. **Session** — is the user signed in? (else *Unauthorized*)
2. **Resolve self** — employee resolved from the session, never from a client-supplied ID (else *No linked / inactive profile*)
3. **Tenant and role check** — tenant taken from the session, then `EmsAccessService` (else *Forbidden*)
4. **Module toggle** — attendance, payroll, leave, e-mail (else *Operation rejected*)
5. **Endpoint rule** — resource-specific validation (else *Validation error / rule violation*)

### Real-time model
The endpoint is `/ws`; application messages use the `/app` prefix; the in-memory broker publishes `/topic` and `/queue`. Messages are **durable** (written to the database). Presence, typing, reactions and polls are **live broadcasts only**.

## Multi-tenant database architecture

TeamConnect is multi-tenant: a single deployment (one application instance, one MySQL database) serves many independent organisations, called **tenants**. Each tenant gets its own users, chat spaces, employees, payroll, documents and settings, and can never see another tenant's data.

### Approach: shared database, shared schema

Every tenant-owned table carries a `tenant_id` column, and every query is scoped by it. This keeps hosting cost low (one container, one database, one set of Flyway migrations) while keeping data separated.

```
Tenant A ─┐                        ┌─ users            (tenant_id)
Tenant B ─┼─▶ One Spring Boot app ─┼─ messages         (tenant_id)
Tenant C ─┘      │                 ├─ employees        (tenant_id)
                 │                 ├─ salary_records   (tenant_id)
          tenant resolved from     └─ ... every tenant-owned table
          the signed-in session
```

### How isolation works

1. **Tenant resolution.** At login, the account's tenant is stored in the HTTP session. The tenant is never accepted from request parameters, JSON bodies or client-supplied IDs.
2. **Query scoping.** Repositories and DAOs always filter by the session's `tenant_id`, so lookups by ID also check the tenant.
3. **Write scoping.** New rows get `tenant_id` from the session, not from the client.
4. **Chat isolation.** Chat groups, one-to-one messages, online-user lists and STOMP destinations are tenant-scoped, so presence, typing, reactions and polls never cross tenants.
5. **File isolation.** Uploaded EMS documents are stored under a per-tenant folder in the configured files directory; downloads are authorized against both the tenant and the owning employee.
6. **Per-tenant administration.** Each tenant has its own administrators, announcements, module toggles (attendance, payroll, leave, e-mail), policy library and activity log.
7. **Uniqueness per tenant.** Usernames, employee codes and department names are unique within a tenant, not globally.

### Tenant data model

| Table / column | Purpose |
|---|---|
| `tenants` | One row per organisation: name, status (active/suspended), created date |
| `tenant_id` (on tenant-owned tables) | Foreign key to `tenants`; part of every tenant-scoped lookup and unique constraint |

Tenant-owned tables include `users`, `messages`, `message_attachments`, `chat_groups`, `chat_group_members`, `group_messages`, `employees`, `departments`, `projects`, `project_members`, `attendance`, `leave_requests`, `salary_records`, `documents`, `performance_reviews`, `ems_announcements` and `system_settings`. Platform-level tables, such as `tenants` itself, are shared.

### Rules that keep tenants safe

- A suspended tenant cannot sign in; its data is retained.
- A cross-tenant lookup behaves like a missing record, never like a permission error that reveals the record exists.
- Schema changes that add `tenant_id` ship as Flyway migrations. Existing single-organisation data is migrated into a default tenant.
- Tenant isolation is tested alongside role checks (see [Testing](#testing)).

## Routes and API overview

### Browser routes

| Route | Purpose |
|---|---|
| `/` | Welcome page |
| `/login`, `/logout` | Member login and logout |
| `/views/register.jsp` | Login UI (also reachable from the welcome page) |
| `/register` | Registration endpoint; currently disabled |
| `/chat` | Messaging workspace |
| `/admin`, `/admin/logout` | Administrator console (shows login form with no admin session) |
| `POST /admin/login` | Authenticate administrator |
| `/ems/login` | EMS login using TeamConnect credentials |
| `/ems` | Redirect to the user's EMS workspace or login |
| `/ems/employee`, `/ems/manager`, `/ems/hr` | Role-specific EMS entry routes |
| `/ems/profile` | Employee profile editor |
| `/ems/admin` | EMS operations console for administrators |
| `/health` | Lightweight process health response |

### EMS REST API (`/api/ems`)

| Resource | Common operations |
|---|---|
| `/employees` | List (HR/admin), create/update, self/authorized profile, deactivate, role assignment (admin) |
| `/employees/me/profile` | Update current employee's editable contact/profile fields |
| `/departments` | List, create/update, administrator delete |
| `/projects` | List, create/update/delete, add/remove membership, current employee's projects |
| `/attendance` | HR/admin list and mark; employee self history |
| `/leave` | Employee submit/view; HR/admin list and approve/reject pending |
| `/payroll` | Employee self history; HR/admin list, filter by employee, process pay |
| `/performance` | Employee self reviews; HR/admin list and create |
| `/documents` | Employee self list/upload; HR/admin list; authorized download by ID |
| `/announcements` | Audience-filtered view; administrator publish |
| `/reports/summary` | HR/admin workforce, department and salary analytics |
| `/settings` | Administrator list/update of module toggles |

### Chat and other endpoints
- `GET /api/chat/online` — current online users.
- `POST /api/ai/chat` — optional AI assistant.
- STOMP: `/ws` endpoint, `/app` prefix, `/topic` and `/queue` destinations.

## Data model

The schema has **21 documented tables**: nine for TeamConnect chat and administration, twelve for the EMS. Th