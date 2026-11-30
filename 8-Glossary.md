# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md)
- [docs/PROVIDERS.md](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md)
- [docs/RELEASE_NOTES.md](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md)

</details>



This page provides formal technical definitions, implementation details, data flow mechanisms, and codebase pointers for Beacon-specific domain terms and architectural concepts within the Go and Wails v3 codebase.

---

## 1. Frecency

**Frecency** is a composite ranking metric that combines **frequency** (how often an item is selected) with **recency** (how recently it was selected), utilizing an exponential decay function over time. It ensures that frequently and recently used command bar items float to the top of search results without requiring explicit user pinning.

In the Go implementation, frecency state is tracked, persisted, and queried via backend components in [internal/core/frecency.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/frecency.go), and integrated directly into the ranking pipeline within `SearchEngine` ([internal/core/engine.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/engine.go)). When a user activates an item, a frecency record is updated with the current timestamp and query context.

```mermaid
graph TD
  UserAction["User Action"] --> ClientMsg["frontend/bridge.ts Invoke"]
  ClientMsg --> Bridge["internal/desktop/bridge.go"]
  Bridge --> FrecencyRecord["internal/core/frecency.go Record"]
  FrecencyRecord --> JsonStore["internal/jsonstore Storage"]
  SearchQuery["User Query"] --> Engine["internal/core/engine.go SearchEngine"]
  Engine --> Rank["internal/core/ranking.go Rank"]
  FrecencyRecord --> Rank
  Rank --> SortedList["Stable Sorted Result List"]
```
*Diagram 1: Frecency scoring and recording lifecycle bridging frontend UI actions to backend ranking logic.*

**Sources:** [docs/ARCHITECTURE.md:43](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L43), [docs/PROVIDERS.md:24](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L24)

---

## 2. Provider

A **Provider** is a modular data source plugin that implements the `Provider` interface ([internal/core/types.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/types.go)). Providers are responsible for indexing, querying, and executing actions against specific domains (e.g., applications, files, clipboard history, snippets, system commands).

Each provider defines an `ID`, `Name`, operational `Mode` (`global` or `prefix-only`), optional `Triggers`, and a `Query` method that returns result items concurrently ([internal/core/types.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/types.go)). Providers are registered into the central `SearchEngine` instance ([internal/core/engine.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/engine.go)).

**Sources:** [docs/ARCHITECTURE.md:43](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L43), [docs/PROVIDERS.md:3-20](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L3-L20)

---

## 3. Trigger

A **Trigger** is a literal keyword or prefix (e.g., `cb ` for clipboard, `snip ` for snippets, `ssh ` for SSH hosts) that explicitly scopes a search query to a specific provider or subset of providers, bypassing global search mode ([internal/core/parser.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/parser.go)).

When a query string starts with a registered trigger (parsed via `ParseQuery`), the search engine filters the active provider list to match only those providers declaring that specific trigger.

**Sources:** [docs/ARCHITECTURE.md:43](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L43), [docs/PROVIDERS.md:6-8](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L6-L8)

---

## 4. StableList

**StableList** refers to the result merging rules and UI stability guarantee ([internal/core/stablelist.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/stablelist.go) / protocol definitions). It prevents jarring layout shifts and scroll jumps when asynchronous search batches arrive out of order or when index invalidation events trigger background re-queries.

When data changes under an active query, results are merged such that rows at or above the current selection index are never reordered; late results append or upgrade matching rows in place.

**Sources:** [docs/ARCHITECTURE.md:43](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L43), [docs/RELEASE_NOTES.md:23](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L23)

---

## 5. Effects Contract

