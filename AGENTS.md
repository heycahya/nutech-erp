# Nutech Mini-ERP — Agent Guidelines & Project Context

> **Project**: Nutech Mini-ERP (Integrated Manufacturing & Inventory System)  
> **Company**: PT Nutech Pundi Arta  
> **Workflow Harness**: ECC (Everything Claude Code) on Google Antigravity  

---

## 1. Project Reference & Source of Truth

The documentation in `docs/` defines the boundaries and requirements for Nutech Mini-ERP. All agent workflows must respect these files as the source of truth:

1. **Business Requirements Document (BRD)**: [`docs/brd-nutech.md`](file:///home/cahya/Development/nutech-erp/docs/brd-nutech.md)
   - Status: Living Document — Active Single Source of Truth.
   - Status Labels:
     - `CONFIRMED`: Verified operational fact from the field.
     - `CONFIRMED DESIGN DECISION`: Agreed architectural/system decision.
     - `DESIGN ASSUMPTION`: Temporary assumption for demo; must be validated before go-live.
     - `OUT OF SCOPE`: Strictly out of implementation scope (e.g. digital QC module, separate QC login, full GL accounting).
     - `TBD`: Undecided; never make unilateral assumptions.
     - `TECHNICAL CONSTRAINT`: Absolute architectural constraint.
2. **Feature List**: [`docs/features.md`](file:///home/cahya/Development/nutech-erp/docs/features.md)
   - Official derivative of BRD detailing MVP scope (F-01 through F-15).
   - If any conflict occurs between `features.md` and `brd-nutech.md`, the BRD takes precedence.
3. **Design System**: [`docs/design.md`](file:///home/cahya/Development/nutech-erp/docs/design.md)
   - UI design language inspired by SAP enterprise styling (light-grey 60px chrome bar, primary `#0057d2`, clean flat bands, 8px control radius, 12px media radius).
4. **Data Seeder Guidelines**: [`docs/data-seeder.md`](file:///home/cahya/Development/nutech-erp/docs/data-seeder.md)
   - Standards for initial system and demo seeders. Must adhere strictly to actual migrations and models.

---

## 2. Technical Stack & Architecture

- **Backend**: Laravel 11
- **Runtime**: PHP 8.2+ (environment: PHP 8.3)
- **UI Framework**: Filament PHP v3, Livewire v3, Tailwind CSS
- **Database**: MySQL 8.0 / MariaDB
- **Cache & Queue**: Redis
- **Deployment**: Docker Compose on Ubuntu Server (Local LAN Intranet)
- **Architecture Pattern**: Modular Monolith by Directory (`app/Domains/`)

---

## 3. Core Architectural & Engineering Principles

1. **Presentation Layer Separation**:
   - Filament Resources, Pages, and Widgets serve purely as the Presentation Layer.
   - Do not embed business logic or direct database mutations inside Filament Resources or Livewire components.

2. **Domain Service Layer**:
   - All core business logic must reside within dedicated Service classes inside the respective Domain (`app/Domains/{DomainName}/Services/`).

3. **Inventory Integrity & Mutation Rules**:
   - Inventory mutations must NEVER be executed directly from UI controllers or Filament actions.
   - All stock adjustments, receipts (GRN), and issues (Material Issue / SJ) must go through the Domain Service Layer.
   - All inventory mutations must operate within ACID database transactions using append-only ledgers.
   - Prevent negative stock under all circumstances; transactions causing negative balances must fail and roll back.

4. **Database Schema & Migrations**:
   - Schema modifications must be driven by verified requirements from the BRD, never speculative assumptions.

5. **Data Seeders**:
   - Seeders must reflect actual database migrations and models.
   - Seeders must be idempotent (safe to run multiple times).
   - Seeders must not generate invalid inventory states or delete existing project data.

6. **Authorization & Roles**:
   - Role-Based Access Control (RBAC) across roles: `marketing`, `ppic`, `warehouse`, `production`, `finance`, `management`.

7. **Documentation Integrity**:
   - Business documentation marked as TBD or Pending Decision must never be treated as final decisions without explicit validation.
   - Never overwrite, delete, or alter branding or scope in `docs/`.

---

## 4. ECC Development Workflow

When implementing features, bug fixes, or refactoring, apply the ECC engineering loop:

```text
plan -> test -> implement -> review -> verify -> remember -> improve
```

- **Planning**: Review relevant docs in `docs/` and architectural constraints before proposing changes.
- **TDD & Implementation**: Utilize installed ECC skills:
  - `laravel-patterns`: Laravel idiomatic patterns and conventions.
  - `laravel-tdd`: Test-driven development for Laravel services and endpoints.
  - `laravel-verification`: Automated verification steps and regression prevention.
  - `laravel-security`: Security audits, input validation, and sanitization.
  - `mysql-patterns`: Relational database querying, indexing, and transaction safety.
  - `redis-patterns`: Cache management and queue workers.
  - `docker-patterns`: Containerization and Docker Compose orchestration.
- **Review**: Review changes for separation of concerns (Filament presentation vs Domain service) and transactional safety.
