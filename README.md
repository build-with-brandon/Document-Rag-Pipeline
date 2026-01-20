# Document RAG Pipeline

A self-hosted Retrieval-Augmented Generation (RAG) system designed to capture, store, index, and query technical documentation. Built for AI-assisted development workflows and conversational documentation search.

## Overview

This project is a complete end-to-end pipeline for building a private, searchable knowledge base of technical documentation. It solves the problem of accessing documentation from JavaScript-rendered sites that traditional scrapers can't handle, while providing semantic search capabilities optimized for AI coding assistants.

### Key Capabilities

- **Capture** documentation from any website, including JavaScript-rendered pages
- **Store** captured content in a structured, version-controlled repository
- **Index** documentation with intelligent chunking and vector embeddings
- **Query** via semantic search with metadata filtering
- **Integrate** with AI coding assistants (Claude Code, Cursor, etc.) via MCP

## System Components

The pipeline consists of three interconnected components:

| Component | Description | Technologies |
|-----------|-------------|--------------|
| **Doc Capture Extension** | Cross-browser extension for capturing documentation | React, TypeScript, WXT, Tailwind CSS |
| **Documentation Library** | GitHub repository serving as structured storage | GitHub Actions, YAML, JSON Schema |
| **Documentation API** | RAG backend for indexing and semantic search | Cloudflare Workers, Vectorize, D1, Workers AI |

## Features

### Browser Extension
- Capture documentation from JavaScript-rendered websites
- Convert HTML to clean Markdown with YAML frontmatter
- Site-specific extractors with intelligent fallback
- Queue system for batch captures
- Direct GitHub integration via API
- Cross-browser support (Chrome, Firefox, Safari)

### Storage Layer
- Structured Markdown files with standardized frontmatter
- JSON Schema validation for document metadata
- Automated GitHub Actions workflows for quality control
- Duplicate detection and path convention enforcement
- Automatic pipeline notification on merge

### RAG API
- Intelligent semantic chunking (preserves code + explanation together)
- Vector embeddings via Cloudflare Workers AI
- Metadata filtering by source, version, language, and chunk type
- Dual endpoints: `/retrieve` for AI agents, `/chat` for humans
- MCP server for AI assistant integration
- Incremental indexing with change detection

## Architecture Highlights

### Intelligent Chunking Strategy

The chunking system is optimized for technical documentation:

- **Semantic preservation**: Code blocks and their explanations stay together
- **Heading hierarchy**: Context from parent sections is preserved
- **Optimal sizing**: 400-500 tokens per chunk with 75-token overlap
- **Type classification**: Chunks are tagged as `prose`, `code`, `example`, `api_reference`, or `mixed`

### Three-Layer Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      ACCESS LAYER                               │
│   MCP Server (AI Agents)  │  HTTP Clients (Chat Interface)      │
└─────────────────────────────┬───────────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────────┐
│                      WORKER LAYER                               │
│              Cloudflare Workers (Main API)                      │
│   • Query routing    • Authentication    • Response synthesis   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────────┐
│                     STORAGE LAYER                               │
│   Vectorize (Vectors)  │  D1 (Metadata)  │  R2 (Raw Docs)       │
└─────────────────────────────┬───────────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────────┐
│                   PROCESSING LAYER                              │
│           Cloudflare Workflows (Ingestion Pipeline)             │
│   • Document discovery   • Change detection   • Chunking        │
└─────────────────────────────────────────────────────────────────┘
```

### Document Flow

```
Browser                 GitHub                 Cloudflare
   │                      │                        │
   │  1. Capture page     │                        │
   │──────────────────────►                        │
   │                      │                        │
   │  2. Extract content  │                        │
   │  3. Convert to MD    │                        │
   │  4. Commit to repo   │                        │
   │──────────────────────►                        │
   │                      │  5. Webhook trigger    │
   │                      │────────────────────────►
   │                      │                        │
   │                      │  6. Fetch changes      │
   │                      │◄────────────────────────
   │                      │                        │
   │                      │  7. Process & embed    │
   │                      │  8. Store vectors      │
   │                      │                        │
   │                      │  9. Ready for queries  │
   │◄─────────────────────────────────────────────│
```

## Technology Stack

### Extension
- **Framework**: WXT (Web Extension Tools)
- **UI**: React 18, Tailwind CSS 3
- **State**: Zustand
- **Content Extraction**: @mozilla/readability, Turndown
- **Validation**: Zod

### Storage
- **Platform**: GitHub
- **Validation**: AJV (JSON Schema), gray-matter
- **Automation**: GitHub Actions
- **Format**: Markdown with YAML frontmatter

### API
- **Runtime**: Cloudflare Workers
- **Router**: Hono
- **Database**: Cloudflare D1 (SQLite)
- **Vectors**: Cloudflare Vectorize
- **Embeddings**: Workers AI (`@cf/baai/bge-base-en-v1.5`)
- **LLM**: Workers AI (`@cf/meta/llama-3.1-8b-instruct`)
- **Parsing**: unified/remark ecosystem

## Supported Documentation Sources

The system is configured to capture documentation from:

- Apple Developer Documentation
- React Documentation
- Cloudflare Developers
- TypeScript Handbook
- MDN Web Docs
- Extensible to any documentation site

## Use Cases

1. **AI-Assisted Development**: Integrate with Claude Code or Cursor for instant, contextual documentation access without web search
2. **Enterprise Knowledge Base**: Build a private, searchable repository of internal and external documentation
3. **Multi-Version Support**: Index different versions of frameworks separately for version-specific queries
4. **Offline Reference**: Self-hosted alternative to relying on external documentation sites

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/retrieve` | POST | Semantic search for AI agents (returns ranked chunks) |
| `/chat` | POST | Conversational search for humans (synthesized responses) |
| `/sources` | GET | List configured documentation sources |
| `/sources` | POST | Register a new documentation source |
| `/ingest` | POST | Trigger documentation ingestion workflow |

## MCP Integration

The pipeline includes an MCP (Model Context Protocol) server for seamless AI assistant integration:

```json
{
  "mcpServers": {
    "documentation-domain": {
      "command": "node",
      "args": ["path/to/mcp-server/dist/index.js"],
      "env": {
        "DOCS_API_URL": "https://your-worker.workers.dev",
        "DOCS_API_KEY": "your-api-key"
      }
    }
  }
}
```

**Exposed Tools:**
- `search_docs` - Search documentation with filters
- `list_sources` - List available documentation sources

## Design Principles

- **Convention over Configuration**: Predictable file paths and naming conventions
- **Git as Source of Truth**: Full version history, branching, and collaboration
- **Human-Readable Storage**: Browse documentation directly on GitHub
- **Machine-Parseable**: Consistent frontmatter schema for automated processing
- **Separation of Concerns**: Query-fast Workers, long-running ingestion Workflows
- **Incremental Processing**: Change detection avoids reprocessing unchanged documents

## Performance Characteristics

- **Embedding Model**: 768-dimensional vectors via `@cf/baai/bge-base-en-v1.5`
- **Chunk Size**: 400-500 tokens with 75-token overlap
- **Batch Processing**: Up to 100 texts per embedding call, 10 documents per workflow step
- **Vector Search**: Cosine similarity with configurable threshold
- **Conversation Context**: 24-hour TTL for chat sessions

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Architecture Documentation

For a detailed technical breakdown of the system architecture, see [ARCHITECTURE.md](ARCHITECTURE.md).

---

*This repository showcases the architecture and design of a documentation RAG pipeline. The full implementation is available in a private repository.*
