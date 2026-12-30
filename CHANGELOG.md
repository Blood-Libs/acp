# Changelog

All notable changes to `acp` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-30

### Performance
- **Zero-allocation tagged-object JSON encoding (`meta.blood`)**: rewrote `put_tagged_object`
  to stream payload serialization directly into the target buffer and stitch `{` into `,`,
  eliminating temporary `std.json.encode` string allocations and exponential double-traversal
  across nested `SessionUpdate` / `ContentBlock` / `ToolCallContent` trees.
- **Direct typed JSON-RPC wire encoding (`wire.blood`)**: switched `encode_client_request_into`,
  `encode_agent_request_into`, `encode_agent_response_into`, `encode_client_response_into`,
  `encode_client_notification_into`, and `encode_agent_notification_into` to
  `jsonrpc.encode_request_typed_into`, `jsonrpc.encode_result_into`, and
  `jsonrpc.encode_notification_typed_into`, eliminating intermediate JSON string allocations
  and redundant outbound JSON re-validation. Reordered method dispatch in `decode_client_request`
  and `decode_agent_response` for hot-path methods (`session/prompt`, `session/new`, `initialize`).
- **O(1) tagged-enum discriminator lookup (`meta.blood`)**: `read_object_tag_opt` now returns
  immediately on first match of the tag field instead of scanning the remainder of large payloads.
- **Zero-clone `ToolCall` JSON serialization (`tool_call.blood`)**: serialized `ToolCall` fields
  directly into `out` while preserving default-omission rules for `kind` and `status`, eliminating
  deep field/vector clones into temporary `ToolCallWire` wrappers.
- **Chunked compaction & single-chunk NDJSON framing fast paths (`meta.blood`, `frame.blood`)**:
  added zero-copy fast path in `compact_json_bytes` for already-compact JSON plus chunked
  `push_bytes` copying when whitespace is present; added single-chunk fast path in
  `LineFramer.feed` when the carry-over buffer is empty.

### Added
- GitHub Actions CI workflow (`.github/workflows/ci.yml`) running `blood check`, VM + native
  test suites, `blood lint`, and purity audit (`caps: []`, `0 unsafe`).
- Regression tests covering direct tagged-object encoding, zero-clone `ToolCall` serialization,
  typed JSON-RPC wire round-trips, and `Meta`/`RawJson` compaction fast paths.

## [0.1.0] - 2026-12-30

### Added
- Initial pure-Blood, zero-unsafe, sans-I/O Agent Client Protocol (ACP) SDK layered on
  `pkg/jsonrpc` (`caps: []`, wasm32-compatible).
