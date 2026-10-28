# Quality, Security and Release

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/reeper316099/Beacon/blob/main/.github/workflows/ci.yml)
- [docs/CONTRIBUTING-DEV.md](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md)
- [docs/RELEASE_NOTES.md](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md)

</details>



This page provides a high-level overview of the testing infrastructure, performance constraints, privacy preservation mechanisms, and automated build/release pipelines that govern Beacon. Beacon enforces strict code quality, robust security boundaries, and zero-telemetry guarantees across all supported platforms.

For detailed information on specific subsystems, refer to the child pages:
- [Testing and E2E Harness](6.1-Testing-and-E2E-Harness) — Vitest unit tests, Playwright e2e with `launchBeacon` fixture harness, screenshot pipeline.
- [Performance Budgets and Benchmarks](6.2-Performance-Budgets-and-Benchmarks) — `p95 < 16ms` query budget, memory measurement scripts, nightly budget enforcement.
- [Privacy and Repository Guard](6.3-Privacy-and-Repository-Guard) — No-telemetry policy, sensitive result handling, `guard.mjs` secret/path scanning, `private-fixtures/` rules.
- [Build and Release Pipeline](6.4-Build-and-Release-Pipeline) — `electron-vite` config, `electron-builder` packaging, CI and tag-driven release workflow, icon generation.

---

## Overview of Quality & Release Workflow

Beacon's quality and release architecture relies on automated local and continuous integration checks defined in [.github/workflows/ci.yml](https://github.com/reeper316099/Beacon/blob/main/.github/workflows/ci.yml) and [docs/CONTRIBUTING-DEV.md](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md). Developers rely on a standardized set of scripts (`npm run dev`, `npm test`, `npm run lint`, `npm run typecheck`, `npm run guard`, `npm run bench`, `npm run e2e`) to ensure correctness [docs/CONTRIBUTING-DEV.md:5-14](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L5-L14).

```mermaid
graph TD
    subgraph "Developer and CI Validation"
        Dev[("Developer Workstation")] -->|npm test| Vitest["Vitest Unit & Property Tests"]
        Dev -->|npm run guard| Guard["guard.mjs Secret & Path Scanner"]
        Dev -->|npm run bench| Bench["Query Latency Benchmark p95 < 16ms"]
        CI[(".github/workflows/ci.yml")] -->|Matrix OS Build| Build["electron-vite / electron-builder"]
        Build --> E2E["Playwright E2E Driver"]
    end

```

Sources: [docs/CONTRIBUTING-DEV.md:5-14](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L5-L14), [.github/workflows/ci.yml:8-49](https://github.com/reeper316099/Beacon/blob/main/.github/workflows/ci.yml#L8-L49)

---

## 6.1 Testing and E2E Harness

Testing in Beacon spans unit verification, property-based tests, and end-to-end (E2E) integration testing against packaged binaries. Unit tests run via Vitest, covering individual packages (`@beacon/core`, `@beacon/shared`, etc.). End-to-end tests use Playwright to drive the packaged desktop application across Windows, macOS, and Linux runners in GitHub Actions [docs/CONTRIBUTING-DEV.md:8-11](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L8-L11), [.github/workflows/ci.yml:27-49](https://github.com/reeper316099/Beacon/blob/main/.github/workflows/ci.yml#L27-L49). Synthetic fixtures simulate OS-specific paths and applications without relying on host system state [docs/CONTRIBUTING-DEV.md:23](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L23).

For details, see [Testing and E2E Harness](6.1-Testing-and-E2E-Harness).

Sources: [docs/CONTRIBUTING-DEV.md:8-11](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L8-L11), [.github/workflows/ci.yml:27-49](https://github.com/reeper316099/Beacon/blob/main/.github/workflows/ci.yml#L27-L49)

---

## 6.2 Performance Budgets and Benchmarks

To maintain an instant command-bar experience, Beacon enforces strict performance budgets. Query latency over a 50,000-item dataset must achieve a $p95 < 16\text{ms}$ execution time, verified via `npm run bench` [docs/CONTRIBUTING-DEV.md:10](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L10). Nightly workflows enforce these benchmarks to prevent regression in index traversal, filtering, or scoring loops [docs/CONTRIBUTING-DEV.md:35](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L35).

For details, see [Performance Budgets and Benchmarks](6.2-Performance-Budgets-and-Benchmarks).

Sources: [docs/CONTRIBUTING-DEV.md:10](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L10), [docs/CONTRIBUTING-DEV.md:35](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L35)

---

## 6.3 Privacy and Repository Guard

Beacon operates under a strict **local-first, no-telemetry, zero-network-call** policy [docs/RELEASE_NOTES.md:3](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L3). Logging constraints forbid writing queries, clipboard contents, file names, or note text to disk [docs/CONTRIBUTING-DEV.md:22](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L22). Furthermore, the repository protection script `guard.mjs` scans code and untracked files (`.git/guard-deny.txt`) to prevent accidental leakage of home paths, private keys, or tracked `private-fixtures/` files [docs/CONTRIBUTING-DEV.md:25](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L25).

For details, see [Privacy and Repository Guard](6.3-Privacy-and-Repository-Guard).

Sources: [docs/RELEASE_NOTES.md:3](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L3), [docs/CONTRIBUTING-DEV.md:21-26](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L21-L26)

---

## 6.4 Build and Release Pipeline

The build pipeline leverages `electron-vite` for fast compilation and bundling, followed by `electron-builder` to package platform-specific distributions (NSIS/portable for Windows, universal `.dmg` for macOS, and AppImage/`.deb`/`.rpm` for Linux) [docs/RELEASE_NOTES.md:17](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L17). Tag-driven releases (`git tag v1.0.3`) automatically trigger GitHub Actions workflows to build, verify, and publish signed or unsigned deliverables with corresponding SHA-256 sums [docs/CONTRIBUTING-DEV.md:31-34](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L31-L34).

```mermaid
graph TD
    subgraph "Release Pipeline Execution Flow"
        Tag["Git Tag v1.0.3"] -->|Triggers| ReleaseWorkflow["GitHub Actions Release Workflow"]
        ReleaseWorkflow --> Package["electron-builder Packaging"]
        Package --> Win["Windows NSIS & Portable .exe"]
        Package --> Mac["macOS Universal .dmg"]
        Package --> Lin["Linux AppImage, deb, rpm"]
        Win & Mac & Lin --> Pub["GitHub Release with SHA256SUMS.txt"]
    end

```

Sources: [docs/CONTRIBUTING-DEV.md:31-34](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L31-L34), [docs/RELEASE_NOTES.md:1-17](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L1-L17)

For details, see [Build and Release Pipeline](6.4-Build-and-Release-Pipeline).

Sources: [docs/CONTRIBUTING-DEV.md:31-34](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L31-L34), [docs/RELEASE_NOTES.md:1-17](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L1-L17)

---
