# TicketFlow — Master Technical Specification and Implementation Plan

**Version:** 0.1 · **Date:** 2026-12-03 · **Status:** Consolidated design draft, pending approval

## 1. Executive baseline

TicketFlow is a single-organization enterprise service management application for incident and service request intake, assignment, resolution, reporting and audit. Use synthetic data only. The developer independently implements the system; the assistant acts as product owner, architect, mentor and reviewer. No implementation code is supplied.

### Current progress

| Area | Status |
|---|---|
| Design documents | 11 of 11 drafts prepared |
| Implementation | Not started / not verified |
| Tests and deployment | Not executed / not verified |
| Next assignment | TF-01 repository foundation, after baseline reconciliation |

### Technology stack

| Layer | Baseline |
|---|---|
| UI | Angular, Angular Material, TypeScript, RxJS, Signals, selective NgRx SignalStore |
| Backend | Java 21, Spring Boot, Spring Security OAuth2 Resource Server, Maven, Spring Data JPA |
| Identity | Keycloak reference; Okta alternative; OIDC Authorization Code + PKCE S256 |
| Data | PostgreSQL, Flyway; separate identity provider storage |
| Messaging | Kafka KRaft in R2, transactional outbox/inbox, JSON Schema |
| Testing | JUnit 5, Mockito, AssertJ, MockMvc, Testcontainers, Angular TestBed, Playwright, k6, ZAP |
| Delivery | Docker, Compose, NGINX, Kubernetes, Helm, GitHub Actions |
| Observability | Prometheus, Grafana, Loki, OpenTelemetry, Tempo |
| Optional | GKE, Cloud SQL, Artifact Registry, Secret Manager; Redis only if justified |

Exact dependency versions remain to be selected and pinned in TF-01. No BFF, custom authorization server, Eureka or mandatory cloud subscription.

### Architecture at a glance

```mermaid
flowchart LR
  U[Browser / Angular SPA] -->|OIDC PKCE| I[Keycloak or Okta]
  U -->|HTTPS Bearer JWT| A[Spring Boot modular API]
  I -. JWKS .-> A
  A --> D[(PostgreSQL: directory, ticket, audit)]
  D --> O[Outbox relay R2]
  O --> K[Kafka R2]
  K --> N[Notification worker]
  K --> R[Reporting projection]
  K --> Q[Audit projection]
  A --> S[SLA scheduler R2]
  S --> D
```

R1 is a modular monolith; R2 adds asynchronous workflows; R3 adds Kubernetes and controlled delivery. Extract notification/reporting first only if justified. Business authorization remains in TicketFlow; the IdP owns credentials, MFA and tokens.

### Proposed repository layout

```text
ticketflow/
  README.md
  docs/                     # specifications, ADRs, review evidence
  backend/
    src/main/java/com/ticketflow/
      bootstrap/            # application and configuration
      security/             # JWT, principal and access policies
      directory/            # api, application, domain, infrastructure
      ticket/               # api, application, domain, infrastructure
      audit/                # api, application, infrastructure
      reporting/            # api, application
      shared/               # narrowly scoped common primitives
    src/main/resources/db/migration/
    src/test/
  frontend/
    src/app/
      core/config/
      core/auth/
      layout/
      shared/ui/
      features/dashboard/
      features/tickets/
      features/admin/
      features/audit/
      features/profile/
    public/                 # runtime config.json supplied per environment
  infrastructure/           # local Compose, IdP setup, Helm and observability
  contracts/                # OpenAPI and event schema specifications
  .github/workflows/         # CI/CD definitions
```

Layout is proposed, not a created repository. R2 adds SLA, attachment and notification modules/workers.

## 2. Reconciliation and precedence

The latest explicit owner decisions (external IdP, standard SPA PKCE, runtime JSON) supersede earlier BFF and custom authorization server descriptions. The following are proposed resolutions, not silently approved changes:

| Issue | Proposed baseline / action |
|---|---|
| BRD/UI legacy login and recovery | IdP-hosted screens; update FR01/03/09 and UI before TF-03/04 |
| Title length | API 5–120 chars; DB capacity 150; reconcile LLD validation before TF-06 |
| Identity activation | Admin-approved prebinding of exact issuer + subject; restricted binding workflow/API still needs definition before TF-04; never auto-link by email |
| OPEN vs ASSIGNED queue | Decide whether OPEN may retain team and whether ASSIGNED may lack agent; reconcile API, DB and lifecycle before TF-08 |
| Manager start transition | Default assigned agent only until explicit manager policy approved |
| Idempotency reservation | Choose atomic insert-after-ticket or deferred FK design; verify concurrent retries before TF-06 |
| Event sequencing | Add independent event sequence, watermark, SLA breach marker and delivery lease persistence before TF-15/17 |
| Export jobs | Add durable job metadata and authorization before TF-20 |
| Schedule | 12 weeks is ambitious at 8–12 hours/week; re-estimate after sprint 1; optional extraction/GKE deferred first |
| Provider and infrastructure verification | Okta test tenant/licensing, refresh/logout behavior, performance, security, restore and deployment remain unverified |

The detailed sections below preserve the source design contracts, including historical wording where it has not yet been reconciled. Where they conflict, use this reconciliation register to block the affected story until a decision is approved. Original Word documents are unchanged.

## 3. Detailed specification index

The following eleven sections consolidate the actual source documents in their original phase order. Tables and textual contracts are retained; embedded Word wireframes and diagrams are not copied as images. Refer to the original UI document for exact visual layouts. The overview above provides a portable architecture diagram.


---

## 3.1 Phase 1 — Project Charter and Requirements

Source: `TicketFlow_Project_Charter_and_Requirements.docx`

**TicketFlow**

### Enterprise Service Management Platform

Project charter • Business and functional requirements • Acceptance baseline

Document ID: TF-BRD-001
Version: 0.1 | 02 December 2026
Status: Proposed — awaiting developer / product approval

#### Purpose

Define a realistic internal service desk platform for employees and support teams. This is the authoritative starting point for subsequent UI, system, data and API design. It is an independently designed learning project, not a reproduction of paid course materials.

#### Document map


| Section | Page |
| --- | --- |
| Charter and business objectives | 2 |
| Scope and release boundaries | 3 |
| Personas and access | 4 |
| Identity and ticket requirements | 5 |
| Collaboration and reporting requirements | 6 |
| Business workflows and rules | 7 |
| Non-functional requirements | 8 |
| Acceptance and release gates | 9 |
| Delivery roadmap and decisions | 10 |

### 01 / Project charter

#### Business problem

Employees need a consistent way to report incidents and request services. Email and informal messages obscure ownership, priority, progress and resolution history. Support managers need reliable workload and service-level visibility.

#### Product vision

A secure, browser-based internal service desk that supports a ticket from submission to closure, with clear accountability, measurable service performance and a searchable history.


| ID | Business requirement / success measure |
| --- | --- |
| BR-01 | Centralize intake: all demonstration incidents and requests can be submitted and tracked using one portal. |
| BR-02 | Establish accountability: every active assigned ticket identifies a responsible team and optionally an agent. |
| BR-03 | Improve transparency: requesters can view their own ticket status and public updates without contacting support. |
| BR-04 | Measure service: managers can view backlog, resolution time and SLA breaches for authorized teams. |
| BR-05 | Protect information: enforce access restrictions and record privileged changes. |
| BR-06 | Enable maintainability: deliver a tested, documented, deployable application with reproducible environments. |

#### Governance

Product owner: defines scope and accepts stories. Solution architect: reviews design and trade-offs. Lead developer (learner): owns implementation, tests and technical decisions. These are project roles, not actual enterprise staffing commitments.

### 02 / Scope and releases


| Release | Included capabilities |
| --- | --- |
| R1 — MVP | Identity, roles, teams, ticket creation, assignment, status workflow, public comments, search, basic dashboard and audit history. |
| R2 — Enterprise | MFA, password recovery, attachments, internal notes, subtasks, SLA tracking, email notifications, advanced reporting and asynchronous events. |
| R3 — Operational | Automated delivery, container deployment, Kubernetes, observability, backup/restore and resilience verification. |

#### Out of scope

External customer tenancy, billing, native mobile apps, live chat, AI triage, asset inventory/CMDB, enterprise SSO federation, complex approval chains and real production employee data. These require separate approval.

#### Assumptions and constraints

Single organization; English UI; desktop-first responsive browser experience; synthetic users and tickets only. Java/Spring Boot, Angular and PostgreSQL are the proposed foundation. Kafka, Redis and separate services are introduced only when justified. Cloud costs require explicit approval. No paid dependencies are required for the local MVP.

#### Dependencies and risks


| Risk | Mitigation |
| --- | --- |
| Security complexity | Use established OAuth/OIDC libraries; threat model before implementation. |
| Scope creep | Freeze MVP; maintain a prioritized backlog. |
| Cloud expense | Use local environments first; budget and teardown plan before cloud deployment. |
| Learning dilution | Developer writes code; mentor provides hints and reviews, not default solutions. |

### 03 / Personas and authorization


| Persona | Goals and permitted scope |
| --- | --- |
| Requester | Create tickets, view own tickets, add public comments, confirm or dispute resolution. |
| Support agent | View tickets in assigned teams, claim eligible tickets, update status, add public/internal notes. |
| Team manager | Manage team queue, assign/reassign agents, view team metrics and approve exceptional closure. |
| Administrator | Manage accounts, roles, teams and configuration; no automatic access to ticket content. |
| Auditor | Read authorized audit metadata; no mutation rights or unrestricted ticket content. |

#### Access matrix


| Action | Requester | Agent | Manager | Admin |
| --- | --- | --- | --- | --- |
| Create own ticket | Yes | Yes | Yes | Yes |
| Read ticket | Own | Team | Team | Own* |
| Assign ticket | No | Self / team | Team | No* |
| Resolve ticket | No | Assigned | Team | No* |
| Close resolved ticket | Own | No | Team | No* |
| Internal notes | No | Team | Team | No* |
| Manage roles / teams | No | No | No | Yes |

* Administrators may receive a separate operational role. Permissions are additive, scoped and enforced on the server; hiding UI controls is not sufficient. Auditor access is restricted to authorized audit metadata.

#### Identity lifecycle

Invited employees activate an account. Administrators assign roles and team membership. Disabled users cannot initiate new sessions or perform protected operations; historical records remain attributable.

### 04 / Functional requirements — core

M = mandatory MVP; E = enterprise increment. Each requirement is paired with a verifiable outcome. Detailed API contracts are deferred.


| ID / Priority | Requirement | Acceptance criterion |
| --- | --- | --- |
| FR-01 / M | Invite, activate, sign in and sign out. | Valid active user signs in; invalid or disabled user is denied; logout ends application session. |
| FR-02 / M | Enforce roles and team scope. | Requester A cannot read requester B’s ticket by changing its identifier. |
| FR-03 / M | Manage users and team membership. | Admin can assign an agent to a team; non-admin cannot change roles. |
| FR-04 / M | Create incident or service request with title, description, category and priority. | Valid submission returns unique reference, OPEN status, creator and UTC timestamp; invalid input rejected. |
| FR-05 / M | View ticket detail and history. | Authorized user sees current status and permitted history; unauthorized user receives no ticket data. |
| FR-06 / M | Assign ticket to team and agent. | Only eligible team members can be assigned; change recorded in history. |
| FR-07 / M | Enforce lifecycle transitions. | Invalid transition is rejected without changing stored state. |
| FR-08 / M | Search, filter, sort and paginate. | Results match filters, remain scoped to caller and have deterministic ordering. |
| FR-09 / E | Recover password and enroll TOTP MFA. | Expired/reused recovery token fails; enrolled user must pass second factor. |

### 05 / Functional requirements — collaboration


| ID / Priority | Requirement | Acceptance criterion |
| --- | --- | --- |
| FR-10 / M | Public comments on tickets. | Authorized comment appears with author and timestamp; requester can read it. |
| FR-11 / E | Internal notes and subtasks. | Internal notes never appear in requester responses; subtasks track independent completion. |
| FR-12 / E | Upload and retrieve attachments. | Authorized file passes type/size checks; unauthorized retrieval denied; unsafe file quarantined. |
| FR-13 / M | Dashboard with counts by status and priority. | Counts match scoped ticket data and selected date filters. |
| FR-14 / E | SLA deadlines and breach indicators. | Clock uses configured policy; breach visible when deadline passes without qualifying resolution. |
| FR-15 / E | Notify on creation, assignment and resolution. | Event triggers intended recipient notification; retry does not create duplicate logical notification. |
| FR-16 / M | Record audit history for changes. | Actor, action, target, timestamp and relevant changes are recorded; normal users cannot edit audit history. |
| FR-17 / E | Manager reporting and export. | Export respects team scope and filters; internal fields excluded unless authorized. |
| FR-18 / E | Manage categories and SLA policy. | Admin changes affect new tickets; historical policy remains identifiable. |

#### UI inventory

Login/activation, application shell, dashboard, ticket list, create form, ticket detail, team queue, user/team administration, profile/security, reporting and audit views. Detailed wireframes and interaction specifications follow in Phase 2.

### 06 / Business workflows and rules

#### WF-01 | Intake and assignment

Requester submits ticket → system validates and generates reference → ticket enters OPEN → manager assigns team/agent → agent begins work. If no agent is available, ticket remains in the team queue. Duplicate submissions are reviewed manually in MVP.

#### WF-02 | Resolution and closure

Agent investigates → adds public update → resolves with mandatory resolution summary → requester confirms closure or reopens with reason. Manager may close on behalf of requester with recorded reason. Closed tickets are immutable except authorized audit or administrative retention operations; a new issue becomes a linked ticket in a later release.


| Current state | Allowed next state / actor |
| --- | --- |
| OPEN | ASSIGNED (manager or eligible self-claiming agent) |
| ASSIGNED | IN_PROGRESS (assigned agent); OPEN (manager unassigns) |
| IN_PROGRESS | PENDING, RESOLVED (assigned agent or manager) |
| PENDING | IN_PROGRESS (assigned agent or manager) |
| RESOLVED | CLOSED (requester or manager); IN_PROGRESS (requester disputes or manager reopens) |
| CLOSED | Terminal |

#### Business rules

BRULE-01: Priority values LOW, MEDIUM, HIGH, CRITICAL; manager can override with reason. BRULE-02: Ticket reference is immutable. BRULE-03: Assignment must match team membership. BRULE-04: Internal notes are never exposed to requesters. BRULE-05: Concurrent updates must not silently overwrite each other. BRULE-06: Proposed SLA uses elapsed UTC hours, no pause for PENDING, and resets on reopen; confirm policy before R2.

### 07 / Non-functional requirements

Targets are proposed test baselines for a learning environment, not measured production commitments.


| ID | Quality attribute and measurable target |
| --- | --- |
| NFR-01 | Performance: p95 read API ≤ 500 ms and write API ≤ 1 s under 50 concurrent synthetic users, 10,000 tickets, excluding external identity/email latency. |
| NFR-02 | Security: TLS outside local development; least privilege; secure secret storage; no plaintext passwords/tokens in logs; test object-level authorization. |
| NFR-03 | Reliability: atomic ticket changes and history; recover from transient messaging failure; verify duplicate-event handling in R2. |
| NFR-04 | Availability: proposed 99.5% monthly service objective for R3, measured by successful synthetic requests; not an MVP SLA. |
| NFR-05 | Recovery: R3 target RPO 24 hours and RTO 4 hours; demonstrate backup restoration in a separate environment. |
| NFR-06 | Accessibility: target WCAG 2.2 AA; keyboard navigation, visible focus, labels and contrast checks on core screens. |
| NFR-07 | Observability: correlation IDs, structured logs, health endpoints, request latency/error metrics; trace key workflows in R3. |
| NFR-08 | Maintainability: documented setup, migrations, automated CI tests and review of public API contracts. |
| NFR-09 | Privacy: synthetic data only; proposed audit retention 90 days; no secrets or unnecessary personal data in telemetry. |
| NFR-10 | Compatibility: current stable Chrome and Edge; usable layout at 768–1920 px; verify at agreed viewport sizes. |

### 08 / Acceptance and release gates


| Scenario / Trace | Given / When / Then |
| --- | --- |
| AC-01 / FR-01–03 | Given active requester and disabled user, when each signs in, then only active user receives authorized access. |
| AC-02 / FR-04–05 | Given valid requester, when ticket is submitted, then unique reference and OPEN state appear in own ticket list. |
| AC-03 / FR-02, 05 | Given unrelated requester, when direct ticket URL or API is accessed, then no ticket data is disclosed. |
| AC-04 / FR-06–07 | Given assigned agent, when ticket progresses to resolution, then history is recorded; invalid transitions and stale updates fail. |
| AC-05 / FR-10–13 | Given ticket with comments, when requester opens details and dashboard, then only permitted content and correct counts appear. |
| AC-06 / FR-14–15 | Given SLA deadline and retried event, when deadline passes and event is processed, then breach is visible and one logical notification exists. |
| AC-07 / FR-16–18 | Given privileged configuration change, when audited/exported, then actor and change are traceable and access scope enforced. |

#### Definition of done

Each story meets its own acceptance criterion; positive, negative and authorization tests pass; migrations work on a clean database; code is reviewed; documentation is updated; no unresolved critical/high security defects. MVP release requires FR-01–08, 10, 13 and 16 plus applicable NFR checks. R2 and R3 require their additional tests and documented evidence.

### 09 / Delivery plan and decisions


| Weeks (estimate) | Deliverable / exit gate |
| --- | --- |
| 1 | Approve requirements; UI wireframes, HLD and initial ADRs. |
| 2–3 | Backend foundation, database migrations and ticket domain tests. |
| 4 | Identity, access control and authorization tests. |
| 5–6 | Angular shell, login, ticket list/detail/create and MVP demo. |
| 7–8 | Collaboration, MFA, attachments and SLA features. |
| 9–10 | Kafka notifications, reporting, resilience and integration tests. |
| 11–12 | Docker, CI/CD, Kubernetes, observability and recovery demo. |

#### Open decisions before implementation


| Decision | Proposed direction |
| --- | --- |
| D-01 Identity | Spring Authorization Server for learning; compare managed identity and BFF security model. |
| D-02 Service boundaries | Start with modular backend; extract independently deployable services after boundaries stabilize. |
| D-03 UI | Angular Material with accessible desktop-first design. |
| D-04 SLA | Proposed critical 4h, high 8h, medium 24h, low 72h resolution targets; validate with product owner. |
| D-05 Deployment | Local Docker first, Kubernetes later; GCP optional pending cost approval. |

#### Approval and next action

Developer/product approval: ____________________   Date: __________
Next deliverable: UI design specification and high-level architecture, followed by data model and API contracts. No implementation begins until the MVP scope and access rules are accepted.


---

## 3.2 Phase 2 — UI UX Design Specification v0.3

Source: `TicketFlow_UI_UX_Design_Specification_v0.3.docx`

**01 / UI/UX Design Specification**

TicketFlow • Enterprise service management platform
Phase 2  |  TF-UI-001  |  Version 0.2  |  03 December 2026

#### Purpose and status

Developer handoff for the Angular frontend. This draft translates TF-BRD-001 into screen behavior, visual layout, navigation and verifiable acceptance criteria. No implementation code is included. All sample records are synthetic.

#### Document map


| Page | Design area |
| --- | --- |
| 2 | Navigation and access |
| 3 | Design system and responsive behavior |
| 4 | Dashboard |
| 5 | Ticket list and search |
| 6 | Create ticket |
| 7 | Ticket detail and workflow |
| 8 | Authentication and account |
| 9 | Administration and audit |
| 10 | Enterprise extension screens |
| 11 | Angular component hierarchy |
| 12 | Interaction and accessibility standards |
| 13 | Acceptance and implementation sequence |

#### Release convention

R1 = MVP; R2 = enterprise capabilities; R3 = operational readiness. Wireframes are schematic, not pixel-perfect mockups. Proposed UI choices require product approval.

### 02 / Navigation and access

Desktop-first application shell; menu entries are permission-aware, not security boundaries.


| Route / screen | Audience and behavior |
| --- | --- |
| /login, /activate | Public; activation by invitation only (R1). |
| /dashboard | All active users; scoped counts. |
| /tickets, /tickets/new | All active users; own tickets by default. |
| /tickets/:id | Authorized owner or team member; direct link checked. |
| /queue | Agents and managers; assigned teams only. |
| /admin/users, /admin/teams | Administrators; no automatic ticket access. |
| /audit | Auditors and explicitly authorized administrators; metadata only. |
| /profile | All active users; identity summary and logout. |
| /recover, /mfa, /reports | R2; recovery, MFA and manager reports. |

#### Navigation rules

Persistent header: brand, help, profile and sign out. Sidebar: Dashboard, My tickets, Team queue, Administration, Audit, as permitted. Active route highlighted; breadcrumb on nested pages. Preserve list filters and page in URL; browser Back restores context. Unauthenticated deep links return to safe local destination after login. Unknown routes show 404; denied routes show generic access message without resource details.

#### Role scope

Requester: own tickets. Agent: assigned teams, eligible self-claim. Manager: team assignment and metrics. Administrator: users, roles and teams; ticket rights only through separate role. Auditor: authorized audit metadata, read only. Multiple roles combine only explicitly granted scopes. Server enforces all access (FR-02).

### 03 / Design system

Proposed Angular Material-based visual language. Use consistent tokens and accessible contrast.


| Token | Specification |
| --- | --- |
| Primary / ink | #2457A7 / #18324A; white on primary |
| Surface / border | #FFFFFF / #CBD5E1; canvas #F1F5F9 |
| Semantic colors | Success #166534; warning #92400E; error #B91C1C; always include text. |
| Typography | Roboto or system sans; 28px page title, 20px section, 16px body, 14px supporting. |
| Spacing / shape | 4, 8, 12, 16, 24, 32px; 8px card radius; 44px preferred targets. |
| Shell | 64px header; 240px sidebar; 24px content gutter; max content 1440px. |
| Controls | Filled primary button; outlined secondary; text tertiary; destructive confirmation. |

#### Responsive layout

≥1200px: expanded sidebar, four KPI columns, two-column detail. 768–1199px: collapsible navigation, two KPI columns, stacked detail when needed. Below 768px: proposed enhancement, drawer navigation and one-column cards; MVP compatibility baseline is 768–1920px. At 320 CSS px verify reflow for core content per accessibility target; data tables may scroll within labeled region.

#### Status vocabulary

OPEN • ASSIGNED • IN_PROGRESS • PENDING • RESOLVED • CLOSED. Display human-readable labels, not raw enum strings. Priority: Critical, High, Medium, Low. Color is supplementary to text. Dates use local display with timezone available; stored timestamps remain UTC.

### 04 / Dashboard

UI-01  •  R1  •  FR-13, FR-08  |  Scoped operational overview

#### Behavior and data

Default date range: last 30 days by creation date, proposed. Counts reflect current status of tickets created within range; include all six states in accessible breakdown (combined tile expands). Agents/managers may switch to authorized team scope. Clicking a count opens filtered list with same scope/date. Recent tickets ordered by updated time descending. R2 adds SLA and resolution-time metrics.

States: skeleton while loading; zero counts and create-ticket action for empty scope; retry on failure without showing fabricated zero values. Counts and list must reconcile for identical filters.

### 05 / Ticket list and team queue

UI-02  •  R1  •  FR-02, FR-06, FR-08

#### Interaction contract

Default sort: updated descending, reference as tie-breaker. Search after 300 ms pause or Enter; reset page on filter/sort change. Page sizes 10/25/50. Team queue adds team and assignee filters, including unassigned; only authorized teams appear. Reference/title opens detail. No bulk mutation in R1. Empty result offers clear filters; empty queue offers no unauthorized actions.

Loading retains filter controls; failed refresh marks previous results stale and offers retry. Pagination is server-side; stale responses cannot overwrite newer filter results.

### 06 / Create ticket

UI-03  •  R1  •  FR-04  |  Accessible, validated intake


| Field | Proposed validation / default |
| --- | --- |
| Type | Required; incident or service request. |
| Title | Required; trim; 5–120 characters. |
| Category | Required; active configured category; seeded in R1. |
| Priority | Required; Medium default; four allowed values. |
| Description | Required; trim; 10–4000 characters; plain text. |

Creator and timestamp come from server identity; no editable creator/status. Disable duplicate submit while pending. On success show reference and open detail; on failure preserve input and focus error summary. Cancel with dirty form prompts discard. Attachments deferred to R2.

### 07 / Ticket detail and workflow

UI-04  •  R1  •  FR-05–07, FR-10, FR-16

#### Transition controls

OPEN → ASSIGNED (manager or eligible self-claim); ASSIGNED → IN_PROGRESS (assigned agent) or OPEN (manager); IN_PROGRESS → PENDING or RESOLVED (assigned agent/manager); PENDING → IN_PROGRESS; RESOLVED → CLOSED (owner/manager) or IN_PROGRESS (owner disputes/manager reopens); CLOSED terminal. Only server-authorized actions shown. Require resolution/dispute reason as proposed rule; confirm closure.

Assignment dialog selects team then eligible agent; self-claim uses own identity. On stale update show conflict, reload current state and preserve unsent comment. History is read-only; public comments visible to authorized users; internal notes R2 only.

### 08 / Authentication and account

UI-05–07  •  FR-01, FR-09  |  Identity-provider hosted sign-in

#### Session and identity

Angular redirects to the authorization server; credentials are entered on its hosted page, not collected by Angular. Proposed OAuth authorization code with PKCE; final session/token handling belongs to security design. Generic invalid-credential message; no account enumeration. Logout ends application session; expired session redirects to sign-in with safe return path. Never expose tokens in UI or logs.

Profile: display name, email, roles and teams (read-only R1); sign out. R2 recovery uses generic confirmation, single-use expiring link and new password form. MFA enrollment displays QR plus manual key, verifies TOTP, and offers recovery codes once; challenge accepts code or recovery code. No real secrets in mockups.

### 09 / Administration and audit

UI-08–10  •  R1  •  FR-03, FR-16

#### User and team management

Invite: email, display name, roles, optional team membership; validate duplicate email and eligible roles. Edit roles/teams in dialog with before/after summary; confirm disable. Prevent removal of last active administrator (proposed). Team screen: name, active status, members and manager; block removal that would orphan active assignments until reassigned. R1 categories seeded; editing categories/SLA deferred to R2.

Audit screen: filter by date, actor, action and target; columns timestamp, actor, action, target, change summary. Read-only, paginated; no secrets, internal content or unrestricted ticket details. Auditor cannot mutate. Privileged changes appear after successful save.

### 10 / Enterprise extensions

R2 only; do not expose unfinished routes in MVP.


| Capability | UX rules |
| --- | --- |
| FR-11 / notes, tasks | Explicit public/internal selector; internal default only in dedicated tab. Task completion independent. |
| FR-12 / files | Show progress, scan pending, rejected and available; only clean authorized files downloadable. |
| FR-14,18 / SLA | Show deadline, breach and policy version; admin policy changes apply to new tickets. |
| FR-15,17 / reporting | Email events; scoped manager reports/export; export progress and errors; no unauthorized fields. |

### 11 / Angular component hierarchy

Conceptual component boundaries, not source code or mandated file structure.


| Feature / parent | Child components and responsibility |
| --- | --- |
| App root → public shell | Identity redirect/callback, activation, access denied, not found; provider hosts credentials. |
| App root → authenticated shell | Header, navigation, breadcrumbs, router outlet, global notification region. |
| Dashboard page | Scope/date filters, KPI cards, priority breakdown, recent ticket list. |
| Ticket list / queue page | Filter bar, ticket table, paginator, empty/error state; shared query state. |
| Create ticket page | Ticket form, field errors, submit/cancel actions; dirty-state guard. |
| Ticket detail page | Summary, assignment panel, transition dialog, comment composer, activity timeline. |
| Admin feature | User list, invite/edit dialogs, role/team selectors, team list and membership editor. |
| Audit / profile features | Audit filters/table; identity summary and sign-out. |
| Shared UI | Status/priority chips, confirmation dialog, loading skeleton, error panel, accessible form field. |
| R2 lazy features | Reports, SLA panel, attachments, internal notes, subtasks, MFA/recovery views. |

#### State ownership and boundaries

Route-level feature containers coordinate data fetching and mutations. Presentational components receive typed view data and emit user intent; no direct API calls. Shared session state holds identity/permissions, not credentials. URL owns list filters; local state owns draft forms; feature store owns cached server results. Use Signals for synchronous view state and RxJS for asynchronous streams; introduce SignalStore only where complexity warrants. Lazy-load admin and reporting; API contracts defined in later phase.

### 12 / Interaction and accessibility

Cross-screen standards • NFR-01, 02, 06, 09, 10


| State | Required behavior |
| --- | --- |
| Loading | Skeleton or progress with accessible busy announcement; disable duplicate mutation. |
| Empty | Explain no data vs no matching results; provide relevant next action. |
| Validation | Inline error plus summary on submit; focus first invalid field; preserve values. |
| 401 / 403 / 404 | Reauthenticate on expiry; generic denial/not found; no unauthorized data flash. |
| 409 conflict | Explain stale version; reload and allow user to reapply intended change. |
| Network / 5xx | Retry reads; preserve draft; do not blindly retry non-idempotent writes. |
| Success | Non-blocking announcement; persistent reference or updated state; no toast-only critical information. |

#### Accessibility and responsive checks

WCAG 2.2 AA target: semantic landmarks, skip link, logical tab order, visible focus, accessible labels, 4.5:1 normal text contrast, 3:1 large text and essential UI boundaries. Dialog traps focus and restores trigger on close; Escape cancels when safe. Announce dynamic errors and results; charts have text equivalents. Verify keyboard-only and screen-reader flows, 200% zoom and 320 CSS px reflow; test Chrome and Edge at 768, 1024, 1440 and 1920px.

#### Performance and privacy

Proposed UI target: show loading feedback within 200 ms; render usable list within 2 s on agreed local test environment with 10,000 tickets and paginated API. Measure separately from Phase 1 API p95 targets. Never log credentials or sensitive ticket text; synthetic data only. No persistent browser cache of restricted data without security approval.

### 13 / Acceptance and delivery sequence

UI acceptance tests supplement, rather than replace, Phase 1 release gates.


