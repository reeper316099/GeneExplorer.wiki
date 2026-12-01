# Build, Packaging & CI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml)
- [docs/go-port/G2-REPORT.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G2-REPORT.md)
- [goport/cmd/buildui/main.go](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go)
- [goport/go.mod](https://github.com/reeper316099/GeneExplorer/blob/main/goport/go.mod)
- [tools/go-port-bench/launch.py](https://github.com/reeper316099/GeneExplorer/blob/main/tools/go-port-bench/launch.py)
- [tools/go-port-bench/winup.swift](https://github.com/reeper316099/GeneExplorer/blob/main/tools/go-port-bench/winup.swift)

</details>



## Purpose and scope

This page maps how GeneExplorer’s UI is bundled, how the Go/Wails application is packaged, and how CI verifies the result. It stays at the workflow level; implementation and release details are covered by the child pages. The UI bundler uses esbuild’s Go library, while CI uses Node for the UI checks and builds platform packages on separate runners. [goport/cmd/buildui/main.go:1-4](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go#L1-L4) [.github/workflows/ci.yml:1-2](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L1-L2)

Sources: [goport/cmd/buildui/main.go:1-4](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go#L1-L4), [.github/workflows/ci.yml:1-2](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L1-L2)

## Build and verification at a glance

The build path connects the TypeScript entry point to the packaged Wails app: `cmd/buildui` creates the UI assets, and the CI package jobs invoke `scripts/package.sh` for each platform. In parallel, CI runs UI checks and Go checks, including race-enabled tests and fixture-based end-to-end tests. [goport/cmd/buildui/main.go:41-78](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go#L41-L78) [.github/workflows/ci.yml:13-30](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L13-L30) [.github/workflows/ci.yml:32-58](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L32-L58) [.github/workflows/ci.yml:67-105](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L67-L105)

**Diagram: Build workflow mapped to code entities**

```mermaid
flowchart LR
    ui["TypeScript UI: src/main.ts"] --> bundler["cmd/buildui: build"]
    bundler --> assets["goport/frontend/dist"]
    assets --> package["scripts/package.sh"]
    package --> app["GeneExplorer platform package"]
    checks["CI: ui-checks"] --> verify["UI verification"]
    go["CI: go"] --> verify
    packages["CI: packages"] --> verify
```

Sources: [goport/cmd/buildui/main.go:41-78](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go#L41-L78), [.github/workflows/ci.yml:13-30](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L13-L30), [.github/workflows/ci.yml:32-58](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L32-L58), [.github/workflows/ci.yml:67-105](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L67-L105)

**Diagram: Verification stages mapped to CI jobs**

```mermaid
flowchart TB
    trigger["Pull request or push to main"] --> ui["ui-checks"]
    trigger --> gojob["go"]
    trigger --> packages["packages matrix"]
    ui --> lint["lint, format:check, typecheck, npm test, check:palette"]
    gojob --> govet["gofmt, go vet, go test -race"]
    gojob --> fixture["testmode fixtures and e2e"]
    packages --> platform["macOS, Windows, Linux"]
    platform --> artifact["packages-GeneExplorer artifacts"]
```

Sources: [.github/workflows/ci.yml:1-12](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L1-L12), [.github/workflows/ci.yml:13-30](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L13-L30), [.github/workflows/ci.yml:32-65](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L32-L65), [.github/workflows/ci.yml:67-107](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L67-L107)

| Stage | Role |
|---|---|
| UI bundling | Produces browser assets from [src/main.ts](https://github.com/reeper316099/GeneExplorer/blob/main/src/main.ts) using the Go esbuild API. [goport/cmd/buildui/main.go:41-78](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go#L41-L78) |
| UI checks | Runs linting, formatting checks, type checking, unit tests, and palette checks. [.github/workflows/ci.yml:14-30](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L14-L30) |
| Go checks | Checks formatting and vet results, runs race-enabled tests, and verifies fixture and end-to-end paths. [.github/workflows/ci.yml:32-65](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L32-L65) |
| Platform packaging | Builds unsigned packages on macOS, Windows, and Linux runners. [.github/workflows/ci.yml:67-105](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L67-L105) |

Sources: [goport/cmd/buildui/main.go:41-78](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go#L41-L78), [.github/workflows/ci.yml:14-30](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L14-L30), [.github/workflows/ci.yml:32-65](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L32-L65), [.github/workflows/ci.yml:67-105](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L67-L105)

## UI bundling

`cmd/buildui` bundles the TypeScript UI with esbuild’s Go API, writes the output under `frontend/dist`, and injects the built asset references and CSP meta tag into the generated `index.html`. This allows the app’s UI build to run without Node; CI also invokes the bundler directly as a Go command. [goport/cmd/buildui/main.go:1-4](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go#L1-L4) [goport/cmd/buildui/main.go:41-78](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go#L41-L78) [goport/cmd/buildui/main.go:106-125](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go#L106-L125) [.github/workflows/ci.yml:46-47](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L46-L47)

For implementation details, including import restrictions and CSP handling, see [UI Bundling with cmd/buildui](4.1-UI-Bundling-with-cmd-buildui).

Sources: [goport/cmd/buildui/main.go:1-4](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go#L1-L4), [goport/cmd/buildui/main.go:41-78](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go#L41-L78), [goport/cmd/buildui/main.go:106-125](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/buildui/main.go#L106-L125), [.github/workflows/ci.yml:46-47](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L46-L47)

## Packaging and release

The CI `packages` job builds unsigned platform packages using `scripts/package.sh`, with runners for macOS, Windows, and Linux. It uploads the resulting `GeneExplorer-*` files as short-lived workflow artifacts. For release packaging, platform metadata, and licensing details, see [Packaging & Release](4.2-Packaging-Release). [.github/workflows/ci.yml:67-107](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L67-L107)

Sources: [.github/workflows/ci.yml:67-107](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L67-L107)

## CI pipeline and configuration

The workflow runs on pull requests and pushes to `main`. It separates UI checks, Go checks, and cross-platform packaging; the workflow comment specifies recorded fixtures rather than live network calls. The Go module declares the Go version and dependencies, including Wails and esbuild. For the workflow and formatting/lint configuration details, see [CI Pipeline & Lint/Format Config](4.3-CI-Pipeline-Lint-Format-Config). [.github/workflows/ci.yml:1-12](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L1-L12) [.github/workflows/ci.yml:13-30](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L13-L30) [.github/workflows/ci.yml:32-65](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L32-L65) [.github/workflows/ci.yml:67-107](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L67-L107) [goport/go.mod:1-11](https://github.com/reeper316099/GeneExplorer/blob/main/goport/go.mod#L1-L11)

Sources: [.github/workflows/ci.yml:1-12](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L1-L12), [.github/workflows/ci.yml:13-30](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L13-L30), [.github/workflows/ci.yml:32-65](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L32-L65), [.github/workflows/ci.yml:67-107](https://github.com/reeper316099/GeneExplorer/blob/main/.github/workflows/ci.yml#L67-L107), [goport/go.mod:1-11](https://github.com/reeper316099/GeneExplorer/blob/main/goport/go.mod#L1-L11)

---
