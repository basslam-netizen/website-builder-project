# VeriPitch — Production Build Plan

## 1. EXECUTIVE SUMMARY

### Product vision

VeriPitch is a **free, open-source, local-first Electron application** for Arabic- and English-speaking freelancers. It combines a six-stage AI pipeline, the **1-1-1 Rule**—one proof, one risk acknowledgment, one solution—and a sentence-level **Eye Simulator** to create proposals in 60–90 seconds. Users bring an OpenAI, Anthropic, or Gemini key; there is no hosted backend or developer-funded inference.

The MVP must feel as deliberate as Linear, Vercel, or Raycast while remaining trustworthy: `sql.js` stores data locally, API keys are encrypted, the renderer has no Node.js access, and privileged actions use typed, Zod-validated IPC. Arabic is the default and RTL is foundational.

### Key technical decisions

| Area | Decision |
|---|---|
| Application shell | Electron 31 plus statically exported Next.js 14; no production web server |
| Process model | Main owns privileged work; renderer owns UI/media; minimal `contextBridge` |
| Persistence | `sql.js` under `userData`, serialized and atomically flushed |
| AI architecture | Provider adapters behind one streamed, validated six-step orchestrator |
| Security | AES-256-GCM secrets; PBKDF2 machine-bound key; strict IPC schemas |
| State/i18n | Zustand UI state, React Query persisted state, `next-intl`, Arabic default |
| Video | `getUserMedia` and FFmpeg WASM with COOP/COEP for `SharedArrayBuffer` |
| Distribution | `electron-builder`, GitHub Releases, `electron-updater`; optional MVP signing |

### Delivery shape and timeline

The realistic MVP window is **5 weeks**, plus a sixth for compatibility, signing, and release hardening, assuming two senior engineers and part-time product/design QA. A single engineer should expect 8–10 weeks.

| Week | Primary outcomes |
|---|---|
| 1 | Units 0–3: shell, security baseline, design system, database/encryption, base UI |
| 2 | Units 4–8: layout, state/IPC hooks, i18n, API keys, AI orchestration |
| 3 | Units 9–11: workspace, Eye Simulator, project history/detail/comparison |
| 4 | Units 12–14: recording/compression, settings/import-export, onboarding |
| 5 | Units 15–16: resilience, accessibility/RTL polish, packaging, updates, release QA |
| 6 buffer | Windows/macOS/Linux matrix fixes, signing/notarization, documentation, release candidate |

**MVP exit:** all unit gates pass; one model per provider works; plaintext keys never cross into renderer; both locales pass; database recovery and platform install/update are proven.

> **Compatibility decision required during Unit 0:** Electron 31 does not officially support Windows 7, and its macOS minimum may exceed 10.13. The team must verify Electron’s published support matrix before promising those OS targets. The plan keeps Electron 31 mandatory and treats older OS artifacts as best-effort, not falsely “supported,” unless product leadership explicitly revises either the Electron version or OS promise.

---

## 2. DEPENDENCY GRAPH

```mermaid
flowchart TD
    U0["Unit 0<br/>Foundation & Architecture"] --> U1["Unit 1<br/>Design Tokens"]
    U0 --> U2["Unit 2<br/>Database & Encryption"]
    U0 --> U5["Unit 5<br/>State & IPC Hooks"]
    U1 --> U3["Unit 3<br/>Base UI Library"]
    U3 --> U4["Unit 4<br/>Layout Shell"]
    U4 --> U6["Unit 6<br/>i18n"]
    U5 --> U6
    U2 --> U7["Unit 7<br/>API Keys"]
    U3 --> U7
    U5 --> U7
    U6 --> U7
    U2 --> U8["Unit 8<br/>AI Orchestrator"]
    U5 --> U8
    U7 --> U8
    U3 --> U9["Unit 9<br/>Project Workspace"]
    U4 --> U9
    U6 --> U9
    U8 --> U9
    U9 --> U10["Unit 10<br/>Eye Simulator"]
    U2 --> U11["Unit 11<br/>Projects & Detail"]
    U9 --> U11
    U10 --> U11
    U9 --> U12["Unit 12<br/>Video Recorder"]
    U2 --> U13["Unit 13<br/>Settings"]
    U6 --> U13
    U7 --> U13
    U8 --> U13
    U12 --> U13
    U6 --> U14["Unit 14<br/>Onboarding"]
    U7 --> U14
    U8 --> U14
    U9 --> U14
    U10 --> U14
    U11 --> U15["Unit 15<br/>Errors, Shortcuts & Polish"]
    U12 --> U15
    U13 --> U15
    U14 --> U15
    U15 --> U16["Unit 16<br/>Build, Distribution & Updates"]
```

### Parallel workstreams

- After Unit 0, Units 1 and 2 run concurrently; Unit 5 begins when IPC contracts stabilize.
- After Unit 3, Units 4 and 5 overlap. After Unit 6, Unit 7 UI overlaps provider-neutral Unit 8 scaffolding.
- After Unit 9, Units 10–12 run in parallel once proposal and IPC types are frozen.
- Unit 13 may precede Unit 12 completion except for video controls; Unit 14 starts after API-key/workspace stability.

### Critical path

Critical path: **0 → 2 → 5 → 7 → 8 → 9 → 10 → 14 → 15 → 16**. Units 8–9 carry the product risk; Unit 16 carries cross-platform release risk.

---

## 3. DETAILED UNIT BREAKDOWN

### Unit 0 — Foundation & Architecture

**Objective:** Establish the Electron/Next.js boundary, deterministic development and production commands, secure window defaults, typed IPC channel conventions, and static-export loading strategy.

**Files to create/modify**

