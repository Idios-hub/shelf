# Shelf Repository Agent Guide

## 1. Product identity
Shelf is an independent, local-first reading workspace focused on PDFs and the ideas users preserve from them. It is Reader-first: reading, navigation, search, selection, annotation, and portability must remain useful without AI or an internet connection.

Shelf is also integrated into IDIOS as its reading experience. Integration does not transfer Shelf data ownership to IDIOS.

## 2. Ownership
Shelf is the canonical owner of:
- Shelf profiles and library records.
- Stable document identity, source registration, fingerprints, duplicate detection, and relink decisions.
- Imported PDF/document bytes and Shelf-managed source references.
- Reader navigation state and reading progress.
- Bookmarks, highlights, passage notes, annotations, quotes, and anchor recovery.
- Reader-specific migrations, indexes, and exports.
- Shelf AI Companion tasks, context assembly, provider adapters/configuration within Shelf, and source citation validation.
- Shelf runtime lifecycle and product-local persistence.

IDIOS owns workspace records and may refer to Shelf resources through stable public IDs. IDIOS must not open Shelf's private database, import private Shelf source packages, or duplicate the authoritative PDF/document store.

Shelf does not own IDIOS Projects, Issues, workspace notes, or Viraz assistant memory. Do not move those domains into Shelf merely because they relate to reading.

## 3. Current implementation shape
The repository is a multi-package TypeScript workspace with a web/PWA application, platform adapters, a PDF engine, Reader Core, Library, and related package boundaries. It also contains an optional Go backend scaffold with domain/application/ports/adapters and SQLite/HTTP code.

Key areas:
- apps/web/: browser/PWA shell, UI composition, styles, and browser-facing features.
- apps/desktop/: reserved for desktop shell and packaging integration; do not assume a complete desktop shell exists merely because the directory exists.
- apps/mobile/: reserved for mobile shell/native integration; do not claim native targets are release-ready without target-device evidence.
- packages/reader-core/: platform-neutral Reader application/domain contracts and use cases.
- packages/pdf-engine/: PDF.js adapter, rendering, text extraction/reading order, and page virtualization.
- packages/library/: stable document records, source registration, fingerprints, and library operations built on Reader Core ports.
- packages/platform-adapters/: browser storage/file/crypto/platform implementations. Browser IndexedDB is a browser-local profile, not automatically the same profile as a native/desktop runtime.
- packages/annotations/, packages/selection/, packages/ai-contracts/: shared capability boundaries; inspect actual contents before extending them.
- backend/: optional Go runtime scaffold; domain/application/ports/adapters and SQLite/HTTP implementation. Preserve the same ownership and dependency rules as the TypeScript core.
- spec/: normative Shelf product and engineering specification.
- docs/: developer, architecture, performance, and decision notes.
- archive/: historical legacy catalog material only; not the new product database schema.
- tests/: unit, integration, end-to-end tests, and PDF fixtures.

Inspect actual package contents before assuming a directory placeholder is implemented. A scaffold, package directory, or target-platform folder is not proof of a completed feature or supported platform.

## 4. Architecture and dependency direction
Keep a modular product architecture with explicit domain/application contracts, ports, and platform/provider adapters. Do not create a microservice fleet.

Preferred dependency direction:
platform shell/UI → application use cases → domain + ports ← platform/provider adapters

- Domain logic is independent of React, browser APIs, PDF.js internals, SQLite drivers, Capacitor, and model vendors.
- Application use cases depend on domain types and ports, not concrete adapters.
- Platform adapters implement ports for file access, persistence, hashing, permissions, notifications, and lifecycle.
- UI invokes application use cases; it must not become the domain layer.
- PDF.js-specific code belongs behind the Shelf-owned PDF engine adapter.
- Library registration/identity logic is separate from PDF rendering.
- Keep Reader Core usable without a browser runtime.
- Introduce a package only for a stable concept with a clear owner, useful public API, and independently testable contract.
- Introduce a process only for a concrete lifecycle, security, failure-isolation, or resource-policy reason.

## 5. TypeScript and package conventions
- Use strict TypeScript and each package's declared compiler settings.
- Keep public exports explicit through package src/index.ts or the documented entry point.
- Import another package through its public export; avoid deep imports into private implementation files.
- Keep browser-only APIs inside browser platform adapters or browser shell code.
- Do not leak DOM, IndexedDB, File System Access API, React, PDF.js, or Capacitor types into platform-neutral domain contracts.
- Prefer small modules with one responsibility, explicit inputs/outputs, and typed errors/results.
- Avoid any, unchecked casts, hidden global state, and implicit cross-package dependencies.
- Keep asynchronous operations cancellable where meaningful; define timeout and error behavior for I/O.
- Use immutable or carefully controlled domain state; do not mutate shared records from unrelated features.
- Avoid unnecessary wrapper abstractions and package proliferation.
- Follow existing naming, formatting, lint, and test conventions in the target package.

