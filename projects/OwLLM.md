# OwLLM — Honors Thesis Course AI

> **Repository:** `OwLLM` · **Visibility:** private · **Category:** Academic & Education

Undergraduate honors thesis proof of concept: a course-scoped AI companion inside a small learning-management shell. Students study from uploaded course materials through guided commands; educators and school admins manage courses, content, and model settings. Retrieval runs on PostgreSQL with pgvector.

---

## Inspiration

This was my college honors thesis, built to satisfy graduation requirements. I wanted one project that pulled together what I had learned into something purposeful, and that tried to meet a current problem: how course-based AI can support studying and homework while staying close to the actual materials, instead of an open-ended chat with no course context.

It also reached back to a high-school capstone idea. That earlier project had goals I could sketch but not really build at the time. Large language models, embeddings, and retrieval made it possible to carry those ideas into a working whole—roles, courses, content, and a guided assistant in one demo. It stayed a student proof of concept: no live school system, no real LMS integration, and no claim of institutional approval. Part of the point was to leave a concrete baseline that could prompt further research.

## Current State / Phase

Relatively comprehensive, functional demo when the database is set up and an OpenAI key is configured. Local PostgreSQL with the pgvector extension, or Supabase, both work. The app covers master admin, school admin, educator, and student areas: schools and courses, enrollments, a course content directory (uploads, folders, document conversion, YouTube ingest), chunked embeddings, and course-scoped chat with commands for notes, questions, relevance, and feedback. Educators can review notes, questions, engagement, and per-course prompt context. School-level LLM settings cover the chat model, embedding model, and chunking.

It is manageable to bring up on a test VM or demo server and walk through. It is not prepared for real integration or day-to-day use at a school or institution.

## Future Directions

This codebase is finished as a thesis demo. There is no plan to keep extending it.

A later idea is to use OwLLM as the baseline for a larger, more generic AI learning-management proof of concept: the same functions, plus deeper features, rebuilt on a different stack and database, with more polish and room for a wider set of demo scenarios. That follow-on would stay a proof of concept as well—explored for potential use cases, and not formalized or approved for institutional deployment.

## Stack Summary

| Area | Details |
|------|---------|
| **Primary languages** | JavaScript, HTML, CSS, SQL (PostgreSQL) |
| **Frameworks & libraries** | Node.js, Express, `pg`, JWT, bcrypt, OpenAI, pgvector, LibreOffice convert, ffmpeg, multer, optional Supabase client |
| **Architecture** | Static multi-page frontend served by Express · Role APIs (master admin, school admin, educator, student) · Course-scoped RAG (chunk embeddings and similarity search, with full-text fallback) · School-level LLM settings |
| **Deployment hints** | Node server in `backend/` (default port 5000) · PostgreSQL + pgvector, or Supabase · Schema from `backend/sql/database.sql` · OpenAI and database credentials in a gitignored `.env` · Optional pm2 scripts · LibreOffice and ffmpeg on PATH for document and media conversion |

## Features

- Master admin, school admin, educator, and student workspaces with JWT login
- Schools, courses, enrollments, and profiles
- Course content directory: folders, upload, view/download, Office-to-PDF conversion, YouTube ingest
- Multi-format intake (PDF, Office documents, audio/video, images) into chunks and 1536-dimension embeddings
- Course-scoped LLM queries grounded in that material (`\note`, `\question`, `\relevance`, `\feedback`)
- Student notes, questions, and saved relevance responses (Curiotron)
- Educator review of questions and answers, notes, student engagement, and per-course prompt context
- School LLM configuration (chat model, embedding model, chunk settings) and analytics views

## Notable Services & Folders

- backend/api/
- backend/sql/
- backend/utils/
- frontend/pages/
- frontend/scripts/
- frontend/styles/

## Sanitized Directory Overview

High-level layout only — no source files, configs, or secrets are published here.

```
backend/api/ — Express routers for master admin, school admin, educator, and student/
backend/sql/ — schema, functions, and sample data/
backend/utils/ — database pool, LLM/RAG helpers, uploads, validation/
frontend/pages/ — static HTML by role, plus the public landing page/
frontend/scripts/ — page scripts/
frontend/styles/ — page CSS/
```

## Screenshots / Media

<!-- Replace placeholders with sanitized screenshots when ready -->

| View | Placeholder |
|------|-------------|
| Primary UI | `assets/projects/OwLLM/screenshot-primary.png` |
| Architecture / diagram | `assets/projects/OwLLM/screenshot-architecture.png` |
| Secondary flow | `assets/projects/OwLLM/screenshot-secondary.png` |

---

[← Back to portfolio](../README.md#projects)