- `package.json`, `next.config.js`, `tsconfig.json`, `tsconfig.electron.json`, `tsup.config.ts`
- `electron/main.ts`, `electron/preload.ts`
- `electron/ipc/channels.ts`, `electron/ipc/handlers.ts`
- `electron/lib/logger.ts`, `src/types/electron.d.ts`
- `src/app/[locale]/layout.tsx`, `src/app/[locale]/page.tsx`, `src/app/globals.css`
- `.gitignore`, `.cursorrules`

**Dependencies:** None.

**Acceptance criteria**

- [ ] `npm run dev` starts Next.js and Electron through `concurrently`, waits for readiness, and opens exactly one window.
- [ ] `npm run build` produces `out/` and bundled Electron main/preload output in `dist/`.
- [ ] Production loads static assets without a network server and handles deep links/routes.
- [ ] BrowserWindow enforces `contextIsolation: true`, `nodeIntegration: false`, navigation restrictions, permission handlers, and sandbox where compatible.
- [ ] Preload exposes only named, typed operations and event subscriptions with cleanup functions.
- [ ] CSP permits only required local assets and explicit AI provider endpoints; external links open via the OS browser.
- [ ] Electron 31 compatibility is documented against each promised OS before release claims are made.

**Effort:** XL  
**Risk:** High

**QA gate:** Type-check/lint; dev and packaged smoke; test blocked Node/arbitrary IPC/navigation/popups; verify initial keyboard/screen-reader use in both locales.

### Unit 1 — Design Tokens & Tailwind System

**Objective:** Encode the mandatory zinc/indigo visual language, typography, spacing, radii, motion rules, RTL behavior, and accessibility defaults as reusable tokens.

**Files to create/modify**

- `tailwind.config.ts`, `src/app/globals.css`
- `src/lib/cn.ts`
- `src/app/[locale]/layout.tsx`
- `build/fonts/` or documented packaged font assets for Cairo, Inter, and JetBrains Mono

**Dependencies:** Unit 0.

**Acceptance criteria**

- [ ] Exact required hex and RGBA values are mapped to semantic token names.
- [ ] Indigo appears only in primary actions/focus emphasis; semantic colors are reserved for status.
- [ ] Arabic defaults to Cairo at `line-height: 1.8`; English uses Inter at `1.6`; code uses JetBrains Mono.
- [ ] Logical spacing utilities (`ms`, `me`, `ps`, `pe`) are the default component convention.
- [ ] Radius is limited to 6–8px, borders are 1px, and no glass, neon, animated background, or unapproved gradient is present.

**Effort:** M  
**Risk:** Low

**QA gate:** Snapshot exact tokens; verify WCAG AA, RTL/LTR at 100–200% zoom, packaged fonts, and no layout shift.

### Unit 2 — Database & Encryption

**Objective:** Build durable local persistence with migrations, typed queries, encrypted API-key storage, atomic saves, backup/recovery, and no native modules.

**Files to create/modify**

- `electron/db/database.ts`, `electron/db/schema.ts`
- `electron/db/migrations/001_initial.ts`, `electron/db/migrations/002_add_token_usage.ts`
- `electron/db/queries/apiKeys.ts`, `projects.ts`, `proposals.ts`, `videos.ts`, `settings.ts`, `tokenUsage.ts`
- `electron/lib/crypto.ts`, `electron/lib/validators.ts`
- `electron/ipc/handlers.ts`
- `tests/unit/db/`, `tests/unit/crypto/`, `tests/integration/database.test.ts`

**Dependencies:** Unit 0.

**Acceptance criteria**

- [ ] All specified tables, checks, foreign keys, indexes, and migrations are represented exactly.
- [ ] Database bytes are loaded from and atomically persisted to `userData`; writes are serialized and recover from an interrupted temp write.
- [ ] Foreign-key enforcement and cascading proposal/video deletion are verified.
- [ ] AES-256-GCM uses a unique random IV and authentication tag per secret.
- [ ] PBKDF2 uses at least 100,000 iterations, a persisted random salt, and machine-specific input available only in main.
- [ ] Plaintext keys exist only transiently in main-process memory and are never returned by list/get IPC.
- [ ] Export/import excludes API keys by default and validates schema/version before replacement.

**Effort:** XL  
**Risk:** High

**QA gate:** Test fresh/migrated/corrupt/locked/interrupted databases, failed decryption, secret scans, query validation, and 10,000-record performance.

### Unit 3 — Base UI Library

**Objective:** Deliver accessible, localized primitives used everywhere without introducing a competing design system.

**Files to create/modify**

- `src/components/ui/Button.tsx`, `Input.tsx`, `Textarea.tsx`
- `src/components/ui/Card.tsx`, `Badge.tsx`, `Select.tsx`
- `src/components/ui/Toggle.tsx`, `Tooltip.tsx`, `Modal.tsx`
- `src/components/ui/index.ts`
- `tests/unit/components/ui/`

**Dependencies:** Unit 1.

**Acceptance criteria**

- [ ] All nine components support disabled, loading, error, focus, hover, and keyboard states where applicable.
- [ ] Modal uses `focus-trap-react`, restores trigger focus, closes on Escape, and labels title/description correctly.
- [ ] Inputs expose programmatic labels, descriptions, error IDs, and correct RTL text alignment.
- [ ] Variants use `clsx` plus `tailwind-merge`; components avoid hidden color/radius exceptions.
- [ ] Motion is limited to short fade/slide transitions and respects reduced motion.

**Effort:** L  
**Risk:** Medium

**QA gate:** Test keyboard/ARIA with axe; visually check both locales, long/loading/error states, 200% zoom; confirm no extra UI framework.

### Unit 4 — Layout Shell

**Objective:** Create the desktop-native titlebar, responsive sidebar, and scroll-safe main content region shared by all authenticated/local routes.

**Files to create/modify**

