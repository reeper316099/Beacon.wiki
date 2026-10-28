# Providers (@beacon/providers)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/PROVIDERS.md](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md)
- [packages/providers/src/base.ts](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/base.ts)
- [packages/providers/src/index.ts](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts)

</details>



The `@beacon/providers` package houses the provider plugin layer for Beacon, implementing the unified `Provider` interface [docs/PROVIDERS.md:6-16](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L6-L16) for both built-in utilities and external integrations. Every searchable entity in Beacon—from local files and running processes to calculators, personal notes, and sibling-app hubs—implements this common contract, allowing the search core to query, rank, and execute actions uniformly.

```mermaid
graph TD
  subgraph NaturalLanguageSpace["Natural Language Space"]
    Query["User Query Input"]
  end

  subgraph CodeEntitySpace["Code Entity Space"]
    SearchEngine["SearchEngine (@beacon/core)"]
    BaseProvider["LiveProvider (@beacon/providers/base.ts)"]
    Calc["CalculatorProvider"]
    Sys["SystemProvider"]
    Timers["TimerProvider"]
    Files["FilesProvider"]
  end

  Query --> SearchEngine
  SearchEngine --> BaseProvider
  BaseProvider --> Calc
  BaseProvider --> Sys
  BaseProvider --> Timers
  BaseProvider --> Files

  classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Sources: [docs/PROVIDERS.md:3-16](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L3-L16), [packages/providers/src/index.ts:35-202](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts#L35-L202), [packages/providers/src/base.ts:71-110](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/base.ts#L71-L110)*

---

## 3.1 Files, SSH and Bookmarks Sources

The file indexing and parsing subsystem provides rapid local file discovery, SSH host configuration resolution, and browser bookmark indexing. Leveraging native OS indexing tools (`mdfind`, `locate`, `Everything`) alongside a built-in fallback crawler, `FilesProvider` returns matched paths with rich file actions such as opening, revealing in the file manager, or copying paths.

For comprehensive details on crawling strategies, index limits, SSH config parsing rules, and browser bookmark extraction, see [Files, SSH and Bookmarks Sources](3.1-Files-SSH-and-Bookmarks-Sources).

Sources: [docs/PROVIDERS.md:28-34](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L28-L34), [packages/providers/src/index.ts:15-17](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts#L15-L17), [packages/providers/src/base.ts:124-128](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/base.ts#L124-L128)

---

## 3.2 Personal Data Providers

Personal data providers manage sensitive local state including clipboard history, text snippets, notes, todos, quicklinks, and timers. Clipboard history captures text and image items with strict retention policies and deduplication while ensuring sensitive entries are excluded from default global search results. 

For full details on retention rules, placeholder expansion (`{clipboard}`, `{date}`, `{cursor}`), and privacy configurations, see [Personal Data Providers](3.2-Personal-Data-Providers).

Sources: [docs/PROVIDERS.md:30-31](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L30-L31), [packages/providers/src/index.ts:22-25](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts#L22-L25)

---

## 3.3 Utility Providers

Utility providers evaluate expressions and execute offline computations entirely within the process sandbox. This category includes `CalculatorProvider` for currency conversion and math expressions [packages/providers/src/index.ts:35-57](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts#L35-L57), `ColorProvider` for color format translations [packages/providers/src/index.ts:59-84](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts#L59-L84), `DevProvider` for developer utilities like UUID/JWT generation [packages/providers/src/index.ts:86-127](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts#L86-L127), `SystemProvider` for cross-platform system controls [packages/providers/src/index.ts:129-155](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts#L129-L155), and `TimerProvider` for countdown timers [packages/providers/src/index.ts:157-202](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts#L157-L202).

```mermaid
graph TD
  subgraph NaturalLanguageSpace["Query Processing"]
    Input["ParsedQuery Input"]
  end

  subgraph CodeEntitySpace["Utility Provider Implementation"]
    Calc["CalculatorProvider"]
    Color["ColorProvider"]
    Dev["DevProvider"]
    Sys["SystemProvider"]
    Timer["TimerProvider"]
  end

  Input --> Calc
  Input --> Color
  Input --> Dev
  Input --> Sys
  Input --> Timer

  classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Sources: [docs/PROVIDERS.md:35](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L35), [packages/providers/src/index.ts:35-202](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts#L35-L202)*

For deep dives into currency rates, calculation engines, and specific utility command syntax, see [Utility Providers](3.3-Utility-Providers).

Sources: [docs/PROVIDERS.md:35](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L35), [packages/providers/src/index.ts:35-202](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts#L35-L202)

---

## 3.4 Hub Integrations

Hub integration providers supply read-only adapters connecting Beacon to sibling personal knowledge and productivity tools, including Lorekeeper, Cipherkeep, Worldloom, and Classpad. Managed via `HubSourceProvider`, these adapters parse external configurations and expose structured records as searchable items without modifying source repositories.

For configuration schemas and integration guidelines, see [Hub Integrations](3.4-Hub-Integrations).

Sources: [docs/PROVIDERS.md:36](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L36), [packages/providers/src/index.ts:18](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts#L18)

---

## 3.5 Application Discovery (@beacon/apps)

Application discovery indexes installed desktop applications across macOS, Windows (Start Menu and UWP bundles), and Linux (`.desktop` field codes, Flatpak, Snap packages). The package watches application directories for changes and exposes cross-platform launching capabilities through standardized execution runners.

For platform-specific indexing paths, app watching mechanisms, and execution details, see [Application Discovery (@beacon/apps)](3.5-Application-Discovery-beacon-apps).

Sources: [docs/PROVIDERS.md:27](https://github.com/reeper316099/Beacon/blob/main/docs/PROVIDERS.md#L27), [packages/providers/src/index.ts:13-14](https://github.com/reeper316099/Beacon/blob/main/packages/providers/src/index.ts#L13-L14)

---
