# Desktop Application and UI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md)
- [frontend/src/App.tsx](https://github.com/reeper316099/Beacon/blob/main/frontend/src/App.tsx)
- [internal/desktop/platform_linux.go](https://github.com/reeper316099/Beacon/blob/main/internal/desktop/platform_linux.go)

</details>



This page provides an overview of the desktop application architecture in Beacon, spanning the native Wails v3 desktop shell ([internal/desktop](https://github.com/reeper316099/Beacon/blob/main/internal/desktop)), the core backend wiring ([internal/app](https://github.com/reeper316099/Beacon/blob/main/internal/app)), and the embedded React frontend (`frontend/`). Beacon operates as a single Go binary embedding a system web view, eliminating external browser runtimes and cloud telemetry [docs/ARCHITECTURE.md:3-6](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L3-L6).

```mermaid
flowchart TD
    subgraph DesktopShell["internal/desktop"]
      Shell["shell.go"]
      Bridge["bridge.go"]
      Icons["icons.go"]
      Effects["effects.go"]
    end

    subgraph AppBackend["internal/app"]
      Backend["backend.go"]
      Settings["settings.go"]
      ExtManager["extmanager.go"]
    end

    subgraph ReactFrontend["frontend/src"]
      App["App.tsx"]
      Store["store.ts"]
      BridgeTs["bridge.ts"]
    end

    App -- "Bridge.Send / Invoke" --> Bridge
    Bridge -- "beacon:* events" --> App
    Shell --> Backend
    DesktopShell --> Effects

    classDef default stroke:#000,fill:none;
```
*Sources: [docs/ARCHITECTURE.md:7-14](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L7-L14), [internal/desktop/platform_linux.go:1-90](https://github.com/reeper316099/Beacon/blob/main/internal/desktop/platform_linux.go#L1-L90)*

---

## 5.1 Desktop Shell and Bridge

The native desktop shell is initialized via [internal/desktop](https://github.com/reeper316099/Beacon/blob/main/internal/desktop), managing the hidden launcher window lifecycle, system tray generation, global hotkey registration, and IPC bridge mechanisms (`bridge.go`) [docs/ARCHITECTURE.md:9-10](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L9-L10). Communication between the React frontend and the Go backend flows through Wails v3 bindings, exposing methods like `Bridge.Send` and `Bridge.Invoke` alongside asynchronous `beacon:*` events [docs/ARCHITECTURE.md:26-27](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L26-L27).

For deep technical details on window management, tray icon generation, and IPC message contracts, see [Desktop Shell and Bridge](5.1-Desktop-Shell-and-Bridge).

*Sources: [docs/ARCHITECTURE.md:7-12](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L7-L12)*

---

## 5.2 Effects, Clipboard Watcher and Hotkeys

Side effects are centralized within `effects.go`, enforcing a validated boundary for actions such as `Copy`, `OpenURL`, `OpenPath`, `Reveal`, `Notify`, and `CopyImage` [docs/ARCHITECTURE.md:79-84](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L79-L84). Concurrently, a background clipboard polling loop captures clipboard history, respects password-manager concealed hints, and registers global shortcuts via `itemHotkeys` [docs/ARCHITECTURE.md:9-10](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L9-L10).

For details on the background watcher, validation constraints, and global shortcut persistence, see [Effects, Clipboard Watcher and Hotkeys](5.2-Effects-Clipboard-Watcher-and-Hotkeys).

*Sources: [docs/ARCHITECTURE.md:9-10](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L9-L10), [docs/ARCHITECTURE.md:79-84](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L79-L84), [internal/desktop/platform_linux.go:18-88](https://github.com/reeper316099/Beacon/blob/main/internal/desktop/platform_linux.go#L18-L88)*

---

## 5.3 Platform Adapters

To accommodate differences across operating systems, Beacon implements platform-specific modules (`platform_darwin.go`, `platform_linux.go`, and `platform_windows.go`) [docs/ARCHITECTURE.md:3-4](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L3-L4). These adapters handle OS-native clipboard reading (using tools like `wl-paste` or `xclip` on Linux, `NSPasteboard` on macOS, and Win32 APIs on Windows), cursor tracking, DPI scaling, and platform quirks documented in `PLATFORMS.md` [internal/desktop/platform_linux.go:14-88](https://github.com/reeper316099/Beacon/blob/main/internal/desktop/platform_linux.go#L14-L88).

For comprehensive platform quirks, system integration details, and display scaling strategies, see [Platform Adapters](5.3-Platform-Adapters).

*Sources: [docs/ARCHITECTURE.md:3-4](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L3-L4), [internal/desktop/platform_linux.go:1-90](https://github.com/reeper316099/Beacon/blob/main/internal/desktop/platform_linux.go#L1-L90)*

---

## 5.4 React Frontend

The React single-page application located in `frontend/` acts as the command launcher UI [frontend/src/App.tsx:94-118](https://github.com/reeper316099/Beacon/blob/main/frontend/src/App.tsx#L94-L118). It uses `@tanstack/react-virtual` for high-performance virtualized result rendering, Zustand (`store.ts`) for client-side state management, and a custom Wails bridge client (`bridge.ts`) [docs/ARCHITECTURE.md:26](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L26). It also includes specialized components like the actions menu, settings views, onboarding screens, script execution terminals (`ScriptPanel`), and ANSI color rendering (`ansi.tsx`) [frontend/src/App.tsx:1-182](https://github.com/reeper316099/Beacon/blob/main/frontend/src/App.tsx#L1-L182).

```mermaid
flowchart TD
    subgraph FrontendWorkspace["frontend/"]
      Index["main.tsx"]
      AppView["App.tsx"]
      ZustandStore["store.ts"]
      BridgeClient["bridge.ts"]
      ScriptComp["ScriptPanel.tsx"]
    end

    Index --> AppView
    AppView --> ZustandStore
    AppView --> BridgeClient
    AppView --> ScriptComp

    classDef default stroke:#000,fill:none;
```
*Sources: [frontend/src/App.tsx:1-118](https://github.com/reeper316099/Beacon/blob/main/frontend/src/App.tsx#L1-L118), [docs/ARCHITECTURE.md:18-21](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L18-L21)*

For complete component hierarchies, state hooks, theme integration, and build configurations, see [React Frontend](5.4-React-Frontend).

*Sources: [frontend/src/App.tsx:1-182](https://github.com/reeper316099/Beacon/blob/main/frontend/src/App.tsx#L1-L182), [docs/ARCHITECTURE.md:18-21](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L18-L21)*

---

## 5.5 Backend Wiring, Settings and Storage

The application backend ([internal/app](https://github.com/reeper316099/Beacon/blob/main/internal/app)) ties together the search engine, provider registry, script runners, and extension host without depending on any graphical framework [docs/ARCHITECTURE.md:12-14](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L12-L14). It manages data directory resolution, persistent settings (`settings.go`), extension lifecycles (`extmanager.go`), and atomic JSON file persistence via [internal/jsonstore](https://github.com/reeper316099/Beacon/blob/main/internal/jsonstore) (supporting transactional writes, file locking, and corruption quarantine) [docs/ARCHITECTURE.md:44](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L44), [docs/ARCHITECTURE.md:86-92](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L86-L92).

For details on service dependency wiring, atomic storage guarantees, and configuration schemas, see [Backend Wiring, Settings and Storage](5.5-Backend-Wiring-Settings-and-Storage).

*Sources: [docs/ARCHITECTURE.md:12-14](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L12-L14), [docs/ARCHITECTURE.md:44](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L44), [docs/ARCHITECTURE.md:86-92](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L86-L92)*

---
