# Shelf — GitHub work plan

This document records Shelf's product-local milestones and dependencies. Cross-repository sequencing is owned by [spec #4](https://github.com/Idios-hub/spec/issues/4) and the [Integrated Product Delivery Roadmap](https://github.com/Idios-hub/spec/blob/main/docs/implementation/roadmap.md).

## Milestones

| Milestone | Goal | Exit |
|---|---|---|
| 0.1 — Reader Foundation | Offline PDF Reader and durable annotations | Reader MVP passes |
| 0.2 — AI Companion | Local/cloud AI with grounded citations | AI tasks and cancellation pass |
| 0.3 — Knowledge & Portability | Portable quotes/notes and reviewed knowledge drafts | Export preserves source references |
| 1.0 — Cross-platform Standalone Release | Installable Windows/macOS/Linux/Android/iOS | Offline core flow passes each target |

## Custom labels

Types: type:epic, type:feature, type:task, type:research, type:bug.

Areas: area:architecture, area:reader, area:pdf, area:library, area:annotations, area:storage, area:ai, area:ai-local, area:ai-cloud, area:privacy, area:platform, area:desktop, area:mobile, area:knowledge, area:export, area:quality.

Priority: priority:P0, priority:P1, priority:P2.

Platforms: platform:windows, platform:macos, platform:linux, platform:android, platform:ios, platform:all.

## Parent epics and children

### Epic A — Reader Foundation (0.1)
- #6 Architecture/build/CI skeleton.
- #7 Domain contracts and platform ports.
- #8 PDF.js adapter, worker lifecycle, virtualization.
- #9 Document import and local library.
- #10 Navigation, zoom, outline, reading modes.
- #11 Text extraction, search, and selection.
- #12 Bookmarks, highlights, notes, and resilient anchors.
- #13 Local storage, progress, resume, migrations, and export.
- #14 Reader UX, RTL/LTR, keyboard, and accessibility.
- #15 PDF corpus, performance, and E2E tests.

### Epic B — AI Companion (0.2)
- #16 Provider/model capability contract and secure configuration.
- #17 Local provider adapter.
- #18 Cloud provider adapters and remote-consent UX.
- #19 Bounded page/passage context builder.
- #20 Structured citations and source validator.
- #21 Streaming jobs, cancellation, retry, and stale-output protection.
- #22 Explain/Ask/Summarize workflows.
- #23 Translation alignment and reviewed evaluation corpus.

### Epic C — Knowledge & Portability (0.3)
- #24 Quote/note export.
- #25 Versioned deep links within Shelf.
- #29 Concept extraction, flashcard, and quiz drafts.

### Epic D — Cross-platform Standalone Release (1.0)
- #30 Implement selected local runtime and desktop packaging prototype.
- #31 Windows/macOS/Linux file, credential, IPC and package adapters.
- #32 Android document access and local persistence.
- #33 iOS document access and local persistence.
- #34 Native notifications, lifecycle, backup, and permissions.
- #35 Platform E2E matrix, signing, release automation, and docs.

## Dependency rules

- Epic A contracts and Reader source metadata unblock AI work.
- AI UI depends on selection/page metadata.
- Citation validation depends on context assembly and stable source IDs.
- Knowledge capture depends on persisted annotations/quotes.
- Mobile standalone release depends on native file access and local persistence, not merely a Capacitor WebView.
- OCR, sync, and cross-document retrieval remain deferred until the single-document local flow is reliable.


## IDIOS integrated delivery

Shelf's integration is part of the cross-repository delivery roadmap:
- Phase 1: complete the remaining 0.1 browser/offline/restart gate, then build the selected local runtime and profile lease (#2, #30, #31).
- Phase 2: expose the Shelf v1 product descriptor, private OS IPC and Reader API.
- Phase 3: migrate legacy IDIOS Reader data through Shelf-owned import APIs and reconcile document/content IDs.
- Phase 4: serve the same Shelf Reader experience through the IDIOS same-origin proxy.
- Phase 5: implement product-owned immutable export/import for inclusion in .idiosbackup.
- Phase 6/7: prove standalone/integrated behavior, offline operation, update/rollback, packaging and cross-platform E2E.

The standalone AI Companion (0.2), Knowledge & Portability (0.3), and mobile 1.0 tracks remain Shelf-owned product roadmap work. They must not be made prerequisites for the basic integrated Reader vertical slice except where a concrete dependency is listed by Issue #76.

Canonical Shelf integration contract: [spec/09-idios-integration.md](09-idios-integration.md). Cross-product parent: [spec #4](https://github.com/Idios-hub/spec/issues/4).
