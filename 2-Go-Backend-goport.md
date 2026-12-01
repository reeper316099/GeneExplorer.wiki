# Go Backend (goport/)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-port/PLAN.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md)
- [docs/go-port/README.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md)
- [goport/build/appicon.png](https://github.com/reeper316099/GeneExplorer/blob/main/goport/build/appicon.png)
- [goport/build/darwin/Info.plist](https://github.com/reeper316099/GeneExplorer/blob/main/goport/build/darwin/Info.plist)
- [goport/main.go](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go)
- [goport/wails.json](https://github.com/reeper316099/GeneExplorer/blob/main/goport/wails.json)

</details>



## Purpose and scope

`goport/` contains GeneExplorer’s Go application: a Wails v2 desktop shell that keeps the existing TypeScript UI while moving networking, caching, file access, and science and data logic into Go. This page maps the application at a high level; subsystem details are covered by the child pages below. [docs/go-port/README.md:1-3](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L1-L3) [docs/go-port/PLAN.md:5-8](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L5-L8)

Sources: [docs/go-port/README.md:1-3](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L1-L3), [docs/go-port/PLAN.md:5-8](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L5-L8)

## Application shape

The application embeds the UI bundle from `frontend/dist`. At startup, `run` prepares the per-user data directory, cache, network client, saved-gene store, dashboard, shell, and bridge, then passes the embedded assets and Wails options to `wails.Run`. The renderer communicates with Go through the bound bridge rather than making network requests itself. [goport/main.go:1-2](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L1-L2) [goport/main.go:61-125](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L61-L125) [docs/go-port/PLAN.md:11-19](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L11-L19)

**Diagram: From desktop startup to UI and data services**

```mermaid
flowchart LR
    User["User"] --> Wails["wails.Run"]
    Wails --> Main["main.go:run"]
    Main --> Shell["shell"]
    Main --> Bridge["internal/bridge"]
    Main --> Assets["frontend/dist"]
    Bridge --> Net["internal/netclient"]
    Net --> Cache["internal/cache"]
    Bridge --> Dashboard["internal/dashboard"]
    Dashboard --> Store["internal/store"]
    Assets --> UI["TypeScript UI"]
    UI --> Bridge
```

Sources: [goport/main.go:61-125](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L61-L125), [docs/go-port/README.md:5-20](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L5-L20), [docs/go-port/PLAN.md:17-19](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L17-L19)

## Bootstrap and package map

`main.go` is the composition root. It reads test-mode settings, opens the cache and store, constructs the network client and dashboard, creates `bridge.New`, and configures the Wails window, asset server, menu, lifecycle callbacks, bridge binding, and single-instance behavior. [goport/main.go:61-125](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L61-L125)

The package map below summarizes responsibilities. `shell.go` is identified as part of the Wails app alongside `main.go`; its lifecycle and UI-facing behavior are covered in [Application Shell & Window Lifecycle](2.1-Application-Shell-Window-Lifecycle). [docs/go-port/README.md:5-20](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L5-L20)

| Package or file | High-level responsibility |
|---|---|
| `main.go`, `shell.go` | Wails application shell and window integration. [docs/go-port/README.md:20-20](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L20) |
| `internal/bridge` | UI-callable operations; validates arguments and returns errors as data. [docs/go-port/README.md:14-14](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L14) |
| `internal/netclient`, `internal/cache` | Outbound network boundary and response cache. [docs/go-port/README.md:12-13](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L12-L13) |
| `internal/store`, `internal/genekey`, `internal/folders`, `internal/library`, `internal/dashboard` | Saved-gene identity, persistence, folder organization, library metadata, and dashboard data. [docs/go-port/README.md:7-11](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L7-L11) |
| `internal/webguard`, `internal/winstate` | Response security headers and persisted window state. [docs/go-port/README.md:15-16](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L15-L16) |
| `internal/testmode` | Fixture-backed API responses for builds made with the `testmode` build tag. [docs/go-port/README.md:17-17](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L17) |
| `cmd/buildui`, `cmd/uiserve` | UI bundling and a test-mode browser harness, respectively. [docs/go-port/README.md:18-19](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L18-L19) |

Sources: [goport/main.go:61-125](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L61-L125), [docs/go-port/README.md:5-20](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L5-L20)

**Diagram: Gene-exploration responsibilities mapped to Go entities**

```mermaid
flowchart TD
    Explore["Explore genes"] --> Resolve["internal/bridge"]
    Resolve --> Network["internal/netclient"]
    Network --> Cache["internal/cache"]
    Resolve --> Science["internal/core and internal/bio"]
    Save["Save and organize genes"] --> GeneKey["internal/genekey"]
    Save --> Store["internal/store"]
    Save --> Folders["internal/folders"]
    Save --> Library["internal/library"]
    Store --> Dashboard["internal/dashboard"]
    Folders --> Dashboard
    Library --> Dashboard
    UI["frontend/dist"] --> Bridge["bridge.New"]
    Bridge --> Resolve
    Bridge --> Save
```

Sources: [docs/go-port/README.md:5-20](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L5-L20), [goport/main.go:71-100](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L71-L100)

## Subsystem pages

The backend is organized around the boundary between the UI and Go, the services behind that boundary, and the persistence and security concerns that support the desktop app. Use the child pages for implementation details. [docs/go-port/README.md:5-20](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L5-L20) [goport/main.go:71-125](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L71-L125)

| Child page | Scope |
|---|---|
| [Application Shell & Window Lifecycle](2.1-Application-Shell-Window-Lifecycle) | Wails startup wiring, window lifecycle, menus, and shell integration. [goport/main.go:104-125](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L104-L125) [docs/go-port/README.md:20-20](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L20) |
| [Bridge Layer (window.geneExplorer)](2.2-Bridge-Layer-window-geneExplorer) | The UI-to-Go API boundary and its method families. [goport/main.go:98-98](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L98) [docs/go-port/README.md:14-14](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L14) |
| [Networking & Caching](2.3-Networking-Caching) | Outbound requests and response caching. [goport/main.go:71-82](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L71-L82) [docs/go-port/README.md:12-13](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L12-L13) |
| [Core Logic (internal/core)](2.4-Core-Logic-internal-core) | Go data and gene-processing logic. [docs/go-port/PLAN.md:29-29](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L29) |
| [Bioinformatics Algorithms (internal/bio)](2.5-Bioinformatics-Algorithms-internal-bio) | Go implementations of the ported science algorithms. [docs/go-port/PLAN.md:28-29](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L28-L29) |
| [Persistence: Store, Library, Folders, Dashboard](2.6-Persistence-Store-Library-Folders-Dashboard) | Saved genes, folder organization, and dashboard data. [docs/go-port/README.md:7-11](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L7-L11) |
| [Security: webguard & testmode Isolation](2.7-Security-webguard-testmode-Isolation) | Web response security and fixture-mode build separation. [goport/main.go:76-80](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L76-L80) [goport/main.go:111-111](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L111) [docs/go-port/README.md:15-17](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L15-L17) |

Sources: [goport/main.go:71-125](https://github.com/reeper316099/GeneExplorer/blob/main/goport/main.go#L71-L125), [docs/go-port/README.md:7-20](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L7-L20), [docs/go-port/PLAN.md:28-29](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L28-L29)

## Port and build context

The port plan records a Wails-based transition that retains the existing TypeScript/HTML UI and 3Dmol while replacing the Electron main process and moving network, science, and data logic to Go. It also sets the goal of avoiding Node at runtime and for application builds; `cmd/buildui` bundles the UI with esbuild’s Go library. [docs/go-port/PLAN.md:5-9](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L5-L9) The project documents Go 1.24+ and the Wails CLI as build prerequisites. [docs/go-port/README.md:28-36](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L28-L36)

| Build context | What the docs establish |
|---|---|
| UI build | `wails.json` configures `go run ./cmd/buildui` as the frontend build command. [goport/wails.json:1-8](https://github.com/reeper316099/GeneExplorer/blob/main/goport/wails.json#L1-L8) |
| Runtime | The Go port keeps the existing UI and has no Electron or Node runtime. [docs/go-port/README.md:1-3](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L1-L3) |
| Verification | The documented checks include formatting, `go vet`, race-enabled Go tests, and test-mode tests. [docs/go-port/README.md:46-56](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L46-L56) |
| Migration history | The plan records phases G0–G6 as done. [docs/go-port/PLAN.md:21-31](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L21-L31) |

For build workflow, packaging, and CI context beyond the backend overview, see the project’s build and testing documentation pages. [docs/go-port/README.md:28-56](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L28-L56) [docs/go-port/PLAN.md:33-42](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L33-L42)

Sources: [docs/go-port/PLAN.md:5-9](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L5-L9), [docs/go-port/PLAN.md:21-42](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L21-L42), [docs/go-port/README.md:28-56](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L28-L56), [goport/wails.json:1-8](https://github.com/reeper316099/GeneExplorer/blob/main/goport/wails.json#L1-L8)

---