- `src/components/layout/Titlebar.tsx`, `Sidebar.tsx`, `MainContent.tsx`, `AppShell.tsx`
- `src/app/[locale]/layout.tsx`
- `src/store/uiStore.ts`
- `electron/main.ts`, `electron/preload.ts`

**Dependencies:** Units 0 and 3.

**Acceptance criteria**

- [ ] Titlebar supports platform-appropriate drag regions and window controls without blocking interactive elements.
- [ ] Sidebar indicates active route, collapses predictably, persists preference, and mirrors correctly in RTL.
- [ ] Main content prevents nested-scroll traps and supports empty, loading, and error layouts.
- [ ] Window minimize/maximize/close requests use narrow IPC commands.

**Effort:** M  
**Risk:** Medium

**QA gate:** Check platform controls, keyboard, RTL icon/order semantics, minimum-window resizing, and warm transitions under 300ms.

### Unit 5 — State & IPC Hooks

**Objective:** Standardize renderer state ownership and provide cancellation-safe, Zod-validated hooks for request/response and streaming IPC.

**Files to create/modify**

- `src/hooks/useIPC.ts`, `useProjects.ts`, `useApiKeys.ts`, `useAIStream.ts`
- `src/store/uiStore.ts`, `src/lib/providers.tsx`
- `src/types/electron.d.ts`
- `electron/ipc/channels.ts`, `electron/lib/validators.ts`
- `tests/unit/hooks/`, `tests/integration/ipc.test.ts`

**Dependencies:** Unit 0; Unit 2 query contracts for full completion.

**Acceptance criteria**

- [ ] Zustand stores only UI concerns such as sidebar, active tab, locale preference, and transient draft state.
- [ ] React Query owns persisted entities, invalidation, retries, and mutation states.
- [ ] Every IPC call has shared request/response schemas and discriminated success/error envelopes.
- [ ] Stream listeners are scoped by operation ID and always unsubscribed on completion, cancellation, or unmount.
- [ ] Renderer cannot choose arbitrary channel names or filesystem paths.

**Effort:** L  
**Risk:** High

**QA gate:** Reject malformed/spoofed calls; verify no leak over 100 mount cycles, no stale updates after cancel, and localized errors.

### Unit 6 — i18n Setup

**Objective:** Make Arabic the default locale while guaranteeing complete, type-safe English parity and correct directionality across static export routes.

**Files to create/modify**

- `messages/ar.json`, `messages/en.json`
- `src/app/[locale]/layout.tsx`, `src/app/[locale]/page.tsx`
- `src/hooks/useLocale.ts`, `src/lib/providers.tsx`
- `next.config.js`
- `tests/unit/i18n/`, `tests/e2e/locale.spec.ts`

**Dependencies:** Units 4 and 5.

**Acceptance criteria**

- [ ] Startup locale is Arabic unless a persisted valid preference exists.
- [ ] `<html lang>` and `dir` update correctly; locale switches without losing the active workflow.
- [ ] Message keys are identical across locale files and missing keys fail CI.
- [ ] Dates, numbers, token costs, pluralization, and relative times use locale-aware formatters.
- [ ] No user-facing string remains hard-coded in components.

**Effort:** M  
**Risk:** Medium

**QA gate:** Verify key parity, long strings, exported routes, navigation, form/modal focus, truncation, and mixed bidi text.

### Unit 7 — API Keys Management Page

**Objective:** Let users add, test, select, update, and delete provider credentials without exposing plaintext keys outside secure main-process operations.

**Files to create/modify**

- `src/app/[locale]/api-keys/page.tsx`
- `src/components/api-keys/ApiKeyForm.tsx`, `ProviderCard.tsx`, `ConnectionStatus.tsx`
- `src/hooks/useApiKeys.ts`
- `electron/ai/providers/base.ts`, `openai.ts`, `anthropic.ts`, `gemini.ts`
- `electron/ipc/handlers.ts`, `electron/lib/validators.ts`
- `tests/integration/apiKeys.test.ts`, `tests/e2e/api-keys.spec.ts`

**Dependencies:** Units 2, 3, 5, and 6.

**Acceptance criteria**

- [ ] Provider/model combinations are allow-listed and validated with Zod.
- [ ] Key entry is masked, never repopulated, and submitted directly to main via contextBridge.
- [ ] `testConnection` reports success/failure and latency with a timeout and cancellation.
- [ ] Listings expose provider, model, default status, and timestamps—but never encrypted or plaintext key material.
- [ ] One default can be selected transactionally; deleting the default produces an explicit next-state choice.

**Effort:** L  
**Risk:** High

**QA gate:** Mock provider response classes; inspect renderer/log/database for plaintext; test keyboard CRUD and pre-network rejection.

### Unit 8 — AI Pipeline Orchestrator

**Objective:** Implement the six-step, provider-neutral generation engine with streaming, schemas, retry, cancellation, partial recovery, caching, and token-cost accounting.

**Files to create/modify**

- `electron/ai/orchestrator.ts`, `streaming.ts`, `cache.ts`, `costTracker.ts`
- `electron/ai/providers/base.ts`, `openai.ts`, `anthropic.ts`, `gemini.ts`
- `electron/ai/prompts/extractor.ts`, `analyst.ts`, `writer.ts`, `validator.ts`, `eyeSimulator.ts`, `videoScript.ts`
- `electron/lib/validators.ts`, `electron/ipc/handlers.ts`
- `tests/unit/ai/`, `tests/integration/orchestrator.test.ts`

**Dependencies:** Units 2, 5, and 7.

**Acceptance criteria**