| ID / trace | Given / when / then |
| --- | --- |
| UX-01 / FR-01,02 | Active user signs in → permitted navigation; disabled user denied; logout clears session. |
| UX-02 / FR-04 | Valid form submits → one OPEN ticket and reference; invalid form focuses error and retains draft. |
| UX-03 / FR-05,08 | Filter/sort/page then open detail and Back → same list state; unrelated direct URL reveals no data. |
| UX-04 / FR-06,07 | Eligible agent claims and starts work → allowed controls update; invalid or stale action does not overwrite. |
| UX-05 / FR-10,16 | Post public comment → author/time visible; audit immutable; unauthorized notes absent. |
| UX-06 / FR-13 | Same scope/date in dashboard and list → counts reconcile; failure not displayed as zero. |
| UX-07 / FR-03 | Admin invites/edits team → saved state and audit; non-admin direct route denied. |
| UX-08 / NFR-06,10 | Keyboard, zoom and viewport tests → no blocked core action or clipped form; focus restored. |
| UX-09 / FR-09,11–12 | R2 recovery/MFA, internal notes and files → expired links rejected, restricted content absent, scan enforced. |
| UX-10 / FR-14–18 | R2 SLA/reporting → correct breach, scoped export, policy history and notification behavior. |

#### Developer assignment and exit gate

1. Review routes, scope and tokens. 2. Build shell and shared states using synthetic fixtures. 3. Implement dashboard/list/create/detail. 4. Integrate identity and administration after API/security design. 5. Run UX tests and review screenshots. R2 only after R1 gate. No code is supplied here.

Approval pending: field limits, dashboard date semantics, responsive breakpoints, last-admin rule, resolution reason, and hosted identity styling. Next: TF-HLD-001, followed by data and API contracts. Product approval: __________________

### Responsive wireframes / Dashboard

Tablet and mobile layout variants • schematic, not to scale. Desktop reference remains in the corresponding screen section.

KPI cards wrap to two columns, then one when necessary; charts and recent activity stack in reading order.

Acceptance: verify at 320, 390, 768 and 1024 CSS pixels; no page-level horizontal overflow, no clipped controls, keyboard focus remains visible, and touch targets are at least 44 × 44 CSS pixels where practical.

### Responsive wireframes / Ticket list

Tablet and mobile layout variants • schematic, not to scale. Desktop reference remains in the corresponding screen section.

Replace wide tables with labeled ticket cards on mobile. Filters open a drawer; preserve search, sort and pagination.

Acceptance: verify at 320, 390, 768 and 1024 CSS pixels; no page-level horizontal overflow, no clipped controls, keyboard focus remains visible, and touch targets are at least 44 × 44 CSS pixels where practical.

### Responsive wireframes / Create ticket

Tablet and mobile layout variants • schematic, not to scale. Desktop reference remains in the corresponding screen section.

Use one column on mobile; preserve labels, inline errors and submit/cancel actions. Tablet may pair short fields when space permits.

Acceptance: verify at 320, 390, 768 and 1024 CSS pixels; no page-level horizontal overflow, no clipped controls, keyboard focus remains visible, and touch targets are at least 44 × 44 CSS pixels where practical.

### Responsive wireframes / Ticket detail

Tablet and mobile layout variants • schematic, not to scale. Desktop reference remains in the corresponding screen section.

Move metadata above the description; keep status and assignment available. Comments and history remain accessible without horizontal scrolling.

Acceptance: verify at 320, 390, 768 and 1024 CSS pixels; no page-level horizontal overflow, no clipped controls, keyboard focus remains visible, and touch targets are at least 44 × 44 CSS pixels where practical.

### Responsive wireframes / Authentication

Tablet and mobile layout variants • schematic, not to scale. Desktop reference remains in the corresponding screen section.

Center the form on tablet; use full available width on mobile. Activation, recovery and MFA use the same single-column pattern.

Acceptance: verify at 320, 390, 768 and 1024 CSS pixels; no page-level horizontal overflow, no clipped controls, keyboard focus remains visible, and touch targets are at least 44 × 44 CSS pixels where practical.

### Responsive wireframes / Administration

Tablet and mobile layout variants • schematic, not to scale. Desktop reference remains in the corresponding screen section.

Use labeled user cards on mobile; keep role and team tabs accessible and retain invite and edit permissions.

Acceptance: verify at 320, 390, 768 and 1024 CSS pixels; no page-level horizontal overflow, no clipped controls, keyboard focus remains visible, and touch targets are at least 44 × 44 CSS pixels where practical.

### Responsive wireframes / Enterprise extensions

Tablet and mobile layout variants • schematic, not to scale. Desktop reference remains in the corresponding screen section.

Stack SLA, attachments, subtasks and notifications; preserve access restrictions and release scope.

Acceptance: verify at 320, 390, 768 and 1024 CSS pixels; no page-level horizontal overflow, no clipped controls, keyboard focus remains visible, and touch targets are at least 44 × 44 CSS pixels where practical.


---

## 3.3 Phase 3 — High Level Software Design v0.3

Source: `TicketFlow_High_Level_Software_Design_v0.3.docx`

**TicketFlow**

### High-Level Software Design

Enterprise Service Management Platform

TF-HLD-001  |  Version 0.3  |  03 December 2026
Status: Revised baseline — external OIDC identity provider

#### Purpose

Define the architecture for an independently implemented Angular and Spring Boot service desk, from a locally runnable MVP to an observable, deployable enterprise system. No implementation code is included.

#### Design baseline

TF-BRD-001 v0.1 and TF-UI-001 v0.3 remain the requirements and UX references. This revision supersedes HLD v0.2 for identity architecture; hosted identity screens and provisioning responsibilities require reconciliation in those documents.

#### Document map


| Section | Design area |
| --- | --- |
| 01 | Context and constraints |
| 02 | MVP logical architecture |
| 03 | Target logical architecture |
| 04 | Service and data boundaries |
| 05 | Technology stack |
| 06 | Synchronous interactions |
| 07 | Asynchronous interactions |
| 08 | Identity and OAuth2 |
| 09 | Authorization and threat controls |
| 10 | Physical deployment |
| 11 | Reliability and operations |
| 12 | Traceability and release gates |
| 13 | Architecture decision records |
| 14 | Implementation sequence and open decisions |
| 15 | Runtime configuration and SPA controls |
| 16 | Identity provisioning and ownership |
| 17 | Provider portability and security verification |
| 18 | Identity ADRs and change impact |

### 01 / System context

Figure 1. System context; dashed links are later-release integrations.

#### Scope and trust

Single organization, synthetic data, English responsive browser UI. Requesters manage their own tickets; agents and managers work within team scope; administrators manage application access without implicit ticket access; auditors read authorized metadata. No external tenancy, billing, native app, CMDB or enterprise SSO federation rollout.

The browser is untrusted. The external OIDC provider is a separate identity trust boundary. APIs trust only validated tokens from the configured issuer and enforce current application permissions. Email and cloud infrastructure are external dependencies.

#### Release boundaries


| Release | Architecture objective |
| --- | --- |
| R1 | Angular, hosted identity, modular core, PostgreSQL; ticket workflow and audit. |
| R2 | MFA/recovery, notes/tasks/files, SLA, notifications, reporting; introduce durable events. |
| R3 | Automated delivery, Kubernetes, telemetry, recovery and resilience verification. |

### 02 / MVP logical architecture

Figure 2. R1 logical components; Angular is the public OAuth2 client.

Use a modular core and an external OIDC identity provider: Keycloak is the reference implementation; Okta is an alternative. Angular obtains access tokens using authorization code with PKCE S256 and calls the stateless Spring Boot resource server directly. No custom authorization server or backend OAuth client session is required.

Angular owns presentation, route state and responsive behavior, not business authorization. Dashboard, list and detail use the same scoped query rules. Prefer same-origin API routing via a local proxy or ingress; restrict CORS where origins differ. No Kafka, Redis or Eureka is required for R1.

#### Dependency rule

Modules communicate through explicit application interfaces; ticket domain does not depend on controllers, UI or persistence implementation. Shared contracts contain identifiers and stable value types, not shared mutable entities.

### 03 / Target logical architecture

Figure 3. Target logical architecture after justified extraction; databases detailed on next page.

Extract notification worker first because email failures must not block ticket mutations. Extract directory or reporting only after stable contracts and a demonstrated independent scaling or ownership need. Ticket workflow, comments and transactional audit remain cohesive. Audit projection is a read model, not the sole evidence of a committed change.

Gateway, if introduced, handles routing and edge policies without browser sessions; each resource service validates bearer JWTs and scope independently. Kubernetes DNS replaces a separate registry. Reporting and notifications tolerate eventual consistency; ticket detail remains authoritative.

### 04 / Service and data ownership


| Boundary | Owned data and responsibility |
| --- | --- |
| External IdP | Keycloak or Okta owns credentials, identity lifecycle, clients, grants, signing keys, MFA and recovery. No TicketFlow access to IdP storage. |
| Directory | Application user ID, unique issuer + subject mapping, profile, active state, roles, teams and membership. Admin changes audited. |
| Tickets | Ticket reference, type, category, priority, state, assignment, version, public comments; R2 notes, subtasks, SLA snapshot and attachment metadata. |
| Audit | R1 local immutable change records in owning transaction; later restricted cross-domain projection. |
| Reporting | R1 scoped core queries; R2 optional event-fed aggregates and export jobs. |
| Notifications | R2 delivery intent, recipient reference, template, attempt status and deduplication key. |
| File storage | R2 private object store; ticket service owns metadata and authorization; scanner owns verdict. |

#### Persistence rules

R1 uses one core PostgreSQL database with module-owned tables. Keycloak owns its separate database and credentials (a separate logical database locally is acceptable); Okta owns its managed storage. TicketFlow never queries IdP tables. Extracted services own their databases and credentials. No cross-service SQL joins or foreign keys; use stable application user/team IDs and explicit contracts.

Ticket creation, status transition, comment and corresponding audit record commit atomically. Use optimistic version checks; reject stale changes. Unique ticket reference is immutable. Index scoped list queries by owner/team, status and stable sort key; verify query plans against 10,000 synthetic tickets.

Flyway migrations are owned by each database owner. Extract with backfill, reconciliation, cutover and rollback plan; never allow two authoritative writers. Audit retention is proposed at 90 days; approve purge and backup retention together.

### 05 / Technology stack


| Layer | Proposed choice and rationale |
| --- | --- |
| Frontend | Angular standalone components, Material, TypeScript, RxJS, Signals; maintained OIDC library and runtime JSON initializer. |
| Backend | Java 21 LTS, supported Spring Boot release, Maven; Spring MVC and Bean Validation for core. |
| Identity | Keycloak reference; Okta alternative. Standards-based OIDC discovery, public client and PKCE S256; Spring Security OAuth2 Resource Server for APIs. |
| Data | PostgreSQL, Spring Data JPA, Flyway; object storage and scanner in R2. |
| Messaging | Apache Kafka in R2; transactional outbox, consumer deduplication and schema versioning. |
| Caching | Redis optional for measured read bottlenecks; never authoritative for permissions. |
| Edge | Static Angular hosting and direct bearer API; optional Spring Cloud Gateway; Kubernetes ingress in R3. |
| Testing | JUnit, Mockito, Testcontainers, Angular unit tests and browser E2E tests. |
| Delivery | Docker Compose, GitHub Actions, OCI registry, Kubernetes and Helm; GKE optional. |
| Telemetry | Actuator, Micrometer, OpenTelemetry; Prometheus, Grafana and Loki or cloud equivalents. |

#### Compatibility gate

Pin exact supported Java, Spring Boot/Security/Cloud, Angular/Node and database versions before scaffolding. Verify BOM compatibility, dependency vulnerabilities and upgrade policy. No exact release numbers are asserted here because the supported matrix has not been verified.

Keep local development free of paid services. Cloud deployment requires budget approval, quotas and a teardown plan.

### 06 / Synchronous communication

Figure 4. Ticket creation interaction; no external email call on the write path.


| Interaction | Contract / failure behavior |
| --- | --- |
| List and dashboard | Scoped GET, server pagination and deterministic sort; counts use same scope/date semantics. Retry transient reads only. |
| Create / comment | Validate fields and actor; return 201; client request key recommended to prevent duplicate submission. |
| Assignment / transition | Check membership and allowed state; compare version; return 409 on conflict; record reason where required. |
| Directory lookup after extraction | Bounded timeout; fail closed if eligibility cannot be confirmed. No stale permission fallback. |
| Errors | 400 validation, 401 unauthenticated, 403 forbidden or consistent 404 for hidden resources, 409 conflict, 503 transient failure. |

Use versioned REST contracts, correlation IDs and structured error responses. Proposed internal timeout 1–2 seconds, subject to load testing; do not blindly retry writes. Detailed API paths and payloads belong to TF-API-001.

### 07 / Asynchronous communication

Figure 5. R2 event publication and independent consumers.

Use ticket.created, ticket.assigned and ticket.resolved as initial event types. Envelope: event ID, type, schema version, aggregate ID/version, UTC timestamp, correlation ID and minimal payload. Avoid ticket descriptions, credentials and internal notes in broadly consumed events. Directory events use stable application user/team IDs, not provider-specific subjects.

Outbox relay publishes only committed records; crash after publish may cause duplicates. Consumers persist processed event IDs with their local state update before acknowledging. Partition by aggregate ID; use aggregate version to detect gaps or stale events. No global ordering or exactly-once email guarantee.

Notification intent is unique per event, recipient and template. Retry with bounded backoff; quarantine poison messages and alert operators. SMTP may accept a message before a timeout, so duplicate external delivery remains possible unless provider supports idempotency. Replays are authorized and audited. Monitor lag and outbox age; reconcile projections against source.

### 08 / OAuth2 and browser token architecture

Figure 6. OIDC authorization code flow with PKCE S256; browser is the public client.

Angular loads validated runtime config before OIDC initialization. A maintained library generates state, nonce and S256 verifier/challenge, retaining transaction state only across redirects. Keycloak or Okta hosts login and activation; MFA/recovery are provider capabilities targeted for R2. Callback validates state, exchanges code with verifier and validates ID token issuer, audience and nonce. No client secret.

Prefer memory-only access tokens; proposed 15-minute TTL. Baseline reauthorizes on expiry or reload using the IdP session where available. Public-client refresh tokens are optional only after provider-specific verification of rotation or sender constraint, reuse detection and storage risk. Logout clears local state and invokes supported OIDC logout; issued JWTs may remain valid until expiry.

Angular /login redirects to the IdP; callback removes code from URL. Passwords, recovery and MFA never enter TicketFlow. HTTPS except loopback development; exact redirect URIs, S256 only, no implicit/password grant or persistent token storage. Attach bearer tokens only to approved API origins/paths; 401 triggers bounded reauthentication, 403 shows access denied.

### 09 / Authorization and security controls


| Control | Design requirement |
| --- | --- |
| Resource trust | Validate JWT signature, issuer, audience, expiry and intended scopes; cache JWKS with rotation support. ID token is not an API credential. |
| Object authorization | Requester owns ticket; agent/manager team membership checked on every protected operation; assigned agent or manager controls transitions. |
| Admin / auditor | Admin manages directory only unless separately granted operational role. Auditor sees permitted metadata; no ticket body or internal notes. |
| Disable / role change | Disable application access immediately via directory active state; revoke IdP sessions/grants where supported. Check current membership on protected operations; fail closed if directory unavailable. |
| Service identity | Use workload identity or client credentials for service operations; distinguish actor from service principal. Never trust browser-supplied actor IDs. |
| Secrets and keys | Use secret store, least-privilege credentials, key rotation and encrypted backups; no secrets in Git or telemetry. |
| Input / output | Validate server-side, encode text, restrict CORS, apply CSP and rate limits to auth and writes. R2 files quarantined until scan passes. |

#### Threat review

Test IDOR, privilege escalation, CSRF, XSS, token replay, credential brute force, stale membership, malicious attachments and audit tampering. Restrict audit access and separate migration/admin credentials from runtime writers. Audit records are append-only for normal users, not claimed tamper-proof against database administrators.

TF-SEC-001 will specify provider registration, claims normalization, key lifecycle, invitation, recovery, MFA, revocation and operational procedures. See section 16 for provisioning and provider portability.

### 10 / Physical deployment topology

Figure 7. R3 deployment with self-hosted Keycloak or managed Okta (alternative).


| Environment | Deployment approach |
| --- | --- |
| Developer | Angular dev server with proxy; JVM core; Compose for Keycloak and isolated PostgreSQL databases; later Kafka/SMTP sandbox. |
| Integration | Compose or local Kubernetes; Keycloak or approved Okta tenant; immutable UI image and environment JSON; synthetic fixtures and tests. |
| R3 cloud option | GKE, Artifact Registry, private Cloud SQL, Secret Manager and workload identity; Keycloak deployment or managed Okta; Kafka provider TBD. |

Only public HTTPS endpoints are exposed. Network policies restrict service and database traffic. Use probes, resource limits, rolling updates and compatible migrations. APIs scale without session affinity. Keycloak requires supported clustering, persistent storage and key/session continuity; Okta is operated externally. Mount environment config.json from a ConfigMap; promote the same image digest across environments.

### 11 / Reliability and operations


| Baseline | Architecture and verification |
| --- | --- |
| NFR-01 performance | p95 reads ≤500 ms, writes ≤1 s; 50 concurrent synthetic users and 10,000 tickets. Exclude external identity/email latency as specified. Measure UI separately (2 s usable list target). |
| NFR-03 reliability | Atomic writes/audit; optimistic locking; outbox and deduplication in R2. Test crash between commit, publish and acknowledgement. |
| NFR-04 availability | R3 99.5% monthly synthetic-request objective; define eligible requests and measurement window before deployment. |
| NFR-05 recovery | RPO 24 h, RTO 4 h for application data; encrypted restore drill including R2 metadata. Keycloak DB/config/key recovery tested separately; Okta recovery depends on provider contract. |
| NFR-07 telemetry | Structured logs, correlation IDs, latency/error metrics, health; R3 distributed tracing. Alert on errors, lag, saturation and failed backups. |
| NFR-08 delivery | CI runs unit, integration, E2E and dependency checks; immutable images; migration compatibility; rollback application version without unsafe schema downgrade. |
| NFR-09 privacy | Synthetic data; redact secrets and sensitive content; proposed 90-day audit retention; restricted logs and exports. |

#### Operational failure handling

Database outage: return explicit failure, never report successful writes. Kafka outage: core writes continue with durable outbox subject to capacity; alert and drain after recovery. Identity outage: new logins fail; existing unexpired JWTs may work with cached keys and current authorization checks. Reporting lag: show freshness rather than misleading zero counts.

Cloud cost and availability targets are unvalidated; load tests, restore drills and operational evidence are release gates, not claims of current performance.

### 12 / Requirements traceability


| Requirement | Architecture mapping / evidence |
| --- | --- |
| FR-01–03; UX-01,07 | IdP-hosted login/activation, approved directory provisioning, SPA PKCE and JWT resource server; disabled account and role/team tests. |
| FR-04–08; UX-02–04 | Ticket module, versioned REST, transaction and scoped queries; lifecycle and concurrency tests. |
| FR-10,13,16; UX-05,06 | Public comments, scoped dashboard, atomic audit; counts reconcile with list and history. |
| FR-09,11–12; UX-09 | R2 MFA/recovery, notes/tasks, private scanned attachments; negative access tests. |
| FR-14–15,17–18; UX-10 | R2 SLA snapshot, outbox, notification and reporting; policy history, export and retry tests. |
| NFR-02,06,10; UX-08 | Security controls, Angular Material, keyboard/zoom and responsive tests at 320, 390, 768, 1024, 1440, 1920 CSS px. |
| NFR-01,03–05,07–09 | Load, resilience, backup, telemetry, CI and privacy evidence as defined on page 12. |

#### Lifecycle invariant

OPEN → ASSIGNED → IN_PROGRESS → RESOLVED → CLOSED. ASSIGNED may return to OPEN by manager; IN_PROGRESS may enter PENDING and return; RESOLVED may reopen to IN_PROGRESS by requester or manager. CLOSED is terminal. Require resolution summary, reopen reason and manager exceptional closure reason. Internal notes are R2 only.

#### Release gates

R1: FR-01–08, 10, 13, 16 and applicable NFRs; no critical/high security defects. R2: remaining functional requirements and event/attachment/security tests. R3: deployment, monitoring, recovery and resilience evidence. UI must retain core actions across responsive layouts; no authorization by hidden controls alone.

### 13 / Architecture decision records


| ADR / status | Decision, alternatives and consequences |
| --- | --- |
| 001 Proposed | Modular core first vs immediate microservices. Faster learning feedback and atomic writes; requires disciplined module boundaries. Revisit on independent scaling or ownership need. |
| 002 Proposed | SPA public client + PKCE vs BFF. Simpler independent UI deployment; higher XSS/token exposure. Mitigate with CSP, memory storage and short TTL. |
| 003 Proposed | External OIDC IdP (Keycloak reference, Okta alternative) vs custom authorization server. Avoid credential/protocol maintenance; accept provider configuration, availability and portability costs. |
| 004 Proposed | PostgreSQL per owner vs shared service database. Preserves ownership; cross-domain reads need contracts/projections. Extract only with migration plan. |
| 005 Proposed | Outbox + Kafka vs direct publish or synchronous email. Durable events; eventual consistency and operational overhead. Introduce R2 only. |
| 006 Proposed | Kubernetes DNS vs Eureka. Fewer components in R3; local endpoints configured explicitly. Revisit for non-Kubernetes discovery. |
| 007 Proposed | No Redis by default vs cache-first. Avoid stale permissions and unnecessary infrastructure. Introduce only for measured caching need. |
| 008 Proposed | Angular Material + Signals vs custom UI/global store. Accessible baseline and smaller state surface; verify actual accessibility. |
| 009 Proposed | Local-first vs immediate GCP. Lower cost and simpler debugging; cloud parity verified in R3 after budget approval. |

ADR-002 and ADR-003 reflect owner-directed architecture choices; remaining ADRs are proposed. Record approval, date, owner and superseding decisions in the repository. Changes require rationale and updated traceability.

### 14 / Delivery sequence and open decisions


| Milestone | Developer assignment / exit evidence |
| --- | --- |
| Design baseline | Approve scope, ADRs and UI; next produce data model, API contracts, LLD and security design. |
| Foundation | Scaffold Angular and Spring Boot; configure local dependencies, migrations and test harness. |
| Core vertical slice | Create/list/detail ticket, state rules and audit; demonstrate persistence and tests. |
| Identity + UI | Configure IdP registration, hosted login, SPA PKCE, runtime JSON and JWT role/team checks; verify provisioning and negative authorization tests. |
| R1 gate | Demonstrate complete workflow and scoped dashboard; review code and acceptance evidence. |
| R2 | Implement enterprise features and durable events incrementally; justify any service extraction. |
| R3 | Containerize, automate CI/CD, deploy local Kubernetes; optional GCP; verify recovery and monitoring. |

#### Decisions requiring approval

Confirm exact dependency versions and OIDC library; provider edition and API audience support; invitation and last-admin rules; dashboard date semantics; SLA policy (4/8/24/72 elapsed hours, no pending pause, reset on reopen); audit retention; cloud budget. Verify Keycloak and Okta configuration and claims compatibility before claiming portability.

#### Design references

Internal: TF-BRD-001 v0.1; TF-UI-001 v0.3. External standards for subsequent verification: OAuth 2.0 Security BCP (RFC 9700), PKCE (RFC 7636), OpenID Connect Core 1.0, WCAG 2.2. No external version compatibility or cloud pricing verification performed.

Architecture approval: __________________   Date: __________
Next deliverable: TF-LLD-001 and supporting database/API specifications.

**15 / Runtime configuration and SPA controls**

Version 0.3 retains deployment-time public configuration. Build Angular once; promote the same image digest through DEV, QA, STAGE and PROD. Each environment supplies config.json before authentication or protected routes initialize. Local development uses an equivalent configuration.


| Property | Contract |
| --- | --- |
| environment / issuer | Environment label and trusted HTTPS OIDC issuer; discovery metadata must match. |
| clientId / redirectUri | Public client registration per environment; exact callback and logout redirect allowlists. |
| responseType / scope | code; openid and approved API scopes; PKCE S256 mandatory. |
| apiBaseUrl / requireHttps | Approved API origin/path; HTTPS mandatory outside loopback. |
| featureFlags | Presentation only; never grant permissions. No secrets in JSON. |

Startup: fetch config with no-store, validate required fields and trusted origins, initialize OIDC library, process callback, then enable protected navigation. Missing or invalid configuration blocks startup with a safe diagnostic. No cross-environment fallback. Config changes require controlled rollout and smoke tests; rollback image and config together.

Angular responsibilities: configuration loader, initializer, authentication service, callback, route/permission guards, scoped token interceptor and 401/403 handler. Guards are UX only. API validates signature, issuer, audience, expiry, scopes and current object permissions. Restrict CORS to exact origins; configure IdP token endpoint for SPA origin. Apply strict CSP and output encoding; PKCE does not prevent XSS. IdP owns login cookie security.

#### Additional decision records

ADR-010 — Runtime JSON instead of build-time environment files. Enables promotion without rebuild; requires schema validation and controlled configuration rollout.

ADR-011 — Immutable Angular image with mounted ConfigMap instead of per-environment images. Reduces artifact drift; config remains separately versioned.

ADR-012 — Memory-only access tokens and reauthorization by default. Provider-specific refresh support may be enabled only after security review; no persistent browser tokens. Reload may require redirect.

Acceptance: same image digest across environments; invalid config fails closed; wrong issuer/audience, expired JWT, invalid state or verifier rejected; no token sent to unapproved URL; logout clears local state; unauthorized role/object access denied; no secrets in browser assets. Verify callback and reload behavior in all environments. Phase 2 authentication responsibilities must be reconciled with this baseline before implementation.

### 16 / Identity provisioning and ownership

Provisioning baseline: administrator-approved access, not unrestricted just-in-time registration. IdP administrator invites or creates the identity and completes provider-hosted activation. TicketFlow administrator approves an application invitation with intended roles and teams. First authenticated access binds the approved invitation to the verified issuer and subject; use a one-time invitation and verified identity match, never email alone as a permanent identifier. Unapproved identities receive 403.

Directory stores a stable application user ID and unique (issuer, subject) pair. Profile email and display name are mutable attributes. Tickets and audit records reference the application ID. Provider migration requires explicit verified account linking and audit; never automatically merge identities by email.

Disable application access immediately in the directory; IdP disablement and session revocation are separate operational actions. Coordinate both on offboarding. Existing JWTs may remain cryptographically valid; current directory checks deny disabled application users. Retain ticket history. Prevent removal of the last active administrator.

MVP uses IdP console for credential lifecycle and TicketFlow admin screens for application roles and teams. Automated IdP provisioning or SCIM is a later optional integration requiring separate approval. No provider management credentials in Angular.

### 17 / Provider portability and security verification

Use OIDC discovery and standard public-client registration per environment. Configure exact callback/logout URIs, allowed origins, API audience and scopes. Backend trusted issuer and audience are independently configured, never taken from browser JSON. Accept one issuer per environment by default.

Keycloak: realm issuer, public client, standard flow, S256 enforced, audience mapper for TicketFlow API. Okta: use an authorization server capable of issuing tokens for the custom API; verify tenant licensing and policies. Do not use Okta organization authorization server tokens as TicketFlow API credentials.

Normalize verified issuer, subject, display name and email; map scope claims from the selected provider into canonical API permissions. Keycloak realm/client roles and Okta groups may be used only through explicit allowlisted mapping if approved; baseline business roles and teams remain in TicketFlow. Never grant administrator access from arbitrary claims.

Acceptance: both providers pass login/callback, wrong issuer/audience, expired token, missing scope, unapproved user, disabled user, team boundary and logout tests. Test key rotation, IdP outage, invalid config and provider migration. Portability is a design goal, not yet demonstrated.

### 18 / Identity ADRs and change impact

ADR-013 — Standards-based provider portability. Prefer OIDC discovery and normalized claims over provider SDK coupling. Consequence: registration, logout and token policy still require provider-specific configuration and integration tests.

ADR-014 — Separate authentication from business authorization. IdP owns identity and credentials; TicketFlow owns application roles, teams and resource permissions. Consequence: current directory lookup required; fail closed when unavailable.

ADR-015 — Approved provisioning instead of open JIT. Bind verified issuer/subject to an approved invitation; explicit migration linking. Consequence: onboarding coordination and audit required.

ADR-003 supersedes custom authorization server selection. Keycloak reference supports local Compose and Kubernetes; Okta alternative reduces operational burden but depends on tenant features and cost. No custom password, MFA or token issuance implementation.

Document impact: Phase 1 FR-01/03/09 and Phase 2 authentication/admin screens must be reconciled with hosted identity and application-only administration. Those documents are not modified in this revision. Future LLD, API, DB and security specifications must use this baseline.


---

## 3.4 Phase 4 — Low Level Software Design v0.1

Source: `TicketFlow_Low_Level_Software_Design_v0.1.docx`

**TicketFlow**

**Low-Level Software Design**

Enterprise Service Management Platform  |  Phase 4

TF-LLD-001  •  Version 0.1  •  03 December 2026

Status: Proposed design for developer approval. No implementation code.

#### Purpose

Translate the approved product direction into implementable component contracts, domain invariants, interaction sequences and verification gates. Release 1 is a modular Spring Boot application with Angular SPA and external OIDC; Release 2 introduces durable events and enterprise capabilities; Release 3 hardens deployment.

#### Document map


| Page | Design area |
| --- | --- |
| 2 | Baseline and boundaries |
| 3 | Backend package structure |
| 4 | Domain model and class relationships |
| 5 | Lifecycle and authorization |
| 6 | Application services and persistence |
| 7 | Authentication and provisioning |
| 8 | Angular feature structure |
| 9 | Responsive interaction and state |
| 10 | Ticket creation and assignment sequences |
| 11 | Transactions and concurrency |
| 12 | Validation and error contract |
| 13 | R2 enterprise extensions |
| 14 | Event processing and design patterns |
| 15 | Testing and acceptance |
| 16 | Traceability and implementation gates |

References: TF-BRD-001 v0.1; TF-UI-001 v0.3; TF-HLD-001 v0.3. HLD identity decisions supersede earlier custom identity assumptions.

### 01 / Baseline and boundaries

Java 21, Spring Boot MVC, Spring Data JPA, Bean Validation, Flyway and PostgreSQL; Angular standalone components, Material, Signals and RxJS. Keycloak reference IdP; Okta alternative. No BFF, custom authorization server, Redis or Kafka in R1.


| Module | Owns / exposes |
| --- | --- |
| Directory | Application user, external identity link, role, team, membership; active-user and eligibility queries. |
| Tickets | Ticket aggregate, comments, history, category reference; create, query, assign and transition use cases. |
| Audit | Append-only change records; restricted metadata queries; participates in owning transaction in R1. |
| Reporting | Scoped dashboard query facade; no independent R1 persistence. |
| Security | JWT authentication, issuer/audience/scope validation, principal mapping; delegates business permissions to directory and ticket policy. |
| R2 extensions | SLA policy, attachments, notifications, subtasks, internal notes, reporting projections; separate boundaries only when justified. |

