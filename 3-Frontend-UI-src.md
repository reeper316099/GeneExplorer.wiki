# Frontend UI (src/)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-port/G6-REPORT.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md)
- [goport/e2e/quality_test.go](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go)
- [src/styles/base.css](https://github.com/reeper316099/GeneExplorer/blob/main/src/styles/base.css)
- [src/ui/app-ctx.ts](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app-ctx.ts)
- [src/ui/app.ts](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts)

</details>



## Purpose and scope

The frontend is the TypeScript renderer for GeneExplorer. Its main controller builds the application shell, manages navigation, and connects UI actions to gene resolution and views. This parent page maps the renderer’s main layers; detailed behavior is covered by the child pages below. [src/ui/app.ts:1-22](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L1-L22)

Sources: [src/ui/app.ts:1-22](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L1-L22)

## Renderer at a glance

`startApp` initializes preferences and application information, creates shared status and network-observation services, and mounts the top bar, navigation rail, main content area, and status bar. It connects route changes and gene loading to `resolveQuery`, `GeneView`, and `AppCtxImpl`. [src/ui/app.ts:38-53](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L38-L53)[src/ui/app.ts:95-103](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L95-L103)[src/ui/app.ts:139-183](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L139-L183)

The renderer’s styling establishes the shared shell layout and common UI components. The frontend also uses a Go-backed bridge rather than exposing Node APIs; the end-to-end checks verify the bridge surface and absence of Node globals. [src/styles/base.css:69-79](https://github.com/reeper316099/GeneExplorer/blob/main/src/styles/base.css#L69-L79)[src/styles/base.css:172-179](https://github.com/reeper316099/GeneExplorer/blob/main/src/styles/base.css#L172-L179)[goport/e2e/quality_test.go:105-120](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L105-L120)

Sources: [src/ui/app.ts:38-53](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L38-L53), [src/ui/app.ts:95-103](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L95-L103), [src/ui/app.ts:139-183](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L139-L183), [src/styles/base.css:69-79](https://github.com/reeper316099/GeneExplorer/blob/main/src/styles/base.css#L69-L79), [src/styles/base.css:172-179](https://github.com/reeper316099/GeneExplorer/blob/main/src/styles/base.css#L172-L179), [goport/e2e/quality_test.go:105-120](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L105-L120)

## From user action to code entity

This diagram associates common user-facing actions with the renderer entities visible in the controller. [src/ui/app.ts:32-39](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L32-L39)[src/ui/app.ts:52-75](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L52-L75)[src/ui/app.ts:149-183](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L149-L183)

```mermaid
flowchart LR
  User["User action"] --> Search["Quick search"]
  User --> Home["GeneExplorer home"]
  User --> About["About"]
  Search --> StartApp["startApp"]
  Home --> Go["go"]
  About --> Go
  Go --> Route["Route"]
  Route --> Gene["gene"]
  Route --> SearchRoute["search"]
  Route --> AboutRoute["about"]
  StartApp --> ResolveQuery["resolveQuery"]
  ResolveQuery --> GeneView["GeneView"]
  StartApp --> AppCtxImpl["AppCtxImpl"]
```

Sources: [src/ui/app.ts:32-39](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L32-L39), [src/ui/app.ts:52-75](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L52-L75), [src/ui/app.ts:149-183](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L149-L183)

## UI responsibilities and child pages

The frontend’s responsibilities are divided among the controller and context, view components, core logic, visualization code, and platform-facing contracts. The controller defines route variants for home, search, gene, and about, and supplies callbacks for loading a gene, navigating, preferences, toasts, and the sources drawer. [src/ui/app.ts:32-36](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L32-L36)[src/ui/app.ts:149-183](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L149-L183)

The Go port removed TypeScript copies of several backend responsibilities—including API parsing and schemas, the aligner, PDB reader, and superposition—while retaining the UI and its TypeScript unit tests. For details about the renderer’s remaining core logic and the Go boundary, see the relevant child pages. [docs/go-port/G6-REPORT.md:17-23](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L17-L23)[docs/go-port/G6-REPORT.md:43-44](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L43-L44)

| Area | Role in the renderer | Details |
|---|---|---|
| App controller, routing, and context | Starts the UI, maintains route state, and wires shared callbacks. [src/ui/app.ts:38-39](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L38-L39)[src/ui/app.ts:139-183](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L139-L183) | [App Controller, Routing & Context](3.1-App-Controller-Routing-Context) |
| Views and panels | Supplies the screens and panels rendered by the app controller. [src/ui/app.ts:18-30](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L18-L30) | [Views & Panels](3.2-Views-Panels) |
| Frontend core logic | Includes the gene-view and query-resolution modules used by the controller. [src/ui/app.ts:3-6](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L3-L6) | [Frontend Core Logic](3.3-Frontend-Core-Logic) |
| Visualization | Covers the structure and diagram views exercised through the UI. [goport/e2e/quality_test.go:75-90](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L75-L90) | [Visualization: 3Dmol Viewer, SVG & Overlay](3.4-Visualization-3Dmol-Viewer-SVG-Overlay) |
| Platform bridge, shared types, and styling | Connects renderer actions to the native bridge and provides shared layout styling. [src/ui/app-ctx.ts:41-63](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app-ctx.ts#L41-L63)[src/styles/base.css:69-79](https://github.com/reeper316099/GeneExplorer/blob/main/src/styles/base.css#L69-L79) | [Platform Bridge & Shared Types](3.5-Platform-Bridge-Shared-Types) |

Sources: [src/ui/app.ts:3-6](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L3-L6), [src/ui/app.ts:18-30](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L18-L30), [src/ui/app.ts:38-39](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L38-L39), [src/ui/app.ts:139-183](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L139-L183), [src/ui/app-ctx.ts:41-63](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app-ctx.ts#L41-L63), [src/styles/base.css:69-79](https://github.com/reeper316099/GeneExplorer/blob/main/src/styles/base.css#L69-L79), [goport/e2e/quality_test.go:75-90](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L75-L90), [docs/go-port/G6-REPORT.md:17-23](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L17-L23), [docs/go-port/G6-REPORT.md:43-44](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L43-L44)

## Renderer boundary

The controller creates a `Session` for API work and uses `resolveQuery` to resolve a gene before constructing and starting a `GeneView`. `AppCtxImpl` routes operations such as opening external links and saving files through `window.geneExplorer`. [src/ui/app.ts:149-168](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L149-L168)[src/ui/app-ctx.ts:41-63](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app-ctx.ts#L41-L63)

The project’s end-to-end checks assert that the page has no Node `require` or `process` globals and that `window.geneExplorer` exposes a specific bridge surface. [goport/e2e/quality_test.go:105-120](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L105-L120)

Sources: [src/ui/app.ts:149-168](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L149-L168), [src/ui/app-ctx.ts:41-63](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app-ctx.ts#L41-L63), [goport/e2e/quality_test.go:105-120](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L105-L120)

## User flows mapped to code

This diagram connects user-visible flows to controller, context, and bridge symbols that readers can search for in the codebase. [src/ui/app.ts:149-183](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L149-L183)[src/ui/app-ctx.ts:41-63](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app-ctx.ts#L41-L63)[goport/e2e/quality_test.go:105-120](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L105-L120)

```mermaid
flowchart TD
  SearchGenes["Search genes"] --> SearchCallback["search"]
  SearchCallback --> GoRoute["go"]
  GoRoute --> ResolveQuery["resolveQuery"]
  ResolveQuery --> GeneView["GeneView"]
  GeneView --> Start["start"]
  ShowSources["Show sources"] --> SourcesDrawer["sourcesDrawer"]
  SourcesDrawer --> AppCtxImpl["AppCtxImpl"]
  SaveFile["Save file"] --> Save["save"]
  Save --> GeneExplorerBridge["window.geneExplorer.saveFile"]
  ExternalLink["Open external link"] --> OpenExternal["openExternal"]
  OpenExternal --> BridgeExternal["window.geneExplorer.openExternal"]
```

Sources: [src/ui/app.ts:149-183](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L149-L183), [src/ui/app-ctx.ts:41-63](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app-ctx.ts#L41-L63), [goport/e2e/quality_test.go:105-120](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L105-L120)

For details, see [App Controller, Routing & Context](3.1-App-Controller-Routing-Context), [Views & Panels](3.2-Views-Panels), [Frontend Core Logic](3.3-Frontend-Core-Logic), [Visualization: 3Dmol Viewer, SVG & Overlay](3.4-Visualization-3Dmol-Viewer-SVG-Overlay), and [Platform Bridge & Shared Types](3.5-Platform-Bridge-Shared-Types).

Sources: [src/ui/app.ts:1-22](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L1-L22), [src/ui/app.ts:149-183](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts#L149-L183)

---
