# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Beacon/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md)
- [package-lock.json](https://github.com/reeper316099/Beacon/blob/main/package-lock.json)
- [packages/core/src/engine.ts](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts)

</details>



## Purpose and Scope
Beacon is a local-first, keyboard-first command bar built for Windows, macOS, and Linux ([README.md:1-3](https://github.com/reeper316099/Beacon/blob/main/README.md#L1-L3)). Developed as an Electron application within an npm-workspaces monorepo ([docs/ARCHITECTURE.md:3-4](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L3-L4)), Beacon provides sub-millisecond local search across system apps, files, calculations, notes, snippets, terminal utilities, script commands, and workflows ([README.md:13-16](https://github.com/reeper316099/Beacon/blob/main/README.md#L13-L16)). 

This page provides a high-level summary of Beacon's multi-process architecture and monorepo design ([docs/ARCHITECTURE.md:3-24](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L3-L24)). For granular setup guides, workflows, and package dependency trees, refer to the child pages:
- [Getting Started and Developer Workflow](1.1-Getting-Started-and-Developer-Workflow)
- [Monorepo Package Map](1.2-Monorepo-Package-Map)

Sources: [README.md:1-16](https://github.com/reeper316099/Beacon/blob/main/README.md#L1-L16), [docs/ARCHITECTURE.md:3-24](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L3-L24)

## High-Level Architecture and Multi-Process Design
Beacon isolates system operations across distinct processes to protect the search hot path from UI jank ([docs/ARCHITECTURE.md:39-49](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L39-L49)). The Electron **Main Process** handles window management, global hotkeys, settings persistence via `JsonFile`, local Fastify IPC (`127.0.0.1`), and side-effect brokers ([docs/ARCHITECTURE.md:6-11](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L6-L11), [docs/ARCHITECTURE.md:58-60](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L58-L60)). 

The query hot path bypasses the main process entirely: user keystrokes in the React renderer flow over a dedicated `MessagePort` directly into the **Search Worker** (`utilityProcess`), which executes providers concurrently, enforces per-provider timeouts with `AbortSignal`, computes rankings, and streams batches back to the UI ([docs/ARCHITECTURE.md:12-19](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L12-L19), [docs/ARCHITECTURE.md:39-41](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L39-L41), [packages/core/src/engine.ts:96-135](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L96-L135)).

```mermaid
graph TD
  subgraph "MainProcess [apps/desktop/src/main/index.ts]"
    WindowMgr["WindowManager"]
    JsonStore["JsonFile [packages/jsonstore]"]
    EffectsBroker["EffectsBroker [packages/shared]"]
  end

  subgraph "RendererProcess [apps/desktop/src/renderer]"
    LauncherApp["LauncherApp [apps/desktop/src/renderer/App.tsx]"]
    ZustandStore["ZustandStore"]
  end

  subgraph "SearchWorkerProcess [apps/desktop/src/worker]"
    SearchEngine["SearchEngine [packages/core/src/engine.ts]"]
    Providers["ProviderPlugins [packages/providers]"]
  end

  LauncherApp -->|"MessagePort"| SearchEngine
  SearchEngine -->|"Batch / StableList"| LauncherApp
  EffectsBroker -->|"SystemSideEffects"| WindowMgr
```
Sources: [docs/ARCHITECTURE.md:6-24](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L6-L24), [packages/core/src/engine.ts:26-136](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L26-L136)

## Query Lifecycle and Code Entity Mapping
To map user intent from natural language inputs down to the codebase entities, Beacon coordinates query parsing, provider selection, concurrent execution, ranking, and stable rendering through specific packages ([docs/ARCHITECTURE.md:26-38](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L26-L38)).

```mermaid
graph TD
  subgraph "CodeEntitySpace"
    Parser["parseQuery() [packages/core/src/parser.ts]"]
    Engine["SearchEngine [packages/core/src/engine.ts]"]
    Ranking["rank() [packages/core/src/ranking.ts]"]
    Matcher["Matcher [packages/matcher]"]
  end

  subgraph "NaturalLanguageSpace"
    UserQuery["UserKeystrokes"]
    ConcurrentSearch["ConcurrentProviderExecution"]
    StableUI["StableListResultPresentation"]
  end

  UserQuery --> Parser
  Parser --> Engine
  Engine --> ConcurrentSearch
  ConcurrentSearch --> Ranking
  Ranking --> Matcher
  Matcher --> StableUI
```
Sources: [docs/ARCHITECTURE.md:39-41](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L39-L41), [packages/core/src/engine.ts:96-135](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L96-L135)

## Child Pages Overview
The architecture is structured across specialized child documentation pages:

1. **[Getting Started and Developer Workflow](1.1-Getting-Started-and-Developer-Workflow)** — Covers workspace installation, test suites, linters, performance benchmarks, and repository security guards ([README.md:27-35](https://github.com/reeper316099/Beacon/blob/main/README.md#L27-L35)).
2. **[Monorepo Package Map](1.2-Monorepo-Package-Map)** — Details the internal package dependency graph across `@beacon/shared`, `@beacon/jsonstore`, `@beacon/matcher`, `@beacon/core`, `@beacon/apps`, `@beacon/providers`, `@beacon/sdk`, and `@beacon/desktop` ([docs/ARCHITECTURE.md:26-38](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L26-L38)).

Sources: [README.md:27-35](https://github.com/reeper316099/Beacon/blob/main/README.md#L27-L35), [docs/ARCHITECTURE.md:26-38](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L26-L38)

---
