# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Beacon/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md)
- [docs/RELEASE_NOTES.md](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md)
- [docs/go-port/README.md](https://github.com/reeper316099/Beacon/blob/main/docs/go-port/README.md)

</details>



## Purpose and Scope

Beacon is a local-first, keyboard-first command bar built for Windows, macOS, and Linux ([README.md:1-3](https://github.com/reeper316099/Beacon/blob/main/README.md#L1-L3), [docs/RELEASE_NOTES.md:1-3](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L1-L3)). Following its migration to a single Go binary powered by Wails v3 and an embedded React UI ([docs/ARCHITECTURE.md:3-5](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L3-L5), [docs/go-port/README.md:3-6](https://github.com/reeper316099/Beacon/blob/main/docs/go-port/README.md#L3-L6)), Beacon provides high-performance local search across system apps, files, calculations, notes, snippets, terminal utilities, script commands, and workflows ([README.md:13-16](https://github.com/reeper316099/Beacon/blob/main/README.md#L13-L16), [docs/RELEASE_NOTES.md:25-31](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L25-L31)). 

Beacon operates entirely locally under a strict **no-telemetry philosophy**: there are no accounts, no analytics, and no external network calls ([README.md:3](https://github.com/reeper316099/Beacon/blob/main/README.md#L3), [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L5)).

This page provides a high-level summary of Beacon's architecture, repository layout, and design principles ([docs/ARCHITECTURE.md:3-57](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L3-L57)). For granular setup guides, module dependencies, and port history, refer to the child pages:
- [Getting Started and Developer Workflow](1.1-Getting-Started-and-Developer-Workflow)
- [Repository and Module Map](1.2-Repository-and-Module-Map)
- [Electron-to-Go Port History](1.3-Electron-to-Go-Port-History)

Sources: [README.md:1-16](https://github.com/reeper316099/Beacon/blob/main/README.md#L1-L16), [docs/ARCHITECTURE.md:3-57](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L3-L57), [docs/go-port/README.md:3-6](https://github.com/reeper316099/Beacon/blob/main/docs/go-port/README.md#L3-L6)

## Architecture and Process Layout

Beacon runs as a single primary Go process (`beacon`), utilizing Wails v3 to render the React frontend via the operating system's native web view (WebKit on macOS, WebView2 on Windows, WebKitGTK on Linux) ([docs/ARCHITECTURE.md:3-5](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L3-L5), [docs/ARCHITECTURE.md:7-14](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L7-L14)). 

```mermaid
flowchart TD
  subgraph NaturalLanguageSpace["NaturalLanguageSpace"]
    Hotkey["Global Hotkey / CLI"] --> Shell["Shell & Window [internal/desktop]"]
    Keystrokes["User Keystrokes"] --> Launcher["React UI [frontend/]"]
  end

  subgraph CodeEntitySpace["CodeEntitySpace"]
    Launcher -- "Bridge.Send / Invoke" --> Bridge["Bridge [internal/desktop/bridge.go]"]
    Bridge --> Backend["App Backend [internal/app/backend.go]"]
    Backend --> Engine["SearchEngine [internal/core]"]
    Engine --> Providers["Providers [internal/providers]"]
    Backend --> Ext["Extension Host [internal/extensions]"]
  end
```
Sources: [docs/ARCHITECTURE.md:7-35](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L7-L35)

## Query Lifecycle and Code Entity Mapping

To map user intent from natural language inputs down to the codebase entities, Beacon coordinates query parsing, provider selection, concurrent execution, ranking, and stable rendering through specific core packages ([docs/ARCHITECTURE.md:42-43](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L42-L43), [docs/go-port/README.md:13-16](https://github.com/reeper316099/Beacon/blob/main/docs/go-port/README.md#L13-L16)).

```mermaid
flowchart TD
  subgraph NaturalLanguageSpace["NaturalLanguageSpace"]
    UserQuery["User Keystrokes & Query"]
    ConcurrentSearch["Concurrent Provider Execution"]
    StableUI["Stable List Presentation"]
  end

  subgraph CodeEntitySpace["CodeEntitySpace"]
    UserQuery --> Parser["parseQuery() [internal/core/parser.go]"]
    Parser --> Engine["SearchEngine [internal/core/engine.go]"]
    Engine --> ConcurrentSearch
    ConcurrentSearch --> Ranking["rank() [internal/core/ranking.go]"]
    Ranking --> Matcher["Matcher [internal/matcher]"]
    Matcher --> StableList["StableList [internal/core/stablelist.go]"]
    StableList --> StableUI
  end
```
Sources: [docs/ARCHITECTURE.md:58-66](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L58-L66), [docs/go-port/README.md:13-16](https://github.com/reeper316099/Beacon/blob/main/docs/go-port/README.md#L13-L16)

## Repository Layout

The codebase is organized around a clean separation of concerns between backend services, CLI commands, extensions, SDK helpers, and the React frontend ([docs/ARCHITECTURE.md:37-57](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L37-L57)):

| Path | Purpose |
| --- | --- |
| [cmd/beacon](https://github.com/reeper316099/Beacon/blob/main/cmd/beacon) | Main binary entrypoint, CLI commands (`toggle`, `query`, `run`), extension developer tooling, and extension host ([docs/ARCHITECTURE.md:41](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L41)) |
| [internal/matcher](https://github.com/reeper316099/Beacon/blob/main/internal/matcher) | fzf-style fuzzy scorer (boundary, camelCase, consecutive, prefix bonuses) for high-performance indexing ([docs/ARCHITECTURE.md:42](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L42)) |
| [internal/core](https://github.com/reeper316099/Beacon/blob/main/internal/core) | Result types, query parser, frecency, ranking, `StableList`, `SearchEngine`, and UI messaging protocol ([docs/ARCHITECTURE.md:43](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L43)) |
| [internal/jsonstore](https://github.com/reeper316099/Beacon/blob/main/internal/jsonstore) | Atomic file writes, per-file locking, schema versions, corruption quarantine, and backups ([docs/ARCHITECTURE.md:44](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L44)) |
| [internal/apps](https://github.com/reeper316099/Beacon/blob/main/internal/apps) | Cross-platform app discovery (Windows, macOS, Linux), launching, and incremental refresh ([docs/ARCHITECTURE.md:45](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L45)) |
| [internal/providers](https://github.com/reeper316099/Beacon/blob/main/internal/providers) | Built-in providers (calculator, files, clipboard, snippets, bookmarks, SSH, hub adapters) ([docs/ARCHITECTURE.md:46](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L46)) |
| [internal/scripts](https://github.com/reeper316099/Beacon/blob/main/internal/scripts) | Script Command discovery, metadata headers, execution interpreters, and streaming runner ([docs/ARCHITECTURE.md:47](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L47)) |
| [internal/workflows](https://github.com/reeper316099/Beacon/blob/main/internal/workflows) | JSON/YAML automation workflows ([docs/ARCHITECTURE.md:48](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L48)) |
| [internal/extensions](https://github.com/reeper316099/Beacon/blob/main/internal/extensions) | Manifest parsing, permission grants, goja sandbox host, and crash backoff ([docs/ARCHITECTURE.md:49](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L49)) |
| [internal/app](https://github.com/reeper316099/Beacon/blob/main/internal/app) | Backend service wiring connecting subsystems to the local data directory ([docs/ARCHITECTURE.md:50](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L50)) |
| [internal/desktop](https://github.com/reeper316099/Beacon/blob/main/internal/desktop) | Wails v3 desktop shell, window lifecycle, tray, and the `Bridge` service ([docs/ARCHITECTURE.md:51](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L51)) |
| [internal/api](https://github.com/reeper316099/Beacon/blob/main/internal/api), `cli` | Local HTTP control server and command-line interface ([docs/ARCHITECTURE.md:52](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L52)) |
| `frontend/` | React user interface and Vite build configuration ([docs/ARCHITECTURE.md:53](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L53)) |
| `sdk/` | Extension templates, TypeScript SDK, and Script Command helpers ([docs/ARCHITECTURE.md:54](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L54)) |
| `e2e/` | Black-box end-to-end test suite ([docs/ARCHITECTURE.md:55](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L55)) |

Sources: [docs/ARCHITECTURE.md:37-57](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L37-L57)

## No-Telemetry Philosophy

Beacon is built strictly around local execution ([README.md:3](https://github.com/reeper316099/Beacon/blob/main/README.md#L3), [docs/ARCHITECTURE.md:3-5](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L3-L5)). All user data, settings, history, scripts, workflows, and extensions reside entirely in the local data directory ([docs/ARCHITECTURE.md:88-92](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L88-L92)). There is no telemetry tracking, crash reporting telemetry sent to external servers, account registration, or automatic cloud synchronization.

Sources: [README.md:3](https://github.com/reeper316099/Beacon/blob/main/README.md#L3), [docs/ARCHITECTURE.md:3-5](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L3-L5), [docs/ARCHITECTURE.md:88-92](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L88-L92)

## Child Pages Overview

For more detailed technical documentation, refer to the child pages:

1. **[Getting Started and Developer Workflow](1.1-Getting-Started-and-Developer-Workflow)** — System prerequisites, build commands (`npm run build:ui`, `go run ./cmd/beacon`), testing, linting, performance benchmarks, and security guards ([README.md:27-34](https://github.com/reeper316099/Beacon/blob/main/README.md#L27-L34)).
2. **[Repository and Module Map](1.2-Repository-and-Module-Map)** — Detailed breakdown of Go packages ([internal/core](https://github.com/reeper316099/Beacon/blob/main/internal/core), [internal/providers](https://github.com/reeper316099/Beacon/blob/main/internal/providers), [internal/apps](https://github.com/reeper316099/Beacon/blob/main/internal/apps), etc.), frontend structure, SDK, and dependency layering ([docs/ARCHITECTURE.md:37-57](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L37-L57)).
3. **[Electron-to-Go Port History](1.3-Electron-to-Go-Port-History)** — Migration details from Electron/TypeScript to Go + Wails v3, size/memory/latency improvements, and data directory compatibility ([docs/RELEASE_NOTES.md:5-17](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L5-L17), [docs/go-port/README.md:1-20](https://github.com/reeper316099/Beacon/blob/main/docs/go-port/README.md#L1-L20)).

Sources: [README.md:27-34](https://github.com/reeper316099/Beacon/blob/main/README.md#L27-L34), [docs/ARCHITECTURE.md:37-57](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L37-L57), [docs/RELEASE_NOTES.md:5-17](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L5-L17), [docs/go-port/README.md:1-20](https://github.com/reeper316099/Beacon/blob/main/docs/go-port/README.md#L1-L20)

---
