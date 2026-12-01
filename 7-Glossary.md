# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/GeneExplorer/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md)
- [docs/go-port/PLAN.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md)
- [docs/go-port/README.md](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md)
- [goport/build/appicon.png](https://github.com/reeper316099/GeneExplorer/blob/main/goport/build/appicon.png)
- [goport/build/darwin/Info.plist](https://github.com/reeper316099/GeneExplorer/blob/main/goport/build/darwin/Info.plist)
- [goport/cmd/devtool/main.go](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/devtool/main.go)
- [goport/e2e/gene_test.go](https://github.com/reeper316099/GeneExplorer/blob/main/goport/e2e/gene_test.go)
- [goport/internal/bridge/api.go](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/bridge/api.go)
- [goport/internal/bridge/api_test.go](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/bridge/api_test.go)
- [goport/internal/netclient/client.go](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go)
- [goport/internal/netclient/gzip_test.go](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/gzip_test.go)
- [goport/shell.go](https://github.com/reeper316099/GeneExplorer/blob/main/goport/shell.go)
- [src/ui/views/about.ts](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/views/about.ts)

</details>



## Purpose and scope

This glossary maps GeneExplorer-specific terms to their meanings and the code or documentation that defines them. It covers the Go backend, UI, persistence, testing, and bioinformatics vocabulary named in this section’s scope. The Go port keeps the TypeScript UI while moving networking, data logic, and science code into `goport/`. [docs/go-port/PLAN.md:5-9](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L5-L9)

Sources: [docs/go-port/PLAN.md:5-9](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L5-L9)

## Backend, bridge, and networking

| Term | Meaning and code pointer |
|---|---|
| `goport` | The repository directory containing the Go application. It replaces the Electron main process, network layer, and science and data logic; the UI remains in `src/`. [docs/go-port/PLAN.md:5-8](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L5-L8) |
| `bridge` | The Go boundary for operations the UI may request. Wails exposes exported methods on `bridge.Bridge`; arguments are checked, and errors return as data rather than exceptions. [docs/ARCHITECTURE.md:92-107](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L92-L107) |
| `APIResult` | The envelope returned by bridge data methods: `{ok, value, error, fetched}`. `Value` contains JSON for a typed Go value; `Fetched` records fetch metadata. The generic `call` function validates the request ID, runs the operation, collects fetch metadata, and encodes the result. [goport/internal/bridge/api.go:16-27](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/bridge/api.go#L16-L27)[goport/internal/bridge/api.go:49-65](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/bridge/api.go#L49-L65) |
| `netclient` | The only application network code. Requests pass through `Client`, which applies URL and header rules, per-host rate and concurrency controls, request sharing, cancellation, limits, retries, and caching. [goport/internal/netclient/client.go:1-5](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L1-L5)[docs/ARCHITECTURE.md:53-62](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L53-L62) |
| `HostPolicy` | The per-host policy type used in `netclient.Options.Hosts`. The supplied code shows that `Client` defaults this map to `APIHosts` and that each host has rate, concurrency, size, and cache-lifetime policy; the type’s field definitions are not included in the provided excerpts. [goport/internal/netclient/client.go:89-103](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L89-L103)[goport/internal/netclient/client.go:143-145](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L143-L145)[docs/ARCHITECTURE.md:55-59](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L55-L59) |
| `FetchKind` | A request category that selects the expected response format and thereby its size cap, timeout, and `Accept` header. The defined values are `JSON`, `Text`, and `File`. [goport/internal/netclient/client.go:28-36](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L28-L36) |
| `flight` | A shared in-progress network request. Its `done` channel, cancellation function, subscriber map, result text, and error support sharing identical requests among callers. [goport/internal/netclient/client.go:104-111](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L104-L111) |
| `limiter` | The per-host rate-limiting mechanism referenced by `Client`; the client stores one limiter per host. The supplied excerpt does not include the limiter’s definition or algorithm. [goport/internal/netclient/client.go:113-124](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L113-L124)[goport/internal/netclient/client.go:161-164](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L161-L164) |
| `ValidateURL` | The network-boundary check for requests: it requires HTTPS, rejects credentials and nonstandard ports, checks the host allowlist, normalizes the host, and removes the fragment. [goport/internal/netclient/client.go:198-221](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L198-L221) |
| `Meta` | Metadata accompanying fetched content: URL, fetch time, cache status, stale status, and byte count. Bridge results expose fetch metadata in `APIResult.Fetched`. [goport/internal/netclient/client.go:49-56](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L49-L56)[goport/internal/bridge/api.go:21-27](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/bridge/api.go#L21-L27) |

Sources: [goport/internal/bridge/api.go:16-27](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/bridge/api.go#L16-L27), [goport/internal/bridge/api.go:49-65](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/bridge/api.go#L49-L65), [goport/internal/netclient/client.go:1-5](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L1-L5), [goport/internal/netclient/client.go:28-36](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L28-L36), [goport/internal/netclient/client.go:49-56](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L49-L56), [goport/internal/netclient/client.go:89-103](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L89-L103), [goport/internal/netclient/client.go:104-124](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L104-L124), [goport/internal/netclient/client.go:143-145](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L143-L145), [goport/internal/netclient/client.go:161-164](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L161-L164), [goport/internal/netclient/client.go:198-221](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L198-L221), [docs/ARCHITECTURE.md:53-62](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L53-L62)

### Request path: names in the UI and code

This diagram connects the request-facing names to the Go entities described in the supplied implementation. [docs/ARCHITECTURE.md:92-107](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L92-L107)[goport/internal/bridge/api.go:21-65](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/bridge/api.go#L21-L65)[goport/internal/netclient/client.go:28-56](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L28-L56)

**Diagram: Bridge data request through fetch and networking**

```mermaid
flowchart LR
  UI["src/ UI"] -->|"window.geneExplorer"| Bridge["internal/bridge Bridge"]
  Bridge -->|"call[T]"| APIResult["APIResult"]
  APIResult -->|"fetcher.Fetch"| Fetcher["api.Fetcher"]
  Fetcher -->|"saved data first"| Saved["Bridge.fromSaved"]
  Fetcher -->|"Request"| Client["netclient.Client"]
  Client -->|"FetchKind JSON Text File"| Kind["netclient.FetchKind"]
  Client -->|"Meta"| Fetched["APIResult.Fetched"]
```

Sources: [docs/ARCHITECTURE.md:92-107](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L92-L107), [goport/internal/bridge/api.go:21-65](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/bridge/api.go#L21-L65), [goport/internal/bridge/api.go:29-47](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/bridge/api.go#L29-L47), [goport/internal/netclient/client.go:28-56](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L28-L56)

### Network enforcement names and code entities

`netclient` is the network boundary described by the architecture documentation. `ValidateURL` implements the URL checks shown in the supplied source; the remaining named controls are documented as `Client` responsibilities, but their detailed implementation is outside the excerpt. [goport/internal/netclient/client.go:1-5](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L1-L5)[goport/internal/netclient/client.go:198-221](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L198-L221)[docs/ARCHITECTURE.md:53-62](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L53-L62)

**Diagram: Network policy vocabulary mapped to code**

```mermaid
flowchart TD
  Request["netclient.Request"] --> Client["netclient.Client"]
  Client --> URLCheck["ValidateURL"]
  URLCheck --> HostMap["Options.Hosts"]
  Client --> Kind["FetchKind"]
  Client --> Shared["inflight map of flight"]
  Client --> Limits["limiters map of limiter"]
  Client --> Result["netclient.Result and Meta"]
```

Sources: [goport/internal/netclient/client.go:28-60](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L28-L60), [goport/internal/netclient/client.go:89-103](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L89-L103), [goport/internal/netclient/client.go:104-124](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L104-L124), [goport/internal/netclient/client.go:198-221](https://github.com/reeper316099/GeneExplorer/blob/main/goport/internal/netclient/client.go#L198-L221)

## Security and test infrastructure

| Term | Meaning and code pointer |
|---|---|
| `webguard` | The package responsible for the Content-Security-Policy and security headers on app responses. The supplied repository overview identifies its role but does not include its implementation. [docs/go-port/README.md:14-16](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L14-L16) |
| `MetaCSP` | The scope names this term in connection with `webguard`. The provided excerpts establish that `webguard` owns CSP generation, but do not show a `MetaCSP` symbol or its implementation. [docs/go-port/README.md:14-16](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L14-L16)[docs/go-port/PLAN.md:27](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L27) |
| `testmode` | A Go build-tag mode (`-tags testmode`) for fixture-backed testing. The test responder is excluded from ordinary release builds; CI checks that the release binary does not contain it. [docs/go-port/README.md:17-19](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L17-L19)[docs/go-port/PLAN.md:27](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L27) |
| `uiharness` | The test-only mechanism used by Go end-to-end tests to exercise the real UI and Go bridge in a browser without opening the desktop window. The port plan identifies it as the route for chromedp tests. [docs/go-port/PLAN.md:39-42](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L39-L42)[docs/ARCHITECTURE.md:38-40](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L38-L40) |
| `parity test` | A check that compares Go behavior with recorded TypeScript results. The port plan says results were checked for identity with the TypeScript implementation; the README reports identical results on recorded responses and broken-response cases. [docs/go-port/PLAN.md:7-9](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L7-L9)[README.md:70-80](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L70-L80) |

Sources: [docs/go-port/README.md:14-19](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L14-L19), [docs/go-port/PLAN.md:27-27](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L27), [docs/go-port/PLAN.md:39-42](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L39-L42), [docs/ARCHITECTURE.md:38-40](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L38-L40), [README.md:70-80](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L70-L80)

## Saved data, folders, and dashboard

| Term | Meaning and code pointer |
|---|---|
| `genekey` | The package that checks NCBI Gene IDs and gene symbols before they are used in keys or filenames, and constructs a per-gene tag such as `TP53_7157`. GeneExplorer keys by Gene ID rather than symbol so that identical symbols in different species do not collide. [docs/go-port/README.md:7-8](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L7-L8)[docs/go-port/README.md:22-25](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L22-L25) |
| `TAG` | The per-gene file tag produced by `genekey`, normally `SYMBOL_GENEID`, such as `TP53_7157`. If a symbol fails the character check, the fallback is `GENE_<GeneID>`. [docs/go-port/README.md:7-8](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L7-L8)[docs/go-port/README.md:22-25](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L22-L25) |
| `<TAG>~<hash>.json` | The saved-gene store’s filename format. A file represents saved response data; the tag allows files for one gene to be listed, sized, and deleted using filenames, while the hash supports integrity checking. Writes are atomic. [docs/go-port/README.md:10-10](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L10)[docs/ARCHITECTURE.md:62-66](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L62-L66) |
| Folders depth limit | The folder model limits nesting to depth 6. It also prevents loops, requires unique sibling names, and keeps genes by default when a folder is deleted. [docs/go-port/README.md:8-8](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L8) |
| Library staleness | A saved-gene library entry is marked “Out of date” after 7 days. Age does not delete saved data; it remains available for offline use. [docs/go-port/README.md:9-9](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L9)[docs/go-port/PLAN.md:30-30](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L30) |
| Dashboard card | A home-screen representation built by `dashboard` from the library, folders, and store. Gene cards include size and an out-of-date flag; the dashboard also supplies breadcrumbs and subfolders. [docs/go-port/README.md:11-11](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L11)[docs/ARCHITECTURE.md:64-66](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L64-L66) |
| `store` | The package that persists saved gene data, using `<TAG>~<hash>.json`, SHA-256 checks on read, atomic writes, and refresh behavior that preserves old data if a download fails. [docs/go-port/README.md:10-10](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L10)[docs/go-port/README.md:22-26](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L22-L26) |

Sources: [docs/go-port/README.md:7-11](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L7-L11), [docs/go-port/README.md:22-26](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/README.md#L22-L26), [docs/ARCHITECTURE.md:62-68](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L62-L68), [docs/go-port/PLAN.md:30-30](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L30)

## Bioinformatics terms

| Term | Meaning and code pointer |
|---|---|
| pLDDT | AlphaFold’s per-residue model-confidence value, read from the PDB B-factor column. The About page describes the confidence bands as above 90 very high, 70–90 confident, 50–70 low, and below 50 very low. Low-confidence regions are often disordered; the structure is a prediction, not an experiment. [docs/ARCHITECTURE.md:85-89](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L85-L89)[src/ui/views/about.ts:125-127](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/views/about.ts#L125-L127) |
| RMSD | A measure of backbone closeness for matched residues in a structural superposition; it is not a measure of shared function. [README.md:63-68](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L63-L68) |
| BLOSUM62 | The substitution matrix used to score global protein alignment in the Go bioinformatics package. [docs/ARCHITECTURE.md:85-89](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L85-L89) |
| Gotoh | The affine-gap method used by GeneExplorer’s global Needleman–Wunsch protein aligner. It is paired with BLOSUM62. [README.md:50-55](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L50-L55)[docs/ARCHITECTURE.md:85-89](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L85-L89) |
| Horn superposition | The optimal rigid structural superposition method used by `internal/bio`; the architecture documentation identifies Horn’s quaternion method. [docs/ARCHITECTURE.md:85-89](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L85-L89) |

Sources: [README.md:50-55](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L50-L55), [README.md:63-68](https://github.com/reeper316099/GeneExplorer/blob/main/README.md#L63-L68), [docs/ARCHITECTURE.md:85-89](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L85-L89), [src/ui/views/about.ts:125-127](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/views/about.ts#L125-L127)

## Validation and developer tools

| Term | Meaning and code pointer |
|---|---|
| `drift` | In `devtool smoke`, a `BadResponse` error is reported as `DRIFT`; it indicates a response rejected by the application’s checks because the service’s format changed. Other errors are reported as `FAIL`; no error is `PASS`. [goport/cmd/devtool/main.go:190-199](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/devtool/main.go#L190-L199) |
| `spotcheck` | A `devtool` command that writes the facts shown for test genes to `scratch/spotcheck-app.json` for use by [tools/spotcheck.py](https://github.com/reeper316099/GeneExplorer/blob/main/tools/spotcheck.py). [goport/cmd/devtool/main.go:7-9](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/devtool/main.go#L7-L9) |
| `crosscheck` | A `devtool` command that runs the Go aligner and superposition on inputs prepared by [tools/crosscheck.py](https://github.com/reeper316099/GeneExplorer/blob/main/tools/crosscheck.py). [goport/cmd/devtool/main.go:10-11](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/devtool/main.go#L10-L11) |
| `uivendor` | The directory [goport/uivendor](https://github.com/reeper316099/GeneExplorer/blob/main/goport/uivendor) containing vendored 3Dmol.js. The port plan explains that vendoring and import restrictions prevent the UI build from silently depending on `node_modules`. [docs/ARCHITECTURE.md:40-42](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L40-L42)[docs/go-port/PLAN.md:8-8](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L8) |
| `winup` | The scope names `winup` in relation to startup and memory measurement. The supplied excerpts do not define its implementation or provide a file-and-line pointer for that tool. The architecture overview does identify `tools/` as containing benchmark helpers. [docs/ARCHITECTURE.md:45-47](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L45-L47) |
| `footprint` | The scope names `footprint` as a glossary term, but the supplied excerpts do not define a codebase-specific meaning or show a corresponding symbol. The port plan states that phase reports measure speed and size against the Electron version. [docs/go-port/PLAN.md:8-9](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L8-L9) |

Sources: [goport/cmd/devtool/main.go:7-11](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/devtool/main.go#L7-L11), [goport/cmd/devtool/main.go:190-199](https://github.com/reeper316099/GeneExplorer/blob/main/goport/cmd/devtool/main.go#L190-L199), [docs/ARCHITECTURE.md:40-47](https://github.com/reeper316099/GeneExplorer/blob/main/docs/ARCHITECTURE.md#L40-L47), [docs/go-port/PLAN.md:8-9](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L8-L9)

## UI and shell terms

| Term | Meaning and code pointer |
|---|---|
| `zoom` | The View menu sends `zoom-in`, `zoom-out`, and `zoom-reset` commands to the UI. Wails v2 does not provide zoom roles here, so the UI applies CSS zoom. [goport/shell.go:131-141](https://github.com/reeper316099/GeneExplorer/blob/main/goport/shell.go#L131-L141)[docs/go-port/PLAN.md:39-42](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L39-L42) |
| Sources drawer | The per-gene UI drawer built by `sourcesDrawer`. It collects gene, protein, transcript, and selected structure provenance, then displays the source database, record ID, fetch time, and optional request URL. [src/ui/views/about.ts:8-28](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/views/about.ts#L8-L28)[src/ui/views/about.ts:29-83](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/views/about.ts#L29-L83) |

Sources: [goport/shell.go:131-141](https://github.com/reeper316099/GeneExplorer/blob/main/goport/shell.go#L131-L141), [docs/go-port/PLAN.md:39-42](https://github.com/reeper316099/GeneExplorer/blob/main/docs/go-port/PLAN.md#L39-L42), [src/ui/views/about.ts:8-28](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/views/about.ts#L8-L28), [src/ui/views/about.ts:29-83](https://github.com/reeper316099/GeneExplorer/blob/main/src/ui/views/about.ts#L29-L83)