#### Dependency rules

Feature packages expose explicit application interfaces. Controllers depend on application services, which orchestrate domain policies and repository ports. Persistence adapters implement ports; domain does not depend on controllers or Angular. Directory never depends on Tickets. Reporting reads through scoped query interfaces. Audit append must share the transaction in R1. No direct cross-module repository access.

#### Identity reconciliation

FR-01 and FR-09 remain outcomes, but activation, password recovery and MFA screens are IdP-hosted. TicketFlow administers application access only. Earlier UI mockups for credentials are superseded; retain sign-in entry, callback, access-denied and profile screens.

### 02 / Backend package structure


| Proposed package under com.ticketflow | Responsibility |
| --- | --- |
| bootstrap / configuration | Application startup, typed properties, MVC and persistence configuration. |
| security | JWT decoder configuration, principal resolver, scope policy, authentication error handlers. |
| directory.api / application | User/team controllers, DTOs, provisioning and membership use cases, public eligibility port. |
| directory.domain / infrastructure | User, IdentityLink, Team, Membership, Role; repository ports and JPA adapters. |
| ticket.api / application | TicketController, CommentController, command/query services, DTO mapping. |
| ticket.domain / infrastructure | Ticket aggregate, lifecycle policy, assignment policy, repository ports, JPA entities/adapters. |
| audit.api / application / infrastructure | Audit query controller, append port, immutable records and persistence. |
| reporting.api / application | DashboardController, scoped aggregation query service. |
| shared | Small stable primitives: clock, identifiers, pagination, error vocabulary; no business entities. |
| R2: notification / attachment / sla | Independent feature packages following the same internal layering. |

#### Class responsibility conventions

Controllers translate HTTP and validate request shape. Application services own transaction boundaries and actor context. Domain objects enforce invariants. Repositories handle persistence only. Mappers explicitly project DTOs; never serialize JPA entities. Query services enforce access in database predicates before pagination.

Use package-level architecture tests to prevent cycles and unauthorized dependencies. Prefer constructor injection and immutable command/response objects. Exact package and class names are proposed, not mandatory implementation syntax.

### 03 / Domain model and class relationships

Figure 1. Conceptual domain class diagram; relationships use identifiers across module boundaries. Comments and history may be loaded separately to avoid unbounded aggregate reads.


| Value / entity | Invariant |
| --- | --- |
| IdentityLink | Unique issuer + subject; immutable association unless audited migration. |
| Membership | Unique user/team pair; active user and active team required for assignment. |
| Ticket | Immutable reference; status and version mandatory; assigned agent must belong to assigned team. |
| Comment / History | Author and UTC time from server; public vs internal visibility; append-only history. |

TicketHistory is user-visible only after projection/redaction; AuditRecord is a separate restricted security record. Do not expose internal changes in requester history.

### 04 / Lifecycle and authorization


| From → To | Actor / guard |
| --- | --- |
| OPEN → ASSIGNED | Manager for target team or eligible agent self-claim; team required, agent optional for manager. |
| ASSIGNED → IN_PROGRESS | Assigned agent; agent must exist and remain eligible. |
| ASSIGNED → OPEN | Manager of current team; clear assignment. |
| IN_PROGRESS → PENDING / RESOLVED | Assigned agent or team manager; resolution summary required for RESOLVED. |
| PENDING → IN_PROGRESS | Assigned agent or team manager. |
| RESOLVED → CLOSED | Requester or team manager; manager closure reason required. |
| RESOLVED → IN_PROGRESS | Requester dispute or manager reopen; reason required. |
| CLOSED | Terminal; no business mutations. |

#### Authorization policy

Requester sees own tickets; agent and manager see authorized team tickets; admin has no implicit ticket access; auditor sees approved audit metadata only. Roles are additive but each operation must satisfy its resource scope. Self-claim requires eligibility for the queue; proposed unassigned OPEN intake is visible to designated intake managers only.

Assignment and reassignment require current and destination scope for cross-team transfers (proposed). Priority override requires manager scope and reason. Closed tickets reject comments and assignment. Internal notes require team operational role even if caller is also requester.

Resolve authorization using current directory state, not stale JWT role claims. For inaccessible ticket identifiers return consistent 404; for visible resource with prohibited action return 403.

### 05 / Application services and persistence

Figure 2. Application class collaboration. Command service additionally calls DirectoryEligibility and AuditAppend ports.


| Class / port | Contract |
| --- | --- |
| DirectoryService | Approve user, link identity, disable, assign role/team; audit every change. |
| CommentService | Append authorized comment; enforce visibility and ticket state. |
| DashboardQueryService | Count scoped tickets by status/priority with identical list filters. |
| AuditAppend / AuditQuery | Append actor/action/target/time/change; read metadata only within authorized scope. |

Persistence: separate logical schemas or tables by module, Flyway migrations, UTC timestamps, UUID internal identifiers and unique human-readable reference. Index scope/status/date and membership lookups; detailed ERD follows Phase 5.

### 06 / Authentication and provisioning

Figure 3. Login and application identity resolution. IdP performs credentials/MFA; API validates JWT signature, issuer, audience, expiry and scope using cached JWKS. ID token is not an API credential.

#### Provisioning and offboarding

Administrator approves application user and binds verified issuer/subject through a trusted provisioning process. Unknown identities receive no business access; never auto-link by email. Disable application user immediately for protected operations; revoke IdP sessions where supported. Retain historical actor identifiers. Bootstrap first admin through controlled seed/operations procedure, not public registration.

Provider mapping: one trusted issuer per environment; normalize subject, display name and approved API scope claims. Keycloak realm/client audience and Okta authorization server audience must be configured and tested separately.

### 07 / Angular feature structure


| Feature / folder | Components and services |
| --- | --- |
| core/config | RuntimeConfigService, startup initializer; load and validate config.json before auth or API initialization. |
| core/auth | OIDC adapter, AuthService, AuthState, CallbackPage, AuthGuard, PermissionGuard, token/error interceptors. |
| layout | AppShell, Header, Sidebar, MobileDrawer, Breadcrumbs; role-aware navigation. |
| shared/ui | StatusChip, PriorityChip, LoadingState, ErrorState, ConfirmDialog, Pagination, EmptyState. |
| features/dashboard | DashboardPage, KPI cards, priority chart, recent tickets, DashboardFacade. |
| features/tickets | TicketListPage, FilterPanel, TicketTable, TicketCard, TicketCreatePage, TicketForm, TicketDetailPage, AssignmentDialog, TransitionDialog, CommentPanel, HistoryPanel; TicketApi and TicketFacade. |
| features/admin | UsersPage, UserEditor, TeamsPage, MembershipEditor; DirectoryApi and AdminFacade. |
| features/audit / profile | AuditListPage, AuditFilter, ProfilePage, AccessDeniedPage; scoped APIs. |
| features/reports (R2) | SLA indicators, export jobs, attachment and subtask components. |

#### Dependency and state rules

Lazy-load feature routes; shared UI receives inputs and emits intent without calling APIs. Page/facade owns orchestration; API adapters own transport. Signals hold local UI state; RxJS handles cancellation and async requests. Use SignalStore only when multiple components need durable feature state. No global store for all forms.

Token interceptor attaches access tokens only to approved API origin/path. Access token in memory; transient PKCE verifier/state stored by OIDC library across redirect. Refresh rotation only if provider supports it; otherwise reauthenticate. Clear state on logout; IdP logout is provider-dependent.

### 08 / Responsive interaction and state


| Route / feature | Desktop / tablet / mobile behavior |
| --- | --- |
| /dashboard | Expanded sidebar / compact rail / drawer; KPI grid adapts to two columns or stacked cards. |
| /tickets and /team-queue | Table / compact table / cards; filter toolbar becomes drawer; preserve filter and page in URL. |
| /tickets/new | Multi-column / adaptive / single-column form; visible validation and submit progress. |
| /tickets/:id | Main detail plus side panel / adaptive panels / stacked sections; action dialog remains keyboard accessible. |
| /admin/users, /admin/teams | Table / compact table / cards; editor dialog or full-width mobile form. |
| /auth/callback, /profile | Callback progress/error; profile shows application identity and IdP account-management link. |

#### State and interaction contracts

List state: filter, sort, page, page size and request status. Cancel obsolete searches; reset page on filter change. Detail state: current ticket, version, allowed actions, history and comments. On 409, retain user input and offer reload/reapply; never silently overwrite. Create state: dirty form, pending submit, field errors and stable request key.

Breakpoints from UI v0.3: 320–767 mobile, 768–1023 tablet, 1024–1439 desktop, ≥1440 large desktop. No horizontal page scroll; tables may use intentional contained scrolling where necessary. Restore focus after dialogs; announce errors and loading; use text with status colors.

Runtime config: environment, issuer, clientId, exact redirect/logout URIs, code response type, scopes, API base URL, HTTPS policy and presentation flags. Validate before startup; no secrets. Same immutable Angular image with environment-specific ConfigMap.

### 09 / Ticket command sequences

Figure 4. Create ticket: validate category and priority, resolve active actor, generate immutable reference and OPEN state. Same key and same payload returns original outcome; different payload conflicts.

Figure 5. Assignment: membership and version must be checked in the same consistency boundary. Reassignment cannot silently overwrite a concurrent change.

### 10 / Transactions and concurrency


| Use case | Transaction boundary and failure behavior |
| --- | --- |
| Create ticket | One write transaction: ticket, initial history, audit, request key. Roll back all on failure. |
| Assign / transition | Load current version; validate actor, scope, state and membership; update ticket and append history/audit atomically. |
| Comment | Validate visibility and ticket state; append comment and audit; coordinate with ticket version/lock to prevent comment after closure. |
| Directory changes | Update user/role/team membership and audit together. Prevent invalid active assignments or require explicit reassignment before removal (proposed). |
| Read / dashboard | Read-only scoped query; deterministic sort with ID tie-breaker; counts and list use same predicates. |
| R2 event publication | Write outbox in same transaction as domain mutation; publish after commit; no broker call inside business transaction. |

#### Concurrency and isolation

Use optimistic versioning for ticket mutations. Return 409 for stale version; UI reloads current state. Use PostgreSQL read committed by default, with explicit row locking or conditional writes for membership/assignment races. Lock directory eligibility rows in a consistent order for changes and assignments; recheck eligibility before commit. Test concurrent disable, reassignment and closure.

No remote network call inside a long-running database transaction. After service extraction, directory eligibility is a bounded fail-closed call; cross-service consistency requires explicit reservation or compensation design before extraction. No distributed two-phase commit.

#### Idempotency

Proposed key scoped by actor and operation; persist payload fingerprint and result reference atomically; unique constraint handles concurrent retries. Retention proposed 24 hours; do not retry ambiguous writes without the same key.

### 11 / Validation and error contract


| Input / rule | Proposed validation |
| --- | --- |
| Title / description | Trim title; 5–150 characters; description 10–4000; plain text, output encoded. |
| Category / type / priority | Active category; INCIDENT or SERVICE_REQUEST; LOW/MEDIUM/HIGH/CRITICAL. |
| Assignment | Existing active team and eligible agent; agent optional only for queue assignment. |
| Transition / reason | Allowed state edge; expected version; resolution summary or reason required where specified; max 2000 characters. |
| Comment | Nonblank, max 2000; public in R1; internal in R2 only with permission. |
| List query | Allowlisted filters and sort; page ≥0; size 1–100; default 20; UTC date range valid. |
| Identity / admin | Trusted issuer and subject; unique mapping; role allowlist; active membership; prevent removing last admin (proposed). |


| HTTP status | Meaning / UI action |
| --- | --- |
| 400 | Malformed input or field validation; show inline errors. |
| 401 | Missing/invalid/expired access token; reauthenticate once, no retry loop. |
| 403 / 404 | Forbidden action / hidden or missing resource; show generic access or not-found state. |
| 409 | Stale version, invalid lifecycle, duplicate key mismatch; reload or correct action. |
| 429 / 503 | Rate limit or dependency unavailable; bounded retry for safe reads; respect Retry-After. |
| 500 | Unexpected failure; generic message and correlation ID; no stack trace. |

Use RFC 9457 Problem Details with type, title, status, detail, instance, stable error code, correlation ID and optional field errors. Security filter failures and controller exceptions use consistent shape. Log sanitized diagnostics; never log tokens, credentials or ticket bodies.

### 12 / R2 enterprise extensions


| Component | Design contract |
| --- | --- |
| SlaPolicy / SlaSnapshot | Snapshot policy version and deadline on ticket creation; proposed elapsed UTC hours: critical 4, high 8, medium 24, low 72. No pending pause; reset on reopen, pending approval. |
| SlaEvaluator | Derive breach from deadline and qualifying resolution; scheduled scan for alerts; idempotent breach event. |
| AttachmentService | Authorize upload; private object storage; metadata PENDING_SCAN → CLEAN/QUARANTINED; download only CLEAN and scoped; size/type limits TBD. |
| SubtaskService | Ticket-owned subtask with independent completion; no implicit ticket closure; enforce team scope. |
| InternalNoteService | Internal visibility; exclude from requester DTOs, exports, search and notifications. |
| NotificationWorker | Consume creation/assignment/resolution events; recipient resolution, template, delivery status, retry and dedup. |
| ReportingProjection | Scoped event-fed aggregates and export jobs; expose freshness; authorize export retrieval again. |
| Category / policy admin | Versioned policy changes apply to new tickets; preserve historical snapshot and audit. |

#### Extraction criteria

Extract notification worker first if independent delivery retries or scaling justify it. Reporting may become a separate read model. Ticket and directory remain together until cross-boundary consistency and ownership contracts are proven. Each extracted service owns its database; no cross-service SQL joins.

R2 MFA and password recovery are configured in the IdP, not implemented by TicketFlow. Verify enrollment, recovery and session behavior with the selected provider.

### 13 / Event processing and design patterns

Figure 6. R2 asynchronous flow. Relay marks published only after acknowledgement; crash can duplicate publication. Consumer records event ID and business result atomically; external email requires provider idempotency or reconciliation of ambiguous delivery.


| Pattern | Application / trade-off |
| --- | --- |
| Aggregate / policy | Ticket enforces lifecycle; explicit policy handles authorization and eligibility. |
| Repository / adapter | Persistence and OIDC integrations behind contracts; avoid unnecessary generic abstractions. |
| Facade / DTO mapper | Angular feature orchestration and explicit API projections. |
| Strategy | Provider claims mapping and notification channel selection; no custom OAuth protocol. |
| Transactional outbox / inbox | Durable publication and deduplication; eventual consistency and cleanup overhead. |
| Optimistic locking | Detect lost updates; conflicts surfaced to user. |

Event envelope: eventId, type, schemaVersion, aggregateId, aggregateVersion, occurredAt, correlationId, minimal payload. Partition by ticket ID; consumers handle duplicate and out-of-order versions; bounded retry and dead-letter handling with audited replay. No sensitive ticket body in events.

### 14 / Testing and acceptance


| ID / requirement | Acceptance evidence |
| --- | --- |
| LLD-01 / FR-01–03 | Keycloak login succeeds with PKCE; invalid issuer/audience/token denied; unknown or disabled app user denied; admin-only role/team mutation. |
| LLD-02 / FR-04–05 | Create valid ticket returns unique OPEN reference; invalid form rejected; requester cannot retrieve another user’s ticket. |
| LLD-03 / FR-06–07 | Eligible assignment succeeds; invalid membership/state rejected; concurrent updates produce one winner and 409; audit atomic. |
| LLD-04 / FR-08,13 | Scoped filters, deterministic pagination and dashboard counts reconcile against same fixture. |
| LLD-05 / FR-10,16 | Public comment visible to requester; audit metadata restricted; closed ticket rejects mutation; rollback leaves no partial history. |
| LLD-06 / UX-08 | 320, 390, 768, 1024, 1440, 1920 px layouts; keyboard/focus, zoom, no unintended overflow; WCAG 2.2 AA checks. |
| LLD-07 / NFR-01,03 | 50 concurrent users, 10k tickets; p95 reads ≤500 ms, writes ≤1 s excluding external latency; duplicate request and race tests. |
| LLD-08 / R2 | Internal note isolation, attachment quarantine, SLA deadline, duplicate event and notification tests; provider MFA/recovery. |
| LLD-09 / R3 | CI, migration, observability, backup restore RPO 24h/RTO 4h; 99.5% synthetic availability objective. |

#### Test architecture

JUnit domain policy tests; Spring integration tests with PostgreSQL Testcontainers; JWT negative cases and real Keycloak integration; Angular unit tests for facades/forms/guards; browser E2E for requester, agent, manager and admin journeys. Verify Okta separately before claiming compatibility. No critical/high security defects at release.

### 15 / Traceability and implementation gates


| Gate | Deliverable / exit condition |
| --- | --- |
| G0 — design | Approve LLD, reconcile FR-01/09 and UI identity screens; confirm intake and membership policies. |
| G1 — contracts | Phase 5 ERD and migrations design; Phase 6 REST API contract including version and error schema; security design before protected endpoints. |
| G2 — foundation | Module boundaries, runtime config, Keycloak local environment, test harness and clean database migration. |
| G3 — vertical slice | Create/list/detail with scoped auth, history and audit; prove concurrency and idempotency. |
| G4 — R1 | Assignment, transitions, public comments, admin and dashboard; responsive and negative authorization tests pass. |
| G5 — R2/R3 | Enterprise extensions, events and deployment only after R1 acceptance; extraction justified by evidence. |

#### Open decisions / proposed defaults

Confirm package namespace, field limits, intake routing, cross-team transfer policy, membership removal policy, idempotency retention and last-admin protection. Confirm OIDC library, provider claims and token refresh/logout behavior; proposed 15-minute access token lifetime. Confirm SLA rules before R2. Exact dependency versions and cloud costs remain undecided.

#### Traceability summary

FR-01–03 and 09: sections 1, 6–8, 14. FR-04–08 and 10: sections 3–5, 9–11, 14. FR-13 and 16: sections 5, 10, 14. FR-11–12 and 14–15, 17–18: sections 12–14. NFRs: sections 6–8, 10–14 and HLD operations baseline.

Approval: __________________________     Date: __________________

Next document: TF-DB-001 — Database Design and ER Diagrams. This LLD is a design proposal, not tested implementation.


---

## 3.5 Phase 5 — Database Design v0.1

Source: `TicketFlow_Database_Design_v0.1.docx`

**TicketFlow**

**Database Design & ER Diagrams**

TF-DB-001  |  Version 0.1  |  03 December 2026

Phase 5 • PostgreSQL persistence architecture • Draft for approval

#### Purpose

A build-ready design specification, not a migration script. Defines relational ownership, integrity, access paths, concurrency and evolution from the R1 modular monolith to R2 enterprise extensions and R3 deployment. No executable SQL or implementation code.

#### Baseline and scope


| Reference | Design alignment |
| --- | --- |
| TF-BRD-001 v0.1 | FR-01–18; NFRs; R1/R2/R3 scope |
| TF-UI-001 v0.3 | Scoped list, dashboard, detail, admin and responsive screens |
| TF-HLD-001 v0.3 | External OIDC IdP; stateless APIs; module ownership |
| TF-LLD-001 v0.1 | UUIDs, optimistic locking, atomic audit and request keys |

#### Reading map

2–4: logical and physical ER models; 5–9: R1 data dictionary; 10–12: integrity, transactions and access paths; 13–15: R2 extensions and messaging; 16–17: migrations, operations and acceptance.

Notation: PK primary key; FK foreign key; UQ unique; NN not null; NULL optional. Unless explicitly marked NULL, all columns are required. UUIDs generated by application; timestamps are timestamptz in UTC; all identifiers use snake_case.

### 2  |  Logical ER model

Figure 1. R1 conceptual relationships. A ticket may also reference an optional agent; comments and history reference actors. Audit targets are polymorphic identifiers, not foreign keys.

### 3  |  Physical ERD: directory

Figure 2. Directory schema. A membership is unique for each team/user pair; inactive rows are retained. Role grants are additive; team scope is checked independently.

#### Identity boundary

Keycloak owns its separate database; Okta owns managed storage. No TicketFlow foreign key, query or migration touches IdP storage. The verified issuer and subject pair identifies an external identity, never email alone.

### 4  |  Physical ERD: ticket and audit

Figure 3. Physical R1 model, key columns only. Comment/history authors and request-key actor also reference app_user. Ticket history captures each aggregate version, including comment activity.

### 5  |  Directory data dictionary

#### directory.app_user

Application profile; no password or token storage.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| id | uuid | PK |
| email | varchar(320) | Contact/display; not identity key |
| display_name | varchar(150) | Nonblank |
| status | varchar(16) | INVITED, ACTIVE, DISABLED |
| version | bigint | NN; starts 0; nonnegative |
| created_at, updated_at | timestamptz | Server clock |

#### directory.identity_link

Approved binding to an external account.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| id | uuid | PK |
| user_id | uuid | FK app_user; restrict delete |
| issuer | text | Exact trusted OIDC issuer |
| subject | text | Opaque case-sensitive subject |
| linked_at | timestamptz | Server clock |
| linked_by | uuid | FK app_user; NULL for bootstrap |

UQ (issuer, subject); proposed UQ (user_id, issuer) to prevent multiple identities from one issuer. Link changes require explicit audited migration.

#### directory.role / directory.user_role

Seed role catalog: REQUESTER, AGENT, MANAGER, ADMIN, AUDITOR.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| role.code | varchar(24) | PK; allowlisted |
| role.label | varchar(80) | Display label |
| user_role.user_id | uuid | PK part; FK app_user |
| user_role.role_code | varchar(24) | PK part; FK role |
| user_role.granted_at | timestamptz | Server clock |
| user_role.granted_by | uuid | FK app_user; NULL bootstrap |

### 6  |  Teams and categories

#### directory.team

Team names unique under normalized case-insensitive comparison.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| id | uuid | PK |
| name | varchar(100) | Nonblank; UQ normalized name |
| active | boolean | Default true |
| version | bigint | Starts 0; nonnegative |
| created_at, updated_at | timestamptz | Server clock |

#### directory.team_membership

Current eligibility with retained inactive rows.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| team_id | uuid | PK part; FK team |
| user_id | uuid | PK part; FK app_user |
| active | boolean | Default true |
| joined_at | timestamptz | Initial grant time |
| updated_at | timestamptz | Latest membership change |

#### ticket.category

R1 seeded catalog; R2 administrator-managed.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| id | uuid | PK |
| code | varchar(40) | UQ; stable machine key |
| label | varchar(100) | Nonblank |
| active | boolean | Default true |
| version | bigint | Starts 0 |
| created_at, updated_at | timestamptz | Server clock |

Inactive category remains visible on historical tickets; reject new intake using inactive categories. Directory role and membership changes are audited.

### 7  |  Ticket aggregate

#### ticket.ticket

Authoritative record for intake, assignment and lifecycle.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| id | uuid | PK |
| reference | varchar(32) | UQ; immutable TF-number |
| requester_id | uuid | FK directory.app_user |
| category_id | uuid | FK category |
| type | varchar(24) | INCIDENT or SERVICE_REQUEST |
| title | varchar(150) | Trimmed; 5–150 chars |
| description | text | 10–4000 chars; plain text |
| priority | varchar(12) | LOW, MEDIUM, HIGH, CRITICAL |
| status | varchar(16) | OPEN, ASSIGNED, IN_PROGRESS, PENDING, RESOLVED, CLOSED |
| team_id | uuid | FK directory.team; NULL |
| agent_id | uuid | FK directory.app_user; NULL |
| resolution_summary | text | NULL; max 2000; required resolved/closed |
| created_at, updated_at | timestamptz | Server clock |
| resolved_at, closed_at | timestamptz | NULL until corresponding state |
| version | bigint | Starts 0; increment per mutation |

Reference generated from a database sequence; gaps acceptable after rollback. Never use reference as authorization. Composite FK (team_id, agent_id) to membership when both present; agent requires team. Active eligibility is a transactional business rule, not implied by the FK. OPEN clears assignment; ASSIGNED requires team; later states require team and agent. Reopen clears current resolution fields; history preserves prior resolution.

### 8  |  Comments and lifecycle history

#### ticket.comment

Append-only comment; internal visibility enabled only in R2.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| id | uuid | PK |
| ticket_id | uuid | FK ticket |
| author_id | uuid | FK directory.app_user |
| body | text | Nonblank; max 2000 |
| visibility | varchar(12) | PUBLIC; INTERNAL in R2 |
| created_at | timestamptz | Server clock |

#### ticket.ticket_history

One row per aggregate version, including creation and comments.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| id | uuid | PK |
| ticket_id | uuid | FK ticket |
| actor_id | uuid | FK directory.app_user |
| ticket_version | bigint | UQ with ticket_id; nonnegative |
| action | varchar(40) | CREATE, ASSIGN, TRANSITION, COMMENT, PRIORITY_CHANGE |
| from_status, to_status | varchar(16) | NULL where not applicable |
| reason | text | NULL; max 2000 |
| change_summary | jsonb | Allowlisted changed fields; no comment body |
| occurred_at | timestamptz | Server clock |

Requester history projection excludes internal note activity and sensitive assignment details where policy requires. Version gaps in requester-visible history are expected. Internal notes must not leak through search, export, dashboard or notifications.

### 9  |  Audit and idempotency

#### audit.audit_record

Append-only business audit; restricted metadata access.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| id | uuid | PK |
| actor_id | uuid | FK app_user; NULL for system |
| actor_kind | varchar(12) | USER or SYSTEM |
| action | varchar(60) | Allowlisted operation |
| target_type | varchar(40) | Ticket, user, team, etc. |
| target_id | uuid | Polymorphic; no FK |
| team_id | uuid | NULL; scope at event time |
| occurred_at | timestamptz | Server clock |
| correlation_id | varchar(100) | Request correlation |
| change_summary | jsonb | Redacted allowlisted metadata |

#### ticket.request_key

Create-ticket idempotency; proposed 24-hour retention.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| actor_id | uuid | PK part; FK app_user |
| operation | varchar(40) | PK part |
| key | varchar(128) | PK part; client-generated opaque key |
| request_hash | char(64) | SHA-256 canonical request digest |
| ticket_id | uuid | FK ticket; committed result |
| created_at, expires_at | timestamptz | Expiry after creation |

Same actor/operation/key and hash returns original ticket reference; mismatched hash returns 409. Reauthorize replay. Store no raw request or access token. Audit retention proposed 90 days; privileged retention job only.

### 10  |  Integrity and normalization


| Rule | Enforcement |
| --- | --- |
| Identity uniqueness | Unique issuer + subject; verified issuer/audience before lookup; no email auto-link. |
| Role / team | Composite membership PK; allowlisted roles; prevent removal of last active admin. |
| Ticket lifecycle | Status/type/priority checks; state-dependent nullability; allowed transitions enforced by domain service. |
| Assignment | Composite membership FK; active team/user, role and membership verified under lock. |
| History | Unique ticket/version; append in same transaction as ticket mutation. |
| Deletion | Restrict FK deletes; deactivate users, teams and categories; closed tickets retained. |
| Text / time | Length checks for bounded fields; nonblank text; updated time not before created time. |
| Audit | Application audit role insert/read only; no update/delete; separate maintenance identity. |

#### Normalization

R1 tables follow third normal form: user details, team names, categories and roles are stored once; many-to-many relationships use junction tables. Ticket status and priority are bounded codes rather than mutable lookup tables. Audit JSON is intentional historical denormalization, not authoritative business state.

#### Identity onboarding

Administrator approves an application profile and verified external subject binding. An authenticated but unlinked or disabled user receives no business access. Initial administrator is established by controlled bootstrap. Keycloak and Okta claim adapters normalize identity; provider changes require verified relinking, never matching email automatically.

### 11  |  Transactions and concurrency


| Use case | Atomic work and lock policy |
| --- | --- |
| Create | Reserve request key through unique constraint; create ticket, version 0 history, audit and key result in one transaction. Concurrent duplicate waits/retries after rollback; never commits partial reservation. |
| Assign / transition | Lock directory eligibility rows in stable order, load ticket, compare expected version, validate state, update version, append history and audit. |
| Comment | Check ticket state and expected version; update aggregate version and append comment/history/audit together; closure race cannot both succeed with same version. |
| Disable / remove membership | Lock same directory rows; reject while active assignments would become invalid; require reassignment first. Serialize last-admin changes via common guard lock. |
| Read / dashboard | Read-only scoped queries; consistent predicates; repeatable-read transaction only if same-response snapshot required. |
| R2 event | Insert outbox row in same transaction; publish after commit; no remote call inside transaction. |

#### Concurrency contract

Default PostgreSQL READ COMMITTED. Optimistic version check on every ticket mutation; stale writes return HTTP 409. Directory eligibility checks and removal share a lock protocol; acquire user/team/membership locks in deterministic order before ticket locks. Recheck eligibility after acquiring locks. Retry deadlocks only for bounded idempotent operations.

Rollback on business or persistence failure; map unique conflicts and version conflicts to standardized Problem Details without exposing SQL.

### 12  |  Index and query design


| Table | Proposed access path / purpose |
| --- | --- |
| ticket | Unique reference; requester_id + updated_at + id (my tickets); team_id + status + updated_at + id (queue); agent_id + status + updated_at + id (assigned work). |
| ticket | category_id; status + priority + created_at + id (dashboard candidate); assess actual plans before adding. |
| comment | ticket_id + created_at + id (ordered thread); author_id (FK maintenance). |
| ticket_history | Unique ticket_id + ticket_version; actor_id (FK maintenance). |
| identity_link | Unique issuer + subject; unique user_id + issuer. |
| team_membership | PK team_id + user_id; user_id + active + team_id (user scope). |
| user_role | PK user_id + role_code; role_code + user_id (role lookup). |
| audit_record | target_type + target_id + occurred_at; team_id + occurred_at + id; actor_id; occurred_at for retention. |
| request_key | Composite PK; expires_at for cleanup; ticket_id for FK. |

#### Query contract

Scope predicates must be applied before filtering, aggregation or pagination. Default page size 20, max 100; stable sort by updated_at and id. Search reference exactly or title/description using bounded case-insensitive matching in R1; consider PostgreSQL full-text or trigram indexes only after measurement. Never search internal content for requester.

Measure with realistic 10k-ticket synthetic fixture and 50 concurrent users. Target p95 reads ≤500 ms and writes ≤1 s excluding external latency. Review execution plans, lock waits and index write amplification.

### 13  |  R2 enterprise ER model

Figure 4. Future extension model. Outbox, inbox and notification event references are logical, not cross-service FKs. Internal notes reuse comment visibility.

