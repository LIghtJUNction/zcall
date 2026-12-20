# Changelog

## 0.4.4

## 0.4.3

- Keep stream encoding compatible with zconv 0.4.3 and its Gemini chat history configuration.
- Include the optional bounded server runtime and its transport and gateway contracts.

## 0.4.2 — 2026-11-22

- Publish the current Git source through Project Z registry staging with an exact, independently rebuildable source receipt.
- Preserve Git-only development dependencies and public runtime behavior.

## 0.4.1

- Publish against the matching zconv 0.4.1 source package while retaining Git-only development inputs and the existing zcall runtime API.
- Stage registry publication in an isolated worktree from the committed Git dependency lock; preserve the development manifests and cold-cache release gates.

## 0.4.0

- Add opt-in `std`/`server` HTTP framing, strict conversation conversion and caller-key management while retaining the default no_std kernel and existing APIs.
- Keep host-selected request policy, cancellation, error naming and private credential persistence separate from the reusable protocol primitives.

- Add a bounded TCP/Unix listener and worker pool, explicit overload rejection, cooperative cancellation and shutdown reports, including tracked disposal of queued custom connections.
- Add a host-routed gateway for six registered conversation protocols, strict JSON/SSE conversion, explicit upstream transport and extensible HTTP handlers.
- Support safe Unix socket ownership and stable lock lifetimes without unsafe code; retain host responsibility for verified peer credentials and bounded stale-socket probes.
- Return 426 for well-formed WebSocket negotiation so compatible clients can retry with HTTP/SSE; retain explicit rejection of malformed upgrades.
- Add an optional host body decoder with wire/decoded limits and the original request deadline; default encoded-body rejection is unchanged.
- Run formal and manually requested validation on five native targets plus no_std cross-target checks; keep ordinary iteration local.

## 0.3.0

- Upgrade the exact zconv dependency to 0.4.0 while keeping the no_std, caller-storage and single-dependency contracts.
- Expose resource codecs through `zcall::api`, including the JSON token workspace used by Embeddings, Images, Batch and Files.
- Add typed nested tool-result views and transactional authoring. Nested media participates in capability checks, and record insertion keeps content spans valid.
- Expose text verbosity and stream usage preferences through request views/builders and transport encode reports; add configurable continuous usage emission.
- Distinguish raw reasoning from summaries in stream block types. Preserve Anthropic provider blocks, citation deltas and namespaced usage metadata; server-side tools never become executable local tools.
- Rust source migration: handle `Data::Content`, `BlockType::ReasoningSummary` and the new provider `EventData` variants. Use `EventEncoderConfig::new` or initialize `usage_emission` explicitly.

## 0.2.0

- Target zconv 0.3.0 while retaining the v1 request, stream and tool lifecycle semantics.
- Preserve schema dialects, provider-bound block/tool signatures, explicit ObjectOrText data, images, grounding, continuation and stop-sequence events.
- Preserve cache lifetime/miss counters, tool-use prompt counts and exact wire cost numbers in StreamUsage. Unknown counters remain absent.
- Retain raw uncached input alongside canonical inclusive input, and preserve explicit signature origin labels through public events and payload repacking.
- Rust source migration: handle the new Data/EventData/StopReason variants and initialize the new public signature, schema_dialect and StreamUsage fields. Existing constructors keep explicit defaults. Continuation finishes an incomplete turn rather than a completed answer.
- Accept repeated Responses identity envelopes only after checking existing identity/timestamp consistency.

## 0.1.3

- Add borrowed `HttpEndpoint` configuration for six protocols, caller-buffered URL
  construction, explicit API prefixes, complete endpoints, query preservation
  and Gemini model/stream routing.
- Add bounded Sans-I/O `Discovery` with configurable candidate order and token
  limits, protocol-specific response validation, inspectable attempt outcomes
  and reusable endpoint selection.
- Add endpoint examples, a runnable curl-backed discovery client, URL and
  discovery regression tests, and local HTTP integration coverage.

## 0.1.2

- Upgrade the sole runtime dependency from published `zconv =0.2.0` to
  `zconv =0.2.2`, preserving the stable `v1` public interface and `no_std` contract.
- Revalidate the exact crates.io dependency, caller-owned workspace paths,
  stream lifecycle, test suite, and standalone fuzz lockfile on Rust 1.99.1.
- Add a separately validated, explicit `main` release-request trigger with
  exact crate/version/dependency matching; prevent tag pushes from republishing.

## 0.1.1

- Upgrade the declared MSRV and pinned development toolchain to Rust 1.99.1,
  the latest stable release verified on 2026-11-11; adopt Rust Edition 2024.
- Update CI, release verification, version-bump locking and package audits to
  Rust 1.99.1 and Cargo lockfile v4. Keep the sole zconv dependency and no-std
  library contract intact.

## 0.1.0

- Add the `v1` request, response, capability and event contract over zconv.
- Add caller-owned IR builders, borrowed views, edits and detailed loss reports.
- Add resumable SSE sessions, checked tool lifecycles and event encoding.
- Add explicit cancellation, transport errors, terminal-once behavior and usage accounting.
- Add Rust 1.74, platform and no-std validation, benchmarks and guarded version-bump publication.
