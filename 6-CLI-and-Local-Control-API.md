# CLI and Local Control API

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md)
- [docs/RELEASE_NOTES.md](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md)

</details>



## Purpose and Scope

This page provides a high-level overview of the command-line interface entrypoint ([cmd/beacon](https://github.com/reeper316099/Beacon/blob/main/cmd/beacon)), the client-side command wrappers ([internal/cli](https://github.com/reeper316099/Beacon/blob/main/internal/cli)), and the local loopback HTTP control server ([internal/api](https://github.com/reeper316099/Beacon/blob/main/internal/api)). Beacon runs as a single-instance desktop application [docs/ARCHITECTURE.md:8-14](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L8-L14) that communicates with secondary CLI invocations via a secured local HTTP API [docs/ARCHITECTURE.md:94-98](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L94-L98). 

For technical details, see the child pages:
- [beacon CLI Commands](6.1-beacon-CLI-Commands)
- [Local HTTP API and Security Model](6.2-Local-HTTP-API-and-Security-Model)

---

## CLI Subcommands and Single-Instance Communication

The [cmd/beacon](https://github.com/reeper316099/Beacon/blob/main/cmd/beacon) binary doubles as both the desktop application process and a command-line client [docs/ARCHITECTURE.md:8-14](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L8-L14), [docs/ARCHITECTURE.md:41](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L41). When users or window managers execute commands like toggling visibility, querying items, or running scripts from a shell, the CLI client discovers the running instance, reads authentication metadata, and issues HTTP requests over the local loopback interface [docs/ARCHITECTURE.md:33-34](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L33-L34), [docs/ARCHITECTURE.md:94-98](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L94-L98).

Supported CLI interactions include toggling or updating the launcher state (`toggle`, `show`, `hide`, `status`, `reload`), executing searches (`query`), triggering actions (`run`), and bootstrapping or developing extensions (`ext new`, `ext dev`) [docs/RELEASE_NOTES.md:22](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L22), [docs/RELEASE_NOTES.md:32](https://github.com/reeper316099/Beacon/blob/main/docs/RELEASE_NOTES.md#L32). 

For details on subcommand flags, argument parsing, and how secondary invocations discover and talk to the running instance, see [beacon CLI Commands](6.1-beacon-CLI-Commands).

```mermaid
graph TD
  subgraph "Code_Entity_Space"
    CLI["cmd/beacon / internal/cli"] -->|"HTTP Request + Token"| API["internal/api"]
    API -->|"State Action"| App["internal/app"]
  end
  subgraph "Natural_Language_Space"
    User["User CLI Command"] --> CLI
  end

  style CLI fill:#none,stroke:#000
  style API fill:#none,stroke:#000
  style App fill:#none,stroke:#000
  style User fill:#none,stroke:#000
```
Sources: [docs/ARCHITECTURE.md:33-35](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L33-L35)

---

## Local HTTP Control Server and Security

To coordinate between separate process executions without relying on brittle OS-specific IPC mechanisms, Beacon runs an embedded HTTP server within the primary application lifecycle [docs/ARCHITECTURE.md:94-98](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L94-L98). This server binds exclusively to loopback address `127.0.0.1` on an ephemeral port [docs/ARCHITECTURE.md:94-98](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L94-L98).

Security is strictly enforced for all loopback requests:
- **Authentication**: A per-launch bearer token is generated and stored securely in `runtime/api.json` with file permissions restricted to `0600` [docs/ARCHITECTURE.md:96-97](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L96-L97).
- **Network Protections**: Incoming requests are validated against strict `Origin` and `Host` header checks to mitigate Cross-Site Request Forgery (CSRF) and DNS rebinding attacks [docs/ARCHITECTURE.md:97-98](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L97-L98).
- **Test Hooks**: When the environment variable `BEACON_E2E=1` is set, an evaluation hook is enabled to support automated end-to-end testing harnesses [docs/ARCHITECTURE.md:99](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L99).

For deep dives into the REST route definitions, token lifecycle, and security validation routines, see [Local HTTP API and Security Model](6.2-Local-HTTP-API-and-Security-Model).

```mermaid
graph TD
  subgraph "Code_Entity_Space"
    Client["internal/cli"] -->|"HTTP POST /v1/*"| HTTPServer["internal/api"]
    HTTPServer -->|"Verify Token"| TokenFile["runtime/api.json"]
    HTTPServer -->|"CSRF / Host Check"| Validator["internal/api"]
  end

  style Client fill:#none,stroke:#000
  style HTTPServer fill:#none,stroke:#000
  style TokenFile fill:#none,stroke:#000
  style Validator fill:#none,stroke:#000
```
Sources: [docs/ARCHITECTURE.md:94-99](https://github.com/reeper316099/Beacon/blob/main/docs/ARCHITECTURE.md#L94-L99)

---
