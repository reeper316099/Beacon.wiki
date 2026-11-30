# Quality, Security and Release

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/CONTRIBUTING-DEV.md](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md)

</details>



This page provides a high-level overview of the testing infrastructure, performance constraints, privacy preservation mechanisms, automated packaging, and release pipelines governing Beacon. Beacon enforces strict code quality, robust security boundaries, and a zero-telemetry policy across its Go and Wails v3 architecture.

For detailed information on specific subsystems, refer to the child pages:
- [Testing and E2E Harness](7.1-Testing-and-E2E-Harness) — Unit/property tests with synthetic fixtures, and the `e2e/` black-box harness.
- [Performance Budgets and Benchmarks](7.2-Performance-Budgets-and-Benchmarks) — $p95 < 16\text{ms}$ query budget, benchmarking commands, and resource measurements.
- [Privacy and Repository Guard](7.3-Privacy-and-Repository-Guard) — No-telemetry policy, concealed result handling, log sanitization, and [cmd/guard](https://github.com/reeper316099/Beacon/blob/main/cmd/guard) scanning.
- [Build, Packaging and Release Pipeline](7.4-Build-Packaging-and-Release-Pipeline) — CI workflows, tag-driven release matrix, and [cmd/package](https://github.com/reeper316099/Beacon/blob/main/cmd/package) packaging.
- [Lint, Format and Tooling Config](7.5-Lint-Format-and-Tooling-Config) — ESLint flat config, Prettier, TypeScript configuration, and npm workspace scripts.

---

## Overview of Quality & Release Workflow

Beacon's validation and packaging pipeline combines Go unit tests, benchmark suites, repository guard scans, and platform-specific release packaging ([cmd/package](https://github.com/reeper316099/Beacon/blob/main/cmd/package)). Developers rely on standard Go and npm commands to verify correctness, enforce lint rules, and run end-to-end integration tests [docs/CONTRIBUTING-DEV.md:5-16](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L5-L16).

```mermaid
graph TD
    subgraph "Validation Pipeline"
        Dev[("Developer Workstation")] -->|go test ./...| GoTest["Go Unit & Property Tests"]
        Dev -->|go run ./cmd/guard| Guard["cmd/guard Secret & Path Scanner"]
        Dev -->|go run ./cmd/bench| Bench["Query Latency Benchmark p95 < 16ms"]
        Dev -->|go run ./cmd/measure-app| Measure["App Size, Start-up & Memory"]
        CI[(".github/workflows/ci.yml")] -->|Matrix OS Build| Build["go run ./cmd/package"]
        Build --> E2E["e2e/ Black-Box Driver"]
    end
```

Sources: [docs/CONTRIBUTING-DEV.md:5-16](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L5-L16)

---

## 7.1 Testing and E2E Harness

Testing spans Go unit and property tests (`go test ./...`) utilizing synthetic fixtures [docs/CONTRIBUTING-DEV.md:12](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L12), [docs/CONTRIBUTING-DEV.md:26](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L26), and an end-to-end black-box harness located in `e2e/` [docs/CONTRIBUTING-DEV.md:30-36](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L30-L36). The E2E harness drives a compiled binary with isolated data directories (`BEACON_DATA_DIR`), a local API handshake (`api.json`), and custom JavaScript evaluation preludes [docs/CONTRIBUTING-DEV.md:39-42](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L39-L42).

For details, see [Testing and E2E Harness](7.1-Testing-and-E2E-Harness).

Sources: [docs/CONTRIBUTING-DEV.md:12](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L12), [docs/CONTRIBUTING-DEV.md:26](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L26), [docs/CONTRIBUTING-DEV.md:30-42](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L30-L42)

---

## 7.2 Performance Budgets and Benchmarks

To maintain instant query response times across large datasets, Beacon enforces a strict $p95 < 16\text{ms}$ query latency budget on 50,000 items [docs/CONTRIBUTING-DEV.md:14](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L14). Dedicated tooling packages like [cmd/bench](https://github.com/reeper316099/Beacon/blob/main/cmd/bench), [cmd/bench-providers](https://github.com/reeper316099/Beacon/blob/main/cmd/bench-providers), [cmd/bench-runtime](https://github.com/reeper316099/Beacon/blob/main/cmd/bench-runtime), and [cmd/measure-app](https://github.com/reeper316099/Beacon/blob/main/cmd/measure-app) track query traversal, binary size, start-up overhead, and idle memory consumption [docs/CONTRIBUTING-DEV.md:14-15](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L14-L15).

For details, see [Performance Budgets and Benchmarks](7.2-Performance-Budgets-and-Benchmarks).

Sources: [docs/CONTRIBUTING-DEV.md:14-15](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L14-L15)

---

## 7.3 Privacy and Repository Guard

Beacon operates under a strict **local-first and no-telemetry** policy [docs/CONTRIBUTING-DEV.md:25-28](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L25-L28). Logging rules forbid recording user queries, clipboard contents, filenames, or note text [docs/CONTRIBUTING-DEV.md:25](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L25). The repository guard ([cmd/guard](https://github.com/reeper316099/Beacon/blob/main/cmd/guard)) scans source code and untracked denial lists (`.git/guard-deny.txt`) to prevent accidental leakage of home paths, private keys, or tracked `private-fixtures/` files [docs/CONTRIBUTING-DEV.md:28](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L28).

For details, see [Privacy and Repository Guard](7.3-Privacy-and-Repository-Guard).

Sources: [docs/CONTRIBUTING-DEV.md:25-28](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L25-L28)

---

## 7.4 Build, Packaging and Release Pipeline

The release pipeline coordinates CI workflow jobs across UI, Go, and E2E targets [docs/CONTRIBUTING-DEV.md:45-48](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L45-L48). Tag-driven releases trigger cross-platform packaging via [cmd/package](https://github.com/reeper316099/Beacon/blob/main/cmd/package), producing `.app` bundles, NSIS installers, `.deb`, `.rpm`, and `.tar.gz` archives, along with SHA-256 checksums published to GitHub Releases [docs/CONTRIBUTING-DEV.md:47-48](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L47-L48).

```mermaid
graph TD
    subgraph "Release Pipeline"
        Tag["Git Tag v1.0.4"] -->|Triggers| Workflow["GitHub Release Workflow"]
        Workflow --> Pkg["go run ./cmd/package"]
        Pkg --> Win["NSIS & Portable .exe"]
        Pkg --> Mac["Universal .app / .dmg"]
        Pkg --> Lin[".deb, .rpm, .tar.gz"]
        Win & Mac & Lin --> Rel["GitHub Releases with Checksums"]
    end
```

Sources: [docs/CONTRIBUTING-DEV.md:45-49](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L45-L49)

For details, see [Build, Packaging and Release Pipeline](7.4-Build-Packaging-and-Release-Pipeline).

Sources: [docs/CONTRIBUTING-DEV.md:45-49](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L45-L49)

---

## 7.5 Lint, Format and Tooling Config

Beacon maintains code quality through an ESLint flat configuration ([eslint.config.js](https://github.com/reeper316099/Beacon/blob/main/eslint.config.js)) featuring explicit security constraints (such as the no-eval rule forbidding `eval` and `new Function`), Prettier code formatting rules, TypeScript configuration files, and structured npm workspace scripts [docs/CONTRIBUTING-DEV.md:13](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L13), [docs/CONTRIBUTING-DEV.md:24](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L24).

For details, see [Lint, Format and Tooling Config](7.5-Lint-Format-and-Tooling-Config).

Sources: [docs/CONTRIBUTING-DEV.md:13](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L13), [docs/CONTRIBUTING-DEV.md:24](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L24)

---
