# Shelf ↔ IDIOS Integration

**Status:** ACCEPTED contract baseline; implementation and per-platform conformance pending  
**Contract:** idios.product-integration 1.0.0  
**Owner:** Shelf product  
**Consumer/host:** IDIOS

## Product boundary

Shelf is an independent Reader product. IDIOS is an additional host/integration environment. Shelf remains independently installable, launchable, and usable without IDIOS, account, or hosted server.

Shelf is the sole authority for library/document identity, imported PDF bytes, external document locators, bookmarks, annotations, quotes, reading progress, reading sessions, Reader search, Reader metadata, Reader migrations, and Reader exports. IDIOS owns its own Notes, Projects, Plans, and cross-domain links. An IDIOS record may reference a Shelf object, but it may not become an alternative authoritative copy.

## Runtime model

- Shelf is a separately supervised local runtime.
- IDIOS lazily starts Shelf or attaches to an already-running instance.
- Standalone Shelf and IDIOS integration attach to the same per-user Shelf profile.
- At most one writable runtime/migration owner is permitted for a profile; use a process lease and OS lock.
- Shelf runtime communicates with IDIOS over the Product Integration Contract via Unix domain socket (Linux/macOS) or Windows named pipe.
- The IPC transport uses HTTP/1.1 semantics, OS peer authentication, JSON control operations, streaming document bytes, and resumable Server-Sent Events.
- IDIOS exposes same-origin UI/API routes and proxies authorized requests. No browser connection to IPC and no private Shelf database access.
- If Shelf is unavailable/incompatible, IDIOS continues to work; Reader links become unavailable/stale and read-only.

## Runtime identity and discovery (ADR-0038)

Shelf advertises `idios.product-runtime-identity` 1.0.0 in the existing product descriptor's `supported_contracts` and serves authenticated, private-IPC-only `GET /.well-known/runtime-identity.json`. The response is no-store, challenge-bound with `X-IDIOS-Discovery-Challenge`, and conforms to the common [runtime identity schema](https://github.com/Idios-hub/spec/blob/main/schemas/runtime-identity.schema.json). It reports Shelf product/version/build, the exact Shelf profile, runtime generation, runtime-instance UUIDv7, platform/architecture and execution model. It is not a signature and does not self-authenticate the executable.

New integrated IDIOS installations use signed product lock schema 1.2.0. That lock includes a monotonic unsigned-64-bit `lock_generation` and pins Shelf's package artifact and exact runtime executable; if Shelf uses a managed host, it also pins the product application entrypoint. Each digest includes a safe package-relative path and exact byte size. The lock's product-entry `additional_contracts` pins `idios.product-runtime-identity` 1.0.0. IDIOS rejects a lower lock generation or changed lock content under the active generation; rollback to a previous Shelf build uses a newly signed lock with a higher generation. For managed-host Shelf builds, the OS-observed process launch arguments must identify the pinned application entrypoint; if that cannot be verified on a platform, that managed runtime is not attachable there. The product descriptor shape remains unchanged.

