# Shelf — Architecture

## Relationship with IDIOS

Shelf is an independently distributable product and the canonical owner of the Reader domain in both standalone and IDIOS-integrated use. IDIOS integrates Shelf through a public contract; it does not own or duplicate Shelf document, annotation, quote, bookmark, or reading-progress records. The same library must be usable from either product without copying source PDFs or creating duplicate authoritative records.

The hosted composition is selected: Shelf is a separately supervised local runtime, launched lazily or discovered by IDIOS and reached through the versioned public contract over private OS IPC (Unix domain sockets on Linux/macOS; Windows named pipes). IDIOS proxies the integrated browser experience through same-origin routes and never imports Shelf's private packages or opens its database. Standalone Shelf and IDIOS attach to the same single-writer Shelf profile/runtime. Shelf owns the database, schema migrations, document store, access locators, annotations, quotes, bookmarks, reading progress, and Reader export/import. IDIOS may retain stable Shelf IDs and small non-authoritative display snapshots but does not copy PDFs or Reader records. A browser-only IndexedDB/PWA profile is separate until explicitly connected or imported/exported. See [ADR-0015](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0015-separate-product-runtimes.md), [ADR-0016](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0016-shelf-library-ownership-and-sharing.md), and the [Product Integration Contract](https://github.com/Idios-hub/spec/blob/main/docs/contracts/product-integration.md).

See [ADR-0012](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0012-three-product-composition.md).

## Architectural shape

Start as an independently distributable **modular application with explicit ports and adapters**. Do not split every feature into a process or microservice.

```text
Shelf
├── Application shells
│   ├── Web / PWA
│   ├── Desktop (Windows / macOS / Linux)
│   └── Mobile (Android / iOS)
├── Shared UI packages
│   ├── Reader UI
│   ├── PDF.js adapter
│   ├── Selection / annotation UI
│   └── AI Companion UI
├── Application core
│   ├── Library and document lifecycle
│   ├── Reading progress and sessions
│   ├── Bookmarks and annotations
│   ├── AI context and jobs
│   └── Import / export
├── Ports
│   ├── Document access
│   ├── Persistence
│   ├── AI generation / streaming
│   ├── Secure credentials
│   └── Notifications
└── Platform adapters
    ├── Desktop local runtime
    ├── Browser storage and file APIs
    ├── Native mobile APIs
    └── Local / cloud AI providers
```

## Module boundaries

- Reader packages MUST NOT depend on shell-specific or provider-specific internals.
- Domain/application code MUST NOT import React, PDF.js internals, SQLite drivers, or Capacitor APIs.
- PDF.js stays behind a Shelf-owned PdfDocumentAdapter.
- UI shells call typed application use cases; UI does not own persistence, annotation policy, or AI routing.
- Platform-specific behavior stays behind ports/adapters.
- Provider credentials stay in a trusted local/native backend or OS secure store, never in browser JavaScript or logs.
- A module may not query another module's private database tables.
- Shared packages must have a narrow purpose and public API; avoid an unbounded common or utils package.

### Profile catalog and lifecycle

Shelf owns a local profile catalog in its launcher/supervisor control plane for the authenticated OS user, separate from each library's data store and available before a profile runtime is attached. Each library profile receives an owner-generated immutable UUIDv7 `profile_id`; the identity is never the display name or storage path. Multiple profiles may exist for one OS user, but each Shelf profile remains one canonical Reader library with its own database, migrations, managed content and access-locator store. Shelf supports owner-side create, rename, default selection, archive, Trash/recovery and explicitly confirmed permanent purge under ADR-0035.

The IDIOS workspace is a separate IDIOS-owned profile ID. IDIOS stores an explicit binding to one exact Shelf `profile_id`; it never assumes the IDs match, infers the Shelf profile from the active/last-opened/default library, or edits the Shelf catalog. Each Shelf profile may be actively bound to only one IDIOS workspace in v1. Standalone Shelf can still open that same profile as another client of the shared per-profile runtime. Detaching an IDIOS binding does not delete the Shelf library.

Profile selection is explicit. When more than one eligible Shelf profile exists and no profile ID was supplied by the standalone launch context, Shelf shows its own profile picker. Integrated IDIOS always passes the exact bound Shelf `profile_id`; missing/archived profiles are unavailable and never trigger a fallback. A profile with active runtime attachments/nonterminal work cannot be archived/deleted until the owner performs a safe drain under the per-profile lock.

