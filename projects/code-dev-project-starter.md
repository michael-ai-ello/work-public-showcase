# Code Dev Project Starter

> **Repository:** `code-dev-project-starter` · **Visibility:** private · **Category:** Code-Dev Reference

Greenfield starter repo for agentic code development. Copy the folder into a new project, point an agent at the kickoff prompt, and the work begins from the same stack, architecture, data access, hosting, and commit patterns.

---

## Inspiration

After I was introduced to agentic code development, it took time to learn what works best, and what makes the most sense given the experience I already had. I wanted a starter folder that begins projects in a standard way, mixing in the patterns I had picked up so those patterns stay consistent from one project to the next. I made it a repo so it can be fine-tuned later, whenever a purpose or an adjustment needs to be addressed.

## Current State / Phase

Still in testing. The open check is the full flow when the starter is handed to an AI coding agent. It is built around one stack, one architecture, one database access pattern, one VM hosting path, and one git commit pattern that I have become acquainted with. That baseline is expected to stay as it is.

## Future Directions

Later passes can add other stacks, technologies, architectures, database access patterns, hosting paths, and git commit patterns, especially when a role or position calls for something different. This starter is the baseline for those additions. A lot of the fundamentals are expected to remain.

## Stack Summary

The default path is locked. Alternate designs live in separate reference files and are opened only when that fork is selected.

| Area | Details |
|------|---------|
| **Primary languages** | C#, TypeScript, T-SQL, PowerShell, Shell |
| **Frameworks & libraries** | ASP.NET Core Web API, Dapper, React, TypeScript, Vite, ASP.NET Core Identity, xUnit, Playwright |
| **Architecture** | Clean Architecture · DDD-lite by default (Api / Application / Domain / Infrastructure / Web) · Thin HTTP adapters · Stored procedures through `DBQueryHelper` and `DbConstants` · Auth mode A (permission catalog), B (fixed roles), or C (no auth) |
| **Deployment hints** | Local-dev by default on Windows · `LOCAL-SQL-DB-CONNECTION-STRING` · PowerShell runners (`run`, `stop`, `db`, `test`) · Phase commit titles during the planned band, then `Adjustment - ` · Optional hosting fork: Ubuntu 24.04, SQL Server 2025 Express, branches `local-dev` → `dev-prod` → `prod-hosted`, `host-bootstrap-dev-prod.sh` |

## Features

- Phase 00 kickoff prompt that maps unordered product notes into one master plan before application code
- Default stack lock: newest stable ASP.NET Core, SQL Server, Dapper stored procedures, React + TypeScript + Vite
- Reference forks kept beside the prompt: DDD-full, auth mode A, auth mode B, hosting beyond local-dev, and UX
- Data access and layer locks so stores, procedures, constants, and thin controllers stay consistent
- PowerShell runner contract and a phase-based git commit title pattern
- Development log as the single ops doc (shell, runners, corrections, hard-won entries)
- Host bootstrap script for the VM path when hosting is in scope

## Notable Services & Folders

- GREENFIELD-STARTER-PROMPT.md
- greenfield-references/
- DEVELOPMENT-LOG.md
- host-bootstrap-dev-prod.sh

## Sanitized Directory Overview

High-level layout only — no source files, configs, or secrets are published here.

```
GREENFIELD-STARTER-PROMPT.md — Phase 00 kickoff contract (stack locks, phases, handoff)/
greenfield-references/ — DDD-full, auth mode A, auth mode B, hosting, UX (opened only when selected)/
DEVELOPMENT-LOG.md — shell, runners, sqlcmd corrections, entries/
host-bootstrap-dev-prod.sh — Ubuntu 24.04 + SQL Server 2025 Express first-boot template/
```

## Screenshots / Media

<!-- Replace placeholders with sanitized screenshots when ready -->

| View | Placeholder |
|------|-------------|
| Primary UI | `assets/projects/code-dev-project-starter/screenshot-primary.png` |
| Architecture / diagram | `assets/projects/code-dev-project-starter/screenshot-architecture.png` |
| Secondary flow | `assets/projects/code-dev-project-starter/screenshot-secondary.png` |

---

[← Back to portfolio](../README.md#projects)