- [ ] Stages report monotonic progress across 0–10–25–50–60–80–100%.
- [ ] Every provider yields normalized `AsyncGenerator<string>` chunks; main forwards stage/token events with `webContents.send`.
- [ ] Each stage output passes a dedicated Zod schema before feeding the next stage.
- [ ] Transient failures retry up to three times with exponential backoff plus jitter; auth/validation failures fail fast.
- [ ] One `AbortController` cancels provider requests, retries, stream events, and downstream stages.
- [ ] Partial validated outputs and failure metadata persist for manual retry without duplicating versions.
- [ ] Cache key includes normalized input, locale, tone, format, provider, model, prompt/schema version; cache is 100MB LRU-like, seven-day TTL, and excludes secrets.
- [ ] Usage records capture provider/model/input/output tokens and estimated USD cost, including partial failures where available.
- [ ] The 1-1-1 Rule is structurally validated before a result is marked completed.

**Effort:** XL  
**Risk:** High

**QA gate:** Fake providers cover success, malformed/mid-stream failure, cancel, timeout, retry, cache lifecycle, partial resume, monotonic progress, isolation, and redaction.

### Unit 9 — Project Workspace

**Objective:** Deliver the primary input-to-proposal workflow with autosaved project input, streamed generation progress, recoverable results, and five output tabs.

**Files to create/modify**

- `src/app/[locale]/projects/new/page.tsx`, `src/app/[locale]/projects/[id]/page.tsx`
- `src/components/projects/ProjectWorkspace.tsx`, `InputPanel.tsx`, `OutputPanel.tsx`, `GenerationProgress.tsx`
- `src/components/projects/tabs/PitchTab.tsx`, `AnalysisTab.tsx`, `EyeSimulatorTab.tsx`, `ScoreTab.tsx`, `VideoScriptTab.tsx`
- `src/hooks/useProjects.ts`, `useAIStream.ts`
- `tests/e2e/workspace.spec.ts`

**Dependencies:** Units 3, 4, 6, and 8.

**Acceptance criteria**

- [ ] Job description is required; portfolio, tone, and format validate and autosave without excessive disk writes.
- [ ] Generation displays current stage, percentage, localized message, streamed text, cancel, and retry.
- [ ] Leaving/reloading during generation restores the persisted project and any validated partial output.
- [ ] Five tabs are keyboard-accessible, preserve state, and handle long Arabic/English content.
- [ ] Starting a new generation creates an intentional proposal version and prevents accidental duplicate jobs.

**Effort:** XL  
**Risk:** High

**QA gate:** Test golden path, cancel, restart, error/retry, duplicate submit, input extremes, bidi/copy, streaming responsiveness, accessibility, and RTL.

### Unit 10 — Eye Simulator & Acceptance Score

**Objective:** Visualize sentence-level attention, skepticism, and satisfaction signals while clearly framing the acceptance score as an AI estimate rather than a guarantee.

**Files to create/modify**

- `src/components/projects/tabs/EyeSimulatorTab.tsx`, `ScoreTab.tsx`
- `src/components/projects/EyeSentenceRow.tsx`, `ReactionLegend.tsx`, `AcceptanceGauge.tsx`
- `electron/ai/prompts/eyeSimulator.ts`, `electron/lib/validators.ts`
- `messages/ar.json`, `messages/en.json`
- `tests/unit/eyeSimulator/`, `tests/e2e/eye-simulator.spec.ts`

**Dependencies:** Unit 9.

**Acceptance criteria**

- [ ] Each source sentence maps deterministically to one analysis item and stable identifier.
- [ ] Reaction dimensions use text, icons, and accessible labels—not color alone.
- [ ] Score is constrained to 0–100 and accompanied by rationale, uncertainty language, and improvement suggestions.
- [ ] Mismatched sentence counts or invalid values trigger safe fallback/retry rather than a broken visualization.
- [ ] Arabic punctuation and sentence segmentation are explicitly tested.

**Effort:** L  
**Risk:** High

**QA gate:** Test malformed data, bilingual segmentation, contrast/non-color cues, uncertainty copy, and smooth rendering at 200 sentences.

### Unit 11 — Projects List & Detail Pages

**Objective:** Make local work discoverable through search, filters, detail history, and safe version comparison.

**Files to create/modify**

- `src/app/[locale]/projects/page.tsx`, `src/app/[locale]/projects/[id]/page.tsx`
- `src/components/projects/ProjectsList.tsx`, `ProjectCard.tsx`, `ProjectFilters.tsx`, `ProposalComparator.tsx`, `EmptyProjects.tsx`
- `src/hooks/useProjects.ts`
- `electron/db/queries/projects.ts`, `proposals.ts`
- `tests/e2e/projects.spec.ts`

**Dependencies:** Units 2, 9, and 10.

**Acceptance criteria**

- [ ] Search handles title/job text, debounces input, and remains responsive with 10,000 projects.
- [ ] Filters cover status, tone, format, and date; sort is deterministic and persisted.
- [ ] Detail view shows versions, generation status, cost, video association, and recovery actions.
- [ ] Comparator distinguishes additions/removals accessibly in Arabic and English.
- [ ] Delete is confirmed, transactional, cascades related records/files safely, and reports partial filesystem failure.

**Effort:** L  
**Risk:** Medium

**QA gate:** Measure pagination/query speed; test cascade/file cleanup; cover keyboard, RTL, 200% zoom, and large datasets.

### Unit 12 — Video Recorder & Compression

**Objective:** Record camera/microphone output, preview it, compress it locally with FFmpeg WASM, and persist only user-approved files.

**Files to create/modify**

- `src/components/video/VideoRecorder.tsx`, `DeviceSelector.tsx`, `RecordingPreview.tsx`, `CompressionProgress.tsx`
- `src/hooks/useMediaRecorder.ts`, `useVideoCompression.ts`
- `electron/ipc/handlers.ts`
- `next.config.js`, `electron/main.ts`
- `build/ffmpeg/`
- `tests/e2e/video.spec.ts`

**Dependencies:** Units 0 and 9.

**Acceptance criteria**