IDIOS verifies the detached Ed25519/JCS lock signature against its embedded trusted release keys and validates the active anti-rollback state using the common [product-runtime-lock-state schema](https://github.com/Idios-hub/spec/blob/main/schemas/product-runtime-lock-state.schema.json), then derives the connected Shelf peer process from the OS IPC connection and verifies the actual process image against the locked launch identity. The runtime identity response and `/.well-known/product.json` are compared over that same connection. Shelf must not treat a PID file, socket path, command line, or its own descriptor as evidence that the peer is the pinned binary.

Shelf must publish a new runtime-instance ID on process start and report the existing monotonically increasing profile runtime generation. A process restart requires a strictly greater generation. IDIOS binds integrated sessions to exact profile/generation/runtime-instance identity and re-verifies every new IPC connection.

A pre-existing standalone Shelf runtime is attachable only when it is the exact build and executable pinned by the active IDIOS lock. A mismatched running Shelf instance is not killed, silently upgraded, or bypassed with a second writer; IDIOS marks the Reader integration unavailable until the owner updates/restarts the runtime. These rules preserve ADR-0025: they do not claim isolation from malicious processes running with full privileges as the same OS user.

Normative contract: [ADR-0038](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0038-product-runtime-identity-and-discovery-integrity.md) and [Runtime Identity Contract](https://github.com/Idios-hub/spec/blob/main/docs/contracts/runtime-identity.md). Product signing, process-image verification, standalone attach and platform conformance remain pending.

## Integrated UI asset delivery

Shelf's standalone UI build remains owned and packaged by Shelf. When the integrated Reader surface is included in a release, the Shelf product artifact MUST contain `ui-manifest.json` conforming to the [integrated UI asset manifest](https://github.com/Idios-hub/spec/blob/main/schemas/integrated-ui-asset-manifest.schema.json). The manifest declares Shelf product/build identity, the `idios.product-integration` and `idios.integrated-ui` versions, the fixed `/shelf` route and `/api/integrations/shelf` proxy prefixes, mount entrypoints, and every transitive JS/CSS/worker/WASM/font/image/data asset with byte size, MIME type and SHA-256.

The signed IDIOS product lock (manifest schema 1.2.0 for new integrated installations) pins the UI manifest path, size and digest alongside the executable launch identity and runtime-identity contract. Shelf's product descriptor advertises `idios.integrated-ui` in `supported_contracts`, and `GET /.well-known/integrated-ui.json` returns the exact manifest digest and UI contract version in the new [runtime descriptor schema](https://github.com/Idios-hub/spec/blob/main/schemas/integrated-ui-runtime-descriptor.schema.json). IDIOS verifies the package, manifest and every asset before activating the UI. Shelf does not serve arbitrary static files directly to browser clients and does not provide its own top-level HTML document for the integrated surface. IDIOS owns the HTML shell, route dispatch, session hand-off, CSP and asset-serving boundary.

Integrated assets are served under immutable build/digest URLs on the IDIOS origin. Shelf does not request remote browser assets or add CSP sources. The integrated build does not register a service worker; standalone PWA behavior remains isolated to Shelf's own origin. Product runtime and UI assets are promoted or rolled back as one Shelf integration generation.

If a Shelf release has no valid UI manifest or descriptor match, IDIOS disables the integrated Reader UI with a clear state while keeping unrelated IDIOS features available. Shelf's standalone app and Shelf API remain independently usable when their own runtime is healthy.

Normative contract: [ADR-0033](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0033-integrated-ui-asset-contract.md) and [Product Integration Contract §8.3](https://github.com/Idios-hub/spec/blob/main/docs/contracts/product-integration.md).

### HTTP error, idempotency and retry contract

Shelf follows [ADR-0036](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md), the [Operation and Event Semantics](https://github.com/Idios-hub/spec/blob/main/docs/contracts/operation-semantics.md), the [Endpoint Error and Retry Matrix](https://github.com/Idios-hub/spec/blob/main/docs/contracts/endpoint-error-retry-matrix.md), and the [Problem Details schema](https://github.com/Idios-hub/spec/blob/main/schemas/problem-details.schema.json).

Every Shelf state-changing command requires Idempotency-Key and produces/updates its durable Shelf Operation; same-key/same-request replays the original Operation/result, and the same key with a different semantic request returns 409 `idempotency_key_reused`. This includes import creation, every accepted chunk, import completion/cancellation, document-open/session creation, progress replacement, annotation update/delete, and creation of annotations/bookmarks/quotes. Chunk keys are bound to exact import ID, chunk index and SHA-256; a byte-different payload at an accepted index returns 409 `chunk_conflict` and never overwrites the accepted chunk.

Progress replacement and versioned annotation update/delete require strong If-Match. Missing preconditions return 428; stale validators return 412 with no mutation, requiring refetch/merge and a new intent/key. GET/HEAD, Reader search, and deep-link resolution are read-only and safe to repeat; they do not create an Operation or require Idempotency-Key. A 202 is durable admission with Location to the Operation; a lost response is recovered by querying the import/session/Operation or replaying the exact request with the same key.

Shelf API errors use RFC 9457 `application/problem+json`, stable machine code/status, request ID and retry directive. A 408 is pre-admission only; a 429/503 is retryable only when rejected before admission; 500/502/504 may carry uncertain effect status and require the owning Operation to be queried/reconciled. Shelf never treats timeout as proof that an import/chunk/document/progress mutation failed.

## Canonical profile and library

- Multiple owner-managed Shelf profiles are supported in v1; the first created profile becomes the optional default for standalone launch. The profile catalog is available from the Shelf launcher/supervisor control plane without opening a library database. The default may be highlighted in the standalone picker but requires confirmation when multiple profiles exist; it is not an implicit IDIOS binding.
- The profile contains a Shelf-owned database, migrations, managed content directory, and secure access-locator store.
- A managed import creates one Shelf-managed content copy. An external link stores an opaque locator separately and never claims ownership of the external file.
- IDs are stable UUIDv7 and are independent of paths or content fingerprints.
- IDIOS stores only product ID, profile ID, object type, object ID, optional version, safe display snapshot, and deep link.
- The standalone Shelf UI and IDIOS integrated view resolve and mutate the same objects through the Shelf API.
- Browser-only IndexedDB profiles are separate; no implicit peer sync or merging.


### Profile identity and binding

Every Shelf library/profile has a Shelf-generated immutable UUIDv7. The IDIOS workspace ID is its own IDIOS profile ID and is not equal to, or inferred from, the Shelf profile ID. IDIOS stores one explicit binding from a workspace to an exact Shelf profile; each Shelf profile may be actively bound to at most one IDIOS workspace in v1. The binding is owned by IDIOS, while Shelf remains the authority for profile existence, name, default, archive, Trash/recovery and purge.

Shelf standalone and the integrated Reader surface attach to the same exact Shelf profile/runtime. Standalone selection uses a profile picker when more than one profile is eligible. IDIOS passes the persisted bound profile ID and never substitutes the default or last-opened profile. Detaching the IDIOS binding preserves all Shelf data. Deleting an IDIOS workspace does not cascade into Shelf. If a Shelf profile is archived or moved to Trash from standalone, Shelf increments its profile catalog revision and may emit a lifecycle invalidation; IDIOS re-queries the owner catalog and marks the binding unavailable while reserving that same profile ID. Restoring that exact profile may return the binding to `bound` after revalidation. Permanent purge leaves the binding unavailable until the user explicitly detaches/rebinds; no cross-product deletion follows. Archiving an IDIOS workspace preserves the binding reservation but disables integrated use; moving the IDIOS workspace to Trash detaches/releases it, and workspace recovery requires explicit rebinding.

Shelf advertises `idios.product-profiles` 1.0.0 in `supported_contracts`; its signed IDIOS product-lock entry pins the same exact pair in `additional_contracts`. Profile management follows the [Product Profile Management Contract](https://github.com/Idios-hub/spec/blob/main/docs/contracts/profile-management.md) and its routes in [Product Integration Contract §§2.1–2.3](https://github.com/Idios-hub/spec/blob/main/docs/contracts/product-integration.md). Restore allocates a new Shelf profile ID and consumes the complete source-to-target mapping before rewriting Shelf-owned references.

## v1 integrated capabilities

Shelf provides library/profile discovery, paginated document listing, import, document metadata, document content streaming, open/deep-link, reading progress read/write, annotation CRUD, bookmark CRUD, quote CRUD, Reader search, and event stream. Exact paths and common HTTP semantics are in the canonical [Product Integration Contract](https://github.com/Idios-hub/spec/blob/main/docs/contracts/product-integration.md). The HTTP Range/partial-content behavior and resumable import protocol are accepted in [ADR-0031](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0031-shelf-document-transfer.md). Shelf serves immutable PDF bytes with strong content-derived ETags and single byte ranges, including defined 206/416 and conditional-request semantics. Imports use durable 4 MiB chunk sessions with per-chunk and whole-file SHA-256 verification, one durable import Operation, recoverable commit, restart resume, cancellation, and 24-hour idle/72-hour absolute staging expiry. Implementation and browser/crash-recovery conformance remain pending.

The IDIOS host may expose navigation, global search entry points, project/note/plan links, and cross-domain launch context. It may not read Shelf's private SQL schema or use a file path as an object identity.


## Stream quotas and backpressure (ADR-0037)

Shelf follows the accepted cross-product [Stream Resource Limits and Backpressure Policy](https://github.com/Idios-hub/spec/blob/main/docs/contracts/stream-resource-limits.md) and [ADR-0037](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0037-stream-backpressure-and-resource-quotas.md). The common quotas are enforced per authenticated OS principal, exact Shelf profile ID and active runtime generation; standalone and IDIOS-integrated clients share the same budget. The aggregate egress ceiling is eight streams and also counts snapshot-page responses; class-specific limits do not increase the aggregate.

Shelf's v1 effective limits may be lower than, but never exceed, the common ceilings: four concurrent PDF content responses; four SSE subscriptions; two concurrent export artifact/reference-index responses; two active import sessions; eight in-flight chunk bodies per profile and four per import; two active snapshot sessions and two concurrent snapshot-page reads, with a 1 MiB page maximum. All egress streams also consume the shared eight-stream aggregate ceiling. The 4 MiB import chunk size and 24-hour idle/72-hour absolute session TTL remain unchanged from ADR-0031.

Application/proxy buffering is limited to 256 KiB per egress stream and 2 MiB per process/profile; upload receive buffering is limited to 64 KiB per chunk request and 512 KiB per profile. Shelf streams chunk bytes directly into bounded staging/hash processing and never buffers a complete 4 MiB chunk or PDF in application memory to satisfy an upload/download. IDIOS independently applies its own limits and propagates backpressure/abort to Shelf.

PDF content reads preserve strong SHA-256 ETag, exact Content-Length, single-range 206/416 and If-Range semantics. After disconnect or 60 seconds without downstream byte progress, the response closes; the client resumes only with the same validator and a byte Range. It must not append bytes from a different representation.

Durable Shelf events are never dropped to satisfy a queue limit. Each SSE connection has bounded event and byte queues, sends heartbeat comments at least every 15 seconds, and lasts at most 30 minutes. If a consumer is blocked for 30 seconds, Shelf closes the connection; the consumer reconnects from its last successfully processed opaque cursor. Token/progress-like presentation samples are ephemeral and may be coalesced/dropped, but Shelf durable state-change events retain ADR-0030 replay semantics.

Import chunk request bodies have a 60-second no-progress idle timeout and ten-minute absolute bound. If a chunk has not been fully received, verified and durably accepted before disconnect/timeout, its incomplete staging fragment is discarded and the client retries the exact same import ID/index/body digest with the same Idempotency-Key. An accepted chunk remains durable and updates the same import Operation; disconnect does not cancel that Operation. Explicit cancellation remains a separate idempotent API command.

Export artifacts and reference indexes are immutable snapshot content and support strong SHA-256 ETag plus single-range/If-Range resume. Snapshot sessions retain their 30-minute default TTL; explicit renewal cannot extend beyond two hours from creation and never changes the captured view/watermark. Disconnecting an artifact/page read does not release the snapshot or alter a backup Operation.

Quota exhaustion before response admission returns 429 `quota_exceeded`, Retry-After and RFC 9457 Problem Details. Once response headers have been sent, Shelf closes a stalled stream rather than attempting to change its HTTP status or inject an error document into PDF bytes. Shelf advertises `stream-limits-v1` in its existing descriptor capabilities and serves authenticated, read-only `GET /.well-known/stream-limits.json`; its response conforms to the [stream resource limits schema](https://github.com/Idios-hub/spec/blob/main/schemas/stream-resource-limits.schema.json).

Implementation, browser, memory-bound and slow-consumer conformance remain pending. This section defines the target contract only.

## Canonical deep links

Shelf owns the `shelf://` OS scheme and the only authoritative deep-link resolver. V1 links are profile-bound:
- `shelf://document/{document_id}?profile_id={profile_id}&page={zero_based_page}`
- `shelf://document/{document_id}?profile_id={profile_id}` (saved reading position)
- `shelf://annotation/{annotation_id}?profile_id={profile_id}`
- `shelf://quote/{quote_id}?profile_id={profile_id}`

Shelf desktop registers the OS URI handler. IDIOS does not register a competing handler; its integrated UI uses same-origin `/shelf/open/{kind}/{object_id}?profile_id=...` routes and resolves through `POST /v1/deep-links/resolve` over private IPC. Standalone Shelf browser/PWA uses relative `/open/{kind}/{object_id}` routes on its own origin and can resolve only a profile explicitly attached to that app session. Browser-only IndexedDB/PWA profiles are not implicitly connected to the native profile.

The owner resolver validates each URI and current access. Legacy links without `profile_id` resolve only if exactly one accessible Shelf profile exists; multiple profiles require explicit selection. Document opens at the requested page or saved progress. Annotation/quote opens the parent document and focuses the owner-stored anchor. Missing external files show a repair/permission state; deleted resources are stale; Shelf unavailability is retryable. A URI or object ID never grants access. Unsupported browsers without a registered handler have no universal HTTP fallback; link-producing UI offers copy-link and an IDIOS route where available.

Normative rules and response schemas: [ADR-0032](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0032-shelf-deep-link-resolution.md), [resolver request](https://github.com/Idios-hub/spec/blob/main/schemas/shelf-deep-link-resolve-request.schema.json), and [resolution result](https://github.com/Idios-hub/spec/blob/main/schemas/shelf-deep-link-resolution.schema.json).

## Events and stale references

Shelf emits versioned document, annotation, bookmark, quote, progress, and deletion events. Events carry stable identifiers, version markers and timestamps, not full PDF bytes or private text.

When a referenced object changes, IDIOS refreshes the display snapshot. When it is deleted or unavailable, IDIOS marks the reference accordingly and offers cleanup; it does not silently delete unrelated IDIOS records. No direct cascading delete across product boundaries.

## Backup and portability

Shelf exports its own records and Shelf-managed PDF content through a product-owned immutable snapshot. For `.idiosbackup` 1.1, the Shelf snapshot captures its exact profile ID, UTC snapshot time, event stream epoch/watermark, managed-content inventory, outgoing cross-product references, owned object IDs and retained tombstones at one local consistency boundary. Shelf streams both its export artifact and a content-free `products/shelf/reference-index.json` bound to the same snapshot. The coordinator never reads Shelf's private DB or copies a live database file.

IDIOS dispatches all product snapshots concurrently and requires the complete capture window to be no greater than 30 seconds; this is a bounded set of per-product points in time, not one globally atomic instant. Shelf pins immutable PDF/content generations and resumes normal writes once its local snapshot is established. IDIOS reconciles Shelf references only against the IDIOS/Viraz indexes from that same barrier. Known-deleted references remain stale/deleted with their tombstone; absent targets without a tombstone or targets outside the selected profile set make the archive PARTIAL. The same Shelf object/content appears once in an integrated archive. External links remain external unless the owner explicitly selects their reference IDs for inclusion.

Normative rules: [ADR-0034](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0034-bounded-backup-consistency-and-reference-reconciliation.md), [Backup Format 1.1](https://github.com/Idios-hub/spec/blob/main/docs/contracts/backup-format.md), and the [reference-index schema](https://github.com/Idios-hub/spec/blob/main/schemas/product-backup-reference-index.schema.json).

## Failure, update, and compatibility

- IDIOS waits for readiness and a compatible product descriptor before enabling integrated Shelf.
- Runtime lease heartbeat: 10 seconds; expiry: 30 seconds; last-client idle shutdown: 5 minutes, unless an open document stream, active operation, or pending write exists.
- A runtime update is staged side-by-side; Shelf owns all Shelf migrations and data-integrity checks.
- Contract major support: current and previous major for 12 months. A breaking change receives a migration path and at least 90 days deprecation notice, except an urgent documented security fix.
- Shelf failure never blocks IDIOS core operations and does not create IDIOS-owned substitute Reader data.

## Acceptance gates

1. Open a library from standalone Shelf and from IDIOS and verify identical profile/document IDs and data.
2. Confirm one Shelf runtime/profile lease and no concurrent writer.
3. Confirm no duplicate PDF copy or annotation/progress records during integration.
4. Verify all Reader writes use Shelf application services.
5. Verify UI proxy and IPC peer authentication on Windows, Linux, and macOS.
6. Verify process restart, update rollback, unavailable state, event resume, and idempotent retry.
7. Verify standalone and integrated Shelf export/restore and inclusion in .idiosbackup.
8. Verify PDF.js partial loading (206/416, ETag/If-Range and exact Content-Length), streaming through the IDIOS same-origin proxy, interrupted chunk resume, checksum rejection, commit-crash recovery, cancellation and staging cleanup.
9. Verify Windows/macOS/Linux URI-scheme registration and cold/warm activation; strict URI parsing; explicit profile targeting/legacy profile selection; document/annotation/quote focus; deleted, missing-source, unavailable-runtime and permission-denied states; IDIOS same-origin direct/reload routes; standalone PWA route; and copy-link behavior when no handler is available.
10. Verify the signed IDIOS product lock pins the Shelf UI manifest path/size/hash and contract version; the running descriptor matches it; every asset path/MIME/size/SHA-256 and transitive import is validated; hashed URLs are immutable and no-transform; SRI/CSP are enforced in the actual browser; no integrated service worker or remote asset/API access is present; stale pages receive build-change reload; and runtime/UI update and rollback remain atomic.
11. Verify Shelf's product snapshot captures the profile/database/event watermark/reference index/content inventory from one consistency boundary; the coordinator dispatches IDIOS/Shelf/Viraz concurrently and enforces a 30-second bounded capture window without a global write pause; pinned PDF bytes survive concurrent Reader updates/Trash/GC; each reference index is streamed and checksummed; known-deleted targets retain tombstones; missing/out-of-scope targets force PARTIAL; and format 1.1 restore obeys event-epoch continuity and profile isolation.
12. Verify the Shelf export API accepts the selected profile and barrier IDs, captures Reader records/event watermark/reference edges/tombstones/PDF content inventory at one local consistency boundary, and streams a matching reference index; run concurrent annotation/progress/PDF changes and Trash/GC while exporting to prove immutable snapshot bytes; validate 30-second bounded capture, known-deleted versus unresolved targets, unavailable index reporting, explicit PARTIAL export, backup 1.1 restore and event-epoch rotation when continuity is not restored.

13. Verify Shelf profile catalog/list/create/rename/default/archive/Trash/recovery/permanent purge; profile UUIDs remain stable through rename and restore; exact profile selection and no default/last-used fallback; one active IDIOS binding per Shelf profile; standalone/IDIOS attachment to the same runtime; no cascading deletion from IDIOS workspace deletion; and new profile ID/source-to-target reference mapping during backup restore.
