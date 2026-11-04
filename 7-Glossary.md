# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Beacon/blob/main/README.md)
- [apps/desktop/src/worker/search.ts](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/worker/search.ts)
- [docs/CONTRIBUTING-DEV.md](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md)
- [docs/RELEASE_NOTES.md](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md)
- [packages/core/src/engine.ts](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts)
- [packages/core/src/protocol.ts](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/protocol.ts)

</details>



This page provides formal technical definitions, implementation details, data flow mechanisms, and codebase pointers for Beacon-specific domain terms and architectural concepts.

---

## 1. Frecency

**Frecency** is a composite ranking metric that combines **frequency** (how often an item is selected) with **recency** (how recently it was selected), utilizing an exponential decay function over time. It ensures that frequently and recently used command bar items float to the top of search results without requiring explicit user pinning.

In the codebase, frecency state is tracked, persisted, and queried via the `Frecency` class ([packages/core/src/frecency.ts](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/frecency.ts)), and integrated directly into the ranking pipeline within `SearchEngine` ([packages/core/src/engine.ts:125-129](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L125-L129)). When a user activates an item, a frecency record is updated with the current timestamp and query context ([packages/core/src/protocol.ts:115](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/protocol.ts#L115)).

```mermaid
graph TD
    UserAction["UserAction"] --> ClientMessage_activate["ClientMessage:activate"]
    ClientMessage_activate["ClientMessage:activate"] --> attachSearchService["attachSearchService"]
    attachSearchService["attachSearchService"] --> Frecency_record["Frecency.record"]
    Frecency_record["Frecency.record"] --> PersistenceStore["PersistenceStore"]
    SearchQuery["SearchQuery"] --> SearchEngine_search["SearchEngine.search"]
    SearchEngine_search["SearchEngine.search"] --> rank["rank"]
    Frecency["Frecency"] --> rank["rank"]
    rank["rank"] --> SortedResultList["SortedResultList"]
```
*Diagram 1: Frecency scoring and recording lifecycle bridging user actions to ranking logic.*

**Sources:** [packages/core/src/engine.ts:125-129](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L125-L129), [packages/core/src/protocol.ts:108-119](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/protocol.ts#L108-L119), [apps/desktop/src/worker/search.ts:85](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/worker/search.ts#L85)

---

## 2. Provider

A **Provider** is a modular data source plugin that implements the `Provider` interface ([packages/shared](https://github.com/reeper316099/Beacon/blob/main/packages/shared)). Providers are responsible for indexing, querying, and executing actions against specific domains (e.g., applications, files, clipboard history, snippets, system commands).

Each provider defines an `id`, `name`, operational `mode` (`global` or `trigger`), optional `triggers`, and a `query` method that returns either a synchronous array of `ResultItem[]` or an asynchronous iterator `AsyncIterable<ResultItem>` ([packages/core/src/engine.ts:138-163](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L138-L163)). Providers are registered into the central `SearchEngine` instance ([packages/core/src/engine.ts:35-37](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L35-L37)).

**Sources:** [packages/core/src/engine.ts:26-37](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L26-L37), [packages/core/src/engine.ts:138-163](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L138-L163)

---

## 3. Trigger

A **Trigger** is a literal keyword or prefix (e.g., `cb` for clipboard, `snip` for snippets, `ssh` for SSH hosts) that explicitly scopes a search query to a specific provider or subset of providers, bypassing global search mode ([packages/core/src/engine.ts:83-90](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L83-L90)).

When a query string starts with a registered trigger (parsed via `parseQuery`), `SearchEngine.select()` filters the active provider list to match only those providers declaring that specific trigger ([packages/core/src/engine.ts:85-88](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L85-L88)).

**Sources:** [packages/core/src/engine.ts:70-90](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L70-L90), [packages/core/src/parser.ts](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/parser.ts)

---

## 4. Batch

A **Batch** represents an incremental chunk of search results emitted asynchronously by a provider during query execution ([packages/core/src/engine.ts:18-24](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L18-L24)). 

Because providers execute concurrently with disparate performance characteristics (e.g., fast memory lookup vs. slow disk crawl), the `SearchEngine` streams results using `Batch` messages via `attachSearchService` ([packages/core/src/protocol.ts:33-34](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/protocol.ts#L33-L34)). This prevents fast providers from blocking behind slower ones, reducing perceived latency in the UI.

```mermaid
graph TD
    UserQuery["UserQuery"] --> SearchEngine_search["SearchEngine.search"]
    SearchEngine_search["SearchEngine.search"] --> ProviderA_query["ProviderA.query"]
    SearchEngine_search["SearchEngine.search"] --> ProviderB_query["ProviderB.query"]
    ProviderA_query["ProviderA.query"] -->|"Emit Batch A"| attachSearchService["attachSearchService"]
    ProviderB_query["ProviderB.query"] -->|"Emit Batch B"| attachSearchService["attachSearchService"]
    attachSearchService["attachSearchService"] -->|"ServerMessage:batch"| RendererUI["RendererUI"]
```
*Diagram 2: Concurrent provider batch streaming data flow.*

**Sources:** [packages/core/src/engine.ts:18-24](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L18-L24), [packages/core/src/engine.ts:96-135](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L96-L135), [packages/core/src/protocol.ts:31-34](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/protocol.ts#L31-L34)

---

## 5. StableList

**StableList** refers to the UI rendering stability guarantee and reconciliation pattern in the renderer ([apps/desktop/src/renderer](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/renderer)). It prevents jarring layout shifts and scroll jumps when asynchronous search batches arrive out of order or when index invalidation events trigger a background re-query ([packages/core/src/protocol.ts:127-131](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/protocol.ts#L127-L131)).

When data changes under an active query, `SearchEngine.invalidate()` fires an event that forces attached clients to re-run their latest query under the exact same run identifier ([packages/core/src/protocol.ts:127-131](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/protocol.ts#L127-L131)), ensuring smooth DOM reconciliation in the Zustand-managed renderer state.

**Sources:** [packages/core/src/engine.ts:50-60](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L50-L60), [packages/core/src/protocol.ts:127-131](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/protocol.ts#L127-L131), [apps/desktop/src/worker/search.ts:85](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/worker/search.ts#L85)

---

## 6. Hub Integration

A **Hub Integration** is a read-only adapter module that queries external local applications—specifically **Lorekeeper**, **Cipherkeep**, **Worldloom**, and **Classpad**—without mutating their underlying stores ([apps/desktop/src/worker/search.ts:28-34](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/worker/search.ts#L28-L34)).

Hub integrations are configured via `HubSetupProvider` and `HubSourceProvider` ([apps/desktop/src/worker/search.ts:28-29](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/worker/search.ts#L28-L29)), enforcing safety boundaries (e.g., spoiler hiding in Worldloom, omitting grades in Classpad while surfacing deadlines).

**Sources:** [apps/desktop/src/worker/search.ts:28-34](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/worker/search.ts#L28-L34), [docs/RELEASE_NOTES.md:9](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L9)

---

## 7. Trust-on-First-Use (TOFU)

**Trust-on-First-Use (TOFU)** is the security model applied to Script Commands ([apps/desktop/src/worker/search.ts:16](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/worker/search.ts#L16), [docs/RELEASE_NOTES.md:10](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L10)). 

When a user executes an external script command for the first time or after its content/version changes, Beacon calculates a cryptographic hash (`trustHash`) of the script file. Execution is blocked until the user explicitly confirms and trusts that specific version. Trust records are stored locally to validate subsequent runs without prompting.

**Sources:** [apps/desktop/src/worker/search.ts:15-17](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/worker/search.ts#L15-L17), [packages/core/src/protocol.ts:10-17](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/protocol.ts#L10-L17), [docs/RELEASE_NOTES.md:10](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L10)

---

## 8. Guard

**Guard** refers to the automated security, privacy, and integrity scanner (`guard.mjs`) executed during development and CI pipelines (`docs/CONTRIBUTING-DEV.md:9, 25`).

The guard scanner enforces Beacon's strict zero-telemetry and zero-leakage policies by automatically failing builds if forbidden patterns are detected, including hardcoded home paths, API keys, tracked private fixtures, or telemetry hooks.

**Sources:** [docs/CONTRIBUTING-DEV.md:9](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L9), [docs/CONTRIBUTING-DEV.md:25](https://github.com/reeper316099/Beacon/blob/main/docs/CONTRIBUTING-DEV.md#L25), [docs/RELEASE_NOTES.md:3](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L3)

---

## 9. Effects IPC

**Effects IPC** is the cross-process communication pattern used to safely execute side-effects (such as writing to the system clipboard, opening URLs, showing native notifications, or revealing file paths) from the isolated search worker ([apps/desktop/src/worker/search.ts:113-129](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/worker/search.ts#L113-L129)).

Because the search worker (`utilityProcess`) runs sandboxed and cannot access desktop GUI APIs directly, side-effect requests are marshaled via `parentPort.postMessage()` ([apps/desktop/src/worker/search.ts:115](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/worker/search.ts#L115)) to the Electron main process, which executes the requested effect and returns results when a reply is required.

```mermaid
graph TD
    SearchWorker["SearchWorker"] -->|"effect('copy', text)"| parentPort_postMessage["parentPort.postMessage"]
    parentPort_postMessage["parentPort.postMessage"] --> MainProcess["MainProcess"]
    MainProcess["MainProcess"] -->|"clipboard.writeText"| SystemOS["SystemOS"]
    MainProcess["MainProcess"] -->|"resolver / reply"| SearchWorker["SearchWorker"]
```
*Diagram 3: Effects IPC communication flow between search worker and main process.*

**Sources:** [apps/desktop/src/worker/search.ts:102-129](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/worker/search.ts#L102-L129), [apps/desktop/src/worker/search.ts:1-2](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/worker/search.ts#L1-L2)