### 14  |  R2 ticket extensions

#### ticket.sla_policy / sla_snapshot

Immutable policy versions and one snapshot per resolution cycle.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| policy.id | uuid | PK |
| policy.priority | varchar(12) | UQ with policy_version |
| policy.policy_version | integer | Positive |
| policy.duration_hours | integer | Positive; proposed 4/8/24/72 |
| policy.effective_at | timestamptz | Activation time |
| snapshot.id | uuid | PK |
| snapshot.ticket_id, policy_id | uuid | FK ticket, sla_policy |
| snapshot.cycle | integer | UQ with ticket_id |
| snapshot.started_at, deadline_at | timestamptz | Deadline after start |
| snapshot.resolved_at | timestamptz | NULL until resolution |

#### ticket.attachment

Private object storage; metadata only in PostgreSQL.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| id, ticket_id, uploader_id | uuid | PK id; FK ticket, app_user |
| object_key | text | UQ; opaque private storage key |
| filename, media_type | text | Display name; validated type |
| size_bytes | bigint | Positive; limit TBD |
| scan_status | varchar(16) | PENDING_SCAN, CLEAN, QUARANTINED |
| created_at | timestamptz | Server clock |

#### ticket.subtask

Independent completion; does not close parent.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| id, ticket_id | uuid | PK id; FK ticket |
| title | varchar(150) | Nonblank |
| completed | boolean | Default false |
| version | bigint | Optimistic locking |
| created_at, updated_at | timestamptz | Server clock |

SLA: elapsed UTC; pending does not pause; reopen starts new cycle using original policy version (proposed). Policy edits affect new tickets only.

### 15  |  R2 messaging persistence

#### ticket.outbox_event

Durable event publication; at-least-once delivery.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| event_id | uuid | PK |
| aggregate_id | uuid | Logical ticket ID |
| aggregate_version | bigint | Nonnegative |
| event_type | varchar(80) | Versioned contract name |
| schema_version | integer | Positive |
| payload | jsonb | Minimal approved event data |
| occurred_at, available_at | timestamptz | Creation and retry eligibility |
| status | varchar(16) | PENDING, CLAIMED, PUBLISHED, FAILED |
| attempts | integer | Nonnegative |
| lease_until, published_at | timestamptz | NULL until applicable |
| claim_token | uuid | NULL unless claimed |

#### consumer.consumer_inbox / notification.delivery

Consumer-local deduplication and delivery tracking.


| Column | PostgreSQL type | Rules / meaning |
| --- | --- | --- |
| inbox.consumer, event_id | varchar(80), uuid | Composite PK |
| inbox.processed_at | timestamptz | Commit with local effect |
| delivery.id | uuid | PK |
| delivery.event_id, recipient_id | uuid | Logical IDs |
| delivery.channel, template | varchar(40) | UQ with event and recipient |
| delivery.status | varchar(16) | PENDING, SENT, FAILED |
| delivery.attempts | integer | Nonnegative |
| delivery.next_attempt_at | timestamptz | NULL when terminal |

Index outbox status/available_at and lease expiry; claim bounded batches with row locks, publish using ticket ID as Kafka key, mark published after broker acknowledgment. Crash after publish can duplicate; inbox deduplicates local effects. Preserve per-ticket ordering or handle version gaps. External email delivery requires provider idempotency or reconciliation; not exactly-once.

### 16  |  Ownership, migrations and operations


| Stage | Migration / ownership plan |
| --- | --- |
| V001 | Create directory schema, user, identity, role, team and membership; seed roles. |
| V002 | Create ticket schema, categories, sequence, ticket, comments and history. |
| V003 | Create audit and request-key tables; add indexes and grants. |
| V004+ | Add compatible constraints/indexes as needed; synthetic fixtures outside production migrations. |
| R2 | Add SLA, attachments, subtasks, outbox and consumer-owned tables in incremental versions. |
| Extraction | Move one module at a time; replace cross-schema FKs with validated IDs and event/API contracts; backfill, reconcile, cut over and retire old writes. |

#### Flyway and deployment

One migration owner per database; versioned migrations immutable after application; checksum validation in CI; no automatic schema generation in production. Test empty install and upgrade from prior release. Use expand/backfill/contract for breaking changes; application rollback only while schema remains compatible. Run migration as controlled deployment job with separate credentials.

#### Security and operations

R1 one PostgreSQL database with directory, ticket and audit schemas; reporting reads scoped projections without owning tables. R2/R3 extracted services own databases and credentials; no cross-service SQL joins. Keycloak database and backups remain independent. TLS, least privilege, encrypted backups, secret rotation and no credentials in frontend JSON. Monitor pool saturation, slow queries, deadlocks, vacuum and disk. Restore drill targets RPO 24h/RTO 4h; verify audit and outbox consistency.

### 17  |  Acceptance and decision register


| ID / trace | Acceptance evidence |
| --- | --- |
| DB-01 / FR-01–03 | Unique issuer/subject; unlinked and disabled denied; role/membership integrity; no password/token columns. |
| DB-02 / FR-04–07 | Unique immutable reference; invalid enum, FK and assignment rejected; valid transitions preserve history. |
| DB-03 / FR-08,13 | Scoped list and dashboard counts reconcile; stable pagination; measured plans and p95 targets. |
| DB-04 / FR-10,16 | Public comment and audit atomic; closed ticket rejects writes; rollback leaves no orphan records. |
| DB-05 / NFR-03 | Two concurrent writes: one wins, one 409; disable/assign race cannot leave invalid assignment; duplicate create returns same ID. |
| DB-06 / FR-09,11–18 | R2 policy version preserved; attachment quarantine; internal note isolation; event replay dedup and notification retry. |
| DB-07 / NFR-08 | Flyway clean install and upgrade; checksum validation; compatible rollback; least-privilege tests. |
| DB-08 / R3 | Backup restore meets RPO/RTO; extraction reconciliation proves ownership and no data loss. |

#### Proposed decisions requiring approval

UUID identifiers; sequence-backed ticket references with gaps; 24-hour request-key retention; 90-day audit retention; one identity per issuer per application user; active-assignment removal blocked; original SLA policy on reopen; no hard deletes in R1. Attachment limits, exact indexes, provider claims and retention rules require validation.

#### Next deliverable

TF-API-001: REST API contracts, DTOs, version preconditions, pagination, idempotency, Problem Details and authorization matrix. This design does not contain executable SQL and has not been applied to a live database. Earlier identity-related BRD/UI specifications still require reconciliation with HLD v0.3.


---

## 3.6 Phase 6 — REST API Specification v0.1

Source: `TicketFlow_REST_API_Specification_v0.1.docx`

**TicketFlow**

**REST API Specification**

Phase 6  •  TF-API-001  •  Version 0.1  •  03 December 2026

Contract-first design | Draft for architecture approval

#### Purpose

Define the browser-to-resource-server contract for independent Angular and Spring Boot development. This document specifies behavior and illustrative wire payloads, not implementation code. R1 is a modular monolith; R2 endpoints are reserved design contracts, not deployed capabilities.

#### Baseline references


| Reference | Alignment |
| --- | --- |
| TF-BRD-001 v0.1 | FR-01–18, NFRs and lifecycle |
| TF-UI-001 v0.3 | Responsive screens, scoped lists and dashboard |
| TF-HLD-001 v0.3 | External OIDC IdP, SPA PKCE, runtime configuration |
| TF-LLD-001 v0.1 | Feature modules, transactions, error semantics |
| TF-DB-001 v0.1 | UUIDs, version, idempotency and ownership |

#### Reading guide

2 Conventions and security • 3–5 R1 endpoint catalog • 6–9 DTOs and examples • 10 Queries and dashboard • 11 Authorization • 12 Errors • 13 Concurrency and retries • 14–15 Sequence diagrams • 16 R2 contracts • 17 Acceptance and decisions.

Precedence: HLD v0.3 supersedes custom identity screens; API title limit reconciled to 120 characters (UI), within DB capacity of 150. Earlier documents remain unchanged.

### 02 / REST conventions and security


| Topic | Contract |
| --- | --- |
| Base path | /api/v1; HTTPS outside local development. JSON UTF-8; application/problem+json for errors. |
| Identifiers | UUID path IDs; immutable TF-number for display/search. UTC RFC 3339 timestamps; enums uppercase. |
| Methods | GET safe; POST create or domain command; PUT replaces named admin collection. No hard DELETE in R1. |
| Success | 200 read/update; 201 creation with Location; 204 only where explicitly stated. Cache-Control: no-store for protected responses. |
| Headers | Authorization: Bearer access token; X-Correlation-ID optional, server validates or generates and echoes; Idempotency-Key for ticket creation. |
| Versioning | Major version in URL. Add optional fields compatibly; never repurpose enum semantics. Breaking changes require v2 and migration window. |
| Validation | Reject unknown write fields and invalid enum/UUID/date; trim plain text; reject unsupported content type (415). |
| Limits | Proposed JSON body max 64 KiB; bounded page size and search. 429 with Retry-After when throttled. |

#### Authentication boundary

Angular loads public config.json, discovers Keycloak or Okta OIDC endpoints and uses authorization code + PKCE S256. No client secret, BFF, password API or server-side browser session. API validates signature, issuer, audience, expiry and required scope; maps verified issuer + subject to active application user. ID tokens are not API credentials.

Proposed scopes: ticketflow.read and ticketflow.write; write does not imply read. Provisioning claim requires write scope but is the sole exception to active-user lookup. CORS exact origins and approved headers; expose Location and X-Correlation-ID. Token interceptor only targets configured API origin/path.

### 03 / R1 endpoint catalog — tickets

All paths below are relative to /api/v1. R = read scope; W = write scope. Authorization also requires current application roles and resource scope.


| Method / path | Request → response | Access / FR |
| --- | --- | --- |
| GET /tickets | TicketQuery → Page<TicketSummary> 200 | R; scoped / FR-05,08 |
| POST /tickets | CreateTicket + key → TicketDetail 201 | W; requester / FR-04 |
| GET /tickets/{id} | → TicketDetail 200 | R; scoped / FR-05 |
| POST /tickets/{id}/assignment | Assignment → TicketDetail 200 | W; manager or self-claim / FR-06 |
| POST /tickets/{id}/transitions | Transition → TicketDetail 200 | W; allowed actor / FR-07 |
| POST /tickets/{id}/priority | PriorityChange → TicketDetail 200 | W; manager / FR-07 |
| GET /tickets/{id}/comments | PageQuery → Page<Comment> 200 | R; scoped / FR-10 |
| POST /tickets/{id}/comments | CreateComment → CommentResult 201 | W; scoped / FR-10 |
| GET /tickets/{id}/history | PageQuery → Page<HistoryEntry> 200 | R; scoped / FR-05,16 |
| GET /categories | → Category[] 200 | R; active user / FR-04 |
| GET /dashboard | DashboardQuery → Dashboard 200 | R; scoped / FR-13 |

#### Command semantics

Assignment, transition and priority are explicit commands, not arbitrary entity patches. Each ticket mutation requires expectedVersion; create starts at version 0. Comment creation returns new ticket version. Closed tickets reject all mutations. No generic status PATCH or ticket deletion.

Ticket detail returns allowedActions as UI hints only; every command independently rechecks current authorization, eligibility and state. Missing or hidden ticket returns 404 consistently.

### 04 / R1 endpoint catalog — directory


| Method / path | Request → response | Access |
| --- | --- | --- |
| GET /me | → Profile 200 | R; active user |
| POST /me/activation | Activation → Profile 200 | W; verified approved invite |
| GET /admin/users | UserQuery → Page<User> 200 | R; admin |
| POST /admin/users | InviteUser → User 201 | W; admin |
| GET /admin/users/{id} | → User 200 | R; admin |
| PUT /admin/users/{id}/profile | UserProfileUpdate → User 200 | W; admin |
| PUT /admin/users/{id}/roles | RoleUpdate → User 200 | W; admin |
| PUT /admin/users/{id}/status | UserStatusUpdate → User 200 | W; admin |
| GET /admin/teams | TeamQuery → Page<Team> 200 | R; admin |
| POST /admin/teams | CreateTeam → Team 201 | W; admin |
| PUT /admin/teams/{id} | TeamUpdate → Team 200 | W; admin |
| GET /admin/teams/{id}/members | PageQuery → Page<Member> 200 | R; admin |
| PUT /admin/teams/{id}/members | MembershipUpdate → Team 200 | W; admin |
| GET /assignment-options | ticketId, teamId → Options 200 | R; eligible agent/manager |
| GET /audit | AuditQuery → Page<AuditEntry> 200 | R; authorized auditor |

FR-01–03,06,16. Admin is not a ticket reader by default. IdP console owns credential creation, MFA, password recovery and session revocation. Invitation creates an INVITED application profile; approved identity binding is verified by operations, never by email alone. Activation is permitted only for a pre-bound verified issuer/subject; this is the proposed trusted binding variant of HLD onboarding. No public registration.

### 05 / Directory DTOs and onboarding


| DTO | Fields and constraints |
| --- | --- |
| Profile | id UUID, displayName, email, roles[], teams[{id,name}], status; no issuer tokens or secrets. |
| InviteUser | displayName 1–150, email ≤320, roles[] allowlist, teamIds[] UUID; server status INVITED. |
| Activation | No body; verified issuer/subject must already be bound to approved INVITED profile. Repeated activation returns same active profile. |
| User | Profile fields plus version integer, createdAt, updatedAt. Admin only. |
| UserProfileUpdate | expectedVersion, displayName, email; email is contact data only. |
| RoleUpdate | expectedVersion, roles[] complete replacement; prevent last active admin removal. |
| UserStatusUpdate | expectedVersion, status ACTIVE or DISABLED, reason 1–2000; activation requires verified binding. |
| CreateTeam / TeamUpdate | name 1–100; update adds active boolean, expectedVersion. |
| Team | id, name, active, version, createdAt, updatedAt. |
| MembershipUpdate | expectedVersion, userIds[] complete active membership set; retain inactive history; max 500 proposed. |
| Member | userId, displayName, active. |
| Options | teams[{id,name}], agents[{id,displayName}]; only eligible options for current ticket and destination. |

Role codes: REQUESTER, AGENT, MANAGER, ADMIN, AUDITOR (proposed wire names). Role and membership updates are atomic and versioned. Team deactivation or user removal blocked while active assignments would become invalid. Binding/relinking is a privileged audited operational procedure; never expose provider management credentials in Angular. No invite secret table is assumed; automated one-time invitations would require a DB amendment.

### 06 / Ticket DTOs


| DTO / field | Type and rule |
| --- | --- |
| CreateTicket.type | INCIDENT or SERVICE_REQUEST; required |
| title / description | Required trimmed plain text; 5–120 / 10–4000 chars |
| categoryId | Required UUID; active category |
| priority | Required LOW, MEDIUM, HIGH, CRITICAL; UI defaults MEDIUM |
| TicketSummary | id, reference, type, title, status, priority, category, requester, team, agent, createdAt, updatedAt, version |
| TicketDetail | Summary plus description, resolutionSummary (nullable), allowedActions[]; no embedded unbounded history |
| Category | id UUID, code, label; active boolean |
| UserRef / TeamRef | id, displayName / name; null for unassigned team/agent |
| Assignment | expectedVersion, teamId nullable, agentId nullable; reason optional ≤2000; agent requires team |
| Transition | expectedVersion, targetStatus, reason optional ≤2000, resolutionSummary optional ≤2000; conditional required fields |
| PriorityChange | expectedVersion, priority, reason required 1–2000 |
| CreateComment | expectedVersion, body 1–2000 trimmed, visibility PUBLIC (INTERNAL R2) |
| Comment | id, ticketId, author UserRef, body, visibility, createdAt |
| CommentResult | comment, ticketVersion integer |
| HistoryEntry | id, ticketVersion, action, actor, occurredAt, fromStatus, toStatus, reason, changeSummary; allowlisted projection |

All expectedVersion values are nonnegative integers. Server owns reference, actor, timestamps, status on creation and version. Reject client-supplied ownership or status on create. Requester projections redact internal notes and sensitive history fields; version gaps are expected.

### 07 / Create and read — examples

POST /api/v1/tickets  |  Idempotency-Key: 8b23-create-001

```json
{
  "type": "INCIDENT",
  "title": "VPN access unavailable",
  "description": "Unable to connect to the corporate VPN.",
  "categoryId": "10000000-0000-4000-8000-000000000001",
  "priority": "HIGH"
}
```

201 Created  |  Location: /api/v1/tickets/20000000-0000-4000-8000-000000000001

```json
{
  "id": "20000000-0000-4000-8000-000000000001",
  "reference": "TF-1001",
  "type": "INCIDENT",
  "title": "VPN access unavailable",
  "description": "Unable to connect to the corporate VPN.",
  "status": "OPEN",
  "priority": "HIGH",
  "category": {
    "id": "10000000-0000-4000-8000-000000000001",
    "code": "ACCESS",
    "label": "Access",
    "active": true
  },
  "requester": {
    "id": "30000000-0000-4000-8000-000000000001",
    "displayName": "Sample Requester"
  },
  "team": null,
  "agent": null,
  "createdAt": "2026-12-03T20:00:00Z",
  "updatedAt": "2026-12-03T20:00:00Z",
  "version": 0,
  "resolutionSummary": null,
  "allowedActions": [
    "COMMENT"
  ]
}
```

GET /tickets/{id} returns the same detail shape with current version and caller-specific actions. Replay of successful creation returns 200 with current authorized detail and original Location; no duplicate record.

### 08 / Assignment and lifecycle commands

POST /tickets/{id}/assignment — manager assigns team and agent. Response 200 TicketDetail, status ASSIGNED, version 1.

```json
{
  "expectedVersion": 0,
  "teamId": "40000000-0000-4000-8000-000000000001",
  "agentId": "30000000-0000-4000-8000-000000000002",
  "reason": "Route to access support"
}
```

POST /tickets/{id}/transitions — assigned agent starts work. Response 200 TicketDetail, status IN_PROGRESS, version 2.

```json
{
  "expectedVersion": 1,
  "targetStatus": "IN_PROGRESS"
}
```


| Transition | Actor / condition |
| --- | --- |
| OPEN → ASSIGNED | Intake or team manager; eligible agent self-claims team queue. |
| ASSIGNED → OPEN | Manager unassigns agent; may retain team queue. |
| ASSIGNED → IN_PROGRESS | Assigned agent; manager if explicitly authorized in policy. |
| IN_PROGRESS → PENDING / RESOLVED | Assigned agent or team manager; resolutionSummary required for RESOLVED. |
| PENDING → IN_PROGRESS | Assigned agent or team manager. |
| RESOLVED → CLOSED | Requester or manager; manager reason required. |
| RESOLVED → IN_PROGRESS | Requester dispute or manager reopen; reason required. |

Assignment can set a team without agent while OPEN; setting an eligible agent moves OPEN to ASSIGNED. Reassignment in ASSIGNED/IN_PROGRESS/PENDING retains status and requires eligible replacement; no removal of agent from active work. Cross-team transfers require current and destination manager scope. RESOLVED and CLOSED reject assignment. Priority override requires manager reason; CLOSED rejects override. Invalid state or eligibility conflict: 409.

### 09 / Comments, history and audit

POST /tickets/{id}/comments — requester adds a public comment to version 2.

```json
{
  "expectedVersion": 2,
  "body": "The issue is still occurring.",
  "visibility": "PUBLIC"
}
```

201 Created; Location: /api/v1/tickets/{id}/comments/{commentId} is not advertised because no individual GET is defined; use collection retrieval. Response:

```json
{
  "comment": {
    "id": "50000000-0000-4000-8000-000000000001",
    "ticketId": "20000000-0000-4000-8000-000000000001",
    "author": {
      "id": "30000000-0000-4000-8000-000000000001",
      "displayName": "Sample Requester"
    },
    "body": "The issue is still occurring.",
    "visibility": "PUBLIC",
    "createdAt": "2026-12-03T20:15:00Z"
  },
  "ticketVersion": 3
}
```

#### AuditEntry and AuditQuery

AuditEntry: id, actorKind USER/SYSTEM, actorId nullable, action, targetType, targetId, occurredAt, correlationId, teamId nullable, changeSummary (allowlisted metadata). No credentials, token, raw request, comment body or internal note text. AuditQuery: actorId, action, targetType, targetId, teamId, from, to, page, size. Auditor scope must be explicitly granted; admin does not inherit audit read.

History and comments sort oldest first by timestamp then ID; audit newest first. All are paged. No edit/delete endpoints. Ticket version increments on comment; history and audit append atomically.

### 10 / Query, pagination and dashboard


| Parameter | Contract |
| --- | --- |
| page / size | Zero-based page; default 0; size 20, max 100; out-of-range page returns empty items. |
| sort | field,asc or field,desc; tickets allow updatedAt, createdAt, priority, reference; default updatedAt,desc; ID tie-breaker same direction. |
| scope | mine or team; default mine; teamId optional within authorized team scope; intake manager uses intake scope. |
| status / priority / type | Repeated enum parameters OR within field; AND across fields. |
| categoryId / agentId | UUID; authorized filters only; unassigned=true filters null agent. |
| q | Trimmed 1–100 chars; exact reference or case-insensitive title/description; no internal content. |
| from / to | UTC inclusive start, exclusive end; creation date; from < to. |
| UserQuery / TeamQuery | q, status (user) or active (team), page, size; name ascending + ID tie-breaker. |

Page<T>: items[], page, size, totalElements, totalPages. Counts computed after scope and filters; concurrent changes can shift offset pages. DashboardQuery uses same scope/date/status/priority/type/category/agent/q filters, default last 30 days by creation date. Dashboard returns counts by all six statuses and four priorities, total, recentTickets (up to 5), from, to, asOf.

```json
{
  "items": [],
  "page": 0,
  "size": 20,
  "totalElements": 0,
  "totalPages": 0
}
```

GET /tickets?scope=mine&status=OPEN&status=ASSIGNED&page=0&size=20&sort=updatedAt,desc. Dashboard drill-down carries exact effective date range and scope. Failed query is an error, not fabricated zero counts.

### 11 / Authorization matrix


| Operation | Requester | Agent | Manager | Admin | Auditor |
| --- | --- | --- | --- | --- | --- |
| Own tickets / create | Yes | If R | If R | If R | If R |
| Team read | No | Team | Team | No | No |
| Intake read | No | No | Designated | No | No |
| Assign / transfer | No | Self claim | Scoped | No | No |
| Start / resolve | No | Assigned | Scoped* | No | No |
| Close / dispute | Own | If R | Scoped | No | No |
| Public comment | Own | Team | Team | No | No |
| Internal note R2 | No | Team | Team | No | No |
| Dashboard | Own | Team | Team | If R | If R |
| Directory admin | No | No | No | Yes | No |
| Audit metadata | No | No | No | No | Granted |

R = separate REQUESTER role. Roles additive, never global bypass. *Manager start-work is proposed; BRD specifies assigned agent, so baseline restricts start to assigned agent until approved. Team manager may resolve or reopen within scope. Self-claim only OPEN ticket already routed to own team. Manager must be designated for unassigned intake.

#### Enforcement order

Validate JWT and scope; resolve active app user; check operation role; apply resource scope before reading data or counts; validate business state and version inside transaction. 401 invalid token, 403 insufficient scope or role, 404 hidden resource. Unknown/disabled user gets 403 except approved activation. Audit metadata scope is separate from ticket scope; no raw internal data.

Provider mapping: Keycloak scope and Okta scp normalize into canonical API scopes; business roles and team memberships are loaded from TicketFlow. Never trust arbitrary IdP groups as admin grants.

### 12 / Validation and RFC 9457 errors


| HTTP | Problem code / behavior |
| --- | --- |
| 400 | VALIDATION_FAILED, INVALID_QUERY, MISSING_VERSION, MISSING_IDEMPOTENCY_KEY |
| 401 | INVALID_TOKEN; WWW-Authenticate: Bearer; no token contents |
| 403 | ACCESS_DENIED, INSUFFICIENT_SCOPE, ACCOUNT_NOT_ACTIVE |
| 404 | RESOURCE_NOT_FOUND; same response for hidden and missing |
| 409 | STALE_VERSION, INVALID_TRANSITION, ASSIGNMENT_CONFLICT, IDEMPOTENCY_MISMATCH, LAST_ADMIN |
| 413 / 415 | PAYLOAD_TOO_LARGE / UNSUPPORTED_MEDIA_TYPE |
| 429 | RATE_LIMITED; Retry-After |
| 500 / 503 | INTERNAL_ERROR / SERVICE_UNAVAILABLE; safe message, correlation ID; Retry-After if known |

Content-Type: application/problem+json. Standard members type, title, status, detail, instance; extensions code, correlationId, errors[] (field, code, message). Stable type URI under proposed https://ticketflow.example/problems/; instance identifies request occurrence. Never expose stack traces, SQL or secrets.

```json
{
  "type": "https://ticketflow.example/problems/validation",
  "title": "Validation failed",
  "status": 400,
  "detail": "Correct the highlighted fields.",
  "instance": "/problems/occurrences/req-123",
  "code": "VALIDATION_FAILED",
  "correlationId": "req-123",
  "errors": [
    {
      "field": "title",
      "code": "SIZE",
      "message": "Use 5 to 120 characters."
    }
  ]
}
```

Angular maps field errors to controls, 401 to reauthentication, 403 to access denied, 404 to unavailable, 409 to reload/reapply; preserve unsaved input. No automatic replay of arbitrary mutations.

### 13 / Idempotency and optimistic locking

#### Create-ticket idempotency

Required opaque Idempotency-Key, 1–128 characters. Scope by application actor + operation + key. Fingerprint canonical validated request (trimmed text, normalized UUID/enums); persist key, hash and ticket reference in same transaction as ticket, history and audit. Same key/hash returns original resource with 200; different hash returns 409. Reauthorize replay. Concurrent duplicates wait for unique constraint outcome or return transient 503; retry with same key. Proposed retention 24 hours; after expiry duplicate prevention is not guaranteed.

#### Version contract

All ticket mutations and directory updates use expectedVersion in JSON, not If-Match; aligns with existing 409 baseline. Compare inside transaction; version increments once per successful mutation. Missing version 400; stale version 409. Lock eligibility rows in deterministic order before ticket row; recheck membership and active state. No automatic stale-write retry.

```json
{
  "type": "https://ticketflow.example/problems/stale-version",
  "title": "Ticket changed",
  "status": 409,
  "detail": "Reload the ticket before applying your change.",
  "instance": "/problems/occurrences/req-456",
  "code": "STALE_VERSION",
  "correlationId": "req-456",
  "currentVersion": 3
}
```

currentVersion is disclosed only after authorization. Client retains draft, reloads current detail and asks user to reapply. For ambiguous non-idempotent command timeout, reload history and state before deciding whether to resubmit. GET retries bounded with backoff; create retry uses original key.

### 14 / Sequence — authentication and creation

Figure 1. Angular validates OIDC callback state/nonce through library; API validates JWT and resolves active user. IdP login session is separate from stateless API.

Figure 2. R1 creation transaction. Duplicate replay reads original resource after authorization.

### 15 / Sequence — concurrent updates

Figure 3. The API checks expectedVersion and eligibility inside a transaction. Only one command using the same version commits. Audit/history are written only for successful business changes.

#### Failure handling

If persistence fails before commit, no ticket/history/audit changes survive. If response is lost after commit, the client must reconcile with current state; creation can safely replay the same key. In R2, outbox event is part of the same transaction; Kafka publication is not part of the HTTP success boundary.

### 16 / R2 reserved enterprise contracts


| Method / path | DTO / response and authorization |
| --- | --- |
| POST /tickets/{id}/comments | CreateComment INTERNAL; team agent/manager only; same version contract. |
| GET /tickets/{id}/sla | SlaSnapshot: policyVersion, deadline, cycle, breached, resolvedAt; scoped R. |
| POST /tickets/{id}/attachments | Multipart file + expectedVersion; 201 Attachment; scoped W; quarantine until clean. |
| GET /tickets/{id}/attachments | Page<Attachment>; scoped R; no raw storage key. |
| GET /tickets/{id}/attachments/{aid}/content | 200 binary only CLEAN and scoped; no public URL. |
| POST /tickets/{id}/subtasks | title, expectedVersion → Subtask 201; team W. |
| PUT /tickets/{id}/subtasks/{sid} | completed, expectedVersion, subtaskVersion → Subtask 200; team W. |
| GET /reports | Scoped manager report; date/team filters, counts, freshness timestamp. |
| POST /reports/exports | ReportQuery → ExportJob 202; manager W; Location job URI. |
| GET /reports/exports/{id} | ExportJob status, expiresAt; scoped R; reauthorize download. |
| GET /reports/exports/{id}/content | 200 CSV when ready; scoped R; neutralize formula injection. |
| POST /admin/categories | code, label → Category 201; admin W. |
| POST /admin/sla-policies | priority, durationHours → Policy 201; admin W; immutable version. |

Attachment: id, filename, contentType, sizeBytes, scanStatus, createdAt, ticketVersion. Subtask: id, title, completed, version, ticketVersion. ExportJob: id, status PENDING/RUNNING/READY/FAILED, expiresAt. Proposed limits and export persistence require R2 DB/security design. SLA 4/8/24/72 elapsed hours; no pending pause; reopen uses original policy version. Notifications are event-driven, not browser-triggered; IdP handles MFA/recovery. R2 paths not enabled in R1.

### 17 / Acceptance criteria and decisions


| Test / trace | Acceptance |
| --- | --- |
| API-01 / FR-01–03 | Keycloak and Okta valid tokens work; wrong issuer/audience, expired, ID token, missing scope, unlinked/disabled users denied. |
| API-02 / FR-04–05 | Create returns 201, Location and version 0; requester cannot read another user ticket; hidden IDs 404. |
| API-03 / FR-06–07 | Allowed transitions succeed; invalid actor/state/eligibility denied; two same-version writes yield one success and one 409. |
| API-04 / FR-08,13 | Stable pagination and filters; dashboard counts match list for same scope/date; no internal content leakage. |
| API-05 / FR-10,16 | Public comment and audit/history atomic; closed ticket rejects write; auditor sees only approved metadata. |
| API-06 / NFR-03 | Same key/hash yields same ID; mismatch 409; rollback leaves no partial records; concurrent retries deduplicate. |
| API-07 / NFR-02,05 | Problem Details consistent; no secrets; exact CORS; UI handles 401/403/409 and preserves draft. |
| API-08 / NFR-01 | p95 read ≤500 ms, write ≤1 s at 50 concurrent synthetic users and 10k tickets; measure excluding external latency. |
| API-09 / FR-09,11–18 | R2 gate: internal visibility, quarantine, SLA policy history, export scope, notification dedup and provider MFA/recovery. |

