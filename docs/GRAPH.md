# Architecture Graph

## System

```mermaid
flowchart LR
  subgraph Device["User device (browser)"]
    UI["apps/web · React app"]
    VP["graph-viewport · Sigma + ForceAtlas2 worker"]
    CAP["capture · Markdown, Readability, pdf.js, images, vault import"]
    subgraph DBW["Storage worker"]
      ST["storage · GraphStore + LocalSearchIndex"]
      SQL[("SQLite-WASM · OPFS<br/>notes, links, tags, clusters, FTS5")]
      OPFS[("OPFS files · attachments by SHA-256")]
    end
    GI["graph-intelligence worker · TF-IDF, MinHash/LSH, Louvain, PageRank"]
  end

  subgraph CF["Cloudflare free tier"]
    PAGES["Pages · app + viewer + OG Function"]
    W["workers/share-api · Hono"]
    D1[("D1 · published_maps, abuse_reports")]
    R2[("R2 · snapshots + preview PNGs")]
  end

  Viewer["Anyone · /m/:slug viewer"]

  UI --> VP
  UI --> CAP
  UI --> ST
  UI --> GI
  ST --- SQL
  ST --- OPFS
  CAP -- "GET /api/fetch-page" --> W
  UI -- "POST /api/maps" --> W
  W --- D1
  W --- R2
  PAGES --> Viewer
  Viewer -- "GET /api/maps/:slug" --> W
  Viewer -- "Fork into my Second Brain" --> UI
```

## Package dependencies

The arrows show allowed imports, and no others are allowed. dependency-cruiser enforces this in CI.

```mermaid
flowchart BT
  domain["packages/domain<br/>types + interfaces, no dependencies"]
  pm["packages/published-map<br/>snapshot schema (valibot)"]
  storage["packages/storage"]
  gi["packages/graph-intelligence"]
  capture["packages/capture"]
  viewport["packages/graph-viewport"]
  web["apps/web<br/>composition root"]
  api["workers/share-api"]

  pm --> domain
  storage --> domain
  gi --> domain
  capture --> domain
  viewport --> domain
  storage --> pm
  gi --> pm
  capture --> pm
  viewport --> pm
  web --> storage
  web --> gi
  web --> capture
  web --> viewport
  web --> pm
  web --> domain
  api --> pm
  api --> domain
```

## Domain interfaces → implementations

```mermaid
flowchart LR
  GraphStore --> storage
  LocalSearchIndex --> storage
  GraphIntelligenceEngine --> gi["graph-intelligence"]
  CaptureIngestor --> capture
  GraphViewportAdapter --> viewport["graph-viewport"]
  PublicGraphPublisher --> web["apps/web (share-api client)"]
```

## Publish and fork

```mermaid
sequenceDiagram
  actor Owner
  participant App as apps/web
  participant API as share-api
  participant R2
  participant D1
  actor Visitor
  participant View as viewer

  Owner->>App: Select notes and publish
  App->>App: Build snapshot with positions, render PNG, create ownerSecret
  App->>API: POST /api/maps (snapshot, png)
  API->>R2: put maps/{slug}/{hash}.json.gz and .png
  API->>D1: upsert published_maps (slug, owner_secret_sha256, current_hash)
  API-->>App: slug
  Visitor->>View: open /m/{slug}
  View->>API: GET /api/maps/{slug}
  API-->>View: snapshot (edge-cached, immutable)
  Visitor->>View: Fork into my Second Brain
  View->>App: load full app, import snapshot as map_imports row and new notes
```

## Decision records

| ADR | Topic | Status |
|---|---|---|
| [ADR-000](../HANDOVER_DECISION.md) | Foundation architecture | Accepted |
