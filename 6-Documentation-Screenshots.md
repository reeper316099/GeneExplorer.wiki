# Documentation & Screenshots

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ALGORITHMS.md](https://github.com/reeper316099/GeneExplorer/blob/main/ALGORITHMS.md)
- [DATA-SOURCES.md](https://github.com/reeper316099/GeneExplorer/blob/main/DATA-SOURCES.md)
- [INTERVIEW.md](https://github.com/reeper316099/GeneExplorer/blob/main/INTERVIEW.md)
- [docs/PHASE9-REPORT.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/PHASE9-REPORT.md)
- [docs/screenshots/dark-1-home.png](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-1-home.png)
- [docs/screenshots/dark-2-disambiguation.png](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-2-disambiguation.png)
- [docs/screenshots/dark-3-overview.png](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-3-overview.png)
- [docs/screenshots/dark-4-location.png](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-4-location.png)
- [docs/screenshots/dark-5-protein.png](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-5-protein.png)
- [docs/screenshots/dark-6-about.png](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-6-about.png)
- [docs/screenshots/light-1-home.png](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/light-1-home.png)

</details>



## Purpose and scope

This page maps the project’s documentation and UI-review screenshots. It is an index: use the child pages for the details of the written materials and screenshot flows. The documentation includes algorithm and data-source references, interview notes, and phase reports; the screenshot gallery provides light- and dark-theme examples. [docs/PHASE9-REPORT.md:5-15](https://github.com/reeper316099/GeneExplorer/blob/main/docs/PHASE9-REPORT.md#L5-L15)

Sources: [docs/PHASE9-REPORT.md:5-15](https://github.com/reeper316099/GeneExplorer/blob/main/docs/PHASE9-REPORT.md#L5-L15)

## Documentation map

The written materials serve different audiences and purposes: architecture documentation orients readers to the system; algorithm and data-source documentation explain decisions and provenance; interview notes summarize key tradeoffs; phase reports record delivery and verification. The Phase 9 report records that [ALGORITHMS.md](https://github.com/reeper316099/GeneExplorer/blob/main/ALGORITHMS.md), [DATA-SOURCES.md](https://github.com/reeper316099/GeneExplorer/blob/main/DATA-SOURCES.md), and [INTERVIEW.md](https://github.com/reeper316099/GeneExplorer/blob/main/INTERVIEW.md) were deliverables, and notes that [ALGORITHMS.md](https://github.com/reeper316099/GeneExplorer/blob/main/ALGORITHMS.md) had moved out of `docs/`. [docs/PHASE9-REPORT.md:7-15](https://github.com/reeper316099/GeneExplorer/blob/main/docs/PHASE9-REPORT.md#L7-L15)

For details, see [Architecture & Algorithm Docs](6.1-Architecture-Algorithm-Docs).

Sources: [docs/PHASE9-REPORT.md:7-15](https://github.com/reeper316099/GeneExplorer/blob/main/docs/PHASE9-REPORT.md#L7-L15)

### From written concepts to code entities

The documentation can be used as a guide from domain language to implementation symbols. The diagram links documented topics to identifiers explicitly named in [ALGORITHMS.md](https://github.com/reeper316099/GeneExplorer/blob/main/ALGORITHMS.md); follow those identifiers in the code when moving from the explanation to its implementation. [ALGORITHMS.md:5-12](https://github.com/reeper316099/GeneExplorer/blob/main/ALGORITHMS.md#L5-L12)

**Documentation concepts and identity code paths**

```mermaid
flowchart LR
  Identity["Identity and search rules"] --> Search["goport/internal/core/search.go"]
  Identity --> UIsearch["src/core/search.ts"]
  Identity --> Crossrefs["goport/internal/core/identity.go"]
  Identity --> Resolve["goport/internal/core/resolve.go"]
  Canonical["Canonical transcript choices"] --> Loaders["goport/internal/core/loaders.go"]
```

Sources: [ALGORITHMS.md:5-19](https://github.com/reeper316099/GeneExplorer/blob/main/ALGORITHMS.md#L5-L19)

Algorithm documentation likewise connects named computational topics to their Go implementations, supporting code-level exploration without duplicating the detailed explanations on this parent page. [ALGORITHMS.md:22-46](https://github.com/reeper316099/GeneExplorer/blob/main/ALGORITHMS.md#L22-L46)

**Documented algorithms and implementation files**

```mermaid
flowchart LR
  Alignment["Global alignment and Gotoh"] --> Align["goport/internal/bio/align.go"]
  Matrix["BLOSUM62"] --> MatrixGo["goport/internal/bio/blosum62.go"]
  Matrix --> MatrixUI["src/bio/blosum62.ts"]
  Superposition["Horn superposition"] --> Superpose["goport/internal/bio/superpose.go"]
  Structure["PDB and pLDDT reading"] --> PDB["goport/internal/bio/pdb.go"]
  Overlay["Overlay rules"] --> OverlayGo["goport/internal/core/overlay.go"]
  IdentityNumbers["Identity numbers"] --> Compare["goport/internal/core/compare.go"]
```

Sources: [ALGORITHMS.md:22-46](https://github.com/reeper316099/GeneExplorer/blob/main/ALGORITHMS.md#L22-L46), [ALGORITHMS.md:57-65](https://github.com/reeper316099/GeneExplorer/blob/main/ALGORITHMS.md#L57-L65)

## Screenshot gallery

The gallery supports visual review of the interface in light and dark themes. The supplied examples include home, disambiguation, overview, location, protein, and about views; the child page catalogs the gallery by flow and theme. [docs/screenshots/light-1-home.png:1-447](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/light-1-home.png#L1-L447), [docs/screenshots/dark-1-home.png:1-470](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-1-home.png#L1-L470), [docs/screenshots/dark-2-disambiguation.png:1-279](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-2-disambiguation.png#L1-L279), [docs/screenshots/dark-3-overview.png:1-1815](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-3-overview.png#L1-L1815), [docs/screenshots/dark-4-location.png:1-805](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-4-location.png#L1-L805), [docs/screenshots/dark-5-protein.png:1-2405](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-5-protein.png#L1-L2405), [docs/screenshots/dark-6-about.png:1-1146](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-6-about.png#L1-L1146)

For details, see [Screenshot Gallery](6.2-Screenshot-Gallery).

Sources: [docs/screenshots/light-1-home.png:1-447](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/light-1-home.png#L1-L447), [docs/screenshots/dark-1-home.png:1-470](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-1-home.png#L1-L470), [docs/screenshots/dark-2-disambiguation.png:1-279](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-2-disambiguation.png#L1-L279), [docs/screenshots/dark-3-overview.png:1-1815](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-3-overview.png#L1-L1815), [docs/screenshots/dark-4-location.png:1-805](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-4-location.png#L1-L805), [docs/screenshots/dark-5-protein.png:1-2405](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-5-protein.png#L1-L2405), [docs/screenshots/dark-6-about.png:1-1146](https://github.com/reeper316099/GeneExplorer/blob/main/docs/screenshots/dark-6-about.png#L1-L1146)

---