#### Open decisions and reconciliation

Proposed: title max 120 vs DB/LLD 150; API scopes and role codes; pre-bound identity activation instead of one-time invite storage; 64 KiB JSON limit; page/filter semantics; manager start-work remains restricted to assigned agent; audit scope provisioning and export persistence need security/DB refinement. Earlier BRD/UI identity screens and UI cover version label require reconciliation. No live API, IdP, load or contract tests performed.

Standards references: RFC 9457 (Problem Details), RFC 9110 (HTTP semantics), RFC 7636 (PKCE), RFC 9700 (OAuth security BCP), OpenID Connect Core 1.0. Next: TF-SEC-001 Security Architecture. Approval: __________________ Date: __________


---

## 3.7 Phase 7 — Security Architecture and Design v0.1

Source: `TicketFlow_Security_Architecture_and_Design_v0.1.docx`

**TicketFlow**

**Security Architecture & Design**

Phase 7  •  TF-SEC-001  •  Version 0.1  •  03 December 2026

Architecture baseline | Draft for approval | Synthetic data only

#### Purpose

Specify identity, access enforcement, browser security, operational controls and verification for the R1 modular monolith and future R2/R3 services. No implementation code or deployable configuration is supplied.

#### Controlled references


| Baseline | Security alignment |
| --- | --- |
| TF-BRD-001 v0.1 | FR-01–03,09,12,16; scoped roles and NFR security |
| TF-UI-001 v0.3 | Hosted sign-in, responsive navigation, safe errors |
| TF-HLD-001 v0.3 | External IdP, SPA PKCE, immutable artifacts |
| TF-LLD-001 v0.1 | Principal resolution, policies, transactional audit |
| TF-DB-001 v0.1 | identity_link, app_user, roles, memberships |
| TF-API-001 v0.1 | /api/v1, scopes, activation, Problem Details |

#### Reading guide

2 Trust boundaries • 3 Keycloak • 4 Okta • 5 Runtime configuration • 6–7 Login and token lifecycle • 8 API enforcement • 9–10 Authorization • 11–12 Provisioning and offboarding • 13 Browser controls • 14 Data and operations • 15 Service identity • 16 Threat model • 17 Verification • 18 Decisions and references.

Precedence: HLD v0.3 supersedes custom identity implementation in earlier requirements and UI documents. API v0.1 pre-bound activation is the working onboarding contract. Earlier files are not modified.

### 02 / Trust boundaries and ownership

#### Trust rules

Browser, URL parameters, runtime configuration inputs and all request bodies are untrusted. Edge terminates TLS and routes traffic; resource server validates every protected request. IdP owns credentials, MFA, sessions and signing keys; TicketFlow owns business permissions and data. Database and IdP administration are separate privileged boundaries.


| Zone | Controls |
| --- | --- |
| Public | SPA assets, hosted IdP login; no secrets in assets |
| Application | API only through approved ingress; no public database |
| Privileged | IdP console, migration jobs, cluster admin; restricted access |
| Data | Separate runtime and migration credentials; encrypted backups |

### 03 / Keycloak reference configuration


| Setting | Specification / proposed default |
| --- | --- |
| Realm | ticketflow per environment; separate production instance or isolation boundary; never use master realm for app users. |
| SPA client | ticketflow-spa; OpenID Connect; public client (client authentication off); standard flow on; PKCE S256 required. |
| Disabled grants | Implicit, direct access/password, service accounts on SPA, device flow unless separately approved. |
| Redirects | Exact registered callback and post-logout URLs per environment; no wildcard. Web origins exact SPA origins. |
| API audience | ticketflow-api; configure audience mapper/client scope so access token contains API audience; verify actual token. |
| Scopes | openid, profile, email plus ticketflow.read and ticketflow.write; explicit grants; write does not imply read. |
| Tokens | 15 min access token proposed; signed asymmetric JWT; RS256 baseline; no offline_access; refresh not used in R1 baseline. |
| Sessions | Proposed SSO idle 30 min, max 8 h; verify provider settings and interaction with client session limits. |
| Login | Hosted login; self-registration off; generic errors; brute-force protection and rate limits; email verification as appropriate. |
| MFA / recovery | R2 user TOTP and recovery via IdP; privileged administrators MFA from first shared environment. |
| Administration | Dedicated least-privilege realm operators; no shared admin accounts; audit admin events; secrets outside realm exports. |

#### Environment setup acceptance

Use local Docker Compose Keycloak with independent PostgreSQL storage. Shared environments use TLS, stable external issuer, restricted management access, backed-up realm configuration and database. Pin supported versions before build; verify settings against that version. Realm exports must exclude secrets and real identities.

### 04 / Okta compatibility contract


| Concern | Keycloak reference | Okta alternative |
| --- | --- | --- |
| Issuer | Realm issuer URL | Custom authorization server issuer URL |
| Client | Public OIDC client | SPA application integration |
| API audience | Audience mapper | Custom server audience |
| Scopes | Client scopes / mappers | Custom scopes and access policy |
| Identity | iss + sub | iss + sub |
| Business roles | Application DB | Application DB |
| Logout | OIDC end-session if supported | Provider logout endpoint / registered URI |
| MFA | Realm authentication flow | Organization sign-on policy |

Use an Okta authorization server intended for custom API access tokens, not organization-server tokens intended for Okta APIs. Confirm licensing and availability of custom authorization servers, policy controls and developer tenant before committing to production. No assumption that a Keycloak realm export can be imported into Okta.

#### Claims normalization


| Claim | Validation / use |
| --- | --- |
| iss | Exact configured issuer; no dynamic issuer discovery from token |
| sub | Nonempty stable subject; case-sensitive identity lookup |
| aud | Must include ticketflow-api or configured equivalent |
| exp / nbf | Required expiry; reject expired or not-yet-valid; bounded clock skew |
| scope / scp | Normalize provider string or array into exact allowlisted scopes |
| email / name | Display/contact only; never identity binding or privilege |
| groups / realm_access | Not trusted for TicketFlow business roles; ignore by default |

Provider switch requires controlled relinking, configuration changes, token/claim contract tests and logout testing. No automatic email-based merge.

### 05 / Runtime configuration and deployment


| Public field | Rule |
| --- | --- |
| environment | Expected environment label; diagnostic only |
| issuer | HTTPS exact trusted IdP issuer; loopback exception local only |
| clientId | Registered public SPA client identifier |
| redirectUri | Exact SPA callback URL |
| postLogoutRedirectUri | Exact registered safe landing URL |
| responseType / PKCE | code / S256; not user-selectable |
| scope | openid profile email ticketflow.read ticketflow.write as approved |
| apiBaseUrl | Approved HTTPS API origin and /api/v1 path |
| requireHttps | True outside local development |
| featureFlags | Presentation only; never authorize a request |

Load config.json before initializing OIDC. Validate required fields, URL schemes, allowed origins and environment policy; fail closed with a generic configuration error. Serve config with no-store; static hashed assets may be cached. Use deployment-controlled ConfigMap mounted read-only into the SPA web server. Same immutable image across environments. Protect config integrity through deployment RBAC and reviewed changes.

#### Backend configuration

Issuer, audience, allowed scopes, allowed origins and clock skew are independently configured on the API. Never accept browser config as server policy. Secrets reside in a secret manager or restricted Kubernetes Secret with encryption at rest; no secrets in ConfigMaps, source control or SPA. Prefer same-origin ingress routing; TLS and host validation at edge.

#### Release checks

Test wrong issuer, malformed config, mismatched API URL and missing config. Startup must not silently fall back to production or an arbitrary IdP. Validate configuration and issuer discovery before rollout readiness.

### 06 / Authorization code + PKCE

Library generates high-entropy verifier, state and nonce; temporary transaction data survives redirect only. Validate state, ID token signature/issuer/audience/expiry/nonce per library and OIDC requirements; exchange code only at discovered trusted token endpoint. Remove callback parameters from URL; reject unsolicited or replayed callbacks. Never send ID token to API. Safe return path is relative and allowlisted.

On missing active profile, show activation or access-denied state; do not automatically grant roles. No passwords or MFA codes pass through Angular or API.

### 07 / Angular authentication and token lifecycle


| Component | Responsibility |
| --- | --- |
| Config initializer | Load and validate config before auth startup |
| OIDC adapter | Maintained library; discovery, PKCE, callback, logout |
| Auth state | Memory-only tokens; observable auth/profile state |
| Route guards | Navigation hints only; never security enforcement |
| HTTP interceptor | Attach access token only to exact approved origin/path; avoid redirects to untrusted hosts |
| Error handler | 401: single bounded reauth; 403: access denied; no loops |
| Feature facades | Clear protected caches on logout, user change or permission loss |

#### Lifecycle

R1 uses memory-only access tokens and reauthorization on expiry/reload, using existing IdP session if available. Do not store access or refresh tokens in localStorage, sessionStorage, IndexedDB or service worker caches. Temporary PKCE transaction state is separate and cleared after callback. Coordinate multiple tabs without broadcasting tokens.

Proposed access lifetime 15 minutes; no automatic replay of non-idempotent commands after reauthentication. Preserve ticket creation key only for intentional same-payload retry. Optional R2 refresh requires rotation or sender constraint, reuse detection, bounded lifetime and provider-specific tests.

#### Logout

Clear local tokens, profile, sensitive UI state and pending requests; invoke supported IdP end-session flow using registered return URI. Logout does not guarantee immediate invalidation of issued JWTs. Shared-device users must be informed if provider logout fails. Browser back navigation must not reveal cached protected data.

### 08 / Spring Security resource server

#### Validation pipeline

Require bearer token on protected routes; reject malformed JWT, unsigned token, unexpected algorithm, wrong issuer/audience, missing expiry, expired token or future nbf outside proposed 60-second skew. Use trusted discovery/JWKS with cached keys and bounded refresh on unknown kid; never follow token-provided key URLs. Reject ID tokens via audience and access-token contract; verify token type where provider supports it.

Resolve current app_user via identity_link on every protected request; deny disabled/unbound users except the narrowly defined activation route. Enforce scope, role and resource policy before returning data or mutating state. No server-side browser session. Fail closed if directory or verification unavailable.

401 invalid/missing credential with appropriate WWW-Authenticate; 403 valid credential but insufficient scope or inactive user; 404 hidden ticket; sanitized RFC 9457 errors with correlation ID.

### 09 / RBAC and resource authorization


| Action | Requester | Agent | Manager | Admin / auditor |
| --- | --- | --- | --- | --- |
| Create ticket | Own | If requester role | If requester role | Separate requester role |
| Read ticket/list | Own | Authorized teams | Managed teams | No implicit access |
| Assign / claim | No | Eligible self-claim | Managed team | No implicit access |
| Work / resolve | No | Assigned agent | Managed team | No implicit access |
| Close / reopen | Own resolved | No unless other role | Managed team; reason | No implicit access |
| Public comment | Own | Authorized team | Managed team | Separate operational role |
| Internal notes R2 | No | Authorized team | Managed team | No implicit access |
| Manage users/teams | No | No | No | Admin only |
| Audit metadata | No | No | No | Authorized auditor only |

Roles additive only within explicit scope. Require ticketflow.read for reads and ticketflow.write for mutations; write does not imply read. Admin and auditor are separate roles. Do not infer team membership from IdP groups. Apply identical visibility predicates to list, detail, search, dashboard, history and exports. Filter internal notes and audit payloads before serialization.

#### Enforcement layers

Controller validates DTO and scope; application service resolves actor and policy; repository query constrains visibility; domain enforces state invariants. Never trust requesterId, agentId, teamId or role supplied by browser as authority. Recheck membership and account status within mutation transaction; define locking/version strategy for concurrent revocation.

### 10 / Command authorization and API controls


| API operation | Required checks |
| --- | --- |
| POST /tickets | Active requester; server derives owner; valid category; idempotency key scoped to actor |
| POST /tickets/{id}/assignment | Manager scope or eligible self-claim; target team/agent active; expectedVersion |
| POST /tickets/{id}/transitions | Allowed actor and lifecycle edge; resolution/reopen/closure reason as applicable |
| POST /tickets/{id}/priority | Manager scope; reason; expectedVersion |
| POST /tickets/{id}/comments | Visible ticket; public only R1; not CLOSED; expectedVersion |
| PUT /admin/users/{id}/roles | Admin; allowed roles; prevent last active admin removal; audit |
| PUT /admin/teams/{id}/members | Admin; active users; membership replacement; handle assigned tickets |
| GET /audit | Auditor; authorized metadata only; bounded filters |

All paths relative to /api/v1. Commands use expectedVersion and return 409 for stale state; authorization must be checked before revealing conflict details. Ticket creation and audit/history/idempotency commit atomically. Replayed idempotency results require current access and matching payload; never leak another actor’s result.

#### Abuse prevention

Bound JSON body (proposed 64 KiB), page size (100), query length and request rate; reject unknown write fields. Use parameterized persistence and allowlisted sort/filter fields. Rate limits at edge plus per-actor protection for sensitive commands; return 429 with Retry-After. Do not expose stack traces, SQL or token contents.

### 11 / Provisioning and identity binding

Admin creates INVITED application profile via POST /admin/users. IdP operator provisions identity independently and verifies subject from trusted provider administration channel. Authorized operation binds exact issuer/sub to stable application UUID; unique identity_link prevents duplicate association. No password or invitation secret in TicketFlow.

Activation requires valid token, write scope and approved pre-bound INVITED profile. Atomically activate and audit; repeat activation for same active identity is idempotent. Unknown or disabled identity denied. No public registration or email matching. Binding procedure is an operational design gap: API v0.1 has no binding endpoint; define restricted operator workflow and audit before implementation.

#### Migration between providers

Verify new identity through controlled operator approval; preserve application UUID and history; disable old link before enabling new link in target environment. Record actor, reason and timestamp. Never infer identity from matching email.

### 12 / Offboarding and privilege lifecycle

Application disable takes effect for subsequent authorization checks even if JWT is still valid. In-flight operations may complete unless transaction-level locking/recheck prevents it; define and test revocation race behavior. Remove or deactivate memberships and roles according to approved policy; preserve history. Reassign open work through manager workflow.

IdP operator disables account, revokes sessions and refresh tokens where supported; issued access JWTs can remain valid until expiry. Do not rely on IdP logout alone for offboarding. Reconcile failures in IdP step with tracked operational follow-up.

#### Privileged access

Require separate admin identities, MFA, least privilege and periodic access review. Prevent removal of last active administrator; bootstrap first admin through documented controlled migration/operations procedure, never public endpoint. Audit role changes, binding, activation, disablement and failed privileged actions. Emergency access requires named owner, expiry and review.

### 13 / Browser and edge security


| Control | Design specification |
| --- | --- |
| CORS | Prefer same-origin API. Otherwise exact SPA origins; GET/POST/PUT/OPTIONS as required; allow Authorization, Content-Type, Idempotency-Key, X-Correlation-ID; expose Location and X-Correlation-ID. No wildcard or credentialed API cookies. |
| Preflight | Allow valid OPTIONS without bearer token; actual request always authenticated. CORS is not authorization. |
| CSP | Default self; scripts self with nonce/hash where required; no unsafe-eval; object none; base-uri self; frame-ancestors none; connect-src approved API and IdP; style policy tested with Angular Material. |
| XSS | Angular template escaping; avoid bypassing sanitizer; plain-text comments; no untrusted HTML; dependency review; consider Trusted Types after compatibility tests. |
| CSRF | Bearer header only; no ambient API authentication cookies. Disable API CSRF only for strictly stateless bearer routes; IdP retains its own CSRF controls. |
| Headers | HSTS on HTTPS shared environments; nosniff; Referrer-Policy no-referrer or strict-origin; restrictive Permissions-Policy; frame denial. |
| Caching | Protected responses no-store; no service worker caching of API or tokens; config no-store. |
| Transport | TLS outside loopback; trusted proxy headers only; reject unexpected host; no mixed content. |

Roll CSP out in report-only mode during testing, then enforce before release. Validate callback, hosted login, fonts and responsive Angular Material components under policy. Never weaken policy globally to fix a single component.

### 14 / Data protection, audit and operations


| Area | Required control |
| --- | --- |
| PostgreSQL | Separate migration and runtime roles; least privilege per schema; no public access; encrypted transport and backups in shared environments. |
| Audit | Append-only normal-user records; actor UUID, action, target, UTC time, correlation and sanitized change metadata. No passwords, JWTs or ticket body in security logs. |
| Retention | Proposed 90 days audit; restricted purge job and approval; preserve required history separately; synthetic data only. |
| Secrets | Secret manager or restricted encrypted Kubernetes Secrets; rotate credentials; no Git, images, logs or public JSON. |
| Signing keys | IdP owns private keys; overlap old/new public keys during rotation; monitor JWKS failures; emergency compromise runbook. |
| Observability | Monitor 401/403 spikes, login failures, privileged changes, unknown kid, rate limiting and provisioning failures; no high-cardinality token labels. |
| Supply chain | Pin supported versions, dependency/SBOM and image scans, secret scanning, reviewed CI changes, non-root containers and minimal images. |
| Recovery | R3 restore exercise; proposed RPO 24 h/RTO 4 h; restore identity mapping and IdP data consistently; validate disabled accounts after restore. |

#### Incident response

Contain affected client or account, disable application access, revoke provider sessions, rotate compromised credentials/keys, preserve sanitized evidence, assess impacted data, restore and verify. Assign incident owner before shared deployment. Audit records are not tamper-proof against privileged database operators.

### 15 / Future service-to-service security

R1 module calls are in-process; no artificial service tokens. R2/R3 extracted services use separate confidential workload clients, client credentials or approved workload identity, narrow audiences/scopes and short-lived tokens. Prefer asymmetric client authentication or managed workload identity where supported; otherwise rotate secrets. Never reuse SPA client or user token for background jobs.

User-delegated synchronous calls require explicit audience and delegation design; do not blindly forward tokens. Each service validates its own audience and permissions. Gateway routing does not replace resource-server validation. Kafka uses TLS, broker-supported authentication and per-topic producer/consumer ACLs; events contain actor UUID and correlation, not bearer tokens. Consumer validates schema and idempotency; outbox/inbox transactions preserve integrity. Network policies restrict east-west traffic; mTLS evaluated for R3.

### 16 / Threat model and OWASP controls


| Threat / risk | Mitigation | Verification |
| --- | --- | --- |
| Spoofing / stolen token | PKCE, state/nonce, short TTL, TLS, memory storage | Replay, wrong issuer/aud, callback tests |
| Tampering / mass assignment | DTO allowlists, domain policy, version check | Unknown fields, stale write tests |
| Repudiation | Atomic audit, correlation, restricted writers | Rollback and audit access tests |
| Disclosure / BOLA | Scoped queries, response filtering, no-store | Cross-user/team ID and export tests |
| Denial of service | Bounded input, pagination, rate limits, timeouts | Load and oversized payload tests |
| Elevation of privilege | Current DB roles, admin separation, last-admin guard | Role tampering and revocation tests |
| XSS / injection | Escaping, CSP, parameterized queries | Stored/reflected payload and query tests |
| SSRF / malicious discovery | Fixed issuer, approved endpoints, restricted egress | Untrusted URL and redirect tests |
| Supply chain / misconfig | Pinned dependencies, scanning, reviewed config | CI gates and environment drift checks |
| R2 attachment abuse | Quarantine, size/type checks, malware scan, authorized download | Malicious file and cross-ticket tests |

Residual risks: SPA access tokens are exposed to successful same-origin script compromise; PKCE does not prevent XSS or bearer replay. IdP outage can block login and key refresh; cached valid keys may support existing sessions within policy. Privileged insiders and distributed revocation races require operational controls. Threat model must be revisited at microservice extraction and attachment rollout.

### 17 / Security acceptance and traceability


| ID / baseline | Acceptance evidence |
| --- | --- |
| SEC-01 / FR-01 | Real Keycloak login with S256; wrong state/nonce/verifier and replay rejected; no password API. |
| SEC-02 / FR-02 | Reject missing, expired, wrong issuer/audience/signature and ID tokens; scope mismatch 403. |
| SEC-03 / FR-02,05,08,13 | Cross-requester/team detail, list, history and dashboard never leak; admin lacks implicit ticket access. |
| SEC-04 / FR-03 | Unbound identity denied; approved activation succeeds; disabled user denied with still-valid JWT. |
| SEC-05 / FR-03,16 | Role changes and offboarding audited; last-admin removal rejected; concurrency tested. |
| SEC-06 / NFR security | No tokens in persistent storage/logs; interceptor rejects unapproved destinations; logout clears protected state. |
| SEC-07 / NFR security | CORS preflight and actual request tests; CSP enforced; XSS and injection negative tests. |
| SEC-08 / FR-16 | Audit/history atomic with commands; rollback leaves no partial records; unauthorized audit access denied. |
| SEC-09 / NFR performance | p95 reads ≤500 ms, writes ≤1 s at 50 concurrent synthetic users/10k tickets; measure security overhead. |
| SEC-10 / FR-09,12 R2 | MFA/recovery and attachment quarantine verified before R2 release. |
| SEC-11 / HLD portability | Repeat token, claims, login/logout and activation tests with Okta before claiming compatibility. |
| SEC-12 / R3 | Service audience/scope, Kafka ACL, secret rotation and restore evidence. |

Evidence: unit policy tests, Spring integration tests with PostgreSQL, real IdP integration, Angular browser E2E, dependency/image scans and targeted security testing. No unresolved critical/high security defects at release. All criteria are planned, not executed.

### 18 / Decisions, open items and references


| Decision | Status / rationale |
| --- | --- |
| ADR-002 / 003 | Retain SPA PKCE and external IdP; no BFF/custom server. |
| ADR-010 / 011 | Runtime public JSON and immutable artifacts; independent API policy. |
| ADR-012 | Memory-only tokens; reauthorize baseline; proposed 15 min TTL. |
| ADR-013 / 014 | Provider portability; application-owned roles and stable UUID. |
| ADR-015 | Approved pre-bound activation; binding workflow still to specify. |
| SEC-D01 | Proposed exact scope names, audience, 60 s skew and session limits. |
| SEC-D02 | Proposed privileged MFA from first shared environment; general MFA R2. |
| SEC-D03 | Proposed same-origin routing, CSP enforcement and no API cookies. |

#### Open decisions before implementation

Select OIDC library and supported versions; confirm provider token type/claims, logout and refresh behavior, Okta licensing, identity binding operator workflow, first-admin bootstrap, revocation race policy, rate limits, CSP compatibility and retention. Reconcile BRD/UI identity screens and DB/API binding workflow. No running environment or security test evidence exists yet.

#### Normative and implementation references

RFC 9700 OAuth 2.0 Security Best Current Practice — https://www.rfc-editor.org/rfc/rfc9700
RFC 7636 PKCE — https://www.rfc-editor.org/rfc/rfc7636
OpenID Connect Core — https://openid.net/specs/openid-connect-core-1_0.html
RFC 8725 JWT Best Current Practices — https://www.rfc-editor.org/rfc/rfc8725
RFC 9457 Problem Details — https://www.rfc-editor.org/rfc/rfc9457
OWASP ASVS and API Security — https://owasp.org/
Keycloak documentation — https://www.keycloak.org/documentation
Okta developer documentation — https://developer.okta.com/docs/
Spring Security reference — https://docs.spring.io/spring-security/reference/

References are design reading pointers; provider-version-specific settings have not been live verified. Approval: ____________________  Date: __________


---

## 3.8 Phase 8 — Event Driven Architecture and Design v0.1

Source: `TicketFlow_Event_Driven_Architecture_and_Design_v0.1.docx`

**TicketFlow**

**Event-Driven Architecture & Design**

Phase 8  •  TF-EDA-001  •  Version 0.1  •  03 December 2026

Draft for architecture review | Release 2 baseline | Synthetic data only

#### Purpose

Define durable asynchronous integration for notifications, SLA and reporting without changing the synchronous REST contract or making Kafka the system of record. R1 remains a modular monolith; R2 adds messaging; R3 extracts services only when justified. This is a design specification, not implementation code.

#### Controlled baselines


| Reference | Alignment |
| --- | --- |
| TF-BRD-001 v0.1 | FR-14 SLA, FR-15 notifications, FR-16 audit, FR-17 reporting, FR-18 policy |
| TF-UI-001 v0.3 | Responsive dashboards, status and pending/error feedback |
| TF-HLD-001 v0.3 | ADR-005 outbox; external IdP; modular core then extraction |
| TF-LLD-001 v0.1 | Domain commands, transaction boundaries, adapters |
| TF-DB-001 v0.1 | Outbox, inbox, delivery and SLA snapshots |
| TF-API-001 v0.1 | REST 201/409, expectedVersion, idempotency |
| TF-SEC-001 v0.1 | Workload identities, TLS, ACLs, no user tokens in events |

#### Reading guide

2 topology; 3–4 topics and catalog; 5–6 event contracts; 7–10 publication and consumption; 11–12 failures and evolution; 13–15 workflows; 16 extraction; 17 security; 18 operations; 19 verification; 20 decisions. All numerical operational targets are proposed unless inherited from the charter.

### 02 / Logical Kafka architecture

Figure 1. Logical R2 topology; consumer stores are separately owned even when colocated. Notification, reporting and audit projection groups each receive their own copy of the stream. SLA deadline processing uses ticket-owned durable snapshots, not Kafka timers.


| Environment | Topology |
| --- | --- |
| R1 | No Kafka dependency; synchronous REST and PostgreSQL only. |
| R2 local | Single KRaft broker in Compose, synthetic mail sink; replication factor 1, min ISR 1; not HA. |
| Shared / R3 | Private three-broker KRaft or managed Kafka, replication factor 3, min ISR 2, separate environments; controller quorum sized for availability. |

Kafka provider, supported broker/client versions and cloud budget require approval. Spring Kafka is the proposed Java integration; no Kafka Streams dependency unless stateful processing warrants it.

### 03 / Topic and partition strategy


| Topic | Key / partitions | Purpose / retention |
| --- | --- | --- |
| ticketflow.ticket.events.v1 | ticket UUID / 6 | All ticket domain events; 7 days |
| ticketflow.directory.events.v1 | user UUID / 3 | User status and membership changes; 7 days; R3 |
| ticketflow.ticket.notification.dlt.v1 | original key / 6 | Notification quarantine; 14 days |
| ticketflow.ticket.reporting.dlt.v1 | original key / 6 | Reporting quarantine; 14 days |
| ticketflow.ticket.audit.dlt.v1 | original key / 6 | Audit projection quarantine; 14 days |
| ticketflow.directory.reporting.dlt.v1 | original key / 3 | Directory projection quarantine; R3; 14 days |

Names use product.domain.purpose.major; environment isolation is by cluster or namespace with ACLs, not by trusting a payload field. Delete retention policy, no compaction for immutable event history. Disable automatic topic creation. Provision topics through reviewed infrastructure changes. Retention is not an audit or backup guarantee.

#### Ordering and scaling

All ticket events share one topic and a canonical UTF-8 UUID key. Kafka orders records only within a partition. Six partitions are a learning baseline, not a throughput estimate; each group can have at most six active consumers. Start with one or two workers per group. Increasing partitions can remap keys and break continuity: drain, coordinate cutover or migrate to a new topic with a documented watermark. No global ordering across tickets or topics. Directory events are keyed by affected user; team-wide changes require explicit per-user events or reconciliation.

### 04 / Domain event catalog


| Event type | Trigger / minimal payload | Consumers |
| --- | --- | --- |
| ticket.created | Committed creation; requesterId, categoryId, priority, status | Notification, reporting, audit |
| ticket.assigned | Team/agent assignment or reassignment; teamId, agentId (nullable), previous IDs | Notification, reporting, audit |
| ticket.status-changed | Valid non-resolution transition; previousStatus, status | Reporting, audit |
| ticket.resolved | Transition to RESOLVED; status, resolvedAt, cycle | Notification, reporting, audit |
| ticket.reopened | RESOLVED to IN_PROGRESS; status, cycle, deadlineAt | Reporting, audit |
| ticket.priority-changed | Authorized priority change; previousPriority, priority | Reporting, audit |
| ticket.sla-breached | Durable breach recorded once per cycle; cycle, deadlineAt | Reporting, audit; notification optional |
| directory.user-status-changed | R3 activation/deactivation; userId, status | Reporting; never authority for access |
| directory.membership-changed | R3 membership update; userId, teamId, active | Reporting; never authority for access |

Events describe committed facts, not commands. Unassignment uses ticket.assigned with null agent and resulting status/team fields as applicable. Closure uses ticket.status-changed. Public comments and internal notes remain in PostgreSQL; no body content on Kafka. FR-15 requires creation, assignment and resolution notifications only; breach notification is optional. No event on rejected, rolled-back or duplicate REST command.

### 05 / Event envelope and schema


| Field | Type / contract |
| --- | --- |
| eventId | UUID; globally unique, stable across retries and replay |
| eventType | String; exact catalog value |
| schemaVersion | Positive integer; payload contract revision |
| aggregateType / aggregateId | String enum / UUID; key must match aggregateId |
| aggregateVersion | Nonnegative integer; committed domain version |
| eventSequence | Positive integer; contiguous per aggregate event stream |
| occurredAt | UTC ISO 8601 timestamp; server-generated |
| correlationId / causationId | UUID / nullable UUID; request or originating event reference |
| actorId | Nullable application UUID; null for system action |
| payload | Typed JSON object per event type; no credentials or free text |

Use UTF-8 JSON and version-controlled JSON Schema contracts, with producer and consumer contract tests. Optional registry may be introduced when multiple teams own schemas. Kafka headers carry content-type and traceparent where available; envelope is authoritative. Reject key/envelope mismatch, unknown major, malformed IDs or invalid payload.

#### Database alignment

DB v0.1 already defines event_id, aggregate_id, aggregate_version, event_type, schema_version, payload and occurred_at. Add event_sequence with unique aggregate/sequence constraint and persist the complete immutable envelope in payload JSONB (or explicitly revise the dictionary to separate envelope metadata). A ticket version may advance without an event, or emit multiple events; sequence is independent. Allocate sequence transactionally under the aggregate lock; never infer missing events from aggregate version gaps.

### 06 / Illustrative event contracts

#### Ticket creation — ticketflow.ticket.events.v1

