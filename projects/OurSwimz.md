# OurSwimz — Swim Team Management

> **Repository:** [`OurSwimz`](https://github.com/michael-ai-ello/OurSwimz) · **Visibility:** public repo (app runtime is private/VM) · **Category:** Production & Client Applications

Full-stack swim team management app for coaches, parents, and swimmers: seasons, schedules, workouts, meet lineups, logs/video, goals, documents, and related team workflows. Rebuild of earlier SwimSwam season apps on a cleaner ASP.NET Core + React + SQL Server stack.

---

## Inspiration

Began as the same idea behind the earlier showcase entries **SwimSwam — Production** (`swimswam-prod`) and **SwimSwam — Development** (`swimswamzzz-dev`): use web development skills from an assistant coach / competitive swimming background to organize team workflows—schedules, meets, rosters, and day-to-day management tools—in one place.

Those earlier repos ran a live test season with real team use. Relative success and feedback from that run inspired **OurSwimz**: a full revamp with a more organized code approach so the next season can look, perform, and operate smoother. Product screens and actions still follow the production SwimSwam behavior baseline; the platform (Postgres/Supabase + role-split static JS) was replaced rather than patched.

This showcase entry **merges and supersedes** those two project pages. The prior SwimSwam production and development entries are retired here in favor of this single evolutionary line.

## Current State / Phase

Past local-dev feature work and into a **dev-test VM** environment (Linux rehearsal host): season login and navigation smoke-tested over the VM public IP. Ready for migration to a **domain-based VM** for a real production environment with public access for coaches, parents, and swimmers.

Still scoped as a **demo / test season**—not a multi-team SaaS rollout—aimed at a select team/season planned for upcoming coaching use.

## Future Directions

- Promote to hosted-prod on a dedicated VM with DNS (`ourswimz.xyz`), TLS, and verified transactional mail
- Run one coaching season in production; harden backups, promotion, and operator tooling from live use
- Expand only after that season validates the rebuild—not a broad multi-team product yet

## Stack Summary

| Area | Details |
|------|---------|
| **Primary languages** | C#, TypeScript, T-SQL, CSS, PowerShell |
| **Frameworks & libraries** | ASP.NET Core, Dapper, React 19, Vite, Tailwind, Mapbox GL, i18next, Resend, faster-whisper, xUnit, Playwright |
| **Architecture** | Three season roles (coach / parent / swimmer) · API + React SPA · SQL Server stored procedures · Disk file storage · Separate transcription worker · Branch map: `local-dev` → `dev-prod` → `hosted-prod` |
| **Deployment hints** | .NET 10 · SQL Server Express on Ubuntu · nginx + Kestrel · `scripts/run`, `setup`, `sync`, `db`, `deploy` · Secrets via env / gitignored appsettings (names only in examples) |

## Features

- Season people, roster, and role-based auth (coach, parent, swimmer)
- Schedule: practices, meets, team events, announcements, attendance
- Workout builder; swim logs and video (with conversion); goals
- Meet lineups, MeetHelper splits/diving/exports, coach audio transcription notes
- Documents/forms, circles, carpool, playlist, recruit profile, stretch sets
- Swim Data grids, scouting imports, and optional AI write-ups
- Maps for pools/meets; i18n; coach email compose; operator/admin portal on VM
- Unit, integration, and Playwright coverage with scripted local and VM promote flows

## Notable Services & Folders

- src/OurSwimz.Api/
- src/OurSwimz.Data/
- src/OurSwimz.TranscriptionWorker/
- client/
- sql/
- scripts/
- deploy/
- tests/

## Sanitized Directory Overview

High-level layout only — no source files, configs, or secrets are published here.

```
src/OurSwimz.Api/ — ASP.NET Core API (auth, seasons, media routes)/
src/OurSwimz.Data/ — Dapper + DbConstants for procedures/
src/OurSwimz.TranscriptionWorker/ — coach-audio transcription jobs/
client/ — React + TypeScript + Vite SPA/
sql/ — schema, procedures, seed/
scripts/ — setup, run, test, sync, db/
deploy/ — VM host bootstrap and operator notes/
tests/ — unit, integration, Playwright/
```

## Screenshots / Media

<!-- Replace placeholders with sanitized screenshots when ready -->

| View | Placeholder |
|------|-------------|
| Primary UI | `assets/projects/OurSwimz/screenshot-primary.png` |
| Architecture / diagram | `assets/projects/OurSwimz/screenshot-architecture.png` |
| Secondary flow | `assets/projects/OurSwimz/screenshot-secondary.png` |

---

[← Back to portfolio](../README.md#projects)
