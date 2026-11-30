# OnboardingPOC — HR / Candidate Onboarding POC

> **Repository:** `onboarding-poc` · **Visibility:** private · **Category:** HR & Enterprise Onboarding

Local-dev HR onboarding POC that consolidates branding, lifecycle stages, CMS modules (trainings, forms, assessments, challenges), document library, fingerprinting coordination, background-check review, and determination email into one single-tenant company shell—with a candidate portal and staff workspaces.

---

## Inspiration

While applying to various jobs and reflecting on past roles, I kept noticing how onboarding is usually spread across systems, websites, emails, documents, and trainings. That led to another POC-style scenario: a small web app meant to streamline and organize those pieces together. The intent was not to claim HR-process expertise or mirror any one company's real workflows, but to cover a majority of what onboarding often involves, built to account for variability across real company scenarios and dynamics.

## Current State / Phase

Fully functional **POC** app. No live vendor integrations or full network-domain setup for Resend email, but prepared to bootstrap on a local development server and serve internally—or be configured for remote hosting. First version: solid end-to-end coverage with room for smoother interaction, aesthetic tweaks, more options/settings, and performance/caching improvements.

## Future Directions

- Interaction polish and small aesthetic refinements across staff and candidate surfaces
- Broader options/settings and configuration flexibility
- Performance, caching, and related operational enhancements
- Optional live Resend domain and vendor adapters when a real environment warrants them

## Stack Summary

| Area | Details |
|------|---------|
| **Primary languages** | C#, TypeScript, T-SQL, CSS, PowerShell |
| **Frameworks & libraries** | ASP.NET Core (.NET 11), Dapper, ASP.NET Core Identity, React 19, Vite, Puck, TipTap, Excalidraw, Resend (wired), xUnit, Playwright |
| **Architecture** | Clean Architecture (Api / Domain / Application / Infrastructure / Web) · Single-tenant company instance · BFF-style cookie auth · Stored-procedure–heavy SQL · CMS Draft/Publish · Mockable background-check / fingerprinting ports |
| **Deployment hints** | Local-dev via `scripts/run` · SQL Server (`LOCAL-SQL-DB-CONNECTION-STRING`, catalog `OnboardingPOC`) · `db.ps1 -refresh` or `-init` · Secrets via gitignored appsettings / user-secrets |

## Features

- Company branding shell (display name, logo, theme) and flexible RBAC / custom roles
- Configurable candidate lifecycle stages and per-person onboarding packages
- Candidate portal for assigned modules; staff queues and package workspaces
- CMS catalog: trainings (Puck + TipTap + Excalidraw steps), digital forms, assessments, software challenges
- Region-aware document / template library (countries + US states overlays)
- Progression notes, multi-interview records, approvals, and determination compose/send (Resend-shaped)
- Fingerprinting coordination and background-check adapters with mocks
- Unit, integration, and Playwright gates; demo seed and company-fresh `-init` paths

## Notable Services & Folders

- src/OnboardingPOC.Api/
- src/OnboardingPOC.Domain/
- src/OnboardingPOC.Application/
- src/OnboardingPOC.Infrastructure/
- src/OnboardingPOC.Web/
- sql/
- scripts/
- tests/
- docs/

## Sanitized Directory Overview

High-level layout only — no source files, configs, or secrets are published here.

```
src/OnboardingPOC.Api/ — ASP.NET Core host (Identity cookie auth, feature APIs)/
src/OnboardingPOC.Domain/ — entities and domain constants/
src/OnboardingPOC.Application/ — use cases / ports/
src/OnboardingPOC.Infrastructure/ — Dapper/sprocs, Identity, Resend, storage, vendor adapters/
src/OnboardingPOC.Web/ — React + TypeScript + Vite SPA (client/)/
sql/ — schema, procedures, seed/
scripts/ — run, stop, db, test/
tests/ — Unit, Integration, Playwright/
docs/ — master plan and development log/
```

## Screenshots / Media

<!-- Replace placeholders with sanitized screenshots when ready -->

| View | Placeholder |
|------|-------------|
| Primary UI | `assets/projects/onboarding-poc/screenshot-primary.png` |
| Architecture / diagram | `assets/projects/onboarding-poc/screenshot-architecture.png` |
| Secondary flow | `assets/projects/onboarding-poc/screenshot-secondary.png` |

---

[← Back to portfolio](../README.md#projects)
