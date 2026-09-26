# Artitechture — Architecture Firm Showcase

> **Repository:** `artitechture` · **Visibility:** private · **Category:** Platform, CMS & Content

Local multi-tenant CMS for an architecture firm: a public showcase, a firm page builder, and a small client portal for work that is underway.

---

## Inspiration

I met someone who owned an architecture firm, and I also know someone who is into architecture. From that I pictured a simple proof-of-concept site: a CMS-style presentation, showcase, and portfolio, with a few client interactions. It was not meant to be hosted or used as a real online business. I still built it as a neat, cleanly organized full-stack practice project.

## Current State / Phase

Fully functional locally as intended. Public firm pages, firm administration, and the client portal all run on one machine. The interface and several interactions can still be improved, especially the CMS-style editing components.

## Future Directions

Laid out so it can be loaded on a VM once the host, database, and public map token are configured. Putting it online for real web access is outside the current plan.

## Stack Summary

| Area | Details |
|------|---------|
| **Primary languages** | C#, TypeScript, TSQL, CSS, PowerShell |
| **Frameworks & libraries** | ASP.NET Core, Dapper, React 19, Vite, Tailwind, Mapbox GL, xUnit, Playwright |
| **Architecture** | Path-slug tenancy · Page builder with one live theme and layout per slot · Project portal kept separate from platform admin |
| **Deployment hints** | .NET 10 · SQL Server via `LOCAL-SQL-DB-CONNECTION-STRING` · `scripts/run` starts the API and Vite · Release build publishes the API and copies the SPA into `wwwroot` |

## Features

- Public firm site: Home, About, Contact, and project pages
- Page builder with themes, named layouts, and content blocks
- Showcase map, office pin, and a fixed catalog of work icons
- Platform admin, firm admin, labeled staff, and client roles
- Project portal with notes, images, files, and approval tallies
- Slug changes that keep older addresses as redirects
- SQL migrations applied in name order, plus a local demo-firm seed
- API tests and Playwright checks for the main gates

## Notable Services & Folders

- src/Artitechture.Api/
- src/Artitechture.Web/
- db/migrations/
- scripts/
- tests/

## Sanitized Directory Overview

High-level layout only — no source files, configs, or secrets are published here.

```
src/Artitechture.Api/ — firms, identity, pages, projects, portal, maps, storage/
src/Artitechture.Web/ — public site, admin tools, and portal/
db/migrations/ — SQL applied in name order/
scripts/ — setup, build, run, and seed/
tests/ — API and browser checks/
```

## Screenshots / Media

Example views from the application:

### Screenshot 1

![Screenshot 1](../assets/projects/artitechture/screenshot-primary.png)

### Screenshot 2

![Screenshot 2](../assets/projects/artitechture/screenshot-architecture.png)

### Screenshot 3

![Screenshot 3](../assets/projects/artitechture/screenshot-secondary.png)

### Screenshot 4

![Screenshot 4](../assets/projects/artitechture/screenshot-04.png)

---

[← Back to portfolio](../README.md#projects)
