# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/GeneExplorer/blob/main/CHANGELOG.md)
- [README.md](https://github.com/reeper316099/GeneExplorer/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md)
- [docs/go-port/PLAN.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md)
- [docs/go-port/README.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md)
- [goport/build/appicon.png](https://github.com/reeper316099/GeneExplorer/blob/main/goport/build/appicon.png)
- [goport/build/darwin/Info.plist](https://github.com/reeper316099/GeneExplorer/blob/main/goport/build/darwin/Info.plist)

</details>



## Purpose and Scope

GeneExplorer is an offline-first desktop application designed for exploring genes, genomic locations, protein structures, and orthologs across multiple species [README.md:1-3](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L1-L3). Built using Wails v2 [docs/ARCHITECTURE.md:3](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L3), it pairs a Go backend (`goport/`) [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L5) with a vanilla TypeScript renderer (`src/`) [docs/ARCHITECTURE.md:6](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L6) executed within the host system's native web view [README.md:23](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L23). 

This page provides a high-level summary of the application architecture, core invariants, and design principles. For granular technical details, refer to the child pages:
- **Getting Started & Developer Workflow**: [Getting Started & Developer Workflow](1.1-Getting-Started-Developer-Workflow)
- **The Electron-to-Go Port History**: [The Electron-to-Go Port History](1.2-The-Electron-to-Go-Port-History)
- **Domain Concepts & Data Sources**: [Domain Concepts & Data Sources](1.3-Domain-Concepts-Data-Sources)

Sources: [README.md:1-3](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L1-L3), [docs/ARCHITECTURE.md:3-8](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L3-L8)

---

## High-Level Architecture

The system is split into two primary execution boundaries: the web view running the frontend UI, and the Go process handling data acquisition, local persistence, parsing, and bioinformatics computations [docs/ARCHITECTURE.md:5-7](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L5-L7). Communication between them occurs exclusively through typed Wails bindings exposed via `window.geneExplorer` [README.md:48](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L48).

### System Architecture to Code Entities

```mermaid
flowchart TD
    subgraph NaturalLanguage["Natural Language Domain"]
        UI["UI Panels & Views"]
        BridgeAPI["Frontend-Backend Bridge"]
        GoLogic["Core Gene & Bio Logic"]
        DiskStore["Saved Files & Cache"]
    end

    subgraph CodeEntitySpace["Code Entity Space"]
        ViewDir["src/ui/views/*"]
        WailsBridge["goport/internal/bridge/bridge.go"]
        CorePkg["goport/internal/core/*"]
        StorePkg["goport/internal/store/*"]
        CachePkg["goport/internal/cache/*"]
    end

    UI --> ViewDir
    BridgeAPI --> WailsBridge
    GoLogic --> CorePkg
    DiskStore --> StorePkg
    DiskStore --> CachePkg
```
*Figure 1: Mapping of high-level functional concepts to underlying codebase paths.*

Sources: [docs/ARCHITECTURE.md:10-28](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L10-L28)

---

## Network and Data Boundary

All outbound network activity is strictly isolated within the Go backend ([goport/internal/netclient](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient)) [docs/ARCHITECTURE.md:55](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L55). The frontend UI possesses no network capabilities or direct file system access [docs/ARCHITECTURE.md:6](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L6). Cached responses and user-saved gene bundles are managed through atomic file operations and integrity-checked disk caches [docs/ARCHITECTURE.md:62-63](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L62-L63).

### Network Pipeline to Code Entities

```mermaid
flowchart LR
    subgraph NaturalLanguage["Data Pipeline"]
        Allowlist["Host Allowlist"]
        RateLimiting["Rate Limiting & Queue"]
        DiskCache["Disk Cache Layer"]
        DataParser["Strict Schema Validation"]
    end

    subgraph CodeEntitySpace["Code Entity Mapping"]
        AllowCode["goport/internal/netclient/allowlist.go"]
        ClientCode["goport/internal/netclient/client.go"]
        CacheCode["goport/internal/cache/cache.go"]
        ApiCode["goport/internal/api/decode.go"]
    end

    Allowlist --> AllowCode
    RateLimiting --> ClientCode
    DiskCache --> CacheCode
    DataParser --> ApiCode
```
*Figure 2: Mapping of networking and storage abstractions to Go implementation modules.*

Sources: [docs/ARCHITECTURE.md:55-77](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L55-L77)

---

## Key Invariants and Design Rules

GeneExplorer enforces strict architectural invariants across both its Go backend and TypeScript frontend:
- **Zero UI Network Access:** The TypeScript UI (`src/`) cannot execute `fetch` or connect to external servers; all data retrieval is brokered by the Go backend [docs/ARCHITECTURE.md:6](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L6) [docs/go-port/PLAN.md:17](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L17).
- **Strict Host Allowlist:** Outbound HTTP requests are restricted to five allowlisted biological databases (UniProt, NCBI, Ensembl, AlphaFold DB, and OrthoDB) [README.md:58](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L58) [docs/ARCHITECTURE.md:56](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L56).
- **Honest Science Principle:** Software-inferred orthology and computational structure predictions (such as AlphaFold pLDDT scores) are explicitly marked as predictions rather than clinical or measured facts [README.md:3](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L3) [README.md:68](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L68).
- **Atomic Persistence:** Saved gene data on disk uses `<TAG>~<hash>.json` naming conventions with atomic replacement patterns to prevent corruption [docs/go-port/README.md:10](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L10).

Sources: [README.md:3-68](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L3-L68), [docs/ARCHITECTURE.md:56-63](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L56-L63), [docs/go-port/README.md:10](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L10), [docs/go-port/PLAN.md:17](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L17)

---

## Child Pages

For more information on specific sub-systems, refer to the following guides:
- [Getting Started & Developer Workflow](1.1-Getting-Started-Developer-Workflow) — Build instructions, Wails CLI usage, and lint/test scripts. For details, see [docs/go-port/README.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md) and [docs/go-port/PLAN.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md).
- [The Electron-to-Go Port History](1.2-The-Electron-to-Go-Port-History) — Migration phases G0 through G6, benchmark metrics, and parity testing reports. For details, see [docs/go-port/PLAN.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md).
- [Domain Concepts & Data Sources](1.3-Domain-Concepts-Data-Sources) — Biological definitions (isoforms, pLDDT, RMSD) and upstream database constraints. For details, see [README.md](https://github.com/reeper316099/GeneExplorer/blob/main/README.md) and [docs/ARCHITECTURE.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md).

Sources: [README.md:61-72](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L61-L72), [docs/go-port/PLAN.md:21-31](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L21-L31), [docs/go-port/README.md:1-21](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L1-L21)

---