```json
{
  "eventId": "f4a5c2e1-91a0-4b00-8000-000000000001",
  "eventType": "ticket.created",
  "schemaVersion": 1,
  "aggregateType": "ticket",
  "aggregateId": "a0000000-0000-4000-8000-000000000001",
  "aggregateVersion": 0,
  "eventSequence": 1,
  "occurredAt": "2026-12-03T19:00:00Z",
  "correlationId": "c0000000-0000-4000-8000-000000000001",
  "causationId": null,
  "actorId": "b0000000-0000-4000-8000-000000000001",
  "payload": {
    "requesterId": "b0000000-0000-4000-8000-000000000001",
    "categoryId": "d0000000-0000-4000-8000-000000000001",
    "priority": "HIGH",
    "status": "OPEN"
  }
}
```

#### Resolution payload (same envelope; new event ID and sequence)

```json
{
  "status": "RESOLVED",
  "resolvedAt": "2026-12-03T21:00:00Z",
  "cycle": 1
}
```

Examples are illustrative contracts, not executable code. The full schema for each catalog event must be committed and compatibility-tested before implementation. Ticket title, description, resolution summary, email address and JWT are deliberately excluded. Consumers obtain necessary current data through authorized owner interfaces.

### 07 / Transactional outbox

Figure 2. REST success means database commit, not notification delivery. A rollback leaves no outbox row. R2 uses the existing DB outbox fields and proposed event_sequence extension. No network call within the business transaction.

Claim a bounded batch using row locks and skip-locked semantics; commit claim before broker I/O. Only earliest unpublished sequence for each aggregate is eligible; FAILED rows block later events for that aggregate. Claim token fences stale database updates; lease expiry allows recovery. Broker-side duplicate/stale sends remain possible, so consumers must handle them.

### 08 / Producer reliability and relay operations


| Control | Proposed specification |
| --- | --- |
| Producer | Idempotence enabled, acks=all, retries enabled within delivery timeout, max in-flight requests ≤5; verify client compatibility. |
| Relay | Poll 500 ms, batch up to 100, lease 60 s, delivery timeout 30 s; renew or abandon claim before expiry; bounded concurrency. |
| Failure | Retry transient broker failures with jittered exponential backoff, 1 s to 60 s; after 20 attempts mark FAILED and alert; never delete failed rows. |
| Ordering | Serialize active publication per aggregate; do not advance until acknowledged and marked published. Stale lease owner may still send duplicate; consumers deduplicate. |
| Capacity | Warn oldest pending >60 s; critical >5 min; monitor bytes and disk. At configured hard backlog limit reject new event-producing commands with 503 before commit; do not silently drop events. |
| Cleanup | Published rows retained 14 days proposed; delete in bounded batches after reconciliation; preserve pending/failed rows. |

#### Crash windows

Before commit: nothing published. After commit before claim: durable pending row. After claim before send: lease recovery. After broker ack before mark: duplicate publication on retry. After mark: event is considered published, subject to broker durability and disaster recovery. Producer idempotence does not eliminate duplicates across relay restarts. No distributed transaction between PostgreSQL and Kafka.

Use polling initially rather than CDC/Debezium: simpler learning and operational model. Revisit CDC if throughput or latency measurements justify it.

### 09 / Consumer groups and offset management


| Group ID | Local effect / concurrency |
| --- | --- |
| ticketflow-notification-v1 | Inbox + notification intent; 1–2 workers initially |
| ticketflow-reporting-v1 | Inbox + scoped reporting projection; 1–2 workers |
| ticketflow-audit-projection-v1 | Inbox + optional derived audit projection; 1 worker |
| ticketflow-directory-reporting-v1 | R3 directory projection; 1 worker |

Stable group IDs per logical subscriber; replicas share group ID. Disable auto-commit; process one record at a time per partition initially. Commit offset only after local transaction commits or durable quarantine succeeds. Offset committed is next offset to read. Never acknowledge a later offset while an earlier record in that partition is unresolved. Rebalance: stop accepting revoked partition work, finish or roll back bounded work, commit only completed contiguous offsets.

#### Offset initialization and replay

New projection groups start earliest available only when history is sufficient; otherwise bootstrap from owner snapshot and watermark. Existing groups resume committed offsets. Missing/expired offset fails closed and alerts rather than silently jumping to latest. Replays use isolated group or controlled offset reset while group is stopped; preserve event IDs and verify inbox retention. No unrestricted production offset resets. Tune max.poll.interval and batch size against worst-case processing; pause partitions during backoff while maintaining polls.

### 10 / Idempotent consumption

Figure 3. Local exactly-once effect through unique inbox key and atomic local transaction, not end-to-end exactly-once delivery.

Use DB v0.1 consumer_inbox composite key (consumer, event_id). Validate schema first; then reserve inbox key, apply local effect and commit together. Duplicate key means prior committed effect; never insert inbox separately before effect. For ordered projections maintain per-aggregate last eventSequence in the same transaction. Retain inbox at least 30 days proposed and longer than permitted replay horizon; older replays require explicit reconciliation or fresh projection rebuild.

### 11 / Retry, quarantine and replay


| Failure class | Handling |
| --- | --- |
| Transient DB/network | Rollback; pause affected partition; retry 1, 5, 15, 60 s with jitter; bounded attempts. |
| Malformed/unsupported schema | No business effect; quarantine immediately with safe diagnostics. |
| Sequence gap | Do not apply later delta; pause/reconcile from owner; quarantine if unresolved. |
| Exhausted transient | Publish to group-specific DLT with broker acknowledgment before source offset commit; if DLT unavailable, keep partition paused. |
| Permanent business issue | Record reason; reconcile or quarantine; never invent missing owner state. |

DLT envelope includes original topic, partition, offset, event ID/key, schema version, failure category, attempt count and timestamp; preserve original bytes only in restricted encrypted quarantine, never in logs. DLT publication may duplicate after crash; deduplicate by source topic/partition/offset and group.

#### Ordering after quarantine

For reporting/audit deltas, quarantine marks aggregate blocked in durable consumer-owned state; later records for that aggregate are deferred durably until repair. Other keys can progress. This requires a new blocked/deferred store in DB design. Simpler initial alternative: stop the affected partition until operator resolves it. Adopt stop-partition baseline until deferred store is approved. Notification events are independent intents but still respect current recipient eligibility.

Replay requires authorized operator, reason, incident reference, dry-run validation and audit. Repair original consumer state or rebuild projection; do not blindly republish old deltas to the live topic. Preserve event ID; replay only failed effects, not already-sent emails.

### 12 / Ordering and schema evolution

#### Sequence handling


| Observed event | Consumer decision |
| --- | --- |
| Sequence = last + 1 | Apply effect and advance watermark atomically. |
| Sequence ≤ last | If known event ID, skip; otherwise flag stale/conflicting event; never overwrite newer projection. |
| Sequence > last + 1 | Gap: pause and reconcile; no blind delta application. |
| New aggregate | Expect sequence 1 or approved snapshot watermark. |

Every ordered subscriber reads all events in its stream, including types it does not act on; advance watermark for valid no-op types. Ticket aggregate version is used for source concurrency, not contiguous event ordering. No ordering promise across directory and ticket streams.

#### Compatibility rules

Add optional fields with defaults; consumers ignore unknown optional fields. Never rename, remove, change type or change meaning of existing required fields within a major topic. New event types require consumer rollout before producers emit them. For incompatible changes introduce v2 topic, versioned schema, dual-read or controlled dual-publish with shared logical event ID, migration watermark and retirement plan. Avoid double side effects during overlap. CI tests old producer/new consumer and new producer/old consumer for supported revisions.

Use a schema registry only if approved; repository schema ownership and review are mandatory regardless. Keep sample fixtures and contract history alongside application releases.

### 13 / Notification workflow

Figure 4. Notification consumption and external delivery are separate transactions. Creation and resolution notify requester; assignment notifies new eligible agent; team-only assignment uses approved team routing or no email until agent assigned. Recipient rules require product approval.

Unique intent: event ID + recipient ID + channel + template. Resolve current contact and eligibility before sending; skip disabled users and unauthorized recipients. Use minimal template with ticket reference and authenticated deep link; no internal notes or sensitive descriptions. Proposed retry 1, 5, 30 minutes, max 5 attempts; ambiguous provider acceptance requires reconciliation or explicit duplicate-risk policy. Add delivery lease, provider message ID and SKIPPED/UNKNOWN statuses to DB design. SMTP acceptance is not proof of receipt; no exactly-once email guarantee.

### 14 / SLA processing and deadline races

Figure 5. Durable deadline scanning; Kafka is not a delayed-message scheduler. Proposed scan every 30 seconds using indexed deadline and unresolved state. Multiple scheduler replicas use bounded claims and recheck under ticket lock.

Inherited proposed policy: CRITICAL 4 h, HIGH 8 h, MEDIUM 24 h, LOW 72 h elapsed UTC; PENDING does not pause; reopen starts a new cycle using original policy version; edits affect new tickets only. Snapshot created synchronously with ticket in R2. Resolution and breach evaluation serialize on ticket lock; if resolved after deadline, record breach even if scanner has not run. Equality at deadline counts as on time (proposed). Add breached_at and unique breach-per-cycle invariant to DB v0.1; preserve historical cycles. Priority changes do not retroactively alter snapshot without explicit approved policy.

### 15 / Eventual consistency and reporting


| Read model | Consistency contract |
| --- | --- |
| Ticket detail/list | Authoritative PostgreSQL; read-after-write via REST. |
| R1 dashboard | Scoped synchronous queries; unchanged. |
| R2 reporting | Asynchronous projection; proposed p95 freshness ≤5 s under nominal load; show last updated time and stale state. |
| Audit | Authoritative transactional audit_record; Kafka audit projection is derived, not replacement. |
| Notifications | REST success independent of delivery; optional UI delivery status only if authorized. |

Reporting consumer stores inbox, projection and watermark atomically. Use current directory permissions at query time, never stale event-derived roles. If directory unavailable, fail closed. Avoid exposing aggregate counts for unauthorized teams. Reconcile daily against authoritative owner snapshots; alert on discrepancies, rebuild with isolated projection and atomic cutover.

#### Bootstrap and recovery

Before enabling R2 on existing R1 data, take a consistent snapshot with a documented event watermark. Coordinate write pause for initial small migration or implement verified snapshot/change capture; do not assume Kafka contains pre-R2 history. On restore, reconcile DB outbox, Kafka offsets and consumer inbox; rebuild derived projections where needed. Prevent re-sending historical notifications during rebuild. UI must not present stale counts as authoritative or imply a failed ticket creation when only downstream processing is delayed.

### 16 / Microservice extraction and ownership


| Owner | Data and contracts |
| --- | --- |
| Ticket service | Tickets, history, SLA snapshots, ticket outbox; publishes ticket events. |
| Directory service | Profiles, identity links, roles, teams, membership; own outbox in R3. |
| Notification worker | Inbox, delivery intent and provider results; no direct ticket DB access after extraction. |
| Reporting service | Inbox, projection, watermarks; read API with current authorization. |
| Audit projection | Derived event records; authoritative command audit remains with source owner. |

R2 may run workers separately while using isolated schemas and credentials. R3 moves each owner to its own PostgreSQL database; no cross-service joins or foreign keys. Extract notification first (low coupling), then reporting, then directory/ticket only if justified. Use explicit REST owner interfaces for current eligibility; do not use asynchronous membership events to authorize writes.

#### Cutover plan

Define contract and ownership, backfill target store, capture watermark, shadow-read and reconcile, pause or route writes to one owner, cut over consumers, verify, then retire old writes. Never dual-write independently to two databases. Cross-service assignment eligibility cannot preserve the original shared DB lock protocol without a new consistency design; retain directory/ticket together until reservation or equivalent invariant is approved. No saga framework until a real distributed business transaction exists.

### 17 / Security and privacy


| Boundary | Control |
| --- | --- |
| Broker | Private listeners, TLS, broker-supported SASL or mTLS; no anonymous access outside isolated local development. |
| Producer identity | Ticket relay write ticket topic only; directory relay write directory topic only. |
| Consumer identity | Read approved topic and own group; write only own DLT; no topic administration. |
| Operators | Separate topic admin and replay roles; least privilege, MFA and audited changes. |
| Service REST | Confidential workload client, client credentials or approved workload identity; narrow audience/scopes; no SPA token reuse. |
| Data | No JWT, credentials, email, ticket descriptions or internal notes in events; actor UUID is restricted metadata. |
| Secrets | Secret manager/Kubernetes Secrets with encryption and rotation; no secrets in config.json, logs or images. |

Keycloak/Okta authenticate users; Kafka authentication is a separate workload concern. If broker supports OAuth, configure dedicated broker audience and workload clients; otherwise use approved SASL/mTLS. Verify ACL negative tests for topic, group and DLT. Validate all incoming schemas and enforce message size limits (proposed 64 KiB). Use encrypted storage and backups, restricted DLT access and retention. Synthetic data only. No consumer trusts event payload as authorization proof.

### 18 / Observability and operations


| Signal | Proposed alert / action |
| --- | --- |
| Outbox oldest pending age | Warn >60 s, critical >5 min; inspect relay and broker health. |
| Consumer lag / age | Warn oldest unprocessed >60 s for 5 min; inspect partition skew and failures. |
| DLT / blocked partition | Any new record or blocked partition alerts; triage with event ID and safe error code. |
| Producer failures / ISR | Alert sustained failures or under-replicated partitions; do not lower durability silently. |
| Notification delivery | Track pending age, retry count, failed/unknown outcomes; reconcile provider. |
| SLA scan delay | Warn due unprocessed >60 s; verify scheduler and DB locks. |
| Projection freshness | p95 ≤5 s nominal target; stale >60 s shown in UI. |
| Capacity | Monitor DB outbox bytes, broker disk, consumer DB pool and inbox growth. |

Use Micrometer/Actuator, Prometheus/Grafana, structured Loki logs and OpenTelemetry traces. Propagate correlation ID and trace context across outbox; log event type, ID, partition, offset and safe error code; avoid high-cardinality metric labels and payload logs. Dashboards per group and environment.

#### Recovery objectives

Inherit RPO 24 h / RTO 4 h and R3 availability 99.5% synthetic objective. Broker replication is not backup. Restore drill includes DB snapshots, outbox replay, inbox/offset reconciliation and notification suppression. Document incident runbooks for broker outage, poison event, lag, key rotation and replay. Proposed nominal load test: 50 concurrent users, 10k tickets, 10 events/s sustained for 30 min; validate p95 REST writes ≤1 s excluding external latency.

### 19 / Acceptance criteria and traceability


| ID / requirement | Required evidence |
| --- | --- |
| EDA-01 / FR-04,16 | Rollback leaves no event; successful command commits ticket/history/audit/outbox atomically. |
| EDA-02 / NFR reliability | Broker outage does not lose committed events; recover backlog; capacity guard returns 503 before commit. |
| EDA-03 / ADR-005 | Crash after broker ack before mark yields duplicate but one local effect. |
| EDA-04 / NFR reliability | Crash after consumer commit before offset commit yields one effect; rebalance preserves contiguous offsets. |
| EDA-05 / FR-06,07 | Concurrent updates preserve per-ticket sequence; stale and gap events cannot regress projection. |
| EDA-06 / FR-15 | Creation, assignment, resolution produce unique intents; ambiguous mail outcome handled explicitly. |
| EDA-07 / FR-14,18 | Deadline, pending, reopen, late resolution and concurrent scanner cases produce one breach per cycle. |
| EDA-08 / FR-13,17 | Projection reconciles to source; stale UI indicated; unauthorized counts denied. |
| EDA-09 / NFR security | Unauthorized topic/group access denied; no secrets or sensitive text in events/DLT logs. |
| EDA-10 / NFR reliability | Poison event quarantined durably; DLT outage blocks offset; audited replay does not duplicate effect. |
| EDA-11 / NFR maintainability | Compatible schema fixtures pass; incompatible changes require major migration. |
| EDA-12 / NFR performance | Nominal load, backlog drain, lag, freshness and REST latency measured; restore drill meets targets. |

Use unit domain tests, PostgreSQL/Kafka Testcontainers, real broker integration, fault injection, contract fixtures and UI E2E. No unresolved critical/high security defects. All criteria are planned, not executed.

### 20 / Decisions and implementation gates


| Decision | Rationale / status |
| --- | --- |
| EDA-D01 | Polling outbox over CDC; simpler R2 operations. Proposed. |
| EDA-D02 | Single ticket event topic, six partitions; per-ticket order over per-type topics. Proposed. |
| EDA-D03 | At-least-once delivery + inbox; no distributed exactly-once claim. Inherited ADR-005. |
| EDA-D04 | JSON Schema in repository; registry optional. Proposed. |
| EDA-D05 | Stop ordered partition on unrepaired poison/gap; DLT for diagnosis; deferred store later. Proposed. |
| EDA-D06 | DB deadline scanner over delayed Kafka events; durable SLA state. Proposed. |
| EDA-D07 | Separate notification intent from send; external delivery ambiguity explicit. Proposed. |

#### Required reconciliation before R2 build

Revise DB v0.1 for event sequence allocation, immutable envelope storage, projection watermarks, SLA breach marker and delivery leases/outcomes. Define exact event schemas and notification recipient policy. Approve retention, broker sizing, backlog limits, SLA equality/priority rules and mail provider. Reconcile earlier identity requirements/UI with HLD v0.3; no changes to existing files in this phase.

#### Reference standards and reading

Apache Kafka documentation: https://kafka.apache.org/documentation/
Spring for Apache Kafka reference: https://docs.spring.io/spring-kafka/reference/
JSON Schema: https://json-schema.org/
OpenTelemetry: https://opentelemetry.io/docs/

References are suggested implementation reading, not live-verified version-specific configuration. No runtime tests, broker sizing validation or provider selection completed. Approve design and pin supported versions before implementation.


---

## 3.9 Phase 9 — Testing Strategy and QA Design v0.1

Source: `TicketFlow_Testing_Strategy_and_QA_Design_v0.1.docx`

**TicketFlow**

**Testing Strategy & Quality Assurance Design**

Phase 9  •  TF-QA-001  •  Version 0.1  •  03 December 2026

Draft for review | R1–R3 | Synthetic data only

#### Purpose

Define executable-in-principle verification obligations, test architecture, evidence and release gates. This is a design document, not test implementation or a report of executed tests. The developer implements tests independently.

#### Controlled baselines


| Document | Verification focus |
| --- | --- |
| TF-BRD-001 v0.1 | FR-01–18, NFR-01–10, AC-01–07 |
| TF-UI-001 v0.3 | UX-01–10; responsive screens |
| TF-HLD-001 v0.3 | SPA PKCE, external IdP, modular core, R2/R3 |
| TF-LLD-001 v0.1 | Domain rules, module boundaries, transactions |
| TF-DB-001 v0.1 | Constraints, migrations, concurrency, outbox |
| TF-API-001 v0.1 | 26 R1 endpoints, DTOs, errors, versioning |
| TF-SEC-001 v0.1 | Identity, access, browser and workload security |
| TF-EDA-001 v0.1 | Ordering, outbox, inbox, SLA, replay |

#### Reading map

2 strategy; 3 environments; 4–8 component and contract tests; 9 identity; 10 browser; 11 security; 12 concurrency; 13–14 messaging and SLA; 15 performance; 16 resilience; 17 data; 18–19 traceability; 20 CI; 21 defects and release; 22 decisions. All scenario IDs are planned, not passed.

### 02 / Test strategy and pyramid

Figure 1. Relative test volume, not a mandatory percentage. Prefer fast deterministic tests; retain real infrastructure and browser tests for risks mocks cannot detect.


| Layer | Proposed tools / responsibility |
| --- | --- |
| Unit | JUnit 5, AssertJ, Mockito; domain and application policy |
| Component | Angular TestBed, Material harnesses, HTTP testing utilities; supported runner selected with Angular version |
| Integration | Spring Boot Test, MockMvc, Testcontainers PostgreSQL/Kafka/Keycloak |
| Contract | OpenAPI validation, JSON Schema fixtures; consumer/provider checks |
| E2E / nonfunctional | Playwright, k6 or JMeter, OWASP ZAP baseline, axe-core; manual accessibility review |

Developer owns implementation and evidence; product owner approves workflow acceptance; architecture/security reviewer approves risk exceptions. In this learning project these are review roles, not separate staffing commitments.

### 03 / Environments and execution matrix


| Environment | Dependencies | Purpose |
| --- | --- | --- |
| Local | Disposable PostgreSQL, Keycloak; Kafka only R2; mail sink | Fast feedback, deterministic fixtures |
| PR CI | Pinned Testcontainers images, isolated network and random ports | Unit, component, integration, contract and security negatives |
| Shared QA | Production-like ingress, TLS, Keycloak, PostgreSQL; R2 Kafka | Real browser, CSP/CORS, multi-replica and failure tests |
| Okta sandbox | Separate test tenant/custom API authorization server | Provider compatibility; no production accounts |
| Performance / R3 | Dedicated representative topology; controlled resource limits | Load, failover, restore, rolling deployment |

#### Execution policy

Pin Java, Angular, Spring Boot, browser, database, Kafka and IdP versions after compatibility review. Record image digests, commit SHA, migration version, environment configuration revision and test seed in each report. No dependency on public production services in PR CI. Use health/readiness probes rather than fixed sleeps. Isolate test runs by database, realm/client, topic or group namespace; clean resources even on failure.

Mocks are appropriate for pure domain logic and external email outcomes, but do not substitute for real PostgreSQL constraints, real Kafka offsets or actual IdP token issuance. A missing Docker runtime or Okta tenant blocks the corresponding evidence; never mark skipped tests as passed.

### 04 / Backend unit and domain tests


| ID / setup | Action | Expected result |
| --- | --- | --- |
| U01 / OPEN ticket | Manager assigns eligible team/agent; agent self-claims eligible queue | ASSIGNED; correct actor and assignment; unauthorized variants rejected |
| U02 / lifecycle table | Parameterize every state pair and actor; resolve without summary; reopen without reason | Only charter edges allowed; required reasons enforced; CLOSED terminal |
| U03 / roles | Requester, agent, manager, admin, auditor; overlapping roles | Additive scoped access; admin no implicit ticket content; auditor metadata only |
| U04 / validation | Title 4/5/120/121 chars; description 9/10/4000/4001; whitespace | API bounds 5–120, 10–4000; trimmed input; invalid values rejected |
| U05 / priority | Manager changes priority with/without reason; requester attempts change | Authorized change only with reason; enum validated |
| U06 / SLA clock (R2) | Freeze UTC clock; test each priority, pending, reopen | 4/8/24/72 h; no pause; new cycle on reopen; policy snapshot retained |
| U07 / mapping | Map domain to DTO for requester and auditor | No internal notes, credentials or unauthorized metadata |
| U08 / failure mapping | Simulate policy, validation, stale version and unexpected error | Correct error category; safe message; no persistence on rejected command |

#### Design guidance

Test domain aggregates and policies without Spring context. Inject a controllable clock and ID source. Mock only ports at application-service boundaries; assert outcomes and invariants rather than private methods. Use parameterized tests for role/state combinations and boundary values. Proposed coverage gate: 80% changed-line and 70% changed-branch coverage for business code; review exclusions and critical branches separately.

### 05 / Spring Boot integration and PostgreSQL


| ID / setup | Action | Expected evidence |
| --- | --- | --- |
| I01 / clean PostgreSQL | Run Flyway from empty database; start API | All migrations applied; schema history valid; no ORM auto-DDL |
| I02 / previous release snapshot | Upgrade representative data; run old/new compatible app smoke | No loss; checksums valid; rollback app compatible where promised |
| I03 / constraints | Insert invalid FK, duplicate issuer/sub, duplicate reference, invalid enum via test fixture | Database rejects; no orphan rows |
| I04 / valid create | POST with approved user and idempotency key | 201, Location, version 0; ticket/history/audit/key committed |
| I05 / forced failure | Fail audit or history persistence before commit | Entire command rolls back; no ticket, key or R2 outbox residue |
| I06 / scoped queries | Seed own/other/team tickets; filter, sort, page, dashboard | Stable tie-breaker; counts match same scope/date; no leaked rows |
| I07 / least privilege | Connect using runtime role; attempt DDL and audit modification | Denied; migration role separate; authorized operations succeed |
| I08 / transaction visibility | Read from independent connection before/after commit | No uncommitted data; committed state visible; READ COMMITTED baseline |

Use a real PostgreSQL Testcontainer matching deployment major version. Start with Flyway migrations, not H2 or generated schemas. Use Spring MVC slice tests for controller binding and full application tests for transaction/security behavior. Verify committed data from a separate transaction; avoid test rollback hiding production commit behavior. Capture migration logs and database assertions.

### 06 / Angular component and feature tests


| ID | Scenario | Expected result |
| --- | --- | --- |
| F01 | Load valid, missing, malformed and untrusted runtime config | OIDC initializes only after valid config; fail closed; no token sent |
| F02 | Auth guard and interceptor with allowed/unapproved URLs | Protected route blocked when unauthenticated; bearer only to approved API |
| F03 | Create form invalid/valid, double click, network timeout | Errors focus correctly; draft retained; same key reused for same intent |
| F04 | List filter, sort, page, rapid query changes and Back | Latest response wins; state restored; loading/error/empty distinct |
| F05 | Ticket detail allowed actions, stale version, 403/404 | Controls reflect permissions; reload on 409; no blind overwrite |
| F06 | Dashboard loading, failed request and zero counts | Failure not shown as zero; scope and date consistent |
| F07 | Admin edit, disabled user, logout | No privilege from client state; protected state cleared |
| F08 | R2 attachment and internal note components | Scan pending/rejected/clean distinct; no unauthorized content rendered |

Use Angular TestBed and Material component harnesses; mock HTTP responses at the transport boundary. Verify accessible names, focus, keyboard events and asynchronous state. Avoid testing CSS implementation details or snapshot-only assertions. Select supported unit runner after Angular version pinning; no mandated legacy Karma dependency.

### 07 / API contract verification


| ID | Contract surface | Assertions |
| --- | --- | --- |
| C01 | All 26 R1 operations in TF-API-001 | Method/path, status, required headers, request/response shape, role and scope; positive and negative case per operation |
| C02 | Ticket DTO boundaries | UUID, enum, UTC timestamp, title 5–120, description 10–4000; unknown/malformed fields per approved policy |
| C03 | Pagination and sorting | Default 20, max 100; invalid sort/filter rejected; deterministic tie-breaker; empty page contract |
| C04 | Problem Details RFC 9457 | application/problem+json; type/title/status/detail/instance and documented extensions; no stack traces or secrets |
| C05 | Create idempotency | Required key; same principal/key/body returns same result; changed body 409; expiry 24h proposed |
| C06 | Mutation expectedVersion | Missing/invalid version 400; stale version 409; success returns incremented version |
| C07 | Compatibility | Diff approved OpenAPI baseline; additive optional fields tolerated; breaking changes require version plan |
| C08 | R2 contracts | Attachments, subtasks, SLA, reports/export; validate async status and authorization |

Create a reviewed OpenAPI contract from Phase 6 before implementation. Validate provider responses and Angular consumer fixtures against the same artifact. A mock server can unblock UI development, but real API conformance is a separate gate. Contract changes require coordinated frontend/backend review and updated examples. Record operation-level coverage, not only aggregate test count.

### 08 / End-to-end business workflow

Figure 2. Browser journey uses distinct identities and validates persistence through approved test interfaces.


| ID | Journey / expected result |
| --- | --- |
| E01 | Requester creates incident and service request; unique OPEN references appear in own list. |
| E02 | Manager assigns, agent starts, holds, resumes, resolves; requester disputes then confirms closure; history matches each transition. |
| E03 | Requester comments; unrelated requester direct URL denied; admin-only user cannot view ticket content. |
| E04 | Admin creates/updates team and roles, disables user; audit visible only to authorized auditor. |
| E05 | Dashboard filters reconcile to list; Back preserves search; stale mutation prompts reload and retains draft. |

Use Playwright with separate browser contexts per persona. Do not share auth state between roles. Prefer role-based locators and deterministic fixtures. Capture trace, screenshot and network metadata on failure with token redaction.

### 09 / Keycloak and Okta integration


| ID | Procedure | Expected result |
| --- | --- | --- |
| ID01 | Real Keycloak hosted login using public SPA, code + S256 | Successful callback; state/nonce validated; access token accepted; no client secret |
| ID02 | Alter state, nonce, verifier; replay authorization code | Rejected; no authenticated app state |
| ID03 | Wrong issuer/audience/signature, expired/not-yet-valid, ID token, missing scope | 401 for invalid token; 403 for valid token lacking required scope |
| ID04 | Unbound identity, approved pre-bound profile, disabled profile | Unbound denied; approved activation succeeds; disabled denied even with valid JWT |
| ID05 | Expire token, reload page, logout, IdP outage | Reauthorize per R1 baseline; clear state; no token persistence; safe unavailable UX |
| ID06 | Rotate signing key; unknown key; cached JWKS | New valid key accepted after refresh; unknown key denied; no fail-open |
| ID07 | R2 MFA/recovery; privileged MFA in shared env | Hosted flows enforced; recovery cannot bypass policy |
| ID08 | Repeat ID01–07 in Okta sandbox where applicable | Custom API issuer/audience and scope/scp mapping correct; provider logout verified |

Use a real disposable Keycloak instance and independent DB for integration; test actual browser redirect and token exchange, not password grant shortcuts. Seed realm/client and synthetic identities through restricted setup. Okta custom authorization server licensing and sandbox access are prerequisites; compatibility is not claimed until evidence exists. Verify 15-minute access token, 30-minute idle and 8-hour max session proposals separately from shortened test lifetimes.

### 10 / Browser compatibility and accessibility


| ID | Procedure | Expected result |
| --- | --- | --- |
| UX01 | Chrome and Edge stable; 320, 390, 768, 1024, 1440, 1920 CSS px | No unintended horizontal overflow; core actions usable; responsive navigation |
| UX02 | Keyboard-only login, list, form, detail, dialog and admin | Logical focus order; visible focus; escape and focus restoration |
| UX03 | 200% zoom and reflow at 320 CSS px | No loss of content or controls; allowed data-table scrolling only |
| UX04 | Automated axe scan plus manual screen-reader review | WCAG 2.2 AA target; labels, headings, status announcements, contrast |
| UX05 | Slow API, offline, 401/403/404/409/503 | Accessible feedback; no stale protected data; safe retry; draft preserved where safe |
| UX06 | R2 file upload and report progress | Accessible progress and error states; authorized download only |

Run Chromium and actual Edge channel where available; emulated viewports are not a substitute for physical device checks if mobile support is expanded. Test browser history, deep links and reload. Measure usable ticket list separately from API latency; HLD proposes 2 seconds under agreed conditions. Record viewport, zoom, browser version and accessibility findings. Automated checks alone do not establish WCAG conformance.

### 11 / Security verification


