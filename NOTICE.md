# NOTICE

This package (`acp`) is an independent Blood v0.0.26 clean-room port of the
**Agent Client Protocol (ACP) SDK**, licensed under the Apache License, Version 2.0
(see [`LICENSE`](./LICENSE)).

## Upstream References

- **Rust SDK:** [`agentclientprotocol/rust-sdk`](https://github.com/agentclientprotocol/rust-sdk)
  - Crate: `agent-client-protocol` v5.10.0
  - Reference commit: `cee5e12e159d71b38678a19b495cec68d049a70a`
  - Original license: Apache-2.0
  - Original authors / copyright holders: Zed Industries (`Zed <hi@zed.dev>`) and the Agent Client Protocol contributors.
- **ACP Protocol Specification & Schema:** [`agentclientprotocol/agent-client-protocol`](https://github.com/agentclientprotocol/agent-client-protocol)
  - Crate: `agent-client-protocol-schema` v1.26.1 (ACP v1 wire schema)
  - Reference commit: `507bb6e52d209f2e923ac27493478d4661b2fb1b`
  - Original license: Apache-2.0

## Architectural Inspiration

- The sans-I/O framing, `Outbound` queue, `CallId` correlation, and capability-free (`caps: []`) design follow the idioms established by the Blood standard library and official `pkg/mcp` and `pkg/jsonrpc` packages.
