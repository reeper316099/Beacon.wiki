# Scripts, Workflows and Extensions

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/EXTENSIONS.md](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md)
- [docs/SCRIPTS.md](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md)

</details>



Beacon provides a robust user-extensibility layer that allows power users and developers to customize launcher behavior without modifying core source code. This subsystem bridges natural language queries and keystrokes to external scripts, declarative code-free workflows, and isolated sandboxed extensions.

Sources: [docs/SCRIPTS.md:1-3](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md#L1-L3), [docs/EXTENSIONS.md:1-3](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md#L1-L3)

## Subsystem Architecture

The following diagram illustrates how user inputs map to the various extensibility subsystems within the codebase.

```mermaid
graph TD
  UserQuery["UserCommandInput"] --> BeaconCore["BeaconCoreRunner"]
  BeaconCore --> ScriptSubsystem["internal/scripts"]
  BeaconCore --> WorkflowEngine["internal/workflows"]
  BeaconCore --> SandboxExt["internal/extensions"]
  ScriptSubsystem --> ScriptFile["FolderScriptFile"]
  WorkflowEngine --> WorkflowYAML["WorkflowYAMLDefinition"]
  SandboxExt --> GojaSandbox["GojaExtensionProcess"]
```
Sources: [docs/SCRIPTS.md:1-12](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md#L1-L12), [docs/EXTENSIONS.md:3-43](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md#L3-L43), [docs/EXTENSIONS.md:64-67](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md#L64-L67)

---

## 4.1. Script Commands

Beacon can point to designated folders where any executable file becomes an available command [docs/SCRIPTS.md:3-7](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md#L3-L7). Scripts support various interpreters (`.py`, `.js`, `.sh`, `.ps1`, etc.) and utilize comment-based headers (`@beacon.title`, `@beacon.arg`, `@beacon.output`) to define metadata, parameters, and display modes [docs/SCRIPTS.md:9-29](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md#L9-L29).

Execution enforces safety via strict data-passing (no shell string evaluation), trust-on-first-use content hashing per version, streaming runners, ANSI output handling, secret arguments, resource timeouts, SSH remote execution, and minimal environment isolation [docs/SCRIPTS.md:35-53](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md#L35-L53). For details, see [Script Commands](4.1-Script-Commands).

Sources: [docs/SCRIPTS.md:1-56](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md#L1-L56)

---

## 4.2. Sandboxed Extensions

Code-based extensions are packaged in `<dataDir>/extensions/<id>/` containing a `manifest.json` and a JavaScript entry point [docs/SCRIPTS.md:31-40](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md#L31-L40). To protect the host application, each extension runs in a dedicated `beacon __extension-host` subprocess inside a **goja** sandbox (a JavaScript engine written in Go) [docs/SCRIPTS.md:64-67](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md#L64-L67).

The runtime enforces a default-deny permission model covering clipboard access, notifications, local key-value storage, file system boundaries, and allowed network hosts via a JSON-lines host protocol [docs/SCRIPTS.md:41-71](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md#L41-L71). Crashes are handled via a watchdog process with exponential backoff [docs/SCRIPTS.md:68](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md#L68). For details, see [Sandboxed Extensions](4.2-Sandboxed-Extensions).

### Extension Isolation Flow

```mermaid
graph LR
  ExtensionManifest["manifest.json"] --> PermissionCheck["DefaultDenyPermissions"]
  PermissionCheck --> ExtSubprocess["beacon __extension-host"]
  ExtSubprocess --> WatchdogProcess["CrashWatchdog"]
```
Sources: [docs/EXTENSIONS.md:31-43](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md#L31-L43), [docs/EXTENSIONS.md:66-68](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md#L66-L68)

Sources: [docs/EXTENSIONS.md:29-76](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md#L29-L76)

---

## 4.3. Workflows

Workflows provide a code-free mechanism to chain multiple actions together using JSON or YAML configuration files stored in `<dataDir>/workflows/` [docs/EXTENSIONS.md:3-5](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md#L3-L5). 

Steps can perform URL openings, clipboard copies, program executions, time delays, or trigger trusted script commands using template variable substitution like `{term}`, `{query}`, and `{clipboard}` [docs/EXTENSIONS.md:7-27](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md#L7-L27). A failing step halts execution and reports the specific failure point [docs/EXTENSIONS.md:27](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md#L27). For details, see [Workflows](4.3-Workflows).

Sources: [docs/EXTENSIONS.md:3-28](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md#L3-L28)

---

## 4.4. Extension SDK and CLI

The `sdk/` package (including `beacon-sdk.ts`, templates, and embed helpers) provides helper libraries for JavaScript, shell, and Python scripts to emit JSON lines, progress updates, and notifications [docs/SCRIPTS.md:63-71](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md#L63-L71). Additionally, the [internal/sdkdev](https://github.com/reeper316099/Beacon/blob/main/internal/sdkdev) package powers developer command-line interfaces (CLIs) to scaffold extensions (`beacon ext new`) and test execution environments (`beacon ext dev`) [docs/EXTENSIONS.md:77-82](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md#L77-L82). For details, see [Extension SDK and CLI](4.4-Extension-SDK-and-CLI).

Sources: [docs/SCRIPTS.md:63-71](https://github.com/reeper316099/Beacon/blob/main/docs/SCRIPTS.md#L63-L71), [docs/EXTENSIONS.md:77-85](https://github.com/reeper316099/Beacon/blob/main/docs/EXTENSIONS.md#L77-L85)

---