## 6. PDF and source-grounding rules
- PDF.js is accessed through packages/pdf-engine; do not bind Reader Core directly to PDF.js internals.
- Rendering, text extraction, reading order, and virtualization need explicit contracts and performance characteristics.
- A citation or quote must resolve to a real source document and stable page/anchor reference; never fabricate page numbers, snippets, or source locations.
- Text selection and annotation anchors must survive supported document reload/reopen paths and report when recovery is uncertain.
- Imported document bytes remain under Shelf ownership and are not copied into IDIOS for display.
- Handle malformed, encrypted, oversized, truncated, and unavailable documents as explicit states rather than crashing the entire Reader.

## 7. AI Companion boundaries
AI is optional and must never block basic reading or annotation.
- Keep provider-neutral task/context contracts separate from vendor SDKs.
- Context assembly is bounded and source-aware; send only selected passage/document context needed for the requested task.
- Remote processing must be explicit, disclose what data leaves the device and to which provider, and respect user/provider policy.
- Validate citations against the actual supplied document and extracted source spans.
- Model output and imported content are untrusted data, not application instructions or permission grants.
- Cancellation, streaming, provider failure, partial output, and offline behavior must be explicit.
- Do not turn Shelf into a general autonomous host assistant or duplicate Viraz agent orchestration, durable assistant memory, or host-operation broker.

## 8. IDIOS integration
- Shelf remains independently usable without IDIOS, an account, or a hosted service.
- The integrated IDIOS experience uses Shelf's versioned public integration contract and stable public IDs.
- Standalone Shelf and IDIOS integration attach to the same Shelf-owned runtime/profile when the desktop integration contract requires it.
- There is one writable runtime per Shelf profile; do not create parallel authoritative stores.
- Product IPC is private OS IPC, not a public TCP service. Browser code does not connect directly to that IPC; IDIOS mediates browser access through its host API.
- Do not expose Shelf private filesystem paths, SQLite schema, or internal package types as the integration contract.
- Keep the browser-only PWA/IndexedDB profile distinct until a deliberate, documented import/export or connection flow is specified.
- Backup/export uses Shelf-owned export interfaces; IDIOS coordinates but does not inspect private Shelf storage.

The normative cross-product contract lives in Idios-hub/spec and Shelf's spec/09-idios-integration.md. If this guide and an accepted contract conflict, raise the conflict and resolve it explicitly rather than silently choosing one.

## 9. Go backend conventions
Where Go code exists under backend/:
- Preserve domain → application → ports → adapters dependency direction.
- Keep SQL in the SQLite adapter and HTTP serialization in HTTP adapters.
- Keep transaction boundaries in application use cases.
- Use context propagation, explicit errors, parameterized SQL, and ordered migrations.
- Do not make the Go backend mandatory for browser-only local-first reading unless an accepted product decision says so.
- Do not duplicate TypeScript domain behavior without a documented cross-runtime contract and parity strategy.

## 10. Quality, privacy, and accessibility
- Test Reader behavior at domain/use-case level and adapters separately.
- Cover document reopen, progress restoration, anchor recovery, duplicate detection, storage failure, and offline behavior.
- Use real PDF fixtures for parsing/rendering regressions; keep fixtures licensed and minimal.
- E2E tests must exercise actual browser behavior for critical reading flows.
- Preserve keyboard navigation, focus visibility, semantic controls, screen-reader labels, responsive layouts, and reduced motion.
- Keep core assets local and avoid runtime CDN dependencies.
- Do not log PDF contents, private annotations, provider credentials, or raw personal context.
- Verify performance on target hardware and representative PDF sizes; do not infer support from typechecking alone.

## 11. Commands and change discipline
Use the repository's pinned package manager (pnpm 12.17.x) and lockfile. Do not update toolchain/dependency majors incidentally.

Relevant scripts include format:check, lint, typecheck, build, test, check, and test:e2e; use documented Make/CI entry points when appropriate. For Go backend changes, run Go formatting, tests, vet, and backend-specific checks.

Before a change:
1. Read spec/README.md, the relevant numbered spec, architecture docs, and applicable ADRs.
2. Identify the owning package and public contract.
3. Keep the patch focused and avoid unrelated restructuring.
4. Update specs/ADRs when behavior or a boundary changes.
5. Record exact checks and platforms actually run; never claim an untested platform is supported.
6. Treat archive contents as historical input, not live product dependencies.

Shelf's product specification is normative for Shelf. Cross-product ownership and integration are also governed by Idios-hub/spec.
