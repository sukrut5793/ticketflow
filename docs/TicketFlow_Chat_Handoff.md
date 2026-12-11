# TicketFlow - Chat Handoff

This document summarizes the project context, user-provided goals, technical decisions, review feedback, repository state, and verification discussed in the TicketFlow chat. It is intended to be handed to another AI assistant as project context.

## 1. Project identity and current state

- **Project:** TicketFlow
- **Repository:** [sukrut5793/ticketflow](https://github.com/sukrut5793/ticketflow)
- **Local workspace:** `C:\Users\sukru\OneDrive\Desktop\resume-projects\ticketflow`
- **Current branch:** `release1`, tracking `origin/release1`
- **Current HEAD:** `0486b5c` - `docs: add comprehensive project handoff document summarizing context, goals, and architecture`
- **Working tree:** Clean as of 2026-12-11.
- **PR #1:** Merged into `main`. Latest GitHub status reported successful `Backend verification` and `Frontend verification` checks.
- **Release status:** Pre-release development. Backend artifact is `0.0.1-SNAPSHOT`; frontend package is `0.0.0`; there is no stable application release tag.

The project is a planned single-organization enterprise service desk for employees and support teams. It is intended to support incident and service-request intake, assignment, resolution, reporting, and audit.

**Important:** The current applications are starter applications. Most product features and integrations described by the design documents are not implemented. Do not treat the plans as proof of shipped functionality. Use synthetic data only; do not use real employee or customer data.

## 2. Product context and requirements

The business problem is that email and informal messages make support requests difficult to track: ownership, priority, progress, and resolution history are unclear. Support managers also need reliable workload and service-level visibility.

### Proposed release boundaries

- **R1 - MVP:** Identity and roles, teams, ticket intake, assignment, status workflow, public comments, search, a basic dashboard, and audit history.
- **R2 - Enterprise:** MFA and recovery, internal notes, subtasks, attachments, SLA tracking, email notifications, advanced reporting, and asynchronous events.
- **R3 - Operations:** Automated delivery, container/cloud deployment, Kubernetes, observability, backup/restore, and resilience verification.

### Core behavior

Tickets are expected to contain a title, description, category, priority, unique reference, initial `OPEN` status, creator, and UTC timestamp. Ticket data must be scoped to the caller's authorization. Team assignment must respect team membership. Invalid state transitions must be rejected, and relevant changes must be auditable.

Proposed lifecycle:

```text
OPEN -> ASSIGNED -> IN_PROGRESS -> PENDING / RESOLVED -> CLOSED
```

The requester or a manager may close a resolved ticket. A requester dispute or manager action may reopen it. Resolution requires a summary. `CLOSED` is terminal. Assignment, status changes, and other relevant updates should be recorded in history.

The planned roles distinguish requesters, agents, managers, administrators, and auditors. Requesters see their own tickets; agent and manager access is team-scoped; administrators manage application access but do not automatically gain ticket access; auditors can read authorized metadata.

### Out of scope unless explicitly approved

External customer tenancy, billing, native mobile apps, live chat, AI triage, a CMDB, enterprise SSO federation rollout, and complex approval chains. Kafka, Redis, separate services, Kubernetes, and cloud services are not required for the local MVP. Cloud spend requires explicit approval.

### Proposed quality targets

These are design targets, not measured production guarantees:

- p95 read API latency <= 500 ms and write API latency <= 1 s under 50 concurrent synthetic users and 10,000 tickets.
- WCAG 2.2 AA accessibility.
- Secure authorization and secret handling.
- Current Chrome and Edge support.
- R3 proposes a 99.5% availability objective and recovery targets; these are not guarantees for the current starter.

## 3. Architecture: intended vs. implemented

### Intended architecture

- **Frontend:** Angular SPA using standalone components, Angular Material, TypeScript, RxJS, and Signals.
- **Identity:** Keycloak is the reference provider; Okta is an alternative. The revised architecture uses OIDC Authorization Code with PKCE S256, with Angular as a public client and Spring Boot APIs validating bearer JWTs. TicketFlow owns application authorization; the identity provider owns credentials, MFA, and tokens.
- **Backend:** Java 21 and Spring Boot modular monolith, organized around business capabilities.
- **Data:** PostgreSQL and Flyway, with module-owned tables.
- **Later releases:** Transactional outbox/inbox and Kafka for asynchronous workflows; Redis only if justified by measured need; Kubernetes and expanded observability in R3.

An older charter decision table mentions Spring Authorization Server. The revised high-level design and current master specification use external OIDC with Keycloak/Okta and supersede that earlier direction. Identity-related material may need reconciliation if the design docs are revised.

### Current implementation

The backend has only the Spring Boot application bootstrap and a context-load test. It does not yet contain package implementations for ticketing features or integrations. The Angular app has the initial SPA scaffold and starter tests, not the planned ticketing screens and workflows. PostgreSQL, OIDC, Kafka, and the business features should not be assumed to exist in code.

The module-layout ADR defines backend destinations such as `bootstrap`, `directory`, `ticket`, `audit`, `reporting`, and narrowly scoped `shared`. Frontend destinations include `core`, `layout`, `shared/ui`, and `features` such as `dashboard`, `tickets`, `admin`, `audit`, and `profile`.

## 4. Current technology versions

| Component | Current version |
|---|---|
| Java | 21 |
| Spring Boot | 4.2.0 |
| Maven | 3.10.2 via checked-in Maven Wrapper 3.3.4 |
| Angular framework | 22.3.2 |
| Angular CLI / build tooling | 22.3.0 |
| Angular Material / CDK | 22.3.2 |
| TypeScript | 6.0.3 |
| RxJS | 7.8.x |
| Zone.js | 0.15.x |
| CI Node.js | 22.22.3 (Node 22 LTS) |

During the Node setup discussion, the user's PowerShell initially reported Node `22.9.0` and npm `11.5.2`. After installing fnm, the `fnm` command was initially unavailable until the shell PATH was refreshed/initialized. The user then activated fnm and installed Node `26.14.0`, with npm `11.21.3`. CI remains intentionally pinned to Node 22 LTS `22.22.3`.

As of 2026-12-11, the default PowerShell environment reports Node `22.9.0` and npm `11.5.2`. This runtime is below Angular CLI's minimum Node requirement of `22.22.3`; activate a compatible Node version before running frontend build or test commands locally.

### Angular upgrade decision

The user explicitly asked to stop repeated major upgrades and choose one stable Angular version. The upgrade proceeded one major at a time from 19 to 20 to 21 to 22, then stopped at Angular 22. **No Angular 23 upgrade was done.**

Angular 22's CLI migration moved TypeScript to 6.0.3. TypeScript 6 required an explicit `rootDir`; the TypeScript configuration was also adjusted for Jasmine types while preserving separate app/spec configs. The Karma builder required `@babel/core`; the Angular migration also added `istanbul-lib-instrument`.

RxJS remained 7.8.x and Zone.js 0.15.x. Karma/Jasmine were not upgraded after Angular because the user wanted to stop at the stable Angular target rather than continue into additional dependency upgrades.

## 5. Repository layout and useful locations

- [Root README](../README.md) - Project purpose, versions, prerequisites, setup, build/test commands, health endpoint, architecture references, and release status.
- [Master technical specification and implementation plan](TicketFlow_Master_Technical_Specification.md)
- [ADR 0001: module layout](adr/0001-module-layout.md)
- [CI workflow](../.github/workflows/ci.yml)
- [Backend Maven project](../backend/ticketflow-backend/)
- [Backend Maven descriptor](../backend/ticketflow-backend/pom.xml)
- [Frontend Angular project](../frontend/)
- [Frontend dependency manifest](../frontend/package.json)
- [Frontend lockfile](../frontend/package-lock.json)
- [Angular workspace configuration](../frontend/angular.json)
- [TypeScript configuration](../frontend/tsconfig.json)
- [Root ignore rules](../.gitignore)
- [Root EditorConfig](../.editorconfig) - Exists but is currently empty (0 bytes).

The repository also has `contracts/` and `infrastructure/` as reserved/planned areas and `docs/` for designs and ADRs.

### Design documents in `docs/`

- [Project charter and requirements](TicketFlow_Project_Charter_and_Requirements.pdf)
- [High-level software design v0.3](TicketFlow_High_Level_Software_Design_v0.3.pdf)
- [Low-level software design v0.1](TicketFlow_Low_Level_Software_Design_v0.1.pdf)
- [REST API specification v0.1](TicketFlow_REST_API_Specification_v0.1.pdf)
- [Database design v0.1](TicketFlow_Database_Design_v0.1.pdf)
- [Event-driven architecture and design v0.1](TicketFlow_Event_Driven_Architecture_and_Design_v0.1.pdf)
- [UI/UX design specification v0.3](TicketFlow_UI_UX_Design_Specification_v0.3.pdf)
- [Security architecture and design v0.1](TicketFlow_Security_Architecture_and_Design_v0.1.pdf)
- [Deployment architecture and CI/CD design v0.1](TicketFlow_Deployment_Architecture_and_CICD_Design_v0.1.pdf)
- [Testing strategy and QA design v0.1](TicketFlow_Testing_Strategy_and_QA_Design_v0.1.pdf)
- [Development backlog and implementation roadmap v0.1](TicketFlow_Development_Backlog_and_Implementation_Roadmap_v0.1.pdf)

The master specification says the design set is draft/proposed. Read it as intended requirements, not proof that features shipped.

## 6. Conversation history

The user's requests and information, in order:

1. Initialize an Angular project in `/frontend`.
2. Update the root `.gitignore` for the codebase.
3. Account for the Spring Boot project in `backend`.
4. Explain how to build the Maven project from a terminal.
5. Update the root README with project purpose, technology versions, prerequisites, repository structure, startup/build/test instructions, architecture references, and release status. Also commit the Maven Wrapper and `package-lock.json`; exclude generated binaries, build directories, `node_modules`, credentials, and machine-specific configuration.
6. Install Angular Material.
7. Generate a PR description.
8. Address the TF-01 technical review described below.
9. Ask how to update Node; the user provided Node/npm versions and fnm installation/activation output.
10. Stop repeated Angular major upgrades once a stable version was selected. The user said: "just find one stable angular verison and stuick to tik stop the infintie updates". The final upgrade target is Angular 22.
11. Request a detailed summary for export to another AI chat.
12. Ask to save that summary as a Markdown file.

## 7. TF-01 technical review

The user supplied a review of commit `8e068e5` on `release1`, targeting `main`, for [PR #1](https://github.com/sukrut5793/ticketflow/pull/1). At the time of that review:

- Score was **81/100**, below the stated 85/100 passing threshold; the review marked TF-01 as not accepted.
- Both applications built, passed their starter tests, and ran independently from a clean Windows checkout.
- The reviewer said the review was read-only, made no PR changes, and did not merge it at that time.
- Three blockers were identified:
  1. Angular 19.2 was outside its support window; move to a supported stable Angular release and align Material/CDK.
  2. The frontend used CSS where SCSS was required; switch global and component styles and configure new components to default to SCSS.
  3. CI did not enforce build/test gates; add PR checks and make them required on `main`.
- Additional recommendations: document the health endpoint, expected `UP` response, verified toolchain and headless test command; update the PR description with verification results and add a frontend screenshot; make POSIX `mvnw` executable; record module layout in an ADR.

### Follow-up state

The repository now has Angular 22.3.x, SCSS global and component styles, SCSS component-generation defaults, CI, an ADR, README health/test documentation, and executable POSIX `mvnw` (`100755`). The Azure Blue Material baseline theme was retained.

The CI workflow runs:

- **Backend:** Temurin JDK 21, `./mvnw -B clean verify`.
- **Frontend:** Node 22.22.3, `npm ci`, `npm run build`, and `npm run test:ci`.

The previous session reported `Backend verification` and `Frontend verification` as required checks on `main`. Latest PR #1 status reports both checks successful and the PR merged. No post-fix TF-01 score was supplied, so do not claim a new score.

## 8. Build, run, and test commands

### Backend - Windows PowerShell

Run:

```powershell
cd .\backend\ticketflow-backend
.\mvnw.cmd spring-boot:run
```

Build and test:

```powershell
.\mvnw.cmd clean package
.\mvnw.cmd test
```

Actuator health URL: <http://localhost:8080/actuator/health>. A healthy response is `{"status":"UP"}`.

### Frontend

Run:

```powershell
cd .\frontend
npm ci
npm start
```

The Angular development server is <http://localhost:4200>.

Build and test:

```powershell
npm run build
npm run test:ci
```

`test:ci` runs Karma/Jasmine once in Chrome Headless.

### Verification recorded in the chat

- During the Angular 22 upgrade, the final Angular 22 production build passed in the verified chat session.
- During that session, all three Chrome Headless Jasmine tests passed.
- A local HTTP probe for the frontend home page passed in that session.
- The TypeScript compile check passed after TypeScript 6 configuration adjustments.
- GitHub Actions reported the backend and frontend PR checks successful.
- Earlier in the project, local Maven testing was unavailable because the workspace had JDK 17 while the backend requires JDK 21. CI now runs the backend check on JDK 21 and passed.

### Current local verification - 2026-12-11

- Backend `mvnw.cmd package` succeeded on Java 21.0.2 and packaged the Spring Boot JAR.
- Backend tests passed: 1 test, 0 failures, 0 errors.
- A clean Maven `clean verify` attempt failed when Maven could not delete an OneDrive-backed `target\generated-sources\annotations` directory; this is a local filesystem issue, not a source-code failure.
- The current default PowerShell Java command reports Java 17.0.9, while `JAVA_HOME` and Maven test execution use Java 21.0.2. Activate the Java 21 toolchain explicitly when running Java commands outside Maven.
- Frontend `npm run build` is currently blocked by Node `22.9.0`, which is below Angular CLI's minimum Node requirement of `22.22.3`.

## 9. Dependency-upgrade and validation notes

During the Angular upgrade, npm's clean-install validation initially reported lockfile inconsistencies involving Vite/esbuild peer entries. The lockfile was repaired, and the final Angular 22 dependency state was installed and validated. A Windows file-lock error also occurred during one install attempt; a clean reinstall resolved it.

The final package set is aligned at Angular 22.3.x. The user asked to stop at a single stable Angular target, so the remaining Karma/Jasmine stack was not independently upgraded. The final actual `npm run test:ci` output reported three successful tests.

## 10. Repository hygiene and release status

The Maven Wrapper and frontend `package-lock.json` are tracked. The POSIX `mvnw` is executable. Ignore rules cover generated build output, `node_modules`, local IDE/system files, credentials, and machine-specific configuration.

The project is pre-release: backend version `0.0.1-SNAPSHOT`, frontend package version `0.0.0`, and no stable application release tag. The implementation is still a starter and the design documents remain the source of intended product requirements.

## 11. Guidance for the next AI

1. Treat Angular 22.3.x as the chosen frontend baseline. Do not start another Angular major upgrade unless explicitly requested.
2. Read the actual source before assuming planned ticketing behavior exists.
3. Treat the design documents as requirements and architecture intent, not evidence of implemented functionality.
4. Keep synthetic data only.
5. Preserve the modular-monolith direction and revised external-OIDC architecture unless the user changes those decisions.
6. Continue with the next explicitly requested feature, fix, or review; do not infer that the full TicketFlow product has already been implemented.
