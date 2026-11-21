# Generic RAG Chatbot — Enterprise Knowledge POC

> **Repository:** `generic-rag-chatbot` · **Visibility:** private · **Category:** AI / RAG & Knowledge Systems

Generic company-scoped RAG stack: department admin portals, public per-department chatbots, a cross-silo Company Assistant, plus Client / Vendor / Public Help banks and party-scoped portal chats—backed by SQL Server 2025 vectors, hybrid FTS+RRF retrieval, and OpenAI embeddings.

---

## Inspiration

Presented with another business-scoped scenario—and with this showcase already reflecting an inclination and aptitude for app solutions—an idea struck to develop a **generic** first step for adopting AI into company processes and workflows: a RAG chatbot scaffold. The design targets the most common departments with scoped chatbot interactions, some cross-over paths for interdepartmental questions, and a general admin configuration layer for testing, refinement, and ops.

## Current State / Phase

Successful **POC** across the test suite and seed-data matrix, covering a large array of departmental and interdepartmental scenarios/contexts. Not attuned to any specific real company; it is a solid foundation/scaffold to reference for actual integration or scaled implementation. Phases **00–11** in place (through Client/Vendor party portal chatbots).

## Future Directions

- Real authentication / role-based access (current logins are POC demonstration only)
- Security and domain-network hardening for enterprise deployment
- Assessing real scenario situations and optimal areas to roll out RAG solutions at a given company
- Caching, UI polish, and other interaction-convenience improvements if development continues

## Stack Summary

| Area | Details |
|------|---------|
| **Primary languages** | C#, TypeScript, T-SQL, CSS, PowerShell |
| **Frameworks & libraries** | ASP.NET Core, Dapper, React 19, Vite, OpenAI embeddings/chat, xUnit, Playwright |
| **Architecture** | Clean Architecture (Api / Domain / Application / Infrastructure / Web) · Per-department + Company + Client/Vendor/Help knowledge banks · Hybrid vector + FTS with RRF · Party focus filters and hard-scoped portal chats |
| **Deployment hints** | .NET 10 · SQL Server 2025 (`VECTOR` + FTS) · `LOCAL-SQL-DB-CONNECTION-STRING` · OpenAI key via appsettings/SQL (demo storage) · `scripts/run`, `db`, `test`, `stop` |

## Features

- Department-scoped public chatbots (HR, Finance, Sales, IT, Legal, Operations)
- Company Assistant with cross-department retrieval and citations
- Client, Vendor, and Public Help knowledge banks with dedicated admin paths
- Client/Vendor party portal chats hard-scoped to linked knowledge
- Admin portals: knowledge ingest, tags, AI settings/tunables, conversation review
- Document intake: paste, HTML/Markdown, PDF, DOCX, CSV/XLSX, and common code/text formats
- Hybrid retrieval (SQL Server `VECTOR_DISTANCE` + FTS fused with RRF); tag `$` pin UX
- Seed matrix + unit, integration, and Playwright gates

## Notable Services & Folders

- Src/GenericRagChatbot.Api/
- Src/GenericRagChatbot.Domain/
- Src/GenericRagChatbot.Application/
- Src/GenericRagChatbot.Infrastructure/
- Src/GenericRagChatbot.Web/
- sql/
- scripts/
- tests/
- docs/

## Sanitized Directory Overview

High-level layout only — no source files, configs, or secrets are published here.

```
Src/GenericRagChatbot.Api/ — ASP.NET Core host (JWT admin APIs, public chat)/
Src/GenericRagChatbot.Domain/ — entities, value objects, constants/
Src/GenericRagChatbot.Application/ — use cases / ports/
Src/GenericRagChatbot.Infrastructure/ — Dapper, OpenAI, document parsers/
Src/GenericRagChatbot.Web/ — React + TypeScript + Vite SPA/
sql/ — create DB, schema, seed, purge/
scripts/ — run, stop, db, test/
tests/ — Unit, Integration, Playwright/
docs/ — master plan (phase source of truth)/
```

## Screenshots / Media

<!-- Replace placeholders with sanitized screenshots when ready -->

| View | Placeholder |
|------|-------------|
| Primary UI | `assets/projects/generic-rag-chatbot/screenshot-primary.png` |
| Architecture / diagram | `assets/projects/generic-rag-chatbot/screenshot-architecture.png` |
| Secondary flow | `assets/projects/generic-rag-chatbot/screenshot-secondary.png` |

---

[← Back to portfolio](../README.md#projects)
