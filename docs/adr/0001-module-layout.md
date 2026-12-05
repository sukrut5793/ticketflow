# ADR 0001: Organize application code by feature

- Status: Accepted for the initial implementation
- Date: 2026-12-04

## Context

TicketFlow starts as a modular monolith with an independent Angular single-page application. The repository currently contains application bootstraps, not implemented product features, so this decision defines destinations rather than requiring empty placeholder modules.

## Decision

Keep backend feature code under `com.ticketflow`, grouped by business capability. The initial destinations are `bootstrap`, `directory`, `ticket`, `audit`, `reporting`, and narrowly scoped `shared` code. A feature may contain `api`, `application`, `domain`, and `infrastructure` packages as needed; avoid creating empty layers before they have code.

Organize Angular code under `src/app`:

- `core/config` and `core/auth` for app-wide configuration and identity services.
- `layout` for the application shell and navigation.
- `shared/ui` for reusable presentation components.
- `features/<feature>` for feature routes, components, state, and data access (initially `dashboard`, `tickets`, `admin`, `audit`, and `profile`).

## Consequences

Features own their business behavior and are added when implemented. Shared packages remain small and cross-cutting; one feature must not own another feature's internals. This preserves the modular-monolith boundary without prematurely creating deployable services or empty scaffolding.