- [ ] Camera/microphone permission is requested just in time and scoped to trusted app content.
- [ ] Device selection, start, pause/resume where supported, stop, retake, preview, and save are explicit.
- [ ] COOP/COEP is enforced for packaged and development content so `SharedArrayBuffer` is available.
- [ ] FFmpeg assets work fully offline; compression reports progress and can be cancelled.
- [ ] Raw/compressed files use sanitized generated names under managed app storage; renderer never supplies arbitrary paths.
- [ ] Disk-full, permission-denied, device-lost, unsupported codec, and compression failure preserve recoverable user choices.

**Effort:** XL  
**Risk:** High

**QA gate:** Test one real device per OS, mocked failures, 10-minute memory/chunking, playback after restart, and packaged COOP/COEP.

### Unit 13 — Settings & Preferences

**Objective:** Centralize locale, appearance constraints, defaults, usage/cost visibility, cache controls, diagnostics, and validated local data portability.

**Files to create/modify**

- `src/app/[locale]/settings/page.tsx`
- `src/components/settings/PreferencesSection.tsx`, `UsageSection.tsx`, `DataSection.tsx`, `CacheSection.tsx`, `DiagnosticsSection.tsx`
- `electron/db/queries/settings.ts`, `tokenUsage.ts`
- `electron/ipc/handlers.ts`
- `tests/e2e/settings.spec.ts`

**Dependencies:** Units 2, 6, 7, and 8; Unit 12 for video storage settings.

**Acceptance criteria**

- [ ] Locale, default provider/model, tone, format, and reduced-motion preferences persist.
- [ ] Usage view aggregates tokens and estimated cost by provider/model/date with an explicit “estimate” disclaimer.
- [ ] Cache displays size, supports safe clear, and never removes active-job data.
- [ ] Export is versioned, excludes secrets by default, and optionally includes videos only after size confirmation.
- [ ] Import validates version/schema, previews counts/conflicts, backs up current data, and rolls back atomically on failure.

**Effort:** L  
**Risk:** High

**QA gate:** Verify export/import round trip, malicious/oversized archive rejection, cost math, and live bilingual preferences.

### Unit 14 — Onboarding Flow

**Objective:** Guide first-run users through language, privacy/BYOK education, API connection, and a first successful proposal without creating a separate implementation path.

**Files to create/modify**

- `src/app/[locale]/onboarding/page.tsx`
- `src/components/onboarding/OnboardingWizard.tsx`, `LanguageStep.tsx`, `PrivacyStep.tsx`, `ApiKeyStep.tsx`, `FirstProposalStep.tsx`
- `src/hooks/useLocale.ts`, `useApiKeys.ts`, `useAIStream.ts`
- `electron/db/queries/settings.ts`
- `tests/e2e/onboarding.spec.ts`

**Dependencies:** Units 6, 7, 8, 9, and 10.

**Acceptance criteria**

- [ ] Four-step wizard persists progress and can resume after restart.
- [ ] Privacy copy clearly explains local data, direct provider requests, BYOK costs, and optional diagnostics.
- [ ] API-key step reuses Unit 7 security and connection behavior.
- [ ] First proposal reuses the production workspace/pipeline rather than a mock or fork.
- [ ] Completion is written only after the required steps succeed; onboarding can be reopened from Settings.

**Effort:** L  
**Risk:** Medium

**QA gate:** Test fresh/resumed/offline/invalid-key/cancel/success flows in both locales, including focus and progress announcements.

### Unit 15 — Error Handling, Keyboard Shortcuts & Polish

**Objective:** Make failures recoverable and interactions fast, consistent, accessible, and desktop-native before packaging.

**Files to create/modify**

- `src/components/ErrorBoundary.tsx`, `src/components/ui/Skeleton.tsx`, `src/components/ShortcutHelp.tsx`
- `src/lib/keyboardShortcuts.ts`
- `electron/lib/logger.ts`, `electron/main.ts`
- `messages/ar.json`, `messages/en.json`
- `tests/e2e/resilience.spec.ts`, `tests/e2e/shortcuts.spec.ts`

**Dependencies:** Units 11–14.

**Acceptance criteria**

- [ ] Route/component errors show a localized recovery UI and correlation ID without sensitive details.
- [ ] Main-process fatal/unhandled errors are logged redacted and trigger safe restart guidance.
- [ ] Shortcuts cover new project, save, generate/cancel, search, settings, tab movement, and help; platform labels are correct.
- [ ] Shortcuts never fire while conflicting text-entry/modal contexts are active.
- [ ] Skeletons preserve layout; Sonner notifications are concise, non-duplicative, and screen-reader announced.

**Effort:** L  
**Risk:** Medium

**QA gate:** Inject crashes, outage, corrupt cache, read-only/disk-full/update failures; complete axe/keyboard/RTL and memory/listener sweeps.

### Unit 16 — Build, Distribution & Auto-Update

**Objective:** Produce reproducible installers for Windows, macOS Intel/Apple Silicon, and Linux, then safely publish and update them through GitHub Releases.

**Files to create/modify**

- `electron-builder.json`, `package.json`, `tsup.config.ts`, `next.config.js`
- `electron/main.ts`, `electron/lib/logger.ts`
- `build/` icons/entitlements/installer assets
- `.github/workflows/ci.yml`, `.github/workflows/release.yml`
- `tests/smoke/installed-app.md`
- `README.md`, `CHANGELOG.md`

**Dependencies:** Unit 15.

**Acceptance criteria**

