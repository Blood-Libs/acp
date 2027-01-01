# `acp` — Agent Client Protocol SDK for Blood (v0.0.26)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/acp/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/acp/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/acp@v0.2.0`
> **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.867 ms | 1.569 ms | **Blood 1.81× faster** |
| WASM32 `Oz` gz | 169.3 KiB | 222.0 KiB | -24% |
| Native ELF / RSS | 1156.5 KiB / 3020 KiB | 1434.4 KiB / 3300 KiB | -19% ELF |
| LLVM Tests | 35/35 passed (3.70s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood, zero-`unsafe`, capability-free (`caps: []`), WASM-ready, sans-I/O implementation of the **Agent Client Protocol (ACP v1)** — a clean-room Blood port of [`agentclientprotocol/rust-sdk`](https://github.com/agentclientprotocol/rust-sdk) following the sans-I/O architecture of Blood's official `pkg/mcp` and `pkg/jsonrpc`.

## Highlights

- **Core `caps: []`, `0 unsafe`, WASM-ready:** No ambient I/O, no FFI, no hidden threads, no process spawning in the core SDK.
- **Two clean architectural layers:**
  1. **ACP v1 Wire Schema + JSON-RPC 2.0 Bidirectional Codec + Bounded NDJSON Framing:** Faithful wire-format compatibility with `agent-client-protocol-schema` v1.26.1 (`ProtocolVersion` `u16`, tagged unions, flattened `ToolCallUpdate`, untagged `McpServer.Stdio` & `AuthMethod.Agent` fallbacks, default omission on `ToolCall`, `default_on_null!` response compatibility, tri-state `std.FieldPatch` in `SessionInfoUpdate`, `_meta` validation, and bounded O(1) discard `LineFramer`).
  2. **Sans-I/O State Machines (`ClientSession`, `AgentSession`) + Generic Transport (`service AcpTransport` / `layer LoopbackTransport`):** Bidirectional `RequestCorrelator`, handshake ordering (`initialize` → `session/*`), auth gating (`-32000`), capability validation, single-active-prompt-per-session enforcement, full mid-prompt Agent → Client callbacks (`session/request_permission`, `fs/*`, `terminal/*`), spec-compliant `session/cancel` auto-cancelling pending permissions, `$/cancel_request` cooperative cancellation, and deterministic in-memory E2E testing via `provide { LoopbackTransport }`.
- **Formally verified with `pkg/verify`:** Exhaustive BFS finite-state model check (`verify.spec`) + live SUT conformance (`sp.conform`) directly driving real `ClientSession` and `AgentSession`, plus randomized `verify.property` tape tests over NDJSON fragmentation and out-of-order correlation.

## Package Layout

| File | Layer | Responsibility |
| --- | --- | --- |
| `package.blood` | Manifest | `name: "acp"`, `caps: []`, deps: `jsonrpc` (+ `verify` for tests) |
| `error.blood` | Layer 1 | ACP JSON-RPC error codes (`-32700`..`-32022`), `ErrorCode`, `rpc_*` builders, SDK `Error` |
| `meta.blood` | Layer 1 | Compact validated `Meta` (`_meta`), `RawJson`, tagged-object & `default_on_null` helpers |
| `frame.blood` | Layer 1 | Bounded `LineFramer` (LF/CRLF, blank-line skip, O(1) overlong discard/resync, EOF flush) & NDJSON encoder |
| `methods.blood` | Layer 1 | `ProtocolVersion` (`u16`), ACP v1 method constants, `_` extension and `$/` protocol predicates |
| `content.blood` | Layer 1 | `Role`, `Annotations`, `ContentBlock` (`Text`, `Image`, `Audio`, `ResourceLink`, `Resource` text/blob) |
| `plan.blood` | Layer 1 | `Plan`, `PlanEntry`, `PlanUpdate` (`Items`/`Markdown`), `PlanRemoved`, `PlanCapabilities` |
| `tool_call.blood` | Layer 1 | `ToolKind`, `ToolCallStatus`, `ToolCall`, `ToolCallUpdate`, `ToolCallContent` (`Content`/`Diff`/`Terminal`/`Session`), `apply_update`/`from_update`/`to_update` |
| `mcp.blood` | Layer 1 | `McpServer` (`Stdio` untagged/explicit, `Http`, `Sse`, `Acp`), `EnvVariable`, `HttpHeader` |
| `schema_agent.blood` | Layer 1 | Agent-side types: `Initialize*`, `Authenticate*`, `Logout*`, `AuthStatus*`, `SessionMode*`, `SessionConfig*`, `New/Load/Resume/Close/List/Delete/SetTitle` session RPCs, `Prompt*`, `StopReason`, `Cancel*` |
| `schema_client.blood` | Layer 1 | Client-side types: `SessionNotification`, all 13 `SessionUpdate` variants, `RequestPermission*`, `ReadTextFile*`, `WriteTextFile*`, `Create/Output/WaitForExit/Kill/Release` terminal RPCs, `Ext*` |
| `wire.blood` | Layer 1 | Bidirectional JSON-RPC 2.0 request/response/notification codecs over `pkg/jsonrpc` |
| `correlator.blood` | Layer 2 | `CallId`, `Outbound`, `ReplyStatus`, bounded bidirectional `RequestCorrelator` |
| `session_agent.blood` | Layer 2 | Sans-I/O `AgentSession` state machine (`AgentPhase`, `AgentEvent`) |
| `session_client.blood` | Layer 2 | Sans-I/O `ClientSession` state machine (`ClientPhase`, `ClientEvent`) |
| `transport.blood` | Layer 2 | `service AcpTransport`, `service LoopbackControl`, `layer LoopbackTransport`, `ClientTransport`, `AgentTransport` |
| `*_tests.blood` | Tests | `frame_tests`, `schema_tests`, `session_tests`, `e2e_loopback_tests`, `model_tests` |

## Quick Start (End-to-End over `LoopbackTransport`)

```blood
provide { acp.LoopbackTransport } {
    let client = acp.ClientSession.new(acp.ClientSession.Config.new("my-ide", "0.1.0"))?
    let agent = acp.AgentSession.new(acp.AgentSession.Config.new("my-agent", "0.1.0"))?
    let ct = acp.ClientTransport.new()?
    let at = acp.AgentTransport.new()?

    // 1. Handshake: Client sends initialize -> Agent negotiates version & replies
    let init_call = client.initialize()?
    let _ = ct.flush(mut client)?
    if at.poll(mut agent)? is .Some(.Initialize { call, .. }) {
        let _ = agent.reply_initialize_default(call)
    }
    let _ = at.flush(mut agent)?
    assert ct.poll(mut client)? is .Some(.Initialized { call, .. }) && call == init_call

    // 2. Open session & run a prompt turn with streaming SessionUpdate
    let _ = client.new_session(acp.NewSessionRequest.new("/workspace"))?
    let _ = ct.flush(mut client)?
    if at.poll(mut agent)? is .Some(.NewSession { call, .. }) {
        let _ = agent.reply_new_session(call, acp.NewSessionResponse.new("sess_1"))
    }
    let _ = at.flush(mut agent)?
    let _ = ct.poll(mut client)?

    let _ = client.prompt(acp.PromptRequest.text("sess_1", "Hello ACP"))?
    let _ = ct.flush(mut client)?
    if at.poll(mut agent)? is .Some(.Prompt { call, .. }) {
        agent.notify_session_update(acp.SessionNotification.new(
            "sess_1",
            .AgentMessageChunk(acp.ContentChunk.text("Hello from Blood ACP!")),
        ))?
        let _ = agent.reply_prompt(call, acp.PromptResponse.new(.EndTurn))
    }
    let _ = at.flush(mut agent)?
    let events = ct.drain_events(mut client)?
    assert events.len() == 2u64
}
```

## Building, Testing, and Linting (Blood v0.0.26)

Blood v0.0.26 requires `BLOOD_DB` and `BLOOD_PKG_CACHE` to point outside the package checkout directory:

```sh
blood check
blood test --engine vm
blood lint
```

> **Note on VM execution for `LoopbackTransport` tests:** `LoopbackTransport` stores its in-memory pipe queues in `std.sync.Mutex<LoopbackState>` (following the same pattern as official `pkg/sql/recorder.blood`). Under `blood test --engine vm`, Blood marks `std.sync.Mutex` as `vm_safe` for taped tests (`(seed: u64, mut t: std.Tape)`), so E2E loopback tests accept `(seed, mut t: std.Tape)` and draw chunk-fragmentation sizes from `t` — testing 8 deterministic fragmentation patterns per E2E scenario completely on the VM without native toolchains.

## Parity Matrix vs `agentclientprotocol/rust-sdk` (ACP v1)

| Area | Status | Details |
| --- | --- | --- |
| Protocol version & error codes | **Complete** | `ProtocolVersion` (`u16`, `PROTOCOL_V0`/`V1`/`LATEST`), `-32700`, `-32600`, `-32601`, `-32602`, `-32603`, `-32800`, `-32000`, `-32002` (URI & sessionId), `-32003`, `-32004`, `-32022` |
| Client → Agent lifecycle & auth | **Complete** | `initialize`, `authenticate`, `logout`, `auth/status`, `AuthMethod` (`Agent` untagged/explicit, `Terminal`), `AuthState`, `AuthAccount` |
| Client → Agent session RPCs | **Complete** | `session/new`, `session/load`, `session/resume`, `session/close`, `session/list`, `session/delete`, `session/set_mode`, `session/set_config_option`, `session/set_title`, `session/prompt` (`StopReason`), `session/cancel` |
| Agent → Client notifications | **Complete** | `session/update` (all 13 `SessionUpdate` variants: `UserMessageChunk`, `AgentMessageChunk`, `AgentThoughtChunk`, `ToolCall`, `ToolCallUpdate`, `Plan`, `PlanUpdate`, `PlanRemoved`, `AvailableCommandsUpdate`, `CurrentModeUpdate`, `ConfigOptionUpdate`, `SessionInfoUpdate` w/ `FieldPatch`, `UsageUpdate`), `auth/status_update` |
| Agent → Client callbacks | **Complete** | `session/request_permission` (`Selected`/`Cancelled`), `fs/read_text_file`, `fs/write_text_file`, `terminal/create`, `terminal/output`, `terminal/wait_for_exit`, `terminal/kill`, `terminal/release` |
| Content, MCP, Plans, ToolCalls | **Complete** | `ContentBlock` (`Text`, `Image`, `Audio`, `ResourceLink`, `Resource` text/blob), `Annotations`, `McpServer` (`Stdio`, `Http`, `Sse`, `Acp`), `Plan*`, `ToolCall*` (`apply_update`/`from_update`/`to_update`) |
| Extensions & cancellation | **Complete** | `_`-prefixed `ExtRequest`/`ExtResponse`/`ExtNotification`, `$/cancel_request` cooperative cancellation, `_meta` object preservation |
| Sans-I/O state machines & framing | **Complete** | `ClientSession`, `AgentSession`, `RequestCorrelator`, `LineFramer`, `service AcpTransport`, `layer LoopbackTransport`, `ClientTransport`, `AgentTransport` |
| Formal verification | **Complete** | `verify.spec` exhaustive BFS + live `sp.conform` SUT verification + `verify.property` framing & correlator tests |

### Known Scope Boundaries (Phase 2 / Host Adapters)

The following `rust-sdk` / experimental items are intentionally outside the pure `caps: []` core:

- **Host-specific I/O transports:** Subprocess `stdio` spawner (`std.sys.Proc`), TCP/Unix socket, and WebSocket/HTTP transports belong in a thin capability-bearing host adapter package implementing `service AcpTransport` (analogous to `pkg/mcp/stdio/`).
- **ACP v2 preview & unstable RFDs:** ACP v2 draft wire types, proxy conductor chains, and experimental RFD extensions (elicitation, quota/usage limits, LLM providers, cursor pagination helpers, subagent routing, MCP-over-ACP message tunnelling) are not part of stable ACP v1 and can be transported today via `ExtRequest`/`ExtNotification` (`_`-prefixed methods).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `agent-client-protocol-schema` 1.26.1 + `serde_json` using identical fixtures, identical FNV-1a 64-bit output checksums (`1982380804412112049`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Decode 600 ACP v1 JSON-RPC NDJSON frames (157 KiB: `initialize`, `session/new`, `session/prompt`, `session/update`, `fs/read_text_file`, `request_permission`), re-encode, and verify typed roundtrip.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.867 ms/call | 1.569 ms/call | **Blood 1.81× faster** |
| **`v0.1.0` → `v0.2.0` speedup** | `1.063 ms` → **`0.867 ms`** | — | **1.23× faster** (1.18× in WASM) |
| **Native Peak RSS** (`/usr/bin/time -v`) | 3020 KiB | 3300 KiB | -8% |
| **Native ELF binary** (stripped release) | 1156.5 KiB | 1434.4 KiB | -19% |
| **Release build time** (cold) | 5.4s | 46.1s | 8.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.464 ms/call | 2.321 ms/call | **Blood 1.59× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 1236.9 KiB / **269.4 KiB** | 1006.7 KiB / 295.0 KiB | -9% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 510.7 KiB / **169.3 KiB** | 662.2 KiB / 222.0 KiB | -24% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=35 executed=35 passed=35 failed=0 skipped=0 refused=0` (3.70s) | — | 0 failed, 0 refused |

> **Honest note:** In `v0.2.0`, in-place tagged object encoding (`encode_*_typed_into`) and zero-copy `LineFramer` widened Blood's lead to **1.81× faster natively** and **1.59× faster in WASM32**, with 19% smaller ELF, 24% smaller `Oz` gzipped WASM, and 8% lower RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the Apache License, Version 2.0 ([`LICENSE`](./LICENSE)). See [`NOTICE.md`](./NOTICE.md) for upstream credits.
