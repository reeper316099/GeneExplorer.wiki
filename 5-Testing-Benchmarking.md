# Testing & Benchmarking

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-port/G6-REPORT.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md)
- [goport/e2e/quality_test.go](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go)
- [src/styles/base.css](https://github.com/reeper316099/GeneExplorer/blob/main/src/styles/base.css)
- [src/ui/app.ts](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/app.ts)
- [tests/fixtures/api/index.json](https://github.com/reeper316099/GeneExplorer/blob/main/tests/fixtures/api/index.json)

</details>



## Purpose & Scope
This page provides a high-level overview of the multi-layer test strategy and performance benchmarking framework for GeneExplorer. The testing infrastructure verifies system correctness across the Go backend (`goport/`), the vanilla TypeScript renderer (`src/`), and the communication bridge, ensuring zero reliance on Electron or Node in production binaries [docs/go-port/G6-REPORT.md:4-4](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L4). 

For full technical details, see the child pages:
- [Fixtures & Test Harness](5.1-Fixtures-Test-Harness)
- [End-to-End Tests (chromedp)](5.2-End-to-End-Tests-chromedp)
- [Unit Tests & Parity Checks](5.3-Unit-Tests-Parity-Checks)
- [Benchmarks & Performance](5.4-Benchmarks-Performance)

---

## Testing Strategy Architecture

The validation model bridges natural language quality requirements and behavioral specs to concrete code entities across test runners, harnesses, and fixtures.

```mermaid
graph TD
  subgraph "Testing & Verification Layer"
    E2E["End-to-End Specs"] -->|uses| CD["goport/e2e (chromedp)"]
    GoUnit["Go Backend Unit Tests"] -->|tests| Core["internal/core/core_test.go"]
    TSUnit["TypeScript Unit Tests"] -->|runs via| VT["Vitest (tests/unit)"]
    Harness["Test Harness & Fixtures"] -->|drives| UIH["internal/uiharness"]
  end
```
Sources: [docs/go-port/G6-REPORT.md:5-43](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L5-L43), [goport/e2e/quality_test.go:28-42](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L28-L42)

---

## 5.1 Fixtures & Test Harness

The test harness provides reproducible offline datasets and isolated environment simulation. It encompasses recorded API responses under [tests/fixtures/api](https://github.com/reeper316099/GeneExplorer/blob/main/tests/fixtures/api), offline record parsers, and `internal/uiharness` which acts as a server-sent event (SSE) test stand-in for the application window [docs/go-port/G6-REPORT.md:33-43](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L33-L43). 

For implementation details, see [Fixtures & Test Harness](5.1-Fixtures-Test-Harness).

Sources: [docs/go-port/G6-REPORT.md:33-43](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L33-L43), [tests/fixtures/api/index.json:1-15](https://github.com/reeper316099/GeneExplorer/blob/main/tests/fixtures/api/index.json#L1-L15)

---

## 5.2 End-to-End Tests (chromedp)

End-to-end tests are implemented in Go using `chromedp` to drive headless Chrome against the real UI and Go data bridge ([goport/e2e/quality_test.go](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go) and `gene_test.go`) [docs/go-port/G6-REPORT.md:5-5](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L5). These tests validate bridge surfaces, Content Security Policy (CSP) headers, menu actions, zoom rendering, and alignment progress without opening visible browser windows [docs/go-port/G6-REPORT.md:5-35](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L5-L35).

```mermaid
graph TD
  subgraph "E2E Execution Flow"
    Test["TestMainFlowsWithACleanConsole"] -->|opens app| Page["Open(t)"]
    Page -->|evaluates script| Eval["TestBridgeSurfaceAndNoNodeAccess"]
    Page -->|emits event| SSE["internal/uiharness SSE"]
    SSE -->|triggers command| Menu["TestMenuCommands"]
  end
```
Sources: [goport/e2e/quality_test.go:28-42](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L28-L42), [goport/e2e/quality_test.go:105-120](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L105-L120), [goport/e2e/quality_test.go:159-179](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L159-L179)

For full documentation, see [End-to-End Tests (chromedp)](5.2-End-to-End-Tests-chromedp).

Sources: [docs/go-port/G6-REPORT.md:5-35](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L5-L35), [goport/e2e/quality_test.go:28-179](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/quality_test.go#L28-L179)

---

## 5.3 Unit Tests & Parity Checks

Backend logic parity and unit-level correctness are maintained through Vitest suites ([tests/unit](https://github.com/reeper316099/GeneExplorer/blob/main/tests/unit)) covering core UI logic, species routing, and viewer color mappings [docs/go-port/G6-REPORT.md:43-43](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L43). Go unit tests in `internal/core` enforce biological identifier resolution rules and feature mapping consistency against recorded TypeScript outputs [docs/go-port/G6-REPORT.md:43-44](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L43-L44).

For detailed coverage, see [Unit Tests & Parity Checks](5.3-Unit-Tests-Parity-Checks).

Sources: [docs/go-port/G6-REPORT.md:43-44](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L43-L44)

---

## 5.4 Benchmarks & Performance

Performance tracking includes Go benchmarks for networking (`netclient`), disk caching, core resolution, and bioinformatics algorithms (`internal/bio`), alongside automated startup time and memory footprint measurements [docs/go-port/G6-REPORT.md:26-26](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L26).

For benchmark benchmarks and metrics, see [Benchmarks & Performance](5.4-Benchmarks-Performance).

Sources: [docs/go-port/G6-REPORT.md:26-26](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/G6-REPORT.md#L26)

---