- [ ] Clean CI produces NSIS `.exe`, macOS `.dmg` for x64/arm64, `.AppImage`, `.deb`, and `.rpm`.
- [ ] Packaged app contains static renderer, Electron bundles, `sql.js` WASM, fonts, and FFmpeg assets with no development-only files/secrets.
- [ ] First run, database creation, generation, video playback, and uninstall behavior pass per platform.
- [ ] `electron-updater` checks GitHub Releases, exposes download/restart consent, validates signed metadata, and handles rollback guidance.
- [ ] Signing/notarization secrets exist only in CI; unsigned MVP artifacts are labeled with installation warnings if signing is deferred.
- [ ] Published OS support statements match verified Electron 31 capabilities.

**Effort:** XL  
**Risk:** High

**QA gate:** Test clean/existing-data N→N+1, database/key compatibility, security/license scans, checksums, and artifacts under 250MB where feasible.

### Standard QA report required after every unit

```markdown
# QA Report — Unit [X]: [Name]
## Summary
- Status: PASS / FAIL / PASS WITH WARNINGS
- Files checked: [N]
- Issues found: [N]
- Issues fixed: [N]
## Detailed Results
1. File Integrity: [PASS/FAIL + evidence]
2. TypeScript: [PASS/FAIL + command]
3. Linting: [PASS/FAIL + command]
4. Runtime: [PASS/FAIL + smoke evidence]
5. Functional: [PASS/FAIL + acceptance criteria]
6. Security: [PASS/FAIL + checks]
7. Design: [PASS/FAIL + visual evidence]
8. Performance: [PASS/FAIL + measurements]
9. Accessibility: [PASS/FAIL + axe/manual]
10. RTL: [PASS/FAIL + Arabic evidence]
11. i18n: [PASS/FAIL + locale parity]
## Recommendation
[PROCEED / FIX REQUIRED]
```

No unit proceeds with a failed security, data-integrity, type-check, or critical accessibility result. Warnings require an owner, issue link, and deadline.

---

## 4. RISK REGISTER

| # | Risk | Likelihood / Impact | Mitigation | Contingency |
|---|---|---|---|---|
| 1 | Electron 31 conflicts with Windows 7/macOS 10.13 targets | High / High | Verify official support and test a precise matrix. | Mark legacy OS builds best-effort; escalate any required stack/target change. |
| 2 | Spectron is deprecated/incompatible | High / Medium | Time-box a compatibility spike; use it for feasible launch smoke and Playwright broadly. | Document blocked cases; never claim tests that cannot run. |
| 3 | `sql.js` corrupts on crash/concurrent writes | Medium / High | Single writer, transactions, atomic rename, backup, integrity check. | Restore latest valid backup and retain corrupt data for recovery. |
| 4 | Machine identity changes, blocking decryption | Medium / High | Stable identity plus salt; fail without overwriting ciphertext. | Re-enter keys; evaluate OS vault wrapping later. |
| 5 | Provider responses/prompts drift | High / High | Contract tests, schemas, prompt versions, repair retries, model allow-list. | Save partials; switch model/provider or patch schemas. |
| 6 | Streaming IPC leaks/mixes jobs | Medium / High | Operation IDs, unsubscribe, AbortController, concurrency tests. | One active job per window; cancel orphans. |
| 7 | FFmpeg exceeds memory/bundle budgets | High / High | Lazy-load minimal assets; chunk and benchmark recordings. | Preserve raw video and make compression optional. |
| 8 | COOP/COEP fails in packaged app | Medium / High | Test custom protocol/header injection early. | Disable compression, preserve recording, never weaken isolation. |
| 9 | BYOK secrets leak via logs/errors | Medium / Critical | Main-only keys, centralized redaction, safe errors, scans. | Revocation guidance, emergency patch, security advisory. |
| 10 | Platform packaging/update divergence | High / High | Native CI matrix, release candidates, N→N+1 tests, checksums. | Pause updates and offer verified manual downloads. |

Eye Simulator copy must frame results as estimates, not guaranteed acceptance.

---

## 5. TESTING STRATEGY

### Unit tests

- **Schemas and validators:** every IPC request/response, database record, provider output, import file, and Eye Simulator structure.
- **Crypto:** round-trip, unique IVs, tamper detection, wrong key, malformed payload, and redaction.
- **Database:** migrations, constraints, cascades, transactions, atomic flush scheduling, backup selection, and query pagination.
- **AI pipeline:** progress mapping, retry classification/backoff, cancellation, prompt versioning, cache hashes/TTL/eviction, partial persistence, 1-1-1 validation, and token-cost calculations.
- **UI primitives/hooks:** ARIA states, focus restoration, listener cleanup, React Query invalidation, Zustand persistence boundaries, locale formatting, and bidi rendering helpers.
- **Video:** MIME selection, duration calculation, progress mapping, cancellation, track cleanup, filename/path validation.

### Integration tests

1. Add encrypted key → test connection → list safe metadata → set default → delete.
2. Create project → autosave → generate streamed six-stage proposal → persist version and usage.
3. Fail at each pipeline stage → save partial result → restart process → retry from valid boundary.
4. Cancel during provider stream/backoff → ensure no further events, records, or charges are attributed incorrectly.
5. Cache miss → hit → TTL expiry → size eviction, with locale/model/prompt changes producing distinct keys.
6. Export/import with preview, backup, atomic commit, rollback, and malicious fixtures.
7. Save/delete video metadata/files and verify cascades; upgrade every released schema version.

### E2E tests

**Playwright** covers both locales: onboarding, mocked API keys, workspace streaming/cancellation, output tabs, Eye Simulator, projects, settings, import/export, keyboard, resize, and accessibility.

**Spectron** remains mandated for feasible Electron launch smoke: preload exposure, web preferences, titlebar, IPC, navigation blocking, relaunch, and packaged loading. Pin its runtime; cover incompatible cases with platform smoke plus manual release QA.

### Manual testing checklist

