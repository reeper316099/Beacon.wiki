# Search Core (@beacon/core)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/Beacon/blob/main/README.md)
- [e2e/helpers.ts](https://github.com/reeper316099/Beacon/blob/main/e2e/helpers.ts)
- [packages/core/src/engine.ts](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts)
- [packages/core/test/core.test.ts](https://github.com/reeper316099/Beacon/blob/main/packages/core/test/core.test.ts)

</details>



The `@beacon/core` package is the orchestration and query processing engine of Beacon. It coordinates how raw user input is parsed, which providers are selected, how providers execute concurrently with timeouts and abort signals, how results are ranked, and how the user interface maintains stability during streaming responses.

This page provides a high-level overview of the query lifecycle. For deep technical details, refer to the respective child pages:
- [SearchEngine and Provider Execution](2.1-SearchEngine-and-Provider-Execution)
- [Query Parsing, Ranking and Frecency](2.2-Query-Parsing-Ranking-and-Frecency)
- [IPC Protocol and StableList](2.3-IPC-Protocol-and-StableList)

---

## Query Lifecycle Architecture

When a user types into the launcher bar, the input transitions from natural language space through tokenization, provider matching, concurrent collection, multi-factor ranking, and finally stable UI rendering via `StableList`.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        UserInput["RawUserInput"]
    end
    subgraph "CodeEntitySpace"
        UserInput --> Parse["parseQuery(raw, triggers)<br/>[packages/core/src/engine.ts:101]"]
        Parse --> Parsed["ParsedQuery"]
        Parsed --> Select["SearchEngine.select(q)<br/>[packages/core/src/engine.ts:83]"]
        Select --> Chosen["Active Providers"]
        Chosen --> Collect["collect(p, q, ctx, signal)<br/>[packages/core/src/engine.ts:138]"]
        Collect --> Rank["rank(items, options)<br/>[packages/core/src/engine.ts:125]"]
        Rank --> Batch["Batch Emission<br/>[packages/core/src/engine.ts:130]"]
        Batch --> StableList["StableList.merge()<br/>[packages/core/test/core.test.ts:119]"]
    end
```

Sources: [packages/core/src/engine.ts:101-135](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L101-L135), [packages/core/test/core.test.ts:116-140](https://github.com/reeper316099/Beacon/blob/main/packages/core/test/core.test.ts#L116-L140)

---

## 2.1. SearchEngine and Provider Execution

The `SearchEngine` class manages provider registration, lifecycle triggers, execution modes (`global` vs `prefix-only`), per-provider timeouts, and cancellation propagation [packages/core/src/engine.ts:26-136](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L26-L136). Providers can return either standard promises or asynchronous iterators, both of which are wrapped with `AbortSignal` listeners to reclaim resources immediately upon keystroke cancellation or timeout [packages/core/src/engine.ts:138-163](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L138-L163).

For detailed information on registration, dynamic invalidation, batching behavior, and error isolation, see [SearchEngine and Provider Execution](2.1-SearchEngine-and-Provider-Execution).

Sources: [packages/core/src/engine.ts:26-163](https://github.com/reeper316099/Beacon/blob/main/packages/core/src/engine.ts#L26-L163)

---

## 2.2. Query Parsing, Ranking and Frecency

Query processing relies on robust tokenization (`parseQuery`, `tokenize`) that extracts explicit filters (such as `ext:` or `in:`), command identifiers, and trailing arguments while remaining resilient against malformed input [packages/core/test/core.test.ts:25-61](https://github.com/reeper316099/Beacon/blob/main/packages/core/test/core.test.ts#L25-L61). Results are ordered via a multi-factor ranking algorithm that weights provider scores alongside Frecency half-life scoring, ensuring frequently and recently selected items surface rapidly [packages/core/test/core.test.ts:63-114](https://github.com/reeper316099/Beacon/blob/main/packages/core/test/core.test.ts#L63-L114).

For detailed algorithms on tokenization rules, filter extraction, half-life calculations, and persistence serialization, see [Query Parsing, Ranking and Frecency](2.2-Query-Parsing-Ranking-and-Frecency).

Sources: [packages/core/test/core.test.ts:25-114](https://github.com/reeper316099/Beacon/blob/main/packages/core/test/core.test.ts#L25-L114)

---

## 2.3. IPC Protocol and StableList

To maintain a fluid keyboard-first experience, the UI layer communicates with search services over an IPC protocol (`attachSearchService`, `ClientMessage`, `ServerMessage`) that cancels outdated search tasks on every keystroke [packages/core/test/core.test.ts:9-13](https://github.com/reeper316099/Beacon/blob/main/packages/core/test/core.test.ts#L9-L13). The `StableList` data structure prevents visual jitter during streaming or late-arriving provider batches by locking item positions at or above the currently selected row [packages/core/test/core.test.ts:116-140](https://github.com/reeper316099/Beacon/blob/main/packages/core/test/core.test.ts#L116-L140).

```mermaid
graph TD
    subgraph "IPCProtocolAndUI"
        ClientMsg["ClientMessage (Query/Cancel)<br/>[packages/core/test/core.test.ts:12]"] --> Worker["Search Service / Worker"]
        Worker --> ServerMsg["ServerMessage (Batch/Error)<br/>[packages/core/test/core.test.ts:12]"]
        ServerMsg --> Merge["StableList.merge()<br/>[packages/core/test/core.test.ts:119]"]
        Merge --> Render["Stable UI Rendering"]
    end
```

For detailed specifications on the IPC message maps, pin/forget state management, and `NameIndexProvider`, see [IPC Protocol and StableList](2.3-IPC-Protocol-and-StableList).

Sources: [packages/core/test/core.test.ts:9-13](https://github.com/reeper316099/Beacon/blob/main/packages/core/test/core.test.ts#L9-L13), [packages/core/test/core.test.ts:116-140](https://github.com/reeper316099/Beacon/blob/main/packages/core/test/core.test.ts#L116-L140)

---
