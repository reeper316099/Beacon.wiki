# Providers and Integrations

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/PROVIDERS.md](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md)

</details>



The provider plugin layer in Beacon forms the backbone of its search and automation capabilities. Powered by the unified `core.Provider` interface defined in [internal/core/types.go](https://github.com/reeper316099/Beacon/blob/main/internal/core/types.go), every searchable entity in Beacon—from local files and running processes to calculators, personal notes, and sibling-app hubs—implements a common contract. This allows the search core to query, rank, and execute actions uniformly across disparate data sources.

Title: Provider Execution Architecture
```mermaid
graph TD
  subgraph NaturalLanguageSpace["Natural Language Space"]
    Query["User Query Input"]
  end

  subgraph CodeEntitySpace["Code Entity Space"]
    SearchEngine["SearchEngine internal/core/engine.go"]
    Provider["core.Provider internal/core/types.go"]
    ProvidersDir["internal/providers/*"]
    AppsDir["internal/apps/*"]
  end

  Query --> SearchEngine
  SearchEngine --> Provider
  Provider --> ProvidersDir
  Provider --> AppsDir

  classDef default fill:none,stroke:#000,stroke-width:1px;
```
Sources: [docs/PROVIDERS.md:3-17](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L3-L17), [docs/PROVIDERS.md:28-42](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L28-L42)

---

## 3.1 Files, SSH and Bookmarks Sources

The file indexing and parsing subsystem provides rapid local file discovery, SSH host configuration resolution, and browser bookmark indexing. Leveraging native OS indexing tools alongside a built-in fallback crawler implemented in [docs/PROVIDERS.md:31](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L31), providers return matched paths with rich file actions such as opening, revealing in the file manager, or copying paths. 

For comprehensive details on crawling strategies, index limits, SSH config parsing rules, and browser bookmark extraction, see [Files, SSH and Bookmarks Sources](3.1-Files-SSH-and-Bookmarks-Sources).

Sources: [docs/PROVIDERS.md:28-37](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L28-L37)

---

## 3.2 Personal Data Providers

Personal data providers manage sensitive local state including clipboard history, text snippets, notes, todos, quicklinks, and timers. Clipboard history captures text and image items with strict retention policies and deduplication while ensuring sensitive entries are excluded from default global search results. 

For full details on retention rules, placeholder expansion (`{clipboard}`, `{date}`, `{cursor}`), and privacy configurations, see [Personal Data Providers](3.2-Personal-Data-Providers).

Sources: [docs/PROVIDERS.md:30-34](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L30-L34)

---

## 3.3 Utility Providers

Utility providers evaluate expressions and execute offline computations entirely within the process sandbox. This category includes calculation engines, color format translations, developer utilities like UUID/JWT generation, system controls, and countdown timers.

Title: Utility Provider Execution Flow
```mermaid
graph TD
  subgraph NaturalLanguageSpace["Query Execution"]
    ParsedQuery["ParsedQuery internal/core/types.go"]
  end

  subgraph CodeEntitySpace["Utility Provider Implementations"]
    Calc["calc.go"]
    Color["color.go"]
    Dev["devutils.go"]
    Simple["simple.go"]
  end

  ParsedQuery --> Calc
  ParsedQuery --> Color
  ParsedQuery --> Dev
  ParsedQuery --> Simple

  classDef default fill:none,stroke:#000,stroke-width:1px;
```
Sources: [docs/PROVIDERS.md:32-38](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L32-L38)

For deep dives into currency rates, calculation engines, and specific utility command syntax, see [Utility Providers](3.3-Utility-Providers).

Sources: [docs/PROVIDERS.md:32-38](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L32-L38)

---

## 3.4 Hub Integrations

Hub integration providers supply read-only adapters connecting Beacon to sibling personal knowledge and productivity tools, including Lorekeeper, Cipherkeep, Worldloom, and Classpad. Managed via dedicated adapters, these integrations parse external configurations and expose structured records as searchable items without modifying source repositories.

For configuration schemas and integration guidelines, see [Hub Integrations](3.4-Hub-Integrations).

Sources: [docs/PROVIDERS.md:36-39](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L36-L39)

---

## 3.5 Application Discovery (internal/apps)

Application discovery indexes installed desktop applications across macOS (`.app` bundles), Windows (Start Menu shortcuts and UWP bundles), and Linux (`.desktop` field codes, Flatpak, Snap packages). The package watches application directories for changes and exposes cross-platform launching capabilities through standardized execution runners.

For platform-specific indexing paths, app watching mechanisms, and execution details, see [Application Discovery (internal/apps)](3.5-Application-Discovery-internal-apps).

Sources: [docs/PROVIDERS.md:28](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L28)

---
