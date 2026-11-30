# Search Core (internal/core)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md)

</details>



The [internal/core](https://github.com/reeper316099/Beacon/blob/main/internal/core) package is the orchestration and query processing engine of Beacon. It coordinates how raw user input is parsed, which providers are selected, how providers execute concurrently with timeouts and context cancellation, how results are ranked, and how the user interface maintains stability during streaming responses.

This page provides a high-level overview of the query lifecycle. For deep technical details, refer to the respective child pages:
- [SearchEngine and Provider Execution](2.1-SearchEngine-and-Provider-Execution)
- [Query Parsing, Matching, Ranking and Frecency](2.2-Query-Parsing-Matching-Ranking-and-Frecency)
- [Protocol, StableList and Effects Contract](2.3-Protocol-StableList-and-Effects-Contract)

---

## Query Lifecycle Architecture

When a user types into the launcher bar, the input transitions from natural language space through tokenization, provider matching, concurrent collection, multi-factor ranking, and finally stable UI rendering via `StableList`.

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        UserInput["RawUserInput"]
    end
    subgraph "CodeEntitySpace"
        UserInput --> Parse["ParseQuery(raw)<br/>[internal/core/parser.go]"]
        Parse --> Parsed["ParsedQuery"]
        Parsed --> Select["SearchEngine.Select(q)<br/>[internal/core/engine.go]"]
        Select --> Chosen["Active Providers"]
        Chosen --> Collect["ExecuteProvider(p, q, ctx)<br/>[internal/core/engine.go]"]
        Collect --> Rank["Rank(items, options)<br/>[internal/core/ranking.go]"]
        Rank --> Batch["Stream Emission<br/>[internal/core/protocol.go]"]
        Batch --> StableList["StableList.Merge()<br/>[internal/core/stablelist.go]"]
    end
```

Sources: [internal/core/engine.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/engine.go), [internal/core/parser.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/parser.go), [internal/core/ranking.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/ranking.go), [internal/core/stablelist.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/stablelist.go)

---

## 2.1. SearchEngine and Provider Execution

The `SearchEngine` manages provider registration, lifecycle triggers, execution modes (`global` vs `prefix-only`), per-provider timeouts, and cancellation propagation [internal/core/engine.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/engine.go). Providers execute concurrently in dedicated goroutines with context cancellation to reclaim resources immediately upon keystroke updates or timeout.

For detailed information on registration, dynamic invalidation, batching behavior, and error isolation, see [SearchEngine and Provider Execution](2.1-SearchEngine-and-Provider-Execution).

Sources: [internal/core/engine.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/engine.go)

---

## 2.2. Query Parsing, Ranking and Frecency

Query processing relies on robust tokenization (`parser.go`) that extracts explicit filters, command identifiers, and trailing arguments [internal/core/parser.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/parser.go). Results are ordered via fuzzy matching ([internal/matcher](https://github.com/reeper316099/Beacon/blob/main/internal/matcher)) combined with a multi-factor ranking algorithm (`ranking.go`) and Frecency scoring (`frecency.go`) for half-life decay and persistence.

For detailed algorithms on tokenization rules, fuzzy scoring bonuses, half-life calculations, and persistence serialization, see [Query Parsing, Matching, Ranking and Frecency](2.2-Query-Parsing-Matching-Ranking-and-Frecency).

Sources: [internal/core/parser.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/parser.go), [internal/matcher](https://github.com/reeper316099/Beacon/blob/main/internal/matcher), [internal/core/ranking.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/ranking.go), [internal/core/frecency.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/frecency.go)

---

## 2.3. Protocol, StableList and Effects Contract

To maintain a fluid keyboard-first experience, the backend communicates with the UI layer over a protocol (`protocol.go`, `types.go`) that cancels outdated search tasks on every keystroke. The `StableList` data structure (`stablelist.go`) prevents visual jitter during streaming by locking item positions at or above the currently selected row. Additionally, providers interact with system capabilities exclusively through the validated `core.Effects` interface.

```mermaid
graph TD
    subgraph "ProtocolAndUI"
        ClientMsg["ClientMessage(Query/Cancel)<br/>[internal/core/protocol.go]"] --> Worker["SearchEngine / Worker"]
        Worker --> ServerMsg["ServerMessage(Batch/Error)<br/>[internal/core/protocol.go]"]
        ServerMsg --> Merge["StableList.Merge()<br/>[internal/core/stablelist.go]"]
        Merge --> Render["Stable UI Rendering"]
    end
```

For detailed specifications on the protocol message shapes, result merging rules, `NameIndexProvider`, and the `core.Effects` contract, see [Protocol, StableList and Effects Contract](2.3-Protocol-StableList-and-Effects-Contract).

Sources: [internal/core/protocol.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/protocol.go), [internal/core/stablelist.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/stablelist.go), [internal/core/types.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/types.go)

---