- [ ] Complete first run in Arabic, then switch to English and back without data loss.
- [ ] Connect all providers and exercise invalid/revoked/rate-limited states.
- [ ] Generate every tone/format and verify the 1-1-1 elements.
- [ ] Cancel and retry at early, middle, and late pipeline stages.
- [ ] Restart mid-generation and recover partials; inspect bilingual/mixed-bidi Eye Simulator output.
- [ ] Record, retake, compress/cancel, reopen, and delete video.
- [ ] Export/import data; verify keys are absent and invalid imports cannot alter current data.
- [ ] Exercise shortcuts, screen reader, keyboard, reduced motion, 200% zoom, offline/disk/device failures.
- [ ] Install, upgrade N→N+1, retain data, uninstall, and reinstall on every supported platform/architecture.

Release blocking suites run on every release candidate; provider live tests use dedicated low-limit keys in protected CI/manual environments and never run on untrusted pull requests.

---

## 6. PERFORMANCE BUDGET

| Metric | Budget | Measurement and response |
|---|---:|---|
| Cold app usable | **<2s** on reference hardware | Measure from process start to interactive shell; lazy-load FFmpeg, charts, and non-current tabs. |
| Warm page transition | **<300ms** | Use React Profiler and route timings; prefetch only local lightweight routes/data. |
| AI generation | **<90s** target | Record per-stage/provider/model latency; show first streamed feedback quickly; timeout with partial recovery rather than hang. |
| Packaged artifact | **<250MB** per primary artifact | Analyze Electron, FFmpeg, WASM, fonts, and source maps; exclude tests/cache/dev dependencies. |
| Memory during generation | **<200MB** working-set target | Profile idle, stream, long proposal, and cancellation; cap retained chunks and query cache. |
| Idle memory | **<120MB** target | Keep one renderer window and avoid eager FFmpeg/provider SDK loading. |
| Project list | **<100ms** query, **<300ms** render at 10k records | Index sortable/filterable fields, paginate, and virtualize only when measured. |
| Cache | **100MB max**, **7-day TTL** | Sweep on startup/idle, evict expired then least-recently-used entries, never block generation startup. |
| Database flush | **<100ms** typical | Batch autosaves, serialize writes, and move expensive export work off interaction-critical paths. |
| Video UI | **≥30fps** during recording controls | Avoid holding whole recordings in React state; throttle progress and use chunked blobs. |

Budgets are tested on a documented reference machine and one low-spec machine. Any regression above 10% requires a profile and written disposition in the unit QA report. AI latency depends on user network/provider load, so the product distinguishes **application overhead** from provider time and never promises a guaranteed 90-second completion.

---

## 7. SECURITY CHECKLIST

### Threat model

Protect API keys, proposal/portfolio data, videos, database/exports, and update integrity from malicious content, dependencies/provider responses, local processes, crafted imports, traversal, untrusted frames, and release attackers. Root compromise and active memory inspection are out of scope. Trust boundaries are renderer/preload/main, filesystem/database, provider HTTPS, media/FFmpeg, and GitHub updates.

### 20-point audit

- [ ] 1. `contextIsolation` is always enabled.
- [ ] 2. `nodeIntegration` is always disabled.
- [ ] 3. Sandbox is enabled where Electron/preload requirements permit, with exceptions documented.
- [ ] 4. Preload exposes a minimal allow-listed API with no generic `send`, `invoke`, shell, or path primitive.
- [ ] 5. Every IPC input and output is Zod-validated; sender frame/origin and operation ownership are checked.
- [ ] 6. Navigation, new windows, downloads, and external protocols are denied by default; approved HTTPS links use `shell.openExternal`.
- [ ] 7. CSP uses default denial and the narrowest scripts/styles/images/connect/worker sources needed.
- [ ] 8. COOP/COEP enables `SharedArrayBuffer` without relaxing renderer isolation.
- [ ] 9. Media permissions are origin-scoped, user-initiated, revocable, and tracks stop promptly.
- [ ] 10. API keys are encrypted using AES-256-GCM with random IVs and authenticated ciphertext.
- [ ] 11. Master-key derivation uses PBKDF2 at 100k+ iterations, machine identity, and a random persisted salt.
- [ ] 12. Plaintext keys never enter renderer state, database rows, exports, analytics, crash reports, clipboard, or logs.
- [ ] 13. Logging applies centralized redaction to headers, known key patterns, provider errors, paths, and user content.
- [ ] 14. Database writes are transactional/atomic; migrations back up and fail closed.
- [ ] 15. File paths are main-generated and constrained to managed directories; traversal, symlink, and extension checks are enforced.
- [ ] 16. Import files are size-limited, schema-validated, non-executable, previewed, and committed atomically after backup.
- [ ] 17. Provider traffic uses HTTPS only, explicit host allow-lists, bounded timeouts, cancellation, and no proxying through developer infrastructure.
- [ ] 18. Dependencies and licenses are pinned/audited; new packages are established releases and lockfile changes are reviewed.
- [ ] 19. Update metadata/artifacts are published through protected GitHub environments, checksummed, and signed when credentials exist.
- [ ] 20. Security reporting, key-revocation guidance, supported-version policy, and incident response are documented before public launch.

### Mitigation strategy

Security-critical tests block merge/release. Run STRIDE reviews after Units 0, 2, 7, 8, 12, 13, and 16, then independently audit preload, IPC, crypto, updates, imports, providers, and packaged contents before v1.0.

---

## 8. DEPLOYMENT PLAN

### Build process

1. Install from the committed lockfile on a clean supported Node.js runtime.
2. Run key parity, type-check, lint, unit, integration, Playwright, and compatible Spectron suites.
3. Run Next.js static export to `out/`.
4. Bundle Electron main/preload with `tsup` into `dist/`.
5. Verify `sql.js`/FFmpeg WASM, workers, fonts, icons, licenses, and migrations.
6. Package with `electron-builder` on native CI runners:
   - **Windows:** NSIS `.exe`, x64, with install/uninstall and update metadata.
   - **macOS:** `.dmg` for x64 and arm64; optionally a universal artifact only if size/runtime testing justifies it.
   - **Linux:** x64 `.AppImage`, `.deb`, and `.rpm`.