The **Effects Contract** (`core.Effects` / [internal/desktop/effects.go](https://github.com/reeper316099/Beacon/blob/main/internal/desktop/effects.go)) is a validated side-effect interface used by providers and the backend to interact with the OS environment. 

Providers never touch the clipboard, browser, or notifications directly; instead, they invoke `core.Effects` methods (`Copy`, `OpenURL`, `OpenPath`, `Reveal`, `Notify`, `CopyImage`) which perform a fixed set of validations (e.g., http(s)-only URLs, allow-listed deep-link schemes, absolute paths). Programs are always executed via argument arrays (`exec(file, argv)`), prohibiting shell-string execution.

```mermaid
graph TD
  Provider["internal/providers/*"] -- "Calls core.Effects" --> Effects["internal/desktop/effects.go"]
  Effects -- "Validated Input" --> OS["Operating System API"]
  OS -- "Clipboard / URL / Process" --> Environment["System Shell / Host"]
```
*Diagram 2: Effects contract routing provider requests through validated OS bindings.*

**Sources:** [docs/ARCHITECTURE.md:79-84](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L79-L84), [docs/RELEASE_NOTES.md:27](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L27)

---

## 6. Hub Integration

A **Hub Integration** is a read-only adapter module ([internal/providers/hub.go](https://github.com/reeper316099/Beacon/blob/main/internal/providers/hub.go), [internal/providers/hub_adapters.go](https://github.com/reeper316099/Beacon/blob/main/internal/providers/hub_adapters.go)) that queries external local applications—specifically **Lorekeeper**, **Cipherkeep**, **Worldloom**, and **Classpad**—without mutating their underlying data stores.

Hub integrations enforce safety boundaries (e.g., spoiler hiding in Worldloom, omitting grades in Classpad while surfacing deadlines, copying command syntax for Cipherkeep).

**Sources:** [docs/ARCHITECTURE.md:46](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L46), [docs/RELEASE_NOTES.md:29](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L29)

---

## 7. Trust-on-First-Use (TOFU)

**Trust-on-First-Use (TOFU)** is the security model applied to Script Commands ([internal/scripts](https://github.com/reeper316099/Beacon/blob/main/internal/scripts)). 

When a user executes an external script command for the first time or after its content/version changes, Beacon calculates a cryptographic hash of the script file. Execution is blocked until the user explicitly confirms and trusts that specific version. Trust records are stored locally to validate subsequent runs without repeated prompts.

**Sources:** [docs/ARCHITECTURE.md:47](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L47), [docs/RELEASE_NOTES.md:30](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L30)

---

## 8. Extension Host & Goja

The **Extension Host** ([internal/extensions](https://github.com/reeper316099/Beacon/blob/main/internal/extensions), `beacon __extension-host`) runs enabled third-party extensions in isolated subprocesses using **goja** (`github.com/dop251/goja`), a pure-Go JavaScript engine.

Each extension runs in its own subprocess with default-deny permissions, communicating with the main backend via a JSON-lines protocol over standard input/output, backed by a memory limit and crash watchdog.

**Sources:** [docs/ARCHITECTURE.md:49](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L49), [docs/ARCHITECTURE.md:75-78](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L75-L78), [docs/RELEASE_NOTES.md:22](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L22)

---

## 9. Wails Bridge

The **Wails Bridge** ([internal/desktop/bridge.go](https://github.com/reeper316099/Beacon/blob/main/internal/desktop/bridge.go)) is the communication layer connecting the embedded React frontend (`frontend/`) to the Go desktop shell ([internal/desktop](https://github.com/reeper316099/Beacon/blob/main/internal/desktop)) and backend services via Wails v3 `Bridge.Send`, `Bridge.Invoke`, and `beacon:*` event emitters.

**Sources:** [docs/ARCHITECTURE.md:26-28](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L26-L28), [docs/ARCHITECTURE.md:51](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L51), [docs/RELEASE_NOTES.md:7](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L7)

---

## 10. Concealed Clipboard

**Concealed Clipboard** refers to the sensitive item handling within the clipboard history provider ([internal/providers/clipboard.go](https://github.com/reeper316099/Beacon/blob/main/internal/providers/clipboard.go)). Items flagged as sensitive or originating from password managers are masked in the UI and excluded from default global search results to prevent secret leakage.

**Sources:** [docs/ARCHITECTURE.md:46](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L46), [docs/PROVIDERS.md:33](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L33)

---

## 11. Guard

**Guard** ([cmd/guard](https://github.com/reeper316099/Beacon/blob/main/cmd/guard) and legacy validation scripts) is an automated security, privacy, and integrity scanner executed during development and CI pipelines to enforce Beacon's strict zero-telemetry and zero-leakage policies, scanning for forbidden patterns, home paths, or uncommitted private fixtures.

**Sources:** [docs/ARCHITECTURE.md:57](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L57), [docs/RELEASE_NOTES.md:3](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L3)

---

## 12. Fixture Apps

**Fixture Apps** ([internal/apps](https://github.com/reeper316099/Beacon/blob/main/internal/apps), `BEACON_APPS_FIXTURE`) provide deterministic test hooks and mock application bundles used by the E2E test suite and unit tests to simulate cross-platform application discovery without depending on host OS application directories.

**Sources:** [docs/ARCHITECTURE.md:45](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L45), [docs/RELEASE_NOTES.md:48](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L48)

---

## 13. Deep Link

**Deep Link** refers to custom protocol URI schemes (`beacon://`) handled by the desktop shell ([internal/desktop/shell.go](https://github.com/reeper316099/Beacon/blob/main/internal/desktop/shell.go)) to route incoming invocation requests, window toggles, or external actions directly into the running instance.

**Sources:** [docs/ARCHITECTURE.md:10](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L10), [docs/RELEASE_NOTES.md:48](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L48)

---

## 14. Jsonstore

**Jsonstore** ([internal/jsonstore](https://github.com/reeper316099/Beacon/blob/main/internal/jsonstore)) is the local persistence utility providing atomic writes (via temporary file creation, fsync, and atomic rename), per-file locking, schema versioning, corruption quarantine, and automated backup handling for configuration and user data files under `<dataDir>`.

**Sources:** [docs/ARCHITECTURE.md:44](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L44), [docs/ARCHITECTURE.md:88-91](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L88-L91)
