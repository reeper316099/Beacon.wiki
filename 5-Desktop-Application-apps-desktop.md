# Desktop Application (apps/desktop)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/desktop/package.json](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/package.json)
- [apps/desktop/src/main/index.ts](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/main/index.ts)

</details>



The `@beacon/desktop` package serves as the Electron container for the local-first, keyboard-first command bar [apps/desktop/package.json:2-39](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/package.json#L2-L39). It orchestrates a multi-process architecture consisting of the Electron main process [apps/desktop/src/main/index.ts:18-20](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/main/index.ts#L18-L20), a dedicated background search worker via `utilityProcess`, a secure preload context bridge, and a high-performance React renderer UI. 

This page provides a high-level overview of the desktop application architecture. For comprehensive implementation details, consult the respective child pages linked throughout.

```mermaid
graph TD
    subgraph main["Main Process"]
        MainIndex["apps/desktop/src/main/index.ts"]
        Api["startApi()"]
        Clipboard["watchClipboard()"]
        Hotkeys["ItemHotkeys"]
    end

    subgraph worker["Search Worker Process"]
        UtilityProc["utilityProcess worker"]
        Providers["Providers & Indexes"]
    end

    subgraph renderer["Renderer UI"]
        RendererApp["Launcher App.tsx"]
        ZustandStore["Zustand State Store"]
    end

    subgraph bridge["Preload & API"]
        Preload["contextBridge / BeaconApi"]
    end

    MainIndex -->|"Spawns"| UtilityProc
    MainIndex -->|"Creates Window"| RendererApp
    RendererApp -->|"IPC via"| Preload
    Preload -->|"Messages"| MainIndex
    UtilityProc -->|"Effects IPC"| MainIndex

    classDef default stroke:#000,fill:none;
```
*Sources: [apps/desktop/package.json:1-41](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/package.json#L1-L41), [apps/desktop/src/main/index.ts:18-72](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/main/index.ts#L18-L72)*

---

## 5.1 Main Process

The Electron main process manages the native OS lifecycle, window creation and positioning, global hotkeys, tray integrations, clipboard watching, and local HTTP APIs [apps/desktop/src/main/index.ts:5-28](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/main/index.ts#L5-L28). It acts as the privileged boundary handling system-level effects such as opening file paths, writing to the clipboard, and spawning external applications [apps/desktop/src/main/index.ts:88-180](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/main/index.ts#L88-L180).

For deep technical details, window lifecycle specifics, settings persistence schemas, and CLI binding, see [Main Process](5.1-Main-Process).

*Sources: [apps/desktop/src/main/index.ts:1-187](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/main/index.ts#L1-L187)*

---

## 5.2 Search Worker Process

To ensure the user interface remains completely fluid and responsive, CPU-intensive tasks such as application crawling, file indexing, provider query execution, and frecency ranking are isolated inside an Electron `utilityProcess` background worker [apps/desktop/src/main/index.ts:18-70](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/main/index.ts#L18-L70). The worker communicates with the main process and renderer via structured IPC channels and MessagePorts.

For details on index stores, concurrent provider execution, and effects IPC, see [Search Worker Process](5.2-Search-Worker-Process).

*Sources: [apps/desktop/src/main/index.ts:18-70](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/src/main/index.ts#L18-L70)*

---

## 5.3 Preload Bridge and `BeaconApi`

The application enforces strict Electron security boundaries by disabling Node.js integration in renderer windows and exposing a tightly controlled API via `contextBridge`. The preload layer maps IPC channels to strongly typed TypeScript interfaces in `global.d.ts`, managing asynchronous request-response lifecycles and MessagePort handoffs between the renderer and the search worker.

For details on context bridge exposure, channel maps, and typings, see [Preload Bridge and BeaconApi](5.3-Preload-Bridge-and-BeaconApi).

*Sources: [apps/desktop/package.json:1-30](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/package.json#L1-L30)*

---

## 5.4 Renderer UI

The renderer is a React-based single-page application built with Vite and styled via Tailwind CSS, managing state through Zustand stores. It renders the command launcher, list views (`StableList`), settings panels, onboarding flows, and extension script output panels with full ANSI terminal rendering capabilities.

```mermaid
graph TD
    RendererEntry["index.html"] --> AppRoot["App.tsx"]
    AppRoot --> StateManager["Zustand Store"]
    AppRoot --> LauncherUI["Launcher & StableList"]
    AppRoot --> SettingsUI["Settings & SettingsExtras"]
    AppRoot --> Panels["ScriptPanel & Onboarding"]

    classDef default stroke:#000,fill:none;
```
*Sources: [apps/desktop/package.json:12-30](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/package.json#L12-L30)*

For complete UI component hierarchies, theme engines, and state management patterns, see [Renderer UI](5.4-Renderer-UI).

*Sources: [apps/desktop/package.json:12-30](https://github.com/reeper316099/Beacon/blob/main/apps/desktop/package.json#L12-L30)*

---
