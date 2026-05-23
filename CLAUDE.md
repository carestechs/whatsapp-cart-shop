# CLAUDE.md

> This file provides guidance to Claude Code (or any AI assistant) when working with this codebase.

## Pre-Work Checklist

Before generating specs, tasks, mockups, or implementation plans, you MUST follow these steps:

1. **Identify the task type** using the routing table in the "AI-Assisted Development Framework" section below. **If working on a specific task (T-XXX), check its Workflow field** and follow the Workflow Enforcement rules before starting implementation.
2. **Read the required files** listed in the routing table for your task type — read them directly, do not ask the user to paste them.
3. **Read the prompt template** from `.ai-framework/prompts/` — this defines the required sections, structure, and quality criteria for the deliverable.
4. **Derive structure from the prompt template, NOT from existing output files.** Specs, tasks, and plans are *outputs* — they may reflect an older version of the framework. The prompt templates in `.ai-framework/prompts/` are the authoritative source for format and structure.

---

## Project Overview

WhatsApp Cart Shop is a multi-tenant catalog and checkout platform for restaurants in Brazil, powered by WhatsApp Flows. Restaurant owners manage menus and orders through a web dashboard, while end customers browse catalogs and place orders entirely within WhatsApp.

**Tech Stack:** .NET 10+ (ASP.NET Core, EF Core), Angular 20+ (standalone components, Signals), PostgreSQL, Tailwind CSS 4+, Docker Compose
**Repo Type:** Monorepo (backend + frontend in same repo)

---

## Quick Reference

### Common Commands

```bash
# Development — Infrastructure
docker compose up -d                                    # Start PostgreSQL

# Development — Backend
dotnet run --project src/WhatsAppCartShop.Api           # Start API with hot-reload
dotnet ef database update --project src/WhatsAppCartShop.Modules.<Module>  # Run migrations per module

# Development — Frontend
cd client && ng serve --proxy-config proxy.conf.json    # Start Angular dev server (proxies /api)

# Build
dotnet build                                            # Build backend
cd client && ng build                                   # Build frontend

# Test
dotnet test                                             # Run all backend tests
cd client && ng test                                    # Run frontend tests

# Lint
cd client && ng lint                                    # Lint frontend

# Production
docker compose -f docker-compose.prod.yml build         # Build production images
docker compose -f docker-compose.prod.yml up -d         # Deploy
```

### Key Directories

```
src/
├── WhatsAppCartShop.Api/              — Thin API host (composition root, Program.cs only)
├── WhatsAppCartShop.Contracts/        — Shared interfaces and DTOs for cross-module communication
├── WhatsAppCartShop.Modules.Identity/ — Auth, JWT, user management
├── WhatsAppCartShop.Modules.Tenants/  — Restaurant management, config, onboarding
├── WhatsAppCartShop.Modules.Catalog/  — Menu categories and items
├── WhatsAppCartShop.Modules.Orders/   — Order processing and lifecycle
├── WhatsAppCartShop.Modules.WhatsApp/ — WhatsApp Cloud API + Flows integration
└── WhatsAppCartShop.Modules.Payments/ — Asaas payment integration

client/
├── src/app/
│   ├── core/         — Guards, interceptors, auth service
│   ├── shared/       — Reusable standalone components
│   └── features/     — Feature-based route folders (auth, catalog, orders, settings)

tests/
├── WhatsAppCartShop.Modules.*.Tests/  — Unit tests per module
```

---

## Code Style & Conventions

- C#: PascalCase for types and methods, camelCase for locals and parameters, `Async` suffix on all async methods
- Angular: standalone components only, Signals for state management (RxJS only for HTTP calls), separate template files
- Tailwind: utility classes only, no component CSS files
- Database: snake_case for tables and columns (EF Core naming convention), UUIDs for primary keys, `timestamptz` for all timestamps

### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Files (C# classes) | PascalCase | CatalogService.cs |
| Files (Angular components) | kebab-case | order-list.component.ts |
| C# methods | PascalCase | GetOrderByIdAsync |
| Angular methods | camelCase | loadOrders |
| Types/Interfaces | PascalCase | OrderDto, ICatalogService |
| Constants | UPPER_SNAKE (C#), camelCase (TS) | MAX_PAGE_SIZE, defaultPageSize |
| Database tables | snake_case, plural | menu_items, order_items |
| Database columns | snake_case | tenant_id, created_at |
| API routes | kebab-case | /api/categories/{id}/items |

---

## Patterns & Anti-Patterns

### Patterns to Follow

- Modular monolith: each module is a .csproj with its own DbContext, controllers, services, entities, and DTOs
- Thin API host: Program.cs is the composition root only — no controllers, no business logic
- Service layer logic: controllers are thin, all business logic lives in service classes
- DTOs at the boundary: never expose EF entities via API, mapping happens in the service layer
- Cross-module by ID: modules reference each other by ID only, shared interfaces live in the Contracts project
- Async all the way: all I/O operations use async/await
- Response envelope: all API responses wrapped in `{ data, meta }`
- Tenant isolation: every query filters by `tenant_id` extracted from JWT claims
- BSUID-first: identify WhatsApp users by BSUID, phone number is secondary/optional

### Anti-Patterns to Avoid

- Don't put business logic in controllers — use services
- Don't expose EF entities in API responses — use DTOs
- Don't reference other modules' entities directly — use IDs + contracts
- Don't use NgModules — everything is standalone
- Don't use component CSS files — Tailwind utility classes only
- Don't use RxJS for state management — use Angular Signals
- Don't assume WhatsApp `wa_id`/`from` is a phone number — could be a BSUID
- Don't put `tenant_id` in URL paths — extract from JWT

---

## Error Handling

- RFC 7807 Problem Details for all API errors
- Global exception handler middleware in the API host
- Custom domain exceptions per module (e.g., `OrderNotFoundException`)
- Frontend: error interceptor catches 401/403 for auth redirect, toast notifications for user-facing errors

---

## Testing Conventions

- **Test location:** `tests/WhatsAppCartShop.Modules.<Module>.Tests/`
- **Naming:** `*.Tests.cs` — method name follows pattern: `MethodName_Scenario_ExpectedResult`
- **Framework:** xUnit (backend), Jasmine + Karma (frontend)
- **Priority:** Unit tests for service layer business logic, integration tests for API endpoints with real database

---

## Git Conventions

- **Branch naming:** `feature/short-description`, `fix/short-description`, `chore/short-description`
- **Commit style:** Conventional commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`
- **PR requirements:** Must pass CI, meaningful description

---

## AI-Assisted Development Framework

This project includes a bundled AI framework (`.ai-framework/`) with prompt templates, context assembly guides, and documentation maintenance rules.

**If you are an AI agent (e.g., Claude Code):** Read the files listed in the routing table below directly — do not ask the user to paste them. Read the prompt template for your task type to determine the output format. For manual/chat workflows, see `.ai-framework/guides/context-compilation.md` for XML assembly instructions.

### Task Generation Routing

When asked to generate tasks, identify the task type, read the required files, then read the prompt template for output format.

| Task Type | Prompt Template | Files to Read |
|-----------|----------------|---------------|
| New feature | `.ai-framework/prompts/feature-tasks.md` | `docs/work-items/FEAT-*.md` (target feature), `docs/stakeholder-definition.md`, `CLAUDE.md`, `docs/data-model.md`, `docs/api-spec.md`, `docs/ui-specification.md` |
| Bug fix | `.ai-framework/prompts/bugfix-tasks.md` | `docs/work-items/BUG-*.md` (target bug), `CLAUDE.md`, `docs/ARCHITECTURE.md` |
| Refactoring | `.ai-framework/prompts/refactor-tasks.md` | `docs/work-items/IMP-*.md` (target improvement), `CLAUDE.md`, `docs/ARCHITECTURE.md` |
| Spec generation | `.ai-framework/prompts/spec-generation.md` | `docs/stakeholder-definition.md`, `CLAUDE.md`, `docs/ARCHITECTURE.md` |
| UI spec generation | `.ai-framework/prompts/ui-spec-generation.md` | `docs/stakeholder-definition.md`, `CLAUDE.md`, `docs/ARCHITECTURE.md`, `docs/api-spec.md` |
| UI mockup | `.ai-framework/prompts/mockup-generation.md` | `docs/ui-specification.md` (target screen + Design System), `CLAUDE.md` |
| ADR compilation | `.ai-framework/prompts/compile-adrs.md` | ADR files (from shared ADR repo), `.ai-framework/templates/` |
| DDR compilation | `.ai-framework/prompts/compile-ddrs.md` | DDR files (from shared DDR repo), `.ai-framework/templates/` |
| Release transition | `.ai-framework/guides/release-lifecycle.md` | `docs/stakeholder-definition.md`, `CLAUDE.md` |
| Task implementation plan | `.ai-framework/prompts/plan-generation.md` | `CLAUDE.md`, task definition, files listed in task's "Files to Modify/Create" |

**Optional context** (read only when relevant to the specific task):

| Task Type | Optional Files | When to Include |
|-----------|---------------|-----------------|
| New feature | `docs/ARCHITECTURE.md`, `docs/personas/primary-user.md` | Multi-component features, user-facing features |
| Bug fix | `docs/data-model.md`, `docs/api-spec.md`, `docs/ui-specification.md` | Data/API/UI bugs respectively |
| Refactoring | `docs/data-model.md`, `docs/stakeholder-definition.md` | Data refactors, scope questions |
| Spec generation | `docs/personas/primary-user.md` | User-facing entity/endpoint decisions |
| UI mockup | `docs/api-spec.md`, `docs/personas/primary-user.md` | Data-driven screens, content tone |
| Prioritization | `docs/work-items/FEAT-*.md`, `docs/work-items/BUG-*.md`, `docs/work-items/IMP-*.md`, `docs/stakeholder-definition.md`, `docs/personas/` | Comparing and prioritizing work items |

**Work Items** (`docs/work-items/`): Feature Briefs, Bug Reports, and Improvement Proposals are the preferred input for task generation. If no work item document exists for a task, the prompts support inline fallbacks — but structured work items produce higher-quality task breakdowns.

### Workflow Enforcement

Each task definition includes a **Workflow** field. Before starting any task, check its Workflow value and follow the required steps:

| Workflow | Required Steps Before Implementation |
|----------|--------------------------------------|
| `standard` | 1. Generate an implementation plan using `.ai-framework/prompts/plan-generation.md`. Output: `plans/plan-T-XXX-short-title.md`. 2. Implement following the plan. |
| `mockup-first` | 1. Generate an HTML mockup using `.ai-framework/prompts/mockup-generation.md`. Get stakeholder approval. See `.ai-framework/guides/getting-started.md` Step 7.5. 2. Generate an implementation plan using `.ai-framework/prompts/plan-generation.md`. Output: `plans/plan-T-XXX-short-title.md`. 3. Implement following the plan. |
| `investigation-first` | 1. Complete all investigation steps in the task. Document findings (root cause, affected areas). 2. Generate an implementation plan using `.ai-framework/prompts/plan-generation.md`. Output: `plans/plan-T-XXX-short-title.md`. 3. Implement following the plan. |

**If a task has no Workflow field** (legacy tasks), classify it yourself:
- Type is Frontend + adds/changes a screen → treat as `mockup-first`
- Task requires root cause analysis → treat as `investigation-first`
- Otherwise → treat as `standard`

### Development Pipeline

When implementing tasks from a generated task list, follow this sequence for **each task**:

1. **Pick a task** from the task list (respect dependency order).
2. **Check its Workflow field** and complete any prerequisites (see Workflow Enforcement above).
3. **Generate an implementation plan** using `.ai-framework/prompts/plan-generation.md`. Output: `plans/plan-T-XXX-short-title.md`.
4. **Implement** following the steps in the plan.
5. **Verify** the acceptance criteria from the task definition are met.

This sequence applies to every task. The plan file is a developer-facing artifact — it bridges "what to do" (task definition) and "how to do it" (exact code changes).

### Context Assembly Rules

Read files in **Cone of Context** order — broad (strategic) to narrow (tactical):

| Layer | Files | Purpose |
|-------|-------|---------|
| Strategic | `docs/stakeholder-definition.md`, `docs/personas/primary-user.md` | Why? For whom? What's in scope? |
| Architectural | `docs/ARCHITECTURE.md` | What is the system? How is it structured? |
| Specification | `docs/data-model.md`, `docs/api-spec.md` | What are the entities and API contracts? |
| UI | `docs/ui-specification.md` | What do screens look like? What are the components? |
| Work Items | `docs/work-items/FEAT-*.md`, `docs/work-items/BUG-*.md`, `docs/work-items/IMP-*.md` | What specific work to do? Features, bugs, improvements |
| Implementation | `CLAUDE.md` | How do we build things? What are the conventions? |

**For large documents:** Read only the sections relevant to the task (e.g., for a task about labels, read only the Label entity from `data-model.md` and label endpoints from `api-spec.md`). Quality over quantity.

For the full context selection matrix and XML assembly examples, see `.ai-framework/guides/context-compilation.md`.

### Documentation Maintenance Discipline

When code changes happen, check which docs need updating per `.ai-framework/guides/maintenance.md`. Include doc updates in the same PR as the code change.

| Code Change | Document to Update |
|-------------|-------------------|
| New entity or field | `docs/data-model.md` |
| New/changed endpoint or DTO | `docs/api-spec.md` |
| New/changed screen or component | `docs/ui-specification.md` |
| New component or service | `docs/ARCHITECTURE.md` |
| New pattern or convention | `CLAUDE.md` |
| Scope or strategy change | `docs/stakeholder-definition.md` |
| Design token or screen layout change | `mockups/` (affected screens) |
| DDR updated in shared repo | Re-run DDR compilation, update Component Examples + CLAUDE.md Design Patterns |
| Feature tasks completed | `docs/work-items/FEAT-*.md` — update Status to "Completed" |
| Bug resolved | `docs/work-items/BUG-*.md` — update Status to "Resolved" |
| Improvement completed | `docs/work-items/IMP-*.md` — update Status to "Completed" |

**Changelog rule:** Every update to `data-model.md`, `api-spec.md`, `ARCHITECTURE.md`, or `ui-specification.md` must include a changelog entry at the bottom of the document. See `.ai-framework/guides/maintenance.md` for format.

### Framework Reference

For deeper reading on the full workflow and rules:

- `.ai-framework/guides/getting-started.md` — full workflow from docs to task generation
- `.ai-framework/guides/context-compilation.md` — context assembly details and task-type matrix
- `.ai-framework/guides/maintenance.md` — doc update triggers and review checklists
