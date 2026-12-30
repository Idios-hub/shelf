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

## Canonical profile and library

- One default Shelf profile per OS user for the initial desktop release.
- The profile contains a Shelf-owned database, migrations, managed content directory, and secure access-locator store.
- A managed import creates one Shelf-managed content copy. An external link stores an opaque locator separately and never claims ownership of the external file.
- IDs are stable UUIDv7 and are independent of paths or content fingerprints.
- IDIOS stores only product ID, profile ID, object type, object ID, optional version, safe display snapshot, and deep link.
- The standalone Shelf UI and IDIOS integrated view resolve and mutate the same objects through the Shelf API.
- Browser-only IndexedDB profiles are separate; no implicit peer sync or merging.

## v1 integrated capabilities

Shelf provides library/profile discovery, paginated document listing, import, document metadata, document content streaming, open/deep-link, reading progress read/write, annotation CRUD, bookmark CRUD, quote CRUD, Reader search, and event stream. Exact paths and common HTTP semantics are in the canonical [Product Integration Contract](https://github.com/Idios-hub/spec/blob/main/docs/contracts/product-integration.md). The HTTP Range/partial-content behavior and resumable import protocol are accepted in [ADR-0031](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0031-shelf-document-transfer.md). Shelf serves immutable PDF bytes with strong content-derived ETags and single byte ranges, including defined 206/416 and conditional-request semantics. Imports use durable 4 MiB chunk sessions with per-chunk and whole-file SHA-256 verification, one durable import Operation, recoverable commit, restart resume, cancellation, and 24-hour idle/72-hour absolute staging expiry. Implementation and browser/crash-recovery conformance remain pending.

The IDIOS host may expose navigation, global search entry points, project/note/plan links, and cross-domain launch context. It may not read Shelf's private SQL schema or use a file path as an object identity.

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

Shelf exports its own records and any Shelf-managed PDF content as a product-owned immutable snapshot. The IDIOS backup coordinator requests that export; it never reads Shelf's private DB or copies a live database file. The same Shelf object/content appears once in an integrated .idiosbackup. External links are recorded as external references unless the user opts to include reachable files.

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
8. Verify PDF.js partial loading (206/416, ETag/If-Range and exact Content-Length), streaming through the IDIOS same-origin proxy, interrupted chunk resume, checksum rejection, commit-crash recovery, cancellation and staging cleanup.8. Verify PDF.js partial loading (206/416, ETag/If-Range and exact Content-Length), streaming through the IDIOS same-origin proxy, interrupted chunk resume, checksum rejection, commit-crash recovery, cancellation and staging cleanup.
9. Verify Windows/macOS/Linux URI-scheme registration and cold/warm activation; strict URI parsing; explicit profile targeting/legacy profile selection; document/annotation/quote focus; deleted, missing-source, unavailable-runtime and permission-denied states; IDIOS same-origin direct/reload routes; standalone PWA route; and copy-link behavior when no handler is available.