| ID | Attack / negative test | Expected result |
| --- | --- | --- |
| S01 | Cross-requester/team IDs, list filters, history, comments, dashboard and export | No disclosure; hidden object 404; scoped counts |
| S02 | Admin-only, auditor, agent and requester attempt forbidden commands; mass assignment | 403 or hidden 404; no privilege escalation or mutation |
| S03 | Disable account or revoke membership with valid token; last-admin removal | Subsequent access denied; last active admin protected; audit recorded |
| S04 | Unapproved origin preflight/actual request; credentialed cross-origin; CSP violation | Exact allowlist; no API cookies; CSP enforced; no unauthorized token transfer |
| S05 | Stored/reflected XSS, injection strings, malformed JSON, oversized payload | Encoded output; parameterized queries; bounded input; safe errors |
| S06 | Inspect browser storage, logs, traces, config and artifacts | No persisted access/ID tokens, credentials, sensitive payloads or secrets |
| S07 | Rate-limit abuse, dependency/container scan, secret scan, DAST | Bounded response; 429 where configured; no unresolved high/critical findings |
| S08 | R2 upload malicious/oversize/wrong type; access pending file | Quarantine; rejected download; authorized clean file only |
| S09 | R2/R3 unauthorized Kafka topic/group and service audience/scope | Denied; no end-user tokens in events; least privilege |

Run security probes only against owned synthetic test environments. Use OWASP ASVS/API Security Top 10 as review checklists, not certification claims. Verify security headers at actual ingress. Redact evidence; security defects follow restricted reporting and cannot be waived if high/critical.

### 12 / Concurrency and transaction scenarios


| ID | Race | Expected invariant |
| --- | --- | --- |
| R01 | Two same-version assignments or transitions | Exactly one commit; one 409; one history version and audit effect |
| R02 | Comment versus closure at same version | One wins; no comment committed after closure |
| R03 | Concurrent create with identical key/body | One ticket and one initial history; both successful results identify same ticket |
| R04 | Same key, different body | One accepted intent; other 409; no duplicate |
| R05 | Disable or remove membership versus assignment | No newly committed invalid assignment; stable lock ordering; documented existing-assignment policy |
| R06 | Two admins attempt last-admin removal | At least one active admin remains; losing operation rejected |

Use independent connections and synchronization barriers; repeat races with bounded timeouts and capture transaction outcomes. Do not use arbitrary sleeps to manufacture ordering. Test both possible winners and rollback paths. Existing assignment remediation after deactivation requires approved policy.

### 13 / Kafka Testcontainers and failure recovery


| ID | Fault injection | Expected result |
| --- | --- | --- |
| K01 | R2 command rollback before commit | No outbox or event; successful command commits all records |
| K02 | Broker unavailable during committed command | REST succeeds while capacity permits; outbox retained; 503 before commit when guard trips |
| K03 | Relay crashes after broker ack before PUBLISHED mark | Same event ID may republish; one local consumer effect |
| K04 | Consumer crashes after inbox/effect commit before offset commit | Redelivery deduplicated; offset eventually advances |
| K05 | Consumer crashes before DB commit | No partial effect; event retried |
| K06 | Rebalance with in-flight work | No offset beyond contiguous completed records; no lost effects |
| K07 | Poison event and DLT unavailable | No offset advance past failed record; alert; durable quarantine required |
| K08 | Duplicate, stale and sequence-gap events | No regression; gap blocks ordered processing until repaired |
| K09 | Replay approved DLT record | Same event ID; audited operator action; no duplicate local effect |

Use Kafka Testcontainers with KRaft-compatible pinned broker plus PostgreSQL; provision topics explicitly and use unique consumer groups. Assert keys, partition, offsets, event IDs, sequence, inbox rows and effects. Use bounded polling for eventual assertions. Single broker cannot prove RF3/min ISR2 durability; verify multi-broker failures in shared QA. Preserve diagnostic logs before cleanup.

### 14 / SLA, notifications and projections


| ID | Setup and action | Expected result |
| --- | --- | --- |
| A01 | Create each priority; advance controllable UTC clock to just before/at/after deadline | Correct snapshot; one breach per cycle when due; no early breach |
| A02 | PENDING ticket; resolve before/after deadline; reopen | No pending pause; late resolution preserves breach; reopen new cycle |
| A03 | Two SLA scanners race with resolution | One durable breach marker per cycle; consistent deadline decision; outbox atomic |
| A04 | Change SLA policy after ticket creation | Existing snapshot unchanged; new tickets use new policy version |
| A05 | Creation, assignment, resolution events delivered twice | One logical notification intent per event/recipient/template |
| A06 | Mail timeout after possible acceptance; worker lease expires | Ambiguous outcome recorded; provider idempotency or manual reconciliation; no exactly-once claim |
| A07 | Projection delayed, gap, duplicate, rebuild | Freshness shown; stale >60 s flagged; source reconciliation and scoped counts |
| A08 | Schema adds optional field; incompatible required change | Compatible consumers pass; breaking change blocked until major migration |

Use synthetic mail sink and controllable provider adapter; never send real mail. Verify 30-second scheduler interval and proposed p95 projection freshness ≤5 s under nominal load. Test projection bootstrap from consistent snapshot and watermark, including events arriving during rebuild. R2 schema additions must be approved before these tests are implemented.

### 15 / Performance and capacity testing


| Measure | Workload / pass criterion |
| --- | --- |
| API latency | 50 concurrent synthetic users, 10,000 tickets; p95 reads ≤500 ms, writes ≤1 s; exclude external IdP/email latency, report separately |
| UI latency | Usable list ≤2 s proposed; record network/device profile and rendering time |
| Load profile | Proposed 70% list/detail/dashboard reads, 30% create/assignment/comment/transition writes; valid scoped identities and realistic state mix |
| Run design | 5 min warmup, 10 min ramp, 30 min steady, 5 min cooldown; repeat three times; report per-run and endpoint percentiles |
| Errors | Proposed unexpected error rate <1%; expected negative tests excluded and reported separately; no data loss |
| R2 messaging | p95 projection freshness ≤5 s nominal; lag and oldest outbox age; backlog drain after outage; no missing effects |
| Stress / soak | Increase load until saturation; 2-hour nominal soak proposed; identify CPU, memory, DB pool, GC and lag bottlenecks |

Use k6 or JMeter with synthetic users and tokens obtained through approved test flow. Measure client-observed API latency including application security and DB time. Record request count, throughput, p50/p95/p99, errors, hardware, replica count, DB indexes and dataset seed. Do not average percentiles. Compare against a pinned baseline; investigate regressions even if absolute targets pass. Load-test only isolated authorized infrastructure.

### 16 / R3 resilience and operational testing


| ID | Exercise | Acceptance evidence |
| --- | --- | --- |
| O01 | Kill API pod during request; rolling deployment | Readiness removes unhealthy pod; safe retry; no partial write or duplicate ticket |
| O02 | Database disconnect/restart | Bounded timeout; safe 503 where applicable; recovery without corrupt state |
| O03 | Kafka broker loss in RF3/min ISR2 topology | Durability and availability match configured quorum; recover lag; no silent loss |
| O04 | Restore encrypted backup into isolated environment | RPO ≤24 h, RTO ≤4 h; verify ticket/history/audit and R2 metadata; record timestamps |
| O05 | Keycloak restore / signing key rotation; Okta outage | Separate IdP recovery verified; provider dependency documented; no fail-open |
| O06 | Synthetic monitoring over monthly window | 99.5% proposed availability; define eligible requests, denominator and exclusions before measurement |
| O07 | Trace create → outbox → consumer; force alert | Correlation propagated without secrets; actionable alert and runbook evidence |
| O08 | Extract reporting/notification service; cutover and rollback | No dual ownership; watermark reconciled; scoped API results; rollback plan verified |

RTO begins at declared recovery start and ends at verified service restoration; RPO measures latest recoverable committed data against incident point. A short test cannot prove monthly availability. Deployment architecture in Phase 10 will finalize topology, monitoring and recovery runbooks.

### 17 / Test data and evidence management


| Fixture | Minimum content |
| --- | --- |
| Identity | Two requesters, two agents in distinct teams, manager per team, admin-only, auditor, multi-role user, disabled/unbound user, last active admin case |
| Ticket | Incident and service request; all statuses/priorities; assigned/unassigned; public/internal notes; multiple equal sort timestamps |
| Boundary | Min/max field lengths, malformed IDs, duplicate keys, stale versions, UTC deadline edges, inactive category/team |
| Performance | 10k deterministic tickets across teams, realistic history/comments and skew; 50 distinct active users |
| R2 events | Stable event IDs, sequence gaps, duplicates, unknown schema, poison payload, notification timeout, SLA cycles |
| R3 recovery | Known backup marker, expected counts/checksums, isolated restore target |

Generate synthetic data only; never copy production identities, customer records or credentials. Use deterministic seeds and fixed clocks for correctness tests; randomize only with recorded seed. Reset or isolate state per test; do not share mutable fixtures across parallel runs. Store secrets in CI secret manager; redact tokens and payloads from logs, screenshots and traces. Proposed test artifact retention 30 days, distinct from 90-day business audit retention; security evidence restricted.

#### Evidence record

Each result includes test ID, requirement IDs, release, commit, environment, fixture seed, expected/actual result, timestamp, status (pass/fail/blocked/not run), artifact link and defect ID. Retain signed release summary and approvals separately from transient logs.

### 18 / Requirements traceability — functional


| Requirement / release | Planned scenarios | Acceptance focus |
| --- | --- | --- |
| FR-01 R1 | ID01–05, E01, F01–02 | Hosted login, activation, logout |
| FR-02 R1 | U03, S01–03, ID03 | Scoped role and object access |
| FR-03 R1 | E04, ID04, R05–06 | Users, teams, offboarding |
| FR-04 R1 | U04, I04–05, C05, E01 | Create, unique reference |
| FR-05 R1 | I06, E03, S01 | Scoped detail/history |
| FR-06 R1 | U01, E02, R01, R05 | Eligible assignment |
| FR-07 R1 | U02, U05, E02, R01–02 | Lifecycle, priority, version |
| FR-08 R1 | I06, F04, C03 | Search, filter, sort, page |
| FR-09 R2 | ID07–08 | Hosted MFA/recovery |
| FR-10 R1 | E03, R02, I05 | Public comments |
| FR-11 R2 | F08, C08, S01 | Internal notes, subtasks |
| FR-12 R2 | F08, S08, UX06 | Attachment quarantine |
| FR-13 R1 | I06, F06, E05 | Scoped dashboard |
| FR-14 R2 | U06, A01–04 | SLA deadline and breach |
| FR-15 R2 | A05–06, K03–04 | Notification dedup |
| FR-16 R1 | I05, I07, E04, S03 | Atomic audit, restricted access |
| FR-17 R2 | A07, C08, S01 | Scoped reports/export |
| FR-18 R2 | A04, E04, C08 | Versioned configuration |

All FRs mapped; execution status is NOT RUN. Expand each mapped scenario into concrete cases per endpoint, role, state and release. R2 cases do not block R1 unless they cover a shared invariant.

### 19 / Requirements traceability — quality and design


| Baseline | Planned evidence |
| --- | --- |
| NFR-01 performance | Section 15; API-08, SEC-09, EDA-12 |
| NFR-02 security | ID01–08, S01–09; SEC-01–12 |
| NFR-03 reliability | I04–05, R01–06, K01–09; DB-05, EDA-01–05/10 |
| NFR-04 availability | O06; monthly R3 synthetic evidence |
| NFR-05 recovery | O04–05; R3 restore report |
| NFR-06 accessibility | UX01–06; manual WCAG review |
| NFR-07 observability | O07, K02/K07; metrics and trace evidence |
| NFR-08 maintainability | I01–02, C01/C07, A08; CI gates |
| NFR-09 privacy | S06, section 17; audit retention test |
| NFR-10 compatibility | UX01–03; Chrome and Edge |
| BR-01–06 / AC-01–07 | E01–05, ID04, S01, A01–07, I05; product acceptance |
| UX-01–10 / LLD-01–07 | F01–08, E01–05, UX01–06, U01–08, R01–06 |
| DB-01–07 / API-01–09 | I01–08, C01–08, R01–06, ID01–08, section 15 |
| EDA-01–12 | K01–09, A01–08, S09, O03, section 15 |

Design IDs grouped here are coverage families, not one-to-one equivalence. Maintain a case-level traceability register in the repository linking each acceptance assertion to actual test IDs and evidence. No requirement may be marked verified solely because it appears in this matrix.

### 20 / CI/CD quality gates


| Stage | Required checks | Gate |
| --- | --- | --- |
| Developer / PR | Format/lint, compile, unit/component, changed coverage, secret scan | All required checks pass; review approved |
| PR integration | PostgreSQL migrations, API contracts, security negatives, R2 Kafka tests | No failing mandatory tests; no skipped critical cases |
| Main build | Immutable image, dependency/SBOM/container scan, full regression | No unresolved high/critical vulnerabilities; signed evidence |
| QA deployment | Smoke, real Keycloak E2E, responsive/accessibility, DAST, R2 failure suites | All release-critical scenarios pass |
| Release candidate | Performance, Okta compatibility if claimed, R3 restore/failover | Targets met; required approvals and rollback evidence |
| Post-deploy | Synthetic smoke, error/latency/lag checks | Promote or rollback application; no unsafe schema downgrade |

Proposed thresholds: 80% changed-line / 70% changed-branch coverage; 100% mandatory scenario pass; zero unresolved critical/high security findings and severity 1/2 defects. Coverage is not a substitute for meaningful assertions. Quarantine flaky tests only with owner, defect, expiry and replacement evidence; critical quarantined tests block release. Retry for diagnosis, not to hide failure.

Publish JUnit/Angular/Playwright reports, contract diff, migration results, scan summaries and performance evidence tied to commit and image digest. Use branch protection and required checks. Deployment tooling and exact pipeline stages will be finalized in Phase 10.

### 21 / Defect management and release acceptance


| Severity | Definition / disposition |
| --- | --- |
| S1 critical | Data loss, security compromise, complete outage; stop release, immediate triage |
| S2 high | Core workflow blocked, incorrect authorization or major integrity issue; stop release |
| S3 medium | Noncritical functionality degraded with workaround; documented risk approval and target fix |
| S4 low | Cosmetic or minor usability; backlog with owner |

Lifecycle: New → Triaged → Assigned → Fixed → Retest → Closed; reopen on failed retest. Record reproducible steps, expected/actual, environment, severity, priority, evidence, affected requirements and regression test. Restrict security details. Product owner and architecture reviewer approve any S3/S4 exception with expiry; no high/critical security waiver.


| Release | Exit criteria |
| --- | --- |
| R1 | FR-01–08,10,13,16 and applicable NFRs verified; all critical journeys, scoped authorization, migration and performance gates pass; Keycloak real login; Okta claim only after ID08 |
| R2 | R1 regression plus FR-09,11–12,14–15,17–18; Kafka fault, SLA, mail, projection, attachment and MFA gates pass; schema additions approved |
| R3 | R2 regression plus deployment, multi-broker resilience, restore, observability and security workload tests; availability measurement plan approved |

Entry criteria: approved design and contracts, testable build, synthetic fixtures, environment readiness and known dependencies. Exit: traceability evidence, defect disposition, release notes, rollback plan and sign-off. If a required environment is unavailable, mark release gate blocked rather than silently passing.

### 22 / Decisions and implementation prerequisites


| Decision | Status / impact |
| --- | --- |
| QA-D01 | Proposed JUnit/AssertJ/Mockito, Angular supported runner, Playwright, Testcontainers, k6 or JMeter; pin versions before build. |
| QA-D02 | Proposed coverage, error rate, load mix, duration, artifact retention and severity gates; approve before CI enforcement. |
| QA-D03 | API v0.1 title 5–120 supersedes LLD/DB 150 maximum at API boundary; DB capacity remains 150; reconcile documents. |
| QA-D04 | Use SEC v0.1 pre-bound approved identity workflow; earlier invitation/activation screens and restricted binding API need reconciliation. |
| QA-D05 | R2 DB additions: event sequence, watermarks, breach markers, delivery leases; approve migration before Kafka tests. |
| QA-D06 | Okta sandbox/licensing, browser versions, infrastructure sizing, existing assignment remediation and SLA policy defaults remain open. |
| QA-D07 | No tests executed; all scenarios planned. Actual coverage, compatibility, performance and security claims require evidence. |

#### Reference standards

RFC 9457 Problem Details; RFC 7636 PKCE; OpenID Connect Core; WCAG 2.2 AA; OWASP ASVS and API Security Top 10; PostgreSQL, Spring Boot, Angular, Kafka, Testcontainers, Keycloak, Okta and Playwright official documentation for pinned versions. These are design references, not claims of current certification.

#### Next deliverable

TF-DEP-001: Deployment Architecture and CI/CD Design. Define local Compose, Kubernetes topology, environment promotion, Helm, secrets, ingress, database migration jobs, observability, backup and rollback. Then translate the approved designs and test IDs into implementation backlog and acceptance stories.


---

## 3.10 Phase 10 — Deployment Architecture and CICD Design v0.1

Source: `TicketFlow_Deployment_Architecture_and_CICD_Design_v0.1.docx`

**TicketFlow**

### Deployment Architecture & CI/CD Design

TF-DEP-001  |  Version 0.1  |  03 December 2026  |  Draft for approval

Enterprise Service Management Platform • Phase 10

#### Purpose

Define a reproducible local-to-cloud delivery architecture, operational controls and release evidence. This is a design specification, not executable configuration. The developer implements and verifies each control.

#### Controlled baselines


| Document | Version | Deployment implication |
| --- | --- | --- |
| TF-BRD-001 | 0.1 | Release scope, latency, recovery objectives |
| TF-UI-001 | 0.3 | Responsive SPA and hosted login |
| TF-HLD-001 | 0.3 | External IdP, runtime JSON, no BFF |
| TF-LLD-001 | 0.1 | Modular backend and transaction boundaries |
| TF-DB-001 | 0.1 | PostgreSQL ownership and Flyway |
| TF-API-001 | 0.1 | Versioned API and conflict semantics |
| TF-SEC-001 | 0.1 | JWT, TLS, scopes and workload identities |
| TF-EDA-001 | 0.1 | Kafka, outbox, inbox and recovery |
| TF-QA-001 | 0.1 | Test evidence and release gates |

Authority: HLD v0.3 and security design supersede earlier custom identity assumptions. Existing documents are unchanged. All sizing, environment names and tooling defaults below are proposed unless inherited.

### 02 / Environment and release strategy


| Environment | Topology and purpose | Promotion control |
| --- | --- | --- |
| Local | Compose; single developer; synthetic fixtures; optional Kafka profile | Developer tests; no shared credentials |
| CI | Disposable Testcontainers; isolated per run | PR checks; no persistent data |
| Dev | Shared Kubernetes namespace; small replicas | Automatic from protected main after gates |
| QA | Isolated namespace and database; real Keycloak test realm | Integration, E2E, contract and security evidence |
| Stage | Production-like topology and workload; isolated IdP | Manual approval; migration and rollback rehearsal |
| Prod-like | Dedicated cluster or isolated project; synthetic data only | Approved digest and change record |

R1 requires Compose and automated builds; R2 adds Kafka and workers; R3 adds Kubernetes, recovery drills and optional extraction. A shared cluster is acceptable for dev/QA only with quotas, network policies and separate identities. Never reuse production credentials or copy real customer data.

#### Environment inventory

Track cluster/context, namespace, domain, issuer, API audience, database endpoint, secret references, image digests, chart version, migration version, owner and expiry date. Maintain a deployment record per promotion.

#### Cost control

Default to local Compose and local Kubernetes. Require explicit budget approval before provisioning GKE, managed databases or public load balancers. Set budget alerts and teardown dates; alerts are not spending caps.

### 03 / Docker image architecture


| Artifact | Build and runtime contract |
| --- | --- |
| Angular SPA | Pinned Node builder and lockfile; production bundle copied to unprivileged NGINX runtime; static assets immutable; config.json mounted at runtime. |
| Spring Boot API | Pinned Java 21 build/runtime; layered artifact; non-root JVM; writable temporary directory only; no build credentials in layers. |
| Workers (R2) | Reuse application artifact with explicit worker role only if startup and permissions are isolated; otherwise separate image. |
| Keycloak | Pinned upstream image or reviewed optimized derivative; no embedded realm secrets. |
| Migration runner | Same application release migration resources; dedicated entrypoint/artifact and database migration identity. |

Build once per commit, tag with commit SHA and release version, promote by digest. Generate SBOM and provenance; scan dependencies and final image, sign or attest artifact, verify before deployment. Pin base images and rebuild for security patches. Registry retention must preserve active and rollback digests.

#### Container runtime

Use non-root, dropped capabilities, read-only root filesystem where supported, default seccomp, no privileged mode or host mounts. Configure graceful SIGTERM handling. Logs go to stdout/stderr; secrets are injected at runtime, never build arguments. JVM memory must leave headroom for native memory and threads.

### 04 / Local Docker Compose topology

Figure 1. Local logical network; browser-visible issuer must match JWT issuer. Internal DNS is not a browser URL.

Expose only SPA and IdP on loopback by default; API and database stay on private Compose network. Use separate database credentials and volumes for TicketFlow and Keycloak, even if sharing a PostgreSQL instance. Start dependencies using health checks and bounded application retries; run migration before API readiness. R2 profile adds single-broker Kafka and Mailpit; no real email delivery. Reset only disposable volumes after explicit confirmation.

### 05 / Kubernetes deployment topology

Figure 2. Shared environment topology. Okta is external SaaS; no IdP database is deployed for Okta.

Use ClusterIP services and DNS discovery; no Eureka. Deploy SPA and API independently, with two replicas in stage/prod-like where capacity allows. Use separate service accounts, namespace quotas, topology spread and disruption budgets. PostgreSQL and Kafka require durable storage and operational ownership; prefer managed services or mature operators over hand-built StatefulSets. Network policy denies traffic by default and explicitly allows DNS, ingress, database, IdP JWKS and authorized broker flows.

### 06 / Helm packaging and configuration


| Chart area | Design responsibility |
| --- | --- |
| Application chart | SPA/API Deployments, Services, service accounts, probes, HPA, PDB and network policy |
| Ingress resources | Host, path routing, TLS reference; controller-specific settings isolated |
| Runtime config | Public SPA ConfigMap, API non-secret configuration, checksum-driven rollout |
| Migration release | Explicit pre-deploy Job; separately observable and gated |
| R2 worker chart | Relay, notification, reporting and scheduler workloads; per-role identities |
| Infrastructure charts | Separate lifecycle for Keycloak, Kafka and monitoring; database operator only if selected |
| Environment values | Non-secret overrides; validated against chart schema; no credentials |

Pin chart dependencies and image digests. Render and validate manifests in CI; policy-check resource limits, privileged settings, namespace and secret references. Diff desired versus live state before promotion. Helm release history is not a database rollback mechanism. Avoid uninstalling stateful dependencies as part of application rollback.

#### Configuration precedence

Versioned chart defaults → environment overrides → approved deployment parameters. Secrets come from the secret store. Record the resolved non-secret configuration hash and artifact digest. Reject unknown or missing mandatory values.

### 07 / GitHub Actions delivery pipeline

Figure 3. Artifact promotion pipeline; no rebuild between environments.

Use GitHub-hosted runners for builds and approved network-restricted runners or a pull-based deployment agent for private clusters. PRs from forks receive no deployment secrets. Pin third-party actions to reviewed commit SHAs. Use least-privilege job permissions, protected environments and short-lived OIDC federation where supported. Serialize deployments per environment; cancel obsolete CI runs, not active migrations.

Archive test reports, scan results, SBOM, provenance, migration logs, smoke evidence and approval records. Registry and cluster credentials must not appear in logs.

### 08 / CI/CD quality gates and promotion


| Gate | Required evidence / failure action |
| --- | --- |
| PR | Unit/component, lint, contract and integration tests; changed-line ≥80%, changed-branch ≥70% proposed; reject failures. |
| Build | Reproducible lockfiles, SBOM, signed digest, zero unresolved high/critical security findings; quarantine failing artifact. |
| Pre-deploy | Manifest policy, environment config validation, migration compatibility, backup status and capacity check. |
| Post-deploy | Readiness, smoke login, ticket create/read, audit, scoped access; R2 outbox and consumer health. |
| Stage | 50 users / 10k tickets, p95 reads ≤500 ms and writes ≤1 s; R2 reporting p95 ≤5 s; rollback rehearsal. |
| Release | All mandatory tests pass; no S1/S2 defects; approval and recovery evidence; no unapproved breaking contracts. |

Apply TF-QA-001 gates by release. Security exceptions cannot silently bypass the zero-high/critical baseline; any proposed change requires explicit risk acceptance and baseline revision. Store evidence against commit, digest, chart, environment and test data version.

#### Release record

Record change owner, scope, migration IDs, prior digest, canary criteria, rollback triggers, start/end times, incident links and approver. Do not promote if evidence is missing or stale.

### 09 / Runtime JSON and identity deployment


| Configuration | Contract |
| --- | --- |
| SPA public config | environment, issuer, clientId, redirectUri, postLogoutRedirectUri, responseType, scope, apiBaseUrl, requireHttps, featureFlags; no secrets. |
| Serving behavior | Read-only ConfigMap mounted as config.json; no-store response; load before OIDC initialization; hashed static assets cacheable. |
| Validation | Reject malformed config, unexpected issuer/API origin or non-HTTPS outside local; fail closed with safe error screen. |
| Backend | Independently configured trusted issuer, audience ticketflow-api and scopes; never trust SPA configuration for authorization. |
| Keycloak | Per-environment realm/client; public SPA, PKCE S256, exact redirects; private admin endpoint; separate database and backup. |
| Okta | External tenant/custom API authorization server; confirm licensing, issuer, audience, scopes and logout; no local IdP deployment. |

Use same-origin API routing where possible. Runtime config changes are reviewed like releases; restart or roll pods to avoid mixed configuration and verify browser cache behavior. Keep redirect URI and issuer stable during rollouts. Use memory-only tokens, reauthorization on expiry, current application account checks and approved issuer+subject binding. No custom authorization server or BFF.

### 10 / PostgreSQL and Kafka infrastructure


| Component | Local | Shared / production-like |
| --- | --- | --- |
| PostgreSQL | Single instance; separate databases and roles | Managed HA preferred; private endpoint, TLS, backups/PITR; separate IdP database |
| TicketFlow schemas | directory, ticket, audit | Same ownership; separate migration role; runtime least privilege |
| Kafka R2 | Single KRaft broker; RF1 | Three brokers across failure domains; RF3, min ISR2, acks all; dedicated controller quorum or managed equivalent |
| Topics | Explicit creation; synthetic data | Ticket 6 partitions, directory 3; 7-day retention; DLT 14 days; ACL per group |
| Storage | Named disposable volumes | Encrypted durable disks; capacity alerts; no ephemeral data volumes |

Kafka is not the transactional source of truth. Preserve outbox and inbox state in PostgreSQL; 30-day inbox retention proposed. Disable automatic topic creation in shared environments. Partition changes require ordering and migration review. Broker outages must not block committed ticket writes when database is healthy; monitor backlog and bound storage.

Use connection pools sized across all replicas, including migration and administrative headroom. Monitor database connections, locks, replication lag, disk and backup age. Never expose PostgreSQL or Kafka publicly.

### 11 / Ingress, TLS and secrets


| Control | Specification |
| --- | --- |
| Ingress | Route / to SPA and /api/v1 to API without rewriting contract; SPA fallback must not intercept API errors. |
| TLS | Trusted certificates, automatic renewal, HTTPS redirect, HSTS after validation; re-encrypt internal traffic where required. |
| Browser | CSP, exact CORS allowlist if cross-origin, no wildcard credentials, no tokens in URLs or logs. |
| Secrets | External secret manager or encrypted Kubernetes secrets with strict RBAC; separate credentials per environment and workload. |
| Workload access | Short-lived federation where available; Kafka TLS/SASL and ACLs; database roles scoped to owned schemas. |
| Rotation | Overlap old/new credentials where supported, roll workloads, verify access, revoke old credentials and audit. |

Restrict management endpoints to monitoring networks; expose only minimal health status. Disable public Keycloak admin console access; require privileged MFA. Do not put secrets in Helm values, Git, ConfigMaps, image layers or CI artifacts. Apply network policies and admission controls; encrypt backups and restrict restore privileges.

#### Certificate failure

Alert before expiry, verify DNS and issuer status, renew and test full chain. Do not disable TLS verification to restore service.

### 12 / Resource sizing, health and scaling


| Workload | Initial request / limit (CPU, memory) | Scaling |
| --- | --- | --- |
| SPA | 100m / 250m; 128 / 256 MiB | 2 replicas; CPU HPA 2–4 |
| API | 500m / 1 CPU; 768 / 1536 MiB | 2 replicas; CPU HPA 2–6 |
| Keycloak | 500m / 2 CPU; 1 / 2 GiB | 2 replicas only with supported clustering |
| R2 worker | 250m / 1 CPU; 512 / 1024 MiB | 1–6 per ticket consumer group; lag based |
| Migration Job | 250m / 1 CPU; 512 / 1024 MiB | Single active job; no HPA |

Illustrative stage starting points, not benchmarked. Set JVM heap below memory limit, reserve native headroom, verify CPU throttling and GC. Size database/broker separately from load tests. HPA CPU target 70% proposed; stabilization window 5 minutes for scale-down. Cap API replicas by total DB connection budget.


| Probe | Behavior |
| --- | --- |
| Startup | Allow JVM initialization; proposed 120-second budget; failure restarts container. |
| Readiness | API can serve requests and required DB available; Kafka outage alone does not fail ticket API readiness. |
| Liveness | Process health only; avoid external dependency checks causing restart storms. |
| Shutdown | Remove readiness, drain HTTP and consumer work, commit only durable offsets; proposed 60-second grace. |

Use PDB and topology spread for voluntary disruption; they do not guarantee availability during node failures.

### 13 / Flyway migration and release sequencing

Figure 4. Database-first compatible deployment.

Use dedicated migration identity and immutable migration artifact. Validate checksum/history, acquire Flyway lock, set bounded lock and execution timeouts, and capture logs. API startup validates schema but does not perform shared-environment DDL. On failure stop promotion; inspect partial changes and recover via reviewed forward fix or restore. Never automatically repair history or run clean in shared environments.

Use expand–migrate–contract: add compatible structures, deploy dual-compatible application, backfill in bounded batches, verify, then remove obsolete fields in a later release after rollback window closes. Test clean install and upgrade from prior release. Preserve audit and identity data.

### 14 / Rolling, canary and rollback