7. Smoke-test on clean VMs; generate SHA-256 checksums and an SBOM.
8. Publish a draft GitHub Release; promote only after manual release checklist approval.

Avoid cross-building signed deliverables. Exclude `.env`, keys, caches, unsafe source maps, development URLs, and user data.

### Code signing

Signing is optional but recommended. Windows uses Authenticode; macOS uses Developer ID, hardened runtime, notarization, and stapling; Linux receives checksums and optional signed repository metadata.

Unsigned MVP notes must explain warnings and checksum verification. Signing credentials remain outside the repository and pull-request jobs.

### Auto-update

`electron-updater` reads GitHub Releases with backoff and reports through validated IPC. Updates require clear consent/restart; generation/recording blocks restart. Failure keeps the current version and offers manual recovery. Back up before forward-only migrations.

### Release workflow

- Merge through protected `main`; use semantic versions and conventional, user-facing changelog entries.
- Tag `vX.Y.Z` only after CI and release checklist pass.
- Build in GitHub Actions protected environments; require approval for signing/publishing.
- Publish release candidates, promote identical artifacts without rebuilding, monitor 24–48 hours, and pause metadata/publish a fix if needed.

---

## 9. DOCUMENTATION PLAN

### User documentation

`README.md` is bilingual or links prominently to `docs/ar/README.md` and `docs/en/README.md`. It covers the value proposition, local-first/BYOK model, verified OS support, installation warnings, first-run setup, provider-key creation links, generation workflow, Eye Simulator interpretation, video permissions, data location, backup/export/import, updates, troubleshooting, privacy, and security reporting. Screenshots show both Arabic RTL and English LTR on actual packaged builds and contain no real user/API data.

Additional guides:

- `docs/ar/getting-started.md`, `docs/en/getting-started.md`
- `docs/ar/privacy-security.md`, `docs/en/privacy-security.md`
- `docs/ar/troubleshooting.md`, `docs/en/troubleshooting.md`
- `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE`

### Developer documentation

- Root `CONTRIBUTING.md`: prerequisites, architecture, commands, tests, provider mocks, release process, RTL/accessibility expectations.
- `docs/architecture.md`: process boundaries, trust model, data flow, custom protocol/header strategy, database lifecycle, AI pipeline, and ADR links.
- `docs/database.md`: schema, migration rules, backup/restore, query conventions.
- `docs/ai-providers.md`: adapter contract, streaming normalization, token accounting, prompt/schema versioning, test fixtures.
- `docs/testing.md`: unit/integration/E2E/manual matrices and QA report requirements.
- JSDoc documents public contracts and security-sensitive invariants; TypeDoc publishes contributor API reference for preload types, IPC schemas, provider adapters, database services, and orchestrator events. Comments should explain enduring constraints, not restate code.

### Contributor API documentation

Document each contextBridge method and event with input/output schema, process owner, failure codes, cancellation behavior, and security restrictions. Provider-adapter documentation includes the exact `AIProvider` contract, model capability metadata, normalized usage result, retry classification, and a template for adding a provider without bypassing orchestration.

### Changelog

Maintain `CHANGELOG.md` in Keep a Changelog format with **Added, Changed, Fixed, Security, Deprecated, Removed** sections per semantic version. User-visible entries appear in Arabic and English release notes. Database migrations, minimum OS changes, update caveats, and security fixes are always explicit; internal refactors are omitted unless they affect contributors.

---

## 10. SUCCESS METRICS

VeriPitch should collect no analytics by default. Product telemetry, if introduced, is **explicit opt-in**, privacy-preserving, documented, and technically incapable of collecting proposal text, portfolio text, API keys, video, or provider prompts/responses. GitHub and release-platform aggregate metrics are preferred.

| Horizon | Targets | Interpretation |
|---|---|---|
| First 30 days | 300 GitHub stars; 500 total release downloads; ≥60% install-to-first-proposal completion from opt-in/manual survey data; fewer than 5% crash/blocker reports per download cohort | Validate installation, trust, and core value—not vanity reach alone. |
| First 90 days | 1,000 stars; 2,500 cumulative downloads; Discord/community space with 300 members; 10 external contributors; median issue first response <48h | Demonstrate a sustainable open-source feedback and contribution loop. |
| First 180 days | v2.0 shipped; 7,500 cumulative downloads; 25 contributors; at least two additional community-maintained languages; documented provider/plugin contribution path | Prove extensibility and multilingual community ownership. |

### Core KPIs

- **Acquisition:** release downloads by OS/version, GitHub stars/forks, README-to-download conversion where GitHub data permits.
- **Activation:** first valid API connection and first completed proposal; measured only through opt-in aggregate telemetry or voluntary onboarding survey.
- **Reliability:** crash-free sessions, generation completion rate, update success rate, corrupted-database incidents, median recovery time.
- **Performance:** cold startup p50/p95, application overhead per generation, memory p95, artifact size.
- **Quality:** proposal retry/regenerate rate, Eye Simulator usefulness rating, Arabic/English satisfaction parity, accessibility defects.
- **Community:** active contributors, merged external pull requests, issue response/resolution time, translation coverage, Discord active members.
- **Trust:** security reports, secret-exposure incidents (**target: zero**), privacy complaints, percentage of releases with signed artifacts.

The primary MVP success criterion is not maximum generation volume; it is whether a new freelancer can safely install VeriPitch, understand the BYOK/local-first model, connect a key, generate and inspect a credible proposal in under 90 seconds, recover from failures, and retain full control of their data without paying VeriPitch.