Normative mapping and lifecycle: [ADR-0035](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0035-product-profile-lifecycle-and-workspace-bindings.md) and [Product Integration Contract §§2.1–2.3](https://github.com/Idios-hub/spec/blob/main/docs/contracts/product-integration.md).

## Standalone runtime modes

### Standalone local
The product starts without an account or remote server. Core reading, local metadata, and annotations use the device's storage adapter. AI is optional and may use a configured local or cloud provider.

### Connected provider
A user may configure a remote AI endpoint. This connection is task-scoped and does not make document storage or basic reading remote.

### Multi-device sync (future)
Sync is a separate optional service, not a hidden requirement of AI or Reader. It needs conflict rules, deletion semantics, encryption, device authorization, and a recovery model before implementation.

## Runtime topology

### Desktop
- Reuse the shared React/TypeScript UI.
- Provide local application services and SQLite through a packaged local runtime.
- Decide whether Go is shipped as a sidecar or via another package layout before release automation.
- Any local HTTP API binds to loopback and uses origin/CSRF protection and strict request validation.

### Mobile
- Capacitor may host shared Web UI.
- A WebView that only connects to a remote server is not a standalone offline app.
- Standalone mobile requires native document access and durable local persistence.
- Do not assume arbitrary Go daemons can run indefinitely on iOS or Android.
- Use native APIs for document pickers, secure storage, share sheets, local notifications, and lifecycle.

## Contracts

Version commands/events for document import/open/close, progress updates, annotation CRUD, AI submit/stream/cancel, citation resolution, export/import, and local reminders. Use stable opaque IDs; paths and platform URIs are locators, not document identity.

Canonical v1 deep links are profile-bound:
- `shelf://document/{documentId}?profile_id={profileId}&page={zeroBasedPage}`
- `shelf://document/{documentId}?profile_id={profileId}` (saved reading position)
- `shelf://annotation/{annotationId}?profile_id={profileId}`
- `shelf://quote/{quoteId}?profile_id={profileId}`

Shelf owns the OS `shelf://` scheme registration and the owner-side resolver. Integrated IDIOS links use IDIOS same-origin `/shelf/open/...` routes; standalone Shelf web/PWA uses `/open/...` routes on its own origin. All routes resolve the same Shelf-owned profile/object identity. See [ADR-0032](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0032-shelf-deep-link-resolution.md).

A Shelf-local AI job URI is not part of the v1 cross-product resolver; it must not be interpreted as a Viraz task link.

## Integrated UI delivery

Shelf advertises `idios.product-profiles` 1.0.0 in `supported_contracts` whenever the owner profile catalog/lifecycle API is available to IDIOS. The descriptor's `profile_id` remains the exact profile attached to that runtime. The standalone Shelf shell and its UI source/build remain Shelf-owned. If the integrated Reader UI is included in a release, Shelf publishes a `ui-manifest.json` bound to its exact product build and containing the complete hashed static asset inventory. IDIOS verifies the release-lock pin, runtime descriptor match, entrypoints and every asset before loading the UI into the IDIOS-owned HTML shell.

In integrated mode:
- IDIOS owns `/shelf`, the global navigation/shell, same-origin API proxy, bootstrap/session hand-off, CSP and asset host.
- Shelf owns Reader feature routes under `/shelf`, its interaction/state behavior and the manifest-declared module/stylesheet entrypoints.
- Static assets are served from build- and digest-addressed URLs under `/integrations/shelf/`; Shelf never hands browser code an IPC address or private file path.
- Integrated bundles do not provide top-level HTML or register a service worker. Standalone Shelf Web/PWA remains on its own origin and is not merged into the IDIOS origin's storage or service-worker scope.

See [ADR-0033](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0033-integrated-ui-asset-contract.md) and the canonical [Product Integration Contract](https://github.com/Idios-hub/spec/blob/main/docs/contracts/product-integration.md).
 
## Dependency direction

```text
Shells -> UI packages -> Application use cases -> Domain contracts
                                      ^                |
                                      |                v
                             Platform adapters <- Ports
```

The domain defines required capabilities; adapters implement them.

## Extraction readiness

A module is ready to move into a separately published package only when its API is documented/versioned, it has no private cross-module imports, tests run in isolation, dependencies are behind ports, and standalone configuration/failure states are defined. Prove the boundary before creating another repository.


## Reader feature modules

Reader workflows are implemented once in the platform-independent `@shelf/reader-core` application layer and consumed through use-case interfaces. UI shells must not own annotation validation, ID/timestamp generation, repository writes, or anchor recovery. Browser, desktop, and native mobile supply their own repository/runtime adapters.

Web-only composition belongs under `apps/web/src/features/{feature}/` with a public `index.ts`, a small controller, and isolated presentational components. The feature consumes use-case contracts; it does not import PDF.js, IndexedDB, backend internals, or the monolithic Reader workspace.

Backend code follows `domain → application → ports → adapters`. The SQLite adapter receives a host-owned `database/sql` connection. HTTP is a thin optional adapter; local Reader operation does not require a server.


## IDIOS integrated runtime requirements

- The standalone Shelf shell and IDIOS integration must attach to one per-profile Shelf runtime; a profile lease prevents two writable runtimes or concurrent migrations.
- The first Shelf profile created for an OS user becomes that product catalog's default. Multiple independent Shelf profiles are supported in v1 when the user explicitly creates them; each profile is its own library and owns its own Reader database/content store. The default may be highlighted in the standalone profile picker, but requires confirmation when multiple eligible profiles exist; it is not an implicit IDIOS workspace binding.
- Runtime discovery exposes product identity, build ID, contract versions, profile ID, capabilities, health, and readiness. IDIOS disables only the Shelf integration when compatibility/readiness fails. When the integrated Reader UI is included, the Shelf product descriptor advertises `idios.integrated-ui` in `supported_contracts` and exposes `GET /.well-known/integrated-ui.json` with the exact UI manifest digest and UI contract version; see [ADR-0033](https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0033-integrated-ui-asset-contract.md) and the [runtime descriptor schema](https://github.com/Idios-hub/spec/blob/main/schemas/integrated-ui-runtime-descriptor.schema.json).
- IDIOS browser requests are same-origin requests to the IDIOS host; the host proxies authorized operations to Shelf over OS IPC. Browser JavaScript never receives the IPC endpoint or process credential.
- Managed PDF imports are stored once by Shelf. External file links remain external and are reported as external dependencies in backups unless the user elects to include them.
- Shelf owns all mutations to Reader data and managed content. Cross-product references do not grant access and are never path-based.
- On Shelf failure, IDIOS displays linked Reader data as unavailable/stale and read-only; it never creates replacement Reader writes.