| Strategy | Design |
| --- | --- |
| Rolling | Default for stateless SPA/API; max unavailable 0, max surge 1 proposed; readiness and capacity gate. |
| Canary | Optional ingress/controller weighted routing; 5% → 25% → 50% → 100%, each 10 min minimum and sufficient traffic; otherwise synthetic verification. |
| Worker rollout | No HTTP traffic split; coordinate consumer group rebalance, compatible event schemas and graceful drain. Do not duplicate side effects using parallel groups. |
| Rollback | Stop rollout, restore previous image digest/chart/config; verify schema compatibility, smoke and lag. Forward fix if migration incompatible. |

Canary abort triggers: sustained error rate above 1% or baseline +0.5 percentage points, p95 latency beyond inherited targets, failed authorization smoke, readiness failure or growing outbox lag. Thresholds proposed; compare equivalent traffic and minimum sample size. Any security/data-integrity regression aborts immediately.

Keep prior SPA assets available through rollout to avoid stale browser chunk failures; maintain API backward compatibility. Rollback never reverses committed business data or already-sent emails. Record incident and reconcile affected records.

### 15 / Observability architecture

Figure 5. Metrics, logs and traces with independent retention.

Use Micrometer/Actuator metrics and OpenTelemetry propagation across HTTP and Kafka headers. Correlate request ID, trace ID and event ID; never log JWTs, credentials, ticket descriptions or sensitive payloads. Use low-cardinality labels (service, environment, route template, status); IDs belong in structured logs, not labels. Protect dashboards with RBAC and TLS. Proposed retention: logs 30 days, metrics 15 days, traces 7 days; audit retention remains separate at 90 days.

### 16 / Monitoring and alert design


| Signal | Proposed alert / action |
| --- | --- |
| API availability | Synthetic login and ticket read fail twice; investigate edge, IdP, API and DB. |
| Latency / errors | p95 exceeds 500 ms read or 1 s write for 10 min; 5xx >1% for 5 min; inspect traces and saturation. |
| Database | Connections >80% budget, disk >75%, replication lag or backup age >24h; investigate pool and storage. |
| Kafka | Under-replicated partitions or ISR below minimum; investigate broker/storage; do not weaken durability. |
| Outbox | Oldest pending >60s for 5 min; inspect relay, broker and DB locks. |
| Consumer | Lag rising 10 min or reporting freshness p95 >5s; inspect processing and scale within partition count. |
| SLA / DLT | Scheduler heartbeat missing >90s or new DLT records; investigate and quarantine/replay with approval. |
| Kubernetes | Crash loops, OOM, pending pods, certificate expiry <14 days; inspect events and resource pressure |

Dashboards: service RED (rate, errors, duration), infrastructure USE (utilization, saturation, errors), Kafka lag/outbox age, business SLA and notification outcomes. Define alert owner, severity, routing, deduplication and runbook link. Test alerts using synthetic failures. Monthly availability objective 99.5% for R3; define successful eligible requests and report planned exclusions explicitly.

### 17 / Backup, recovery and disaster recovery


| Asset | Protection and restore |
| --- | --- |
| TicketFlow DB | Daily encrypted backup plus WAL/PITR where available; restore to isolated instance; validate ticket/history/audit counts and constraints. |
| Keycloak DB | Independent backup and realm/client configuration; restore consistent identity mapping; protect signing keys and secrets. |
| Kafka | Replication for availability, not backup; retain events and outbox; archive if recovery horizon exceeds retention. |
| Attachments R2 | Encrypted object storage, versioning and lifecycle; reconcile metadata with objects after restore. |
| Configuration | Git/chart history, registry digests, secret store recovery and infrastructure inventory. |

Inherited RPO ≤24 hours and RTO ≤4 hours are R3 demonstration objectives, not measured guarantees. Restore sequence: declare incident, isolate writes, select recovery point, restore DB and IdP, verify identity bindings, deploy compatible artifacts, reconcile outbox/inbox and consumer offsets, validate business flows, reopen traffic. Do not blindly replay notifications; external delivery may already have occurred.

Run quarterly restore drill proposed, record actual RPO/RTO and evidence. Retain backups 30 days proposed, with separate access controls and deletion policy. Verify recovery of audit records and account status before accepting traffic.

### 18 / Optional GCP GKE architecture

Figure 6. Optional GCP target; service availability, region and pricing require verification.

Use separate GCP projects for nonproduction and production-like if funded, private networking, restricted control-plane access, Workload Identity Federation for GKE and GitHub OIDC federation. Prefer Cloud SQL with private connectivity and HA for production-like tests; use supported connector or TLS connection design. Use Artifact Registry and Secret Manager. Choose GKE Autopilot or Standard after evaluating operator/storage requirements; managed Kafka is optional and must meet security and partition requirements.

Budget approval precedes provisioning. Evaluate regional egress, NAT, load balancer, persistent disks, database HA, broker and telemetry costs. Tear down unused clusters and verify deletion of billable resources.

### 19 / Operational runbooks


| Incident / trigger | Triage, mitigation and verification |
| --- | --- |
| API 5xx / latency | Check rollout, ingress, traces, DB pool and locks; stop promotion; scale only if capacity permits; restore prior digest if compatible; smoke ticket flow. |
| Pod crash / OOM | Inspect events, previous logs and limits; identify leak or startup failure; rollback or adjust reviewed sizing; verify stable readiness. |
| IdP outage / JWT failures | Check issuer, DNS, TLS, JWKS and clock; preserve fail-closed behavior; restore IdP or configuration; verify login and invalid-token rejection. |
| DB unavailable | Stop writes if unsafe; check connectivity, storage and failover; restore if necessary; verify schema, audit and data integrity. |
| Kafka / outbox backlog | Check ISR, broker auth, relay leases and DB capacity; restore broker; drain backlog; verify sequence and deduplication. |
| DLT / poison event | Quarantine affected aggregate, inspect redacted payload and schema; approve corrected replay with original identity; verify projection and no duplicate effects. |
| Migration failure | Stop deployment; inspect Flyway history and DB state; forward fix or approved restore; validate old/new compatibility. |
| Secret compromise | Revoke/rotate, isolate affected workload, review audit, redeploy and verify old credential denied. |

Each runbook requires incident owner, severity, timestamps, evidence, communication, recovery confirmation and post-incident action. Never delete volumes, reset offsets or disable authorization as a routine mitigation.

### 20 / Acceptance criteria and traceability


| ID / baseline | Acceptance evidence |
| --- | --- |
| DEP-01 / HLD, UI | Same SPA/API digest promoted across environments; runtime JSON correct; invalid config fails closed. |
| DEP-02 / SEC, API | Keycloak login and Okta compatibility test where tenant available; TLS, scopes, invalid JWT and disabled account checks pass. |
| DEP-03 / DB, LLD | Clean and upgrade migrations pass; failed migration blocks rollout; prior compatible app remains functional. |
| DEP-04 / QA | PR and release gates enforce required tests, coverage and zero unresolved high/critical security findings. |
| DEP-05 / BRD | 50 users, 10k tickets; p95 read ≤500ms/write ≤1s; report actual measurements. |
| DEP-06 / EDA | Kafka outage preserves ticket/outbox; recovery drains backlog; duplicate delivery and offset crash tests pass. |
| DEP-07 / HLD | Rolling deployment and rollback rehearsal maintain compatible API and data; canary abort demonstrated if enabled. |
| DEP-08 / SEC | No secrets in Git/images/config/logs; workload RBAC and network policy deny unauthorized access. |
| DEP-09 / QA | Dashboards and alert drills show correlated logs, metrics and traces; no sensitive payloads. |
| DEP-10 / BRD | Restore drill demonstrates RPO ≤24h, RTO ≤4h; 99.5% monthly objective tracked. |
| DEP-11 / EDA | R2 reporting freshness p95 ≤5s; SLA scheduler and notification recovery verified. |

Release owner reviews evidence and signs off applicable criteria. Unexecuted tests are not passes; cloud-specific criteria remain conditional until cloud deployment is approved.

### 21 / Decisions, dependencies and next phase


| Decision | Status / rationale |
| --- | --- |
| DEP-D01 | Proposed: NGINX SPA image, OCI registry, digest promotion and GitHub Actions. |
| DEP-D02 | Proposed: Helm application charts, separate infrastructure lifecycle and explicit migration Job. |
| DEP-D03 | Proposed: local Compose then Kubernetes; GKE optional, budget gated. |
| DEP-D04 | Proposed: rolling default, canary optional; sizing and thresholds require benchmarks. |
| DEP-D05 | Proposed: Prometheus/Grafana/Loki/OpenTelemetry/Tempo; retention and alert thresholds require approval. |
| DEP-D06 | Inherited: external IdP, one issuer per environment, no BFF; R2 Kafka, PostgreSQL source of truth. |

Open items: reconcile earlier identity requirements/UI, finalize approved identity-binding API, update DB design for event sequence, projection watermarks, SLA markers and delivery leases. Confirm exact dependency versions, registry, cluster access, DNS, certificates, secret provider, Okta tenant/license, operator selection and cloud budget. No infrastructure has been provisioned or tested.

#### Next deliverable

Phase 11 — Development Backlog and User Stories: translate all ten documents into epics, stories, dependencies, technical tasks, acceptance criteria, estimates and a phased implementation plan.

#### Reference standards

Kubernetes documentation: kubernetes.io/docs/ • Helm: helm.sh/docs/ • GitHub Actions: docs.github.com/actions • Flyway: documentation.red-gate.com/flyway • OpenTelemetry: opentelemetry.io/docs/ • Google Cloud: cloud.google.com/kubernetes-engine/docs. Consult version-specific documentation before implementation.


---

## 3.11 Phase 11 — Development Backlog and Implementation Roadmap v0.1

Source: `TicketFlow_Development_Backlog_and_Implementation_Roadmap_v0.1.docx`

**TicketFlow**

### Development Backlog, User Stories & Implementation Roadmap

TF-BLG-001  |  Version 0.1  |  03 December 2026  |  Draft for approval

Enterprise service management platform • Phase 11 of 11 • Independent developer learning project

#### Purpose

Translate the ten design baselines into ordered, testable engineering assignments. The developer owns implementation, tests and final decisions; the assistant supplies product clarification, architecture review and feedback on submitted evidence. No implementation code is included.

#### Delivery contract

Six two-week sprints; three release gates. Estimates are relative Fibonacci points, not hours or promises. All stories start Not Started. P0 is a release blocker, P1 is committed only after capacity review, P2 is optional. Dependencies refer to story IDs. A story is complete only after its acceptance criteria and the common definition of done are met.

#### Reading map

2 Baselines and reconciliation • 3 Roadmap and capacity • 4–15 Sprint assignments • 16 Requirements traceability • 17 Quality and review • 18 Risk and debt • 19 Working agreement and release gates.

### 02 / Controlled baselines and reconciliation


| Document | Binding delivery decision |
| --- | --- |
| BRD v0.1 | FR01–18, BR01–06, R1/R2/R3 scope and lifecycle |
| UI v0.3 | Responsive layouts, Angular Material, role-aware navigation |
| HLD v0.3 | SPA PKCE, external IdP, modular monolith, runtime JSON |
| LLD v0.1 | Feature packages, aggregate policies, transactions |
| DB v0.1 | PostgreSQL schemas, UUID, version, audit, Flyway |
| API v0.1 | /api/v1, explicit commands, expectedVersion, RFC 9457 |
| SEC v0.1 | Issuer/subject binding, current permissions, scopes |
| EDA v0.1 | R2 outbox/inbox, ordered ticket events, durable SLA |
| QA v0.1 | Real dependencies, negative tests, release gates |
| DEP v0.1 | Compose, Helm, immutable images, recovery, optional GKE |

#### Reconciliation gate before coding

HLD/SEC supersede older custom-auth references in BRD/UI. Approve hosted login, restricted provisioning and no automatic JIT. Resolve invitation binding contract and persistence, title limit 120, expectedVersion/409, and 24-hour idempotency. Before R2 approve event sequence, watermarks, SLA breach uniqueness and delivery leases. Record decisions and update affected baselines; do not silently diverge.

### 03 / Twelve-week roadmap and capacity


| Sprint / weeks | Outcome | Points (P0 / all) |
| --- | --- | --- |
| 1 / 1–2 | Foundation and identity | 16 / 16 |
| 2 / 3–4 | Directory and ticket domain | 23 / 23 |
| 3 / 5–6 | Responsive MVP experience | 18 / 18 |
| 4 / 7–8 | MVP completion and enterprise foundation | 18 / 18 |
| 5 / 9–10 | Enterprise workflows | 10 / 26 |
| 6 / 11–12 | Cloud-native delivery and recovery | 20 / 28 |

Total: 129 points including optional work; 105 P0 points. R1 gate in week 8; R2 and R3 gates in week 12, conditional on scope and capacity. R2 work begins only after R1 acceptance.

Capacity assumption: 8–12 focused hours/week (96–144 hours total), not a conversion from points. Calibrate after sprint 1; reserve 20% for learning, defects and review. The full backlog is ambitious for one part-time developer; extend dates rather than waive gates. P1 items are required for full R2 scope unless formally deferred; P2 is outside release commitment.

### Sprint 1 / Foundation and identity

#### TF-01  |  Establish repository and architecture boundaries

P0 • 3 points • Dependencies: None • Trace: NFR07, HLD/LLD

User story: As a platform operator or product owner, I want to establish repository and architecture boundaries so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Create Java 21 and Angular workspaces, feature modules, dependency rules, build and PR checks.

Acceptance criteria: Clean checkout builds both apps; CI rejects failed tests; no secrets committed.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

#### TF-02  |  Run local infrastructure

P0 • 3 points • Dependencies: TF-01 • Trace: NFR07, DEP

User story: As a platform operator or product owner, I want to run local infrastructure so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Set up Compose PostgreSQL, separate Keycloak storage, health checks, synthetic realm and Flyway baseline.

Acceptance criteria: Fresh environment starts; migration succeeds; restart preserves data; no Kafka required.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 1 / Foundation and identity — continued

#### TF-03  |  Authenticate via external IdP

P0 • 5 points • Dependencies: TF-02 • Trace: FR01, FR02

User story: As a platform operator or product owner, I want to authenticate via external IdP so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Configure public SPA client, S256, runtime config, OIDC library, API JWT validation and /me.

Acceptance criteria: Hosted login works; invalid issuer/audience/expired token gives 401; missing config fails closed; no browser secret.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

#### TF-04  |  Approve and bind application identities

P0 • 5 points • Dependencies: TF-03 • Trace: FR01–03

User story: As a platform operator or product owner, I want to approve and bind application identities so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Resolve provisioning contract; create directory tables, approved binding, current active-state checks and role policies.

Acceptance criteria: Unapproved identity gets 403; verified binding is unique; disabled user denied next protected request; last admin protected.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 2 / Directory and ticket domain

#### TF-05  |  Manage teams and roles

P0 • 5 points • Dependencies: TF-04 • Trace: FR02, FR03

User story: As a platform operator or product owner, I want to manage teams and roles so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Implement directory admin APIs, membership constraints, audit and tests.

Acceptance criteria: Admin manages eligible memberships; unauthorized caller denied; history retained on deactivation.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

#### TF-06  |  Create tickets reliably

P0 • 5 points • Dependencies: TF-04, TF-05 • Trace: FR04, FR16

User story: As a requester or authorized support user, I want to create tickets reliably so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Model aggregate, category, reference, history, audit and request key; create endpoint.

Acceptance criteria: Valid create returns 201; same key/body returns original result; changed body conflicts; failure rolls back all records.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 2 / Directory and ticket domain — continued

#### TF-07  |  Read and search scoped tickets

P0 • 5 points • Dependencies: TF-06 • Trace: FR05, FR08

User story: As a requester or authorized support user, I want to read and search scoped tickets so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Implement scoped queries, DTO mapping, indexes, pagination and filters.

Acceptance criteria: Requester sees own tickets only; agent sees allowed team; stable sort and page bounds; inaccessible ID returns 404.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

#### TF-08  |  Assign and transition tickets

P0 • 8 points • Dependencies: TF-05, TF-06 • Trace: FR06, FR07, FR16

User story: As a requester or authorized support user, I want to assign and transition tickets so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Implement explicit commands, policy checks, versioning, resolution/reopen reasons and audit.

Acceptance criteria: Only permitted transitions succeed; stale version returns 409; CLOSED terminal; concurrent updates cannot overwrite.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 3 / Responsive MVP experience

#### TF-09  |  Build application shell and session UX

P0 • 5 points • Dependencies: TF-03, TF-04 • Trace: FR01, FR02

User story: As a platform operator or product owner, I want to build application shell and session UX so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Create responsive navigation, guards, interceptor, login callback and logout.

Acceptance criteria: Tokens memory-only; API origin restricted; 401/403 handled; navigation respects permissions at 320–1920 px.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

#### TF-10  |  Deliver ticket list and creation UI

P0 • 5 points • Dependencies: TF-07, TF-09 • Trace: FR04, FR08

User story: As a requester or authorized support user, I want to deliver ticket list and creation UI so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Build filters, paging, reactive form, error and loading states, idempotency retry.

Acceptance criteria: 120-character title limit; accessible labels; retry does not duplicate; server filters reflected in UI.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 3 / Responsive MVP experience — continued

#### TF-11  |  Deliver ticket detail and workflow UI

P0 • 5 points • Dependencies: TF-08, TF-09 • Trace: FR05–07

User story: As a requester or authorized support user, I want to deliver ticket detail and workflow UI so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Build detail/history, assignment and transition controls, stale-version recovery.

Acceptance criteria: Permitted commands visible; 409 reload prompts preserve intent; keyboard workflow works.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

#### TF-12  |  Enable public collaboration

P0 • 3 points • Dependencies: TF-06, TF-11 • Trace: FR10, FR16

User story: As a requester or authorized support user, I want to enable public collaboration so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Add public comments API/UI, author and timestamp, validation and audit.

Acceptance criteria: Authorized users can comment; unauthorized access denied; text safely rendered; history retained.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 4 / MVP completion and enterprise foundation

#### TF-13  |  Deliver admin, dashboard and audit screens

P0 • 5 points • Dependencies: TF-05, TF-07, TF-09 • Trace: FR03, FR13, FR16

User story: As a platform operator or product owner, I want to deliver admin, dashboard and audit screens so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Build admin UI, scoped counts/date filters, audit metadata view.

Acceptance criteria: Counts match scoped dataset; auditor cannot access ticket content by role alone; admin does not gain blanket ticket access.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

#### TF-14  |  Verify and release MVP

P0 • 5 points • Dependencies: TF-10, TF-11, TF-12, TF-13 • Trace: NFR01–10, QA

User story: As a platform operator or product owner, I want to verify and release MVP so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Run real PostgreSQL/Keycloak integration, Playwright, security and load tests; resolve defects.

Acceptance criteria: All R1 mandatory tests pass; p95 read ≤500 ms/write ≤1 s at 50 users/10k tickets; no S1/S2 or high/critical security issues.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 4 / MVP completion and enterprise foundation — continued

#### TF-15  |  Establish Kafka event contracts and outbox

P0 • 8 points • Dependencies: TF-14 • Trace: FR15, EDA/DB

User story: As a platform operator or product owner, I want to establish Kafka event contracts and outbox so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Reconcile event schema and sequence; create outbox, relay, six-partition topic, producer settings and metrics.

Acceptance criteria: Business commit survives broker outage; relay publishes after recovery; per-ticket sequence maintained; duplicate publication tolerated.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 5 / Enterprise workflows

#### TF-16  |  Build idempotent notification processing

P0 • 5 points • Dependencies: TF-15 • Trace: FR15

User story: As a platform operator or product owner, I want to build idempotent notification processing so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Create inbox, delivery state/lease, consumer group, manual commits, retries and DLT; use Mailpit.

Acceptance criteria: Crash after DB commit redelivers safely; failed email tracked; duplicate risk documented; no sensitive ticket body in event.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

#### TF-17  |  Implement SLA policy and scheduler

P0 • 5 points • Dependencies: TF-15 • Trace: FR14, FR18

User story: As a platform operator or product owner, I want to implement SLA policy and scheduler so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Version policies; persist deadline/cycle; scheduler validates current state and emits breach event.

Acceptance criteria: 4/8/24/72-hour targets; no pending pause; reopen resets cycle; race yields one breach per cycle.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 5 / Enterprise workflows — continued

#### TF-18  |  Support internal notes and subtasks

P1 • 3 points • Dependencies: TF-14 • Trace: FR11

User story: As a requester or authorized support user, I want to support internal notes and subtasks so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Add scoped notes and subtask model/API/UI with audit.

Acceptance criteria: Requester never receives internal notes; authorized agent manages subtasks; audit retained.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

#### TF-19  |  Secure attachments

P1 • 5 points • Dependencies: TF-14 • Trace: FR12

User story: As a requester or authorized support user, I want to secure attachments so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Add metadata, storage adapter, size/type checks, quarantine and scoped downloads.

Acceptance criteria: Unscanned or rejected files unavailable; unauthorized download denied; orphan cleanup tested.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 5 / Enterprise workflows — continued

#### TF-20  |  Deliver reporting and policy administration

P1 • 5 points • Dependencies: TF-15, TF-17 • Trace: FR17, FR18

User story: As a platform operator or product owner, I want to deliver reporting and policy administration so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Create projection/inbox, watermark, scoped export and policy UI; reconcile export persistence.

Acceptance criteria: Projection catches up after replay; p95 freshness ≤5 s; export scope enforced; policy change preserves historical snapshot.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

#### TF-21  |  Enable account security capabilities

P1 • 3 points • Dependencies: TF-14 • Trace: FR09

User story: As a platform operator or product owner, I want to enable account security capabilities so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Configure hosted MFA/recovery; test enrollment, recovery and logout; no custom credentials.

Acceptance criteria: IdP handles credentials; MFA/recovery verified; no password or token logged.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 6 / Cloud-native delivery and recovery

#### TF-22  |  Package and promote immutable artifacts

P0 • 5 points • Dependencies: TF-14 • Trace: NFR07, DEP

User story: As a platform operator or product owner, I want to package and promote immutable artifacts so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Create multi-stage images, scans, SBOM, digest promotion, runtime config and GitHub Actions gates.

Acceptance criteria: Same digest in QA/stage; config differs safely; failed gate blocks promotion.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

#### TF-23  |  Deploy Kubernetes and Helm

P0 • 5 points • Dependencies: TF-22 • Trace: NFR04, DEP

User story: As a platform operator or product owner, I want to deploy Kubernetes and Helm so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Create charts, ingress/TLS, secrets, probes, resource sizing, migration job and network policies.

Acceptance criteria: Two API replicas serve traffic; migration runs before rollout; failed migration blocks deployment; secrets not exposed.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 6 / Cloud-native delivery and recovery — continued

#### TF-24  |  Instrument and exercise recovery

P0 • 5 points • Dependencies: TF-23 • Trace: NFR04, NFR06, DEP

User story: As a platform operator or product owner, I want to instrument and exercise recovery so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Add Prometheus/Grafana/Loki/OTel, alerts, backup/restore, rolling rollback and runbooks.

Acceptance criteria: Trace correlates request/event; alert fires; restore demonstrates RPO24h/RTO4h; rollback retains committed data.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

#### TF-25  |  Verify enterprise and cloud release

P0 • 5 points • Dependencies: TF-16, TF-17, TF-18, TF-19, TF-20, TF-21, TF-24 • Trace: QA, EDA, DEP

User story: As a platform operator or product owner, I want to verify enterprise and cloud release so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Run R2/R3 failure, security, load, accessibility and operational acceptance suites; collect evidence.

Acceptance criteria: All applicable gates pass; no unresolved S1/S2; deferred scope explicitly approved; 99.5% availability objective documented, not inferred from short test.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Sprint 6 / Cloud-native delivery and recovery — continued

#### TF-26  |  Extract notification worker or explore GKE

P2 • 8 points • Dependencies: TF-25 • Trace: HLD, EDA, DEP

User story: As a platform operator or product owner, I want to extract notification worker or explore GKE so that TicketFlow delivers a reliable, secure service workflow.

Developer tasks: Choose one optional experiment; separate ownership and workload identity or provision budget-approved GKE sandbox.

Acceptance criteria: No shared writes after extraction; replay/cutover tested; or GKE smoke and teardown verified; cost approved first.

Evidence: PR diff, relevant automated test results, and a short demo or reproducible verification record. Developer owns implementation and testing; architect reviews the submitted evidence.

Review checkpoint: demonstrate completed behavior, compare against linked specifications, record deviations and re-estimate remaining work before selecting the next assignment.

### Requirements traceability


| Requirement | Backlog stories | Verification gate |
| --- | --- | --- |
| FR01 | TF-03, TF-04, TF-09 | R1 / TF-14 |
| FR02 | TF-03, TF-04, TF-05, TF-09 | R1 / TF-14 |
| FR03 | TF-04, TF-05, TF-13 | R1 / TF-14 |
| FR04 | TF-06, TF-10 | R1 / TF-14 |
| FR05 | TF-07, TF-11 | R1 / TF-14 |
| FR06 | TF-08, TF-11 | R1 / TF-14 |
| FR07 | TF-08, TF-11 | R1 / TF-14 |
| FR08 | TF-07, TF-10 | R1 / TF-14 |
| FR09 | TF-21 | R2 / TF-25 |
| FR10 | TF-12 | R1 / TF-14 |
| FR11 | TF-18 | R2 / TF-25 |
| FR12 | TF-19 | R2 / TF-25 |
| FR13 | TF-13 | R1 / TF-14 |
| FR14 | TF-17 | R2 / TF-25 |
| FR15 | TF-15, TF-16 | R2 / TF-25 |
| FR16 | TF-05, TF-06, TF-08, TF-12, TF-13 | R1 / TF-14 |
| FR17 | TF-20 | R2 / TF-25 |
| FR18 | TF-17, TF-20 | R2 / TF-25 |

BR01 intake → 06/10; BR02 accountability → 05/08; BR03 transparency → 07/11/12; BR04 metrics/SLA → 13/17/20; BR05 protection → 03/04/14; BR06 maintainability → 01/22–24.

### Quality, traceability and review checkpoints


| Quality area | Stories / evidence |
| --- | --- |
| Latency and capacity | TF-14/25: 50 concurrent users, 10k tickets, p95 reads ≤500 ms, writes ≤1 s |
| Security and integrity | TF-03/04/06/08/14: negative JWT, RBAC, atomicity and race tests |
| Availability and recovery | TF-23/24/25: 99.5% objective; restore RPO24h/RTO4h |
| Accessibility and browsers | TF-09–13/14: WCAG 2.2 AA, Chrome/Edge, responsive widths |
| Observability | TF-15/24: correlation, health, metrics and tracing |
| Maintainability and privacy | TF-01/14/22: CI, synthetic data, audit retention, migration checks |

#### Definition of ready

Requirement and actor known; scope, dependencies, API/data contract and acceptance criteria agreed; security and test approach identified; estimate fits sprint; unresolved design decision recorded and resolved before affected coding.

#### Definition of done

Code and tests independently written; reviewed PR; all mandatory tests pass; changed-line coverage ≥80% and changed-branch ≥70% (proposed); no unresolved high/critical security findings or S1/S2 defects; docs and migrations updated; demo evidence attached; no secrets or real data; release owner approves.

#### Architecture checkpoints

S1 identity and module boundaries; S2 transaction and access policies; S3 UI/API contract; S4 R1 gate and outbox design; S5 ordering, SLA and privacy; S6 deployment, recovery and release review. Developer submits diagrams, decisions, diffs and test output; assistant reviews only supplied evidence.

### Risk register and technical debt


| Risk / impact | Mitigation / trigger |
| --- | --- |
| R-01 Solo capacity / high | Re-estimate after S1; defer optional extraction, extend schedule if P0 cannot fit. |
| R-02 Identity mismatch / high | Resolve approved binding and schema before TF-04; test Keycloak; Okta tenant required for compatibility claim. |
| R-03 Data loss or race / high | Real PostgreSQL rollback and concurrent update tests before R1. |
| R-04 Kafka ordering / high | Sequence and replay design before TF-15; failure tests before R2. |
| R-05 Cloud cost / medium | Local first; explicit budget and teardown before GKE. |
| R-06 Scope drift / high | Product owner approves change, updates traceability and estimates. |
| R-07 Security exposure / high | Synthetic data, secret scanning, negative access tests; block release on high findings. |

#### Debt policy

Record debt ID, originating story, rationale, impact, owner, remediation acceptance and target sprint. Reserve 20% capacity for defects/learning/debt. Security, integrity and release-blocking debt cannot be deferred. Review at every retrospective; carry forward only with explicit approval.

#### Defect workflow

New → triaged → assigned → fixed → verified → closed. Record requirement, build, reproduction, expected/actual and evidence. S1 critical and S2 high block release; S3/S4 require documented disposition. Reopen if regression persists.

### Working agreement and release acceptance

#### Sprint operating cadence

At sprint start select ready stories and agree scope. During development ask for clarification or progressive hints, not complete solutions. At each story completion submit diff or files, test output and demo notes. Review correctness, architecture, security, tests and maintainability. At sprint end demonstrate, retrospect and update backlog. No automatic repository access or background review is assumed.

#### Release gates

R1: TF-01–14 complete, all MVP FRs accepted, real PostgreSQL and Keycloak tests, responsive workflows, scoped authorization, no critical/high vulnerabilities. R2: TF-15–21 complete or explicitly approved reduced scope; Kafka crash/replay, SLA races, email failure, attachments and reporting checks. R3: TF-22–25 complete; immutable promotion, migration failure, rollback, restore and observability evidence. TF-26 optional; no cloud spend without approval.

#### First developer assignment — TF-01

Create a repository and decide monorepo versus separate repositories (proposed monorepo for solo learning). Document module boundaries and toolchain choices; establish clean builds and basic test execution for Angular and Java 21. Do not implement business features yet. Submit repository tree, build/test results, and a short ADR for review. Next assignment TF-02 begins after acceptance.

#### Approval record

Pending: capacity and sprint scope, repository layout, estimates, reconciliation decisions, testing thresholds, optional GKE/extraction. All earlier documents remain unchanged. No implementation or tests have been executed by this document.


---

## 4. Implementation handoff

1. Approve the reconciliation register and establish the repository (TF-01).
2. Pin toolchain versions, confirm local build and test evidence, and review package boundaries.
3. Start TF-02 local infrastructure only after TF-01 acceptance.
4. Implement each story independently, provide tests and evidence, and request review before marking it done.
5. Update this specification and ADRs when a decision changes; do not treat proposed thresholds as measured results.

**Current state:** design drafts only. No code, infrastructure, tests or release acceptance has been verified.
