# ADR-000: Foundation Architecture

Status: Accepted · 2026-12-08

## Context

secondB is a local-first Visual Graph Second Brain. It must run at **$0 infrastructure cost**: no paid APIs, no paid vector databases, and only Cloudflare free tiers. Personal brains live on the user's device, and only maps the user explicitly publishes are public. The UX bar is the product: smooth on a mid-range phone and inviting to non-technical users.

## Decisions

| # | Area | Decision |
|---|---|---|
| 1 | Graph renderer | Sigma.js v3 (WebGL) using graphology as its scene model. ForceAtlas2 layout runs in a Web Worker. |
| 1b | Graph model ownership | `packages/domain` owns plain readonly types. graphology is used only inside `graph-viewport` and as a private detail of `graph-intelligence`. |
| 2 | Local storage | Official `@sqlite.org/sqlite-wasm` with the `opfs-sahpool` VFS, in one dedicated worker. Attachments are stored as OPFS files addressed by SHA-256. Safari private mode falls back to an in-memory database with a warning. |
| 2b | Local schema | See [Local schema](#local-schema). |
| 3 | Keyword search | SQLite FTS5 with BM25 ranking. |
| 3a | Linking engine | Deterministic in the MVP: TF-IDF built from `fts5vocab`, MinHash/LSH to find candidate pairs, TF-IDF/YAKE keyphrases, Louvain clustering, Personalized PageRank. Embeddings (Transformers.js) come in a later opt-in slice behind the same `GraphIntelligenceEngine` interface. |
| 3b | Algorithm language | TypeScript in a worker. Rust/WASM only if a benchmark test proves it necessary. |
| 4 | Capture scope | In the MVP: Markdown with `[[wikilinks]]` and `#tags`, universal paste/drop, URLs, text-based PDFs (lazy-loaded `pdfjs-dist`), stored images, PWA share target, Markdown/Obsidian folder and zip import. Later: OCR, browser extension, bookmark and Notion imports. |
| 4b | URL extraction | Stateless Worker proxy `GET /api/fetch-page`: HTML only, 2 MB cap, 5 s timeout, private-network addresses blocked, no logs, rate-limited. Mozilla Readability runs in the browser. A user setting turns fetching off. |
| 4c | Editor | CodeMirror 6 in Markdown live-preview mode, with `[[` autocomplete. |
| 5 | Public maps | `POST /api/maps` writes a gzipped, content-hashed JSON snapshot (notes, links, clusters, precomputed positions) and a PNG preview rendered in the browser to R2. D1 maps the slug to the current hash. Responses are edge-cached as immutable. The viewer is a separate plain-TypeScript entry of 150 KB or less. Pages Function injects OG tags. Limits: 2,000 notes and 5 MB per map. Abuse reports are stored in D1. Hosted on `*.pages.dev`. |
| 5b | Map ownership | A device-held 256-bit owner secret. D1 stores only its SHA-256 hash. Updates and deletes require `Authorization: Bearer`. No accounts. |
| 5c | Published content | Text and graph only; attachments appear as placeholders. Links pointing outside the selection are removed. Forks get new IDs and record their origin in `map_imports`. Slugs are `readable-title-<8 base58>`. |
| 6 | Monorepo | pnpm workspaces. Packages and one-way dependency rules are in [docs/GRAPH.md](docs/GRAPH.md) and enforced by dependency-cruiser. |
| 6b | UI stack | React 19, Vite, CSS modules with design tokens, and Radix UI primitives. The public viewer is plain TypeScript. |
| 6c | Agent split | See [AGENTS.md](AGENTS.md#ownership). Domain contracts are merged before any work builds on them. |
| 7 | UX budgets | Blocking checks in CI. See [AGENTS.md](AGENTS.md#ux-budgets). |
| 7b | Layout | Desktop: sidebar with search, clusters and tags; graph canvas; slide-in note panel; ⌘K palette. Mobile: capture is home, tabs are Capture, Graph and Search, and notes open in a bottom sheet. Suggested links are reviewed as cards. |
| 7c | First run | A bundled 15-note starter map is loaded through the fork flow and removed with one tap. |
| 7d | Visual language | Calm, light and dark themes, system font stack. Cluster colours come from a colour-blind-safe palette; node size reflects PageRank; edge thickness reflects link strength, with suggested links dashed. Undo toasts instead of confirmation dialogs. An accessible outline view mirrors the graph. |
| 7e | UX prototype | The first slice is a throwaway clickable prototype. Later UI slices are checked against it. It is deleted afterwards. |
| 8b | Delivery | GitHub Actions runs every gate on each PR. Cloudflare Pages gives each PR a preview URL. The Worker deploys through `wrangler`, with separate preview and production D1/R2. Forward-only D1 migrations. Rebase-merge onto a protected `main`. |
| 8c | Offline | `vite-plugin-pwa`. A "Reload" toast for updates, never an automatic reload. `navigator.storage.persist()` is requested after the first capture. `.sqlite` and Markdown-zip export are in the MVP. |
| 8d | License | Public repository under AGPL-3.0. |

## Local schema

```sql
notes            (id TEXT PRIMARY KEY, kind TEXT NOT NULL CHECK (kind IN ('text','link','pdf','image')),
                  title TEXT NOT NULL, body TEXT NOT NULL DEFAULT '', source_url TEXT,
                  created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL)
attachments      (id TEXT PRIMARY KEY, note_id TEXT NOT NULL REFERENCES notes ON DELETE CASCADE,
                  sha256 TEXT NOT NULL UNIQUE, mime_type TEXT NOT NULL,
                  byte_size INTEGER NOT NULL CHECK (byte_size > 0))
tags             (id TEXT PRIMARY KEY, name TEXT NOT NULL UNIQUE COLLATE NOCASE)
note_tags        (note_id TEXT NOT NULL REFERENCES notes ON DELETE CASCADE,
                  tag_id TEXT NOT NULL REFERENCES tags ON DELETE CASCADE,
                  PRIMARY KEY (note_id, tag_id))
links            (source_note_id TEXT NOT NULL REFERENCES notes ON DELETE CASCADE,
                  target_note_id TEXT NOT NULL REFERENCES notes ON DELETE CASCADE,
                  origin TEXT NOT NULL CHECK (origin IN ('manual','suggested')),
                  strength REAL NOT NULL CHECK (strength BETWEEN 0 AND 1),
                  created_at INTEGER NOT NULL,
                  PRIMARY KEY (source_note_id, target_note_id),
                  CHECK (source_note_id <> target_note_id))
                  INDEX links_by_target (target_note_id)
clusters         (id TEXT PRIMARY KEY, label TEXT NOT NULL, computed_at INTEGER NOT NULL)
note_clusters    (note_id TEXT PRIMARY KEY REFERENCES notes ON DELETE CASCADE,
                  cluster_id TEXT NOT NULL REFERENCES clusters ON DELETE CASCADE)
notes_search     FTS5 (title, body, content = 'notes'), kept in sync by triggers
schema_migrations(version INTEGER PRIMARY KEY, applied_at INTEGER NOT NULL)
```

- **IDs** are UUIDv7. **Timestamps** are epoch milliseconds.
- **Backlinks** are `links` rows read through `links_by_target`.
- **`clusters` and `note_clusters`** hold engine output and are fully rebuilt on each recompute.
- **Later slices add tables through new migrations:** `map_imports` plus `notes.map_import_id` (fork), `published_maps_local` (publish), and `note_embeddings` (embeddings).

## Deferred to later ADRs

- **Pro sync model:** an encrypted change log or encrypted snapshots (AES-256-GCM through WebCrypto).
- **How deletions reach other devices** once sync exists.
- **Payment provider:** a merchant of record with no monthly fee.
- **Team graphs, versioned snapshots and custom-domain maps.**

## Consequences

- **Fully deterministic intelligence.** Tests assert exact results, but synonyms don't link until the embeddings slice ships.
- **The first visit downloads about 400 KB of SQLite WASM.** It loads lazily and is cached by the service worker.
- **Losing the device means losing edit rights to published maps** until Pro sync exists.
