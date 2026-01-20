# Architecture

This document provides a comprehensive technical breakdown of the Document RAG Pipeline architecture, including system components, data flows, and design decisions.

## Table of Contents

- [System Overview](#system-overview)
- [Component Architecture](#component-architecture)
  - [Doc Capture Extension](#1-doc-capture-extension)
  - [Documentation Library](#2-documentation-library)
  - [Documentation API](#3-documentation-api)
- [Data Flows](#data-flows)
- [Data Models](#data-models)
- [Chunking Strategy](#chunking-strategy)
- [Vector Search](#vector-search)
- [Security Architecture](#security-architecture)
- [Deployment Architecture](#deployment-architecture)

---

## System Overview

The Document RAG Pipeline is a three-component system designed to capture, store, index, and query technical documentation for AI-assisted development workflows.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           DOCUMENT RAG PIPELINE                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────────┐  │
│  │   Doc Capture    │    │  Documentation   │    │   Documentation      │  │
│  │   Extension      │───▶│  Library         │───▶│   API                │  │
│  │                  │    │                  │    │                      │  │
│  │  Browser-based   │    │  GitHub-based    │    │  Cloudflare-based    │  │
│  │  capture tool    │    │  storage layer   │    │  RAG backend         │  │
│  └──────────────────┘    └──────────────────┘    └──────────────────────┘  │
│                                                                             │
│         CAPTURE              STORE                 INDEX & QUERY            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Design Principles

1. **Separation of Concerns**: Each component has a single responsibility
2. **Git as Source of Truth**: All documentation is version-controlled
3. **Convention over Configuration**: Predictable paths and schemas
4. **Incremental Processing**: Only process what has changed
5. **AI-First Design**: Optimized for AI agent consumption

---

## Component Architecture

### 1. Doc Capture Extension

A cross-browser extension built with WXT (Web Extension Tools) that captures documentation from JavaScript-rendered websites.

#### Architecture Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│                    BROWSER EXTENSION                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────┐  Messages  ┌─────────────────────────────┐│
│  │  Content Script │◄──────────▶│       Popup UI              ││
│  │                 │            │                             ││
│  │  • DOM Access   │            │  ┌─────────┐ ┌─────────┐   ││
│  │  • Extraction   │            │  │ Capture │ │  Queue  │   ││
│  │  • Turndown     │            │  │  Page   │ │  Page   │   ││
│  │                 │            │  └─────────┘ └─────────┘   ││
│  └─────────────────┘            │  ┌─────────┐ ┌─────────┐   ││
│                                 │  │Settings │ │ Preview │   ││
│  ┌─────────────────┐            │  │  Page   │ │  Page   │   ││
│  │   Background    │            │  └─────────┘ └─────────┘   ││
│  │  Service Worker │◄──────────▶│                             ││
│  │                 │  Messages  │    React + Zustand          ││
│  │  • GitHub API   │            └─────────────────────────────┘│
│  │  • Queue Mgmt   │                                           │
│  │  • Storage      │                                           │
│  └─────────────────┘                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### Extraction Pipeline

```
Page Load
    │
    ▼
┌─────────────────────┐
│  Wait for Dynamic   │  (2000ms timeout for JS rendering)
│  Content            │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐     ┌─────────────────────┐
│  Select Extractor   │────▶│  Site-Specific      │
│                     │     │  (e.g., Apple)      │
└─────────┬───────────┘     └─────────────────────┘
          │                           │
          │ No match                  │ Match
          ▼                           ▼
┌─────────────────────┐     ┌─────────────────────┐
│  Generic Extractor  │     │  Custom Selectors   │
│  (Readability)      │     │  & Rules            │
└─────────┬───────────┘     └─────────┬───────────┘
          │                           │
          └───────────┬───────────────┘
                      ▼
          ┌─────────────────────┐
          │  HTML → Markdown    │  (Turndown + GFM plugin)
          │  Conversion         │
          └─────────┬───────────┘
                    │
                    ▼
          ┌─────────────────────┐
          │  Generate           │  (gray-matter)
          │  Frontmatter        │
          └─────────┬───────────┘
                    │
                    ▼
          ┌─────────────────────┐
          │  Derive File Path   │  (from breadcrumb/URL)
          │  & Metadata         │
          └─────────────────────┘
```

#### Directory Structure

```
src/
├── entrypoints/
│   ├── popup/               # React popup UI
│   │   ├── App.tsx         # Router and layout
│   │   ├── pages/          # Page components
│   │   │   ├── Capture.tsx
│   │   │   ├── Queue.tsx
│   │   │   ├── Settings.tsx
│   │   │   └── Preview.tsx
│   │   └── components/     # Shared UI components
│   ├── content.ts          # Content script (DOM extraction)
│   └── background.ts       # Service worker (GitHub API)
├── lib/
│   ├── extractors/         # Site-specific extractors
│   │   ├── index.ts        # Extractor registry
│   │   ├── apple.ts        # Apple Developer Docs
│   │   └── generic.ts      # Readability fallback
│   ├── markdown/           # Markdown processing
│   │   ├── turndown.ts     # HTML→MD configuration
│   │   └── frontmatter.ts  # YAML generation
│   ├── github.ts           # GitHub API client
│   ├── path.ts             # Path derivation logic
│   ├── queue.ts            # Queue management
│   └── storage.ts          # Chrome storage wrapper
├── hooks/                  # React hooks
├── store/                  # Zustand state
└── styles/                 # Tailwind CSS
```

---

### 2. Documentation Library

A GitHub repository serving as the structured storage layer for captured documentation.

#### Repository Structure

```
documentation-library/
├── .github/
│   ├── workflows/
│   │   ├── validate.yml           # Validates PRs (frontmatter, paths, duplicates)
│   │   ├── notify-pipeline.yml    # Triggers RAG ingest on merge
│   │   ├── update-stats.yml       # Updates documentation statistics
│   │   ├── stale-check.yml        # Monthly stale document detection
│   │   └── auto-organize.yml      # Auto-fixes formatting issues
│   ├── scripts/                   # Node.js validation scripts
│   │   ├── validate-frontmatter.js
│   │   ├── check-duplicates.js
│   │   ├── validate-paths.js
│   │   └── check-sources.js
│   └── CODEOWNERS
│
├── .doclib/                       # Configuration
│   ├── config.yaml               # Global settings
│   ├── sources.yaml              # Source registry
│   └── schemas/
│       ├── frontmatter.schema.json
│       └── source.schema.json
│
├── sources/                       # Documentation content
│   ├── apple/
│   │   ├── .source.yaml          # Source configuration
│   │   └── {category}/{slug}.md
│   ├── react/
│   ├── cloudflare/
│   ├── typescript/
│   └── mdn/
│
└── templates/                     # New document templates
```

#### GitHub Actions Workflow

```
┌───────────────────────────────────────────────────────────────┐
│                    GITHUB ACTIONS PIPELINE                    │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  Push/PR to sources/**                                        │
│         │                                                     │
│         ▼                                                     │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                    validate.yml                          │ │
│  │  • Frontmatter schema validation (AJV)                   │ │
│  │  • Duplicate URL detection                               │ │
│  │  • Path convention enforcement                           │ │
│  │  • Source registration check                             │ │
│  └─────────────────────────────────────────────────────────┘ │
│         │                                                     │
│         │ On PR                                               │
│         ▼                                                     │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                  auto-organize.yml                       │ │
│  │  • Normalize timestamps to ISO 8601                      │ │
│  │  • Remove trailing slashes from URLs                     │ │
│  │  • Convert breadcrumb strings to arrays                  │ │
│  │  • Add missing source field                              │ │
│  └─────────────────────────────────────────────────────────┘ │
│         │                                                     │
│         │ Merge to main                                       │
│         ▼                                                     │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                notify-pipeline.yml                       │ │
│  │  1. Detect changed files (git diff)                      │ │
│  │  2. Extract affected sources                             │ │
│  │  3. Map source names → UUIDs                             │ │
│  │  4. POST /ingest { sourceId, mode: "incremental" }       │ │
│  └─────────────────────────────────────────────────────────┘ │
│         │                                                     │
│         ▼                                                     │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                  update-stats.yml                        │ │
│  │  • Count documents per source                            │ │
│  │  • Update last captured timestamps                       │ │
│  │  • Update README statistics table                        │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

#### Document Format

Every document follows a strict format with YAML frontmatter:

```markdown
---
title: "Document Title"                    # Required, 1-200 chars
url: "https://source.com/path"            # Required, valid URI
capturedAt: "2025-01-20T10:30:00.000Z"    # Required, ISO 8601

breadcrumb:                                # Recommended
  - Category
  - Subcategory
  - Document Title
version: "18"                              # Optional (platform/semver)
language: "typescript"                     # Optional (from enum)
source: "react"                            # Recommended
lastModified: "2025-01-15T00:00:00.000Z"  # Optional
tags:                                      # Optional, max 10
  - hooks
  - state-management
---

# Document Content

Markdown content follows...
```

#### Path Convention

```
sources/{source}/{category}/[{subcategory}/...]{slug}.md

Rules:
• All lowercase letters and numbers
• Words separated by hyphens (-)
• Maximum 6 directory levels below source
• File extension: .md

Examples:
✓ sources/react/hooks/use-state.md
✓ sources/apple/swiftui/views/text.md
✗ sources/React/Hooks/useState.md (case, camelCase)
```

---

### 3. Documentation API

A Cloudflare Workers-based RAG backend for indexing and querying documentation.

#### Layer Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        ACCESS LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────────┐    ┌──────────────────────────────┐  │
│  │     MCP Server       │    │      HTTP Clients            │  │
│  │                      │    │                              │  │
│  │  • search_docs       │    │  • /retrieve (agents)        │  │
│  │  • list_sources      │    │  • /chat (humans)            │  │
│  │                      │    │  • /sources (management)     │  │
│  │  Local Node.js       │    │  • /ingest (triggers)        │  │
│  └──────────┬───────────┘    └──────────────┬───────────────┘  │
│             │                               │                   │
│             └───────────────┬───────────────┘                   │
│                             │ HTTP                              │
└─────────────────────────────┼───────────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────────┐
│                       WORKER LAYER                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    Cloudflare Workers                           │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   Router     │  │    Auth      │  │   Response           │  │
│  │   (Hono)     │  │  Middleware  │  │   Synthesis          │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│                                                                 │
└─────────────────────────────┬───────────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────────┐
│                      STORAGE LAYER                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Vectorize   │  │     D1       │  │         R2           │  │
│  │              │  │              │  │                      │  │
│  │  768-dim     │  │  sources     │  │  Raw documents       │  │
│  │  vectors     │  │  documents   │  │  (backup/audit)      │  │
│  │  + metadata  │  │  chunks      │  │                      │  │
│  │              │  │  ingest_logs │  │                      │  │
│  │              │  │  conversations│ │                      │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│                                                                 │
└─────────────────────────────┬───────────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────────┐
│                    PROCESSING LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                  Cloudflare Workflows                           │
│                                                                 │
│  ┌────────────────────────────────────────────────────────────┐│
│  │                   Ingestion Pipeline                       ││
│  │                                                            ││
│  │  Document      Change        Process       Embed &         ││
│  │  Discovery ──▶ Detection ──▶ & Chunk ──▶  Store           ││
│  │                                                            ││
│  │  • GitHub API  • SHA-256    • Parse MD    • Workers AI     ││
│  │  • Web crawl   • Hash       • Chunk       • Vectorize      ││
│  │  • R2 bucket   • Compare    • Classify    • D1 metadata    ││
│  │                                                            ││
│  └────────────────────────────────────────────────────────────┘│
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### Directory Structure

```
src/
├── index.ts                    # Worker entry, Hono router
├── routes/
│   ├── retrieve.ts            # POST /retrieve (agent endpoint)
│   ├── chat.ts                # POST /chat (human endpoint)
│   ├── ingest.ts              # POST /ingest (trigger workflow)
│   └── sources.ts             # Source CRUD operations
├── workflows/
│   └── ingest.ts              # Cloudflare Workflow definition
├── lib/
│   ├── chunker/               # Chunking logic
│   │   ├── index.ts           # Orchestrator
│   │   ├── markdown.ts        # AST parsing (unified/remark)
│   │   ├── code.ts            # Code block handling
│   │   └── tokenizer.ts       # Token counting (tiktoken)
│   ├── embedder.ts            # Workers AI wrapper
│   ├── vectorize.ts           # Vectorize operations
│   ├── storage.ts             # D1 operations
│   └── fetchers/
│       ├── github.ts          # GitHub API
│       ├── website.ts         # Web crawler
│       └── r2.ts              # R2 storage
├── types/                     # TypeScript interfaces
└── utils/                     # Helpers (auth, errors, validation)

mcp-server/
├── src/
│   └── index.ts               # MCP server (Node.js)
└── package.json

migrations/
└── 0001_initial.sql           # D1 schema
```

---

## Data Flows

### Capture Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CAPTURE FLOW                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  User navigates to documentation page                                       │
│       │                                                                     │
│       ▼                                                                     │
│  [Click Extension Icon]                                                     │
│       │                                                                     │
│       ▼                                                                     │
│  Popup sends EXTRACT message to Content Script                              │
│       │                                                                     │
│       ▼                                                                     │
│  Content Script waits for dynamic content (2000ms)                          │
│       │                                                                     │
│       ▼                                                                     │
│  ┌─────────────────┐                                                        │
│  │ Domain Match?   │──Yes──▶ Site-Specific Extractor                        │
│  └────────┬────────┘                │                                       │
│           │ No                      │                                       │
│           ▼                         │                                       │
│  Generic Extractor (Readability)    │                                       │
│           │                         │                                       │
│           └─────────┬───────────────┘                                       │
│                     ▼                                                       │
│  Extract: title, HTML, breadcrumb, version, language                        │
│                     │                                                       │
│                     ▼                                                       │
│  Convert HTML → Markdown (Turndown + GFM)                                   │
│                     │                                                       │
│                     ▼                                                       │
│  Generate YAML frontmatter                                                  │
│                     │                                                       │
│                     ▼                                                       │
│  Derive file path from breadcrumb/URL                                       │
│                     │                                                       │
│                     ▼                                                       │
│  Return to Popup for user review                                            │
│                     │                                                       │
│                     ▼                                                       │
│  [User clicks Push] or [Add to Queue]                                       │
│                     │                                                       │
│                     ▼                                                       │
│  Background Worker commits to GitHub via API                                │
│                     │                                                       │
│                     ▼                                                       │
│  File appears in documentation-library repo                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Ingestion Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          INGESTION FLOW                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  GitHub Webhook (push to main) or Manual POST /ingest                       │
│       │                                                                     │
│       ▼                                                                     │
│  ┌────────────────────────────────────────┐                                 │
│  │        STAGE 1: DISCOVERY              │                                 │
│  │                                        │                                 │
│  │  • List files in source directory      │                                 │
│  │  • Filter for .md files                │                                 │
│  │  • Build document inventory            │                                 │
│  └────────────────┬───────────────────────┘                                 │
│                   │                                                         │
│                   ▼                                                         │
│  ┌────────────────────────────────────────┐                                 │
│  │     STAGE 2: CHANGE DETECTION          │                                 │
│  │                                        │                                 │
│  │  • Compute SHA-256 hash of content     │                                 │
│  │  • Compare with stored hash in D1      │                                 │
│  │  • Mark: NEW | CHANGED | UNCHANGED     │                                 │
│  │                                        │                                 │
│  │  Incremental: Skip UNCHANGED           │                                 │
│  │  Full: Process all                     │                                 │
│  └────────────────┬───────────────────────┘                                 │
│                   │                                                         │
│                   ▼                                                         │
│  ┌────────────────────────────────────────┐                                 │
│  │    STAGE 3: PROCESSING (per doc)       │                                 │
│  │                                        │                                 │
│  │  ┌──────────────────────────────────┐  │                                 │
│  │  │ 3a. Fetch                        │  │                                 │
│  │  │  • Download from GitHub/R2       │  │                                 │
│  │  │  • Parse frontmatter             │  │                                 │
│  │  └──────────────┬───────────────────┘  │                                 │
│  │                 ▼                      │                                 │
│  │  ┌──────────────────────────────────┐  │                                 │
│  │  │ 3b. Chunk                        │  │                                 │
│  │  │  • Parse Markdown AST            │  │                                 │
│  │  │  • Identify semantic boundaries  │  │                                 │
│  │  │  • Split into 400-500 token chunks│ │                                 │
│  │  │  • Add 75-token overlap          │  │                                 │
│  │  │  • Classify chunk types          │  │                                 │
│  │  └──────────────┬───────────────────┘  │                                 │
│  │                 ▼                      │                                 │
│  │  ┌──────────────────────────────────┐  │                                 │
│  │  │ 3c. Embed                        │  │                                 │
│  │  │  • Batch chunks (up to 100)      │  │                                 │
│  │  │  • Call Workers AI               │  │                                 │
│  │  │  • Get 768-dim vectors           │  │                                 │
│  │  └──────────────┬───────────────────┘  │                                 │
│  │                 ▼                      │                                 │
│  │  ┌──────────────────────────────────┐  │                                 │
│  │  │ 3d. Store                        │  │                                 │
│  │  │  • Upsert vectors to Vectorize   │  │                                 │
│  │  │  • Upsert metadata to D1         │  │                                 │
│  │  │  • Update document hash          │  │                                 │
│  │  └──────────────────────────────────┘  │                                 │
│  │                                        │                                 │
│  └────────────────┬───────────────────────┘                                 │
│                   │                                                         │
│                   ▼                                                         │
│  Log ingestion results (documents processed, chunks created, errors)        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Query Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            QUERY FLOW                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────┐    ┌─────────────────────────────────────┐│
│  │    /retrieve (Agents)       │    │         /chat (Humans)              ││
│  │                             │    │                                     ││
│  │  Input:                     │    │  Input:                             ││
│  │  • query: string            │    │  • message: string                  ││
│  │  • topK: number             │    │  • conversationId?: string          ││
│  │  • threshold: number        │    │  • filters?: object                 ││
│  │  • filters?: object         │    │  • stream?: boolean                 ││
│  └──────────────┬──────────────┘    └──────────────┬──────────────────────┘│
│                 │                                  │                       │
│                 └──────────────┬───────────────────┘                       │
│                                │                                           │
│                                ▼                                           │
│                 ┌──────────────────────────────┐                           │
│                 │      Embed Query             │                           │
│                 │                              │                           │
│                 │  Workers AI → 768-dim vector │                           │
│                 └──────────────┬───────────────┘                           │
│                                │                                           │
│                                ▼                                           │
│                 ┌──────────────────────────────┐                           │
│                 │     Vector Search            │                           │
│                 │                              │                           │
│                 │  Vectorize query with:       │                           │
│                 │  • Cosine similarity         │                           │
│                 │  • Metadata filters          │                           │
│                 │  • Score threshold           │                           │
│                 └──────────────┬───────────────┘                           │
│                                │                                           │
│                 ┌──────────────┴───────────────┐                           │
│                 │                              │                           │
│                 ▼                              ▼                           │
│  ┌─────────────────────────┐    ┌─────────────────────────────────────────┐│
│  │   /retrieve Response    │    │         /chat Response                  ││
│  │                         │    │                                         ││
│  │  Return ranked chunks:  │    │  1. Load conversation context           ││
│  │  • chunkId              │    │  2. Build prompt with top chunks        ││
│  │  • content              │    │  3. Call Llama 3.1 8B for synthesis     ││
│  │  • score                │    │  4. Stream or return response           ││
│  │  • metadata             │    │  5. Save to conversation history        ││
│  │                         │    │  6. Include source citations            ││
│  └─────────────────────────┘    └─────────────────────────────────────────┘│
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Data Models

### Database Schema (D1)

```sql
-- Documentation sources (React, TypeScript, etc.)
CREATE TABLE sources (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL UNIQUE,
    display_name TEXT NOT NULL,
    type TEXT NOT NULL,           -- 'github' | 'website' | 'manual'
    config TEXT NOT NULL,         -- JSON: repo, branch, docs_path, etc.
    status TEXT DEFAULT 'active',
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);

-- Individual documentation pages/files
CREATE TABLE documents (
    id TEXT PRIMARY KEY,
    source_id TEXT NOT NULL REFERENCES sources(id),
    url TEXT NOT NULL,
    file_path TEXT NOT NULL,
    title TEXT NOT NULL,
    version TEXT,
    content_hash TEXT NOT NULL,   -- SHA-256 for change detection
    status TEXT DEFAULT 'active',
    captured_at TEXT NOT NULL,
    indexed_at TEXT,
    UNIQUE(source_id, url, version)
);

-- Searchable chunks with classifications
CREATE TABLE chunks (
    id TEXT PRIMARY KEY,
    document_id TEXT NOT NULL REFERENCES documents(id),
    content TEXT NOT NULL,
    chunk_type TEXT NOT NULL,     -- 'prose' | 'code' | 'example' | 'api_reference' | 'mixed'
    chunk_index INTEGER NOT NULL,
    token_count INTEGER NOT NULL,
    char_count INTEGER NOT NULL,
    code_language TEXT,           -- For code chunks
    heading_hierarchy TEXT,       -- JSON array of parent headings
    created_at TEXT NOT NULL
);

-- Ingestion run tracking
CREATE TABLE ingest_logs (
    id TEXT PRIMARY KEY,
    source_id TEXT NOT NULL REFERENCES sources(id),
    workflow_id TEXT,
    mode TEXT NOT NULL,           -- 'full' | 'incremental'
    status TEXT NOT NULL,         -- 'running' | 'completed' | 'failed'
    documents_processed INTEGER DEFAULT 0,
    documents_skipped INTEGER DEFAULT 0,
    chunks_created INTEGER DEFAULT 0,
    errors TEXT,                  -- JSON array
    started_at TEXT NOT NULL,
    completed_at TEXT
);

-- Chat conversation history
CREATE TABLE conversations (
    id TEXT PRIMARY KEY,
    messages TEXT NOT NULL,       -- JSON array of messages
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    expires_at TEXT NOT NULL      -- 24-hour TTL
);
```

### Vector Metadata (Vectorize)

Each vector in Vectorize includes metadata for filtering:

```typescript
interface VectorMetadata {
  // Source identification
  source: string;           // "react", "typescript", etc.
  sourceDisplayName: string;

  // Document context
  documentId: string;
  path: string;             // File path in repo
  url: string;              // Original documentation URL
  version: string | null;

  // Chunk classification
  chunkType: 'prose' | 'code' | 'example' | 'api_reference' | 'mixed';
  chunkIndex: number;
  codeLanguage: string | null;
  headingHierarchy: string[];  // ["React", "Hooks", "useState"]
}
```

---

## Chunking Strategy

The chunking system is designed specifically for technical documentation, prioritizing code context preservation.

### Chunk Types

| Type | Description | Handling |
|------|-------------|----------|
| `prose` | Regular explanatory text | Split at paragraph boundaries |
| `code` | Standalone code blocks | Preserve whole if <600 tokens |
| `example` | Code with surrounding explanation | Keep as atomic unit |
| `api_reference` | API method/property documentation | Group related items |
| `mixed` | Prose with embedded code | Preserve code-prose relationships |

### Chunking Algorithm

```
Input: Markdown document

1. Parse to AST (unified/remark)
2. Walk AST identifying:
   - Headings (establish hierarchy)
   - Code blocks (mark boundaries)
   - Paragraphs (split points)

3. Build chunks:
   For each section:
     - If code block alone < 600 tokens:
         → Create single 'code' chunk
     - If code block with surrounding text:
         → Create 'example' chunk (atomic)
     - If prose without code:
         → Split at paragraph boundaries
         → Target 400-500 tokens
         → Add 75-token overlap

4. Classify each chunk by content analysis

5. Preserve heading hierarchy as metadata

Output: Array of typed chunks with metadata
```

### Configuration

```typescript
const chunkingConfig = {
  maxTokens: 500,         // Maximum chunk size
  minTokens: 50,          // Avoid tiny fragments
  overlapTokens: 75,      // Context continuity
  codeBlockHandling: 'preserve',  // Keep code intact
  headingAsContext: true  // Include parent headings
};
```

---

## Vector Search

### Embedding Model

- **Model**: `@cf/baai/bge-base-en-v1.5`
- **Dimensions**: 768
- **Batch Size**: Up to 100 texts per API call
- **Provider**: Cloudflare Workers AI

### Search Parameters

```typescript
interface SearchRequest {
  query: string;
  topK?: number;           // Default: 5, Max: 20
  threshold?: number;      // Default: 0.7, Range: 0-1
  filters?: {
    sources?: string[];    // Filter by source
    versions?: string[];   // Filter by version
    chunkTypes?: string[]; // Filter by chunk type
    languages?: string[];  // Filter by code language
  };
}
```

### Similarity Metrics

- **Algorithm**: Cosine similarity
- **Threshold**: Configurable, default 0.7
- **Ranking**: Descending by similarity score

---

## Security Architecture

### Authentication

```
┌─────────────────────────────────────────────────────────────────┐
│                    AUTHENTICATION FLOW                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Client Request                                                 │
│       │                                                         │
│       ▼                                                         │
│  Authorization: Bearer <API_KEY>                                │
│       │                                                         │
│       ▼                                                         │
│  ┌─────────────────────────────────────┐                       │
│  │        Auth Middleware              │                       │
│  │                                     │                       │
│  │  1. Extract Bearer token            │                       │
│  │  2. Compare with Worker secret      │                       │
│  │  3. Reject if mismatch              │                       │
│  └─────────────────────────────────────┘                       │
│                                                                 │
│  Protected Routes:                                              │
│  • POST /retrieve                                               │
│  • POST /chat                                                   │
│  • POST /ingest                                                 │
│  • POST /sources                                                │
│  • DELETE /sources/:id                                          │
│                                                                 │
│  Public Routes:                                                 │
│  • GET /health                                                  │
│  • GET /sources (list only)                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Browser Extension Security

- **GitHub PAT**: Stored in `chrome.storage.sync` (encrypted by browser)
- **Permissions**: Minimal (activeTab, storage, contextMenus)
- **Content Scripts**: Only injected on user action
- **CSP**: Strict Content Security Policy in manifest

### API Security

- **Secrets**: Stored as Cloudflare Worker secrets (encrypted)
- **CORS**: Configurable allowed origins
- **Rate Limiting**: Cloudflare automatic DDoS protection
- **Input Validation**: Zod schemas on all endpoints

---

## Deployment Architecture

### Production Setup

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        DEPLOYMENT ARCHITECTURE                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         CLOUDFLARE EDGE                             │   │
│  │                                                                     │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌───────────┐  │   │
│  │  │   Worker    │  │  Vectorize  │  │     D1      │  │    R2     │  │   │
│  │  │   (API)     │  │  (Vectors)  │  │  (SQLite)   │  │  (Blobs)  │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └───────────┘  │   │
│  │                                                                     │   │
│  │  ┌─────────────┐  ┌─────────────────────────────────────────────┐  │   │
│  │  │  Workflows  │  │              Workers AI                     │  │   │
│  │  │ (Ingestion) │  │  • Embeddings (bge-base-en-v1.5)           │  │   │
│  │  │             │  │  • LLM (llama-3.1-8b-instruct)             │  │   │
│  │  └─────────────┘  └─────────────────────────────────────────────┘  │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                            GITHUB                                   │   │
│  │                                                                     │   │
│  │  ┌─────────────────────────────┐  ┌─────────────────────────────┐  │   │
│  │  │   documentation-library     │  │      GitHub Actions         │  │   │
│  │  │   (Storage Repository)      │  │      (CI/CD Workflows)      │  │   │
│  │  └─────────────────────────────┘  └─────────────────────────────┘  │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         LOCAL (Developer)                           │   │
│  │                                                                     │   │
│  │  ┌─────────────────────────────┐  ┌─────────────────────────────┐  │   │
│  │  │   Browser Extension         │  │      MCP Server             │  │   │
│  │  │   (Chrome/Firefox/Safari)   │  │      (Node.js)              │  │   │
│  │  └─────────────────────────────┘  └─────────────────────────────┘  │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Scaling Characteristics

| Component | Scaling Model |
|-----------|---------------|
| Worker (API) | Edge-distributed, auto-scales |
| Vectorize | Managed, auto-scales |
| D1 | Replicated SQLite, read replicas |
| R2 | Object storage, unlimited |
| Workflows | Durable execution, step-based |
| Workers AI | Shared GPU inference, queued |

### Cost Optimization

- **Incremental ingestion**: Only process changed documents
- **Batch operations**: Embeddings batched up to 100 texts
- **Edge caching**: Frequently accessed sources cached
- **Conversation TTL**: Auto-expire chat history after 24 hours

---

*This architecture document describes the design of a documentation RAG pipeline. Implementation details are available in the private repository.*
