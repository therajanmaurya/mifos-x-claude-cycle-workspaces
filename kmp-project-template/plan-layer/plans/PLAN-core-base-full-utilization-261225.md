# PLAN-core-base-full-utilization-261225: Every core-base capability proven end to end by a feature

| Field | Value |
|-------|-------|
| ID | core-base-full-utilization-261225 |
| Status | **Draft** (starts after PR #353 / KMPPT-121 merges) |
| Priority | P0 |
| Scope | `core/CAPABILITIES.yaml` + `scripts/product-health` · `feature/**` showcases · `core-base/{store,ui,designsystem,security,platform,sync,network,common}` (prove or retire) · docs + training corpus |
| Created | 2026-12-25 |
| Prerequisites | KMPPT-121 (one read idiom + capability map, PR #353) merged |
| Effort | 9 phases (P0–P7 platform, P8 product = 10 feature stories) |
| Delivery | **ONE PR for the whole epic** (user decision 2026-12-25) — phases are commits/stories inside it, each commit leaving the branch green; the template `dev` branch receives the epic as a single merge |
| Jira | Epic [KMPPT-122](https://mifosforge.jira.com/browse/KMPPT-122) · phases: KMPPT-123 (P0) · KMPPT-124 (P1) · KMPPT-125 (P2) · KMPPT-126 (P3) · KMPPT-127 (P4) · KMPPT-128 (P5) · KMPPT-129 (P6) · KMPPT-130 (P7 clean build) · KMPPT-131..140 (P8 Money Toolkit F1–F10) |

---

## Problem statement

PR #353 fixed the READ half: every ViewModel derives on `ScreenDataStream`, and the capability map
(`core/CAPABILITIES.yaml`, 65 rows) proves each listed capability has a caller. But the map is one row
per MODULE where core-base is richest, so a module reads "showcased" while most of its public API has
no consumer anywhere. Measured 2026-12-25 on `feat/stream-idiom-one-way` @ 08f9752d (public symbols in
`core-base/*/src/commonMain`, matched as whole words against `feature/**`, `core/**`, `cmp-*`):

| core-base module | public | used by a feature | used only by core/cmp | unused anywhere |
|---|---:|---:|---:|---:|
| store | 345 | 149 | 81 | 115 |
| designsystem | 340 | 93 | 62 | 185 |
| ui | 230 | 82 | 59 | 89 |
| network | 145 | 27 | 58 | 60 |
| security | 121 | 26 | 49 | 46 |
| platform | 50 | 8 | 18 | 24 |
| sync | 47 | 18 | 10 | 19 |
| common | 42 | 6 | 7 | 29 |

(The scan is regex-based and counts some members, so the absolute numbers are approximate; the
capability-level findings below were each confirmed by a direct `grep -rlw`.)

A core-base design nothing calls is weight for every fork AND teaches the generators nothing — the
training corpus is folded from the template, so an unproven API is an API `/kmp-implement` never emits.
The template's own rule already says it: a sample nothing invokes is a dead sample.

**Goal:** every public core-base capability either has a feature that exercises it end to end
(ViewModel → screen → test → golden → doc Note) or is removed from core-base. No third state.

---

## Confirmed zero-caller capabilities (the backlog)

Each item: `grep -rlw` over `feature/**` = 0 AND over `core/**` + `cmp-*` = 0, unless noted.

**core-base/store — mutation half**
- `BatchSubmitHandler` + `BatchSubmitMode.{AllOrNothing,Independent}` + `BatchResult`
- `FormDraftRepository` · `SavedFormDraft` · `FormDraftSlot` · `FormDraftJson` (resume an abandoned form; distinct from `DraftSubmitHandler`, which IS used 11×)
- `mutation/conflict`: `ConflictReport` · `ConflictStrategy.{ServerWins,LastWriteWins,Merge,ClientWins}` · `ConflictInbox` (Room impl exists, no consumer)
- `scope/`: `OwnerScopedStore` · `OwnerKeyedStore` · `OwnerScope` · `CurrentOwner`
- `push/`: `PushStoreAdapter` · `PushEvent` · `PushMergeStrategy`
- `ScreenWithMutationStream` · `FreshnessBands` · `IdempotencyKey` · `StoreRegistry`

**core-base/ui**
- `RefreshableScreenContent` · `ScreenStateCta` · `SubmitButton` / `MutationAction`
- `DraftSavePrompt` · `DraftResumeBanner` · `FormDraftBanner` (one reference from `core/data`, no screen)
- `DataFreshnessIndicator` · `KptConnectivityBanner` (drawn once by `RootNavScreen`, never by a feature)
- `GestureDetector.kt`: `detectLongPressGesture` · `detectDoubleTapGesture` · `detectMultiTapGesture`
- `nav/`: `composableWithSlideTransitions` · `composableWithRootPushTransitions` (the Transition Gallery shows them; no real route uses them)

**core-base/designsystem** (185 of 340 unused — the largest hole)
- `layout/`: `AdaptiveListDetailPaneScaffold` · `AdaptiveNavigableSupportingPaneScaffold` · `AdaptiveNavigationSuiteScaffold` · `KptGrid` · `KptMasonryGrid` · `KptFlowRow` · `KptFlowColumn` · `GridConfiguration` · `BreakpointConfiguration` · `ContentWidth`
- `component/`: `KptLargeTopAppBar` · `KptCenterAlignedTopAppBar` · `BounceAnimation` · `KptAnimationSpecs`
- `core/`: the component DSL — `ComponentRegistry` · `ComponentFactory` · `ComponentRenderer` · `ComponentVariant` · `ComponentState(Holder)` · `ComponentConfiguration(Scope)` · `ComponentDsl` · `ComponentTheme` · `ComponentColors` · `ComponentElevation` · `KptColorSchemeBuilder` · `KptElevationBuilder` — **no consumer, no doc Note; candidate to retire**

**core-base/security** — `feature/applock` imports NONE of it (it goes through `core/model` + `core/data`; the gate lives in `cmp-navigation`)
- `SecureAuthManager` · `FailedAttemptTracker` · `AttemptLedger` / `InMemoryAttemptLedger` / `VaultAttemptLedger` · `PasscodeHasher` · `SensitiveString` · `TamperDetector` · `BiometricKeyBinding` · `SecurityState` / `LocalSecurityState` · `SettingsVaultStore`
- Wired only in `cmp-navigation`/`core/data`, no feature surface: `SecurityGate` · `SessionManager` · `BiometricAuthenticator` · `DeepLinkValidator`

**core-base/platform** (CAPABILITIES already says `share` + `system-intents` are api-only)
- `ShareManager(Impl)` · `LocalShareManager` · `shareFile` / `shareUrl` · `UrlLauncher(Impl)` · `launchInBrowser` / `canLaunch` · `IntentManager(Impl)` · `openAppSettings` · `LocalPdfManager` · `MimeType`
- Wired in `cmp-navigation`, never triggered by a feature: `AppReviewManager` (`promptForReview`) · `AppUpdateManager` (`checkForAppUpdate`)

**core-base/sync** (beyond the bills reminder that uses `WorkScheduler` 3×)
- `schedulePeriodic` · `schedulePeriodicData` · `enqueueUniqueData` · `observeWork` · `cancelWork` · `WorkConstraints` · `WorkNetwork` · `PeriodicSpec` · `UniqueWorkPolicy` · `Notifier` / `notifyNow` / `schedulePeriodicNotification`

**core-base/network**
- Runtime config: `NetworkConfigRepository` · `NetworkConfigStore` / `SettingsNetworkConfigStore` / `InMemoryNetworkConfigStore` · `NetworkConfigOverrides` · `effectiveUrl` / `effectiveFor`
- `AuthProviders`: `basicCredentialsProvider` · `bearerTokensProvider` · `bearerRefresh` · `digestCredentialsProvider` (CAPABILITIES: `network-auth-header-showcase` api-only)
- `DynamicBaseUrlPlugin` is installed in `core/network`; no screen ever switches a base URL
- `HttpTimeouts` · `NetworkError` · `activeWebCorsRelay` / `fallbackToDirect`

**core-base/common**
- `Parcelize` / `Parcelable` / `Parceler` / `TypeParceler` / `IgnoredOnParcel` and the `Parcel` read/write actuals
- `toBase64` / `fromBase64(OrNull)` / `toBase64DataUri` / `fromBase64DataUri(OrNull)` / `extractMimeTypeFromDataUri`

**core-base/observability** — `CrashReporter.recordMessage` · `setUser` · `ConsoleCrashReporter`
**core-base/datastore** — `putJson` / `getJsonOrNull` · `flushNow`
**core-base/database** — `RawSqlConnection` / `withRawConnection` · `FetchedAtEntity`
**core-base/crypto** — `hmac` · `DecryptFailure` / `FieldDecryptException`

---

## Design principles (carry over from KMPPT-121)

1. **Prove in an existing demo, not a new "kitchen sink".** Each capability lands where a real app
   would need it (table below). A showcase that only exists to call the API is a dead sample again.
2. **Prove or retire — never "api-only" without an owner.** `api-only` stays legal only with a
   `reason:` AND a `planned_in: <phase>`; after this epic the only legal `api-only` rows are the ones
   the template structurally cannot show (no login).
3. **Stream idiom holds.** New reads derive on `ScreenDataStream`; new writes go through
   `SubmitHandler` / `DraftSubmitHandler` / `BatchSubmitHandler`; `vm-stream-idiom.sh` must stay green.
4. **Feature-layer boundary holds.** `feature-layer-boundary.sh` FB-1..3 stay green — features reach
   core-base through `core/` repositories and the UI/designsystem modules only.
5. **Every showcase ships its proof:** desktopTest (ViewModel + screen), a Roborazzi golden for new
   `@Preview`s (recorded on Linux via the record-goldens workflow — never on a Mac), a `## Notes` /
   `## Significance` paragraph on the module's tree page, and a FEATURE_AUTHORING recipe when the
   pattern is reusable.
6. **Docs refresh + corpus retrain in the same change.** `scripts/docs/refresh.sh` per PR; one
   `/kmp-project-template-retrain` after the epic so the generators learn every new showcase.
7. **Template-only.** `core-base` and `feature/` demos are template-owned; nothing here touches a fork.
   Forks adopt through `/kmp-project-template-sync` afterwards.

---

## Phases (one child story each; all land in the single epic PR)

### Phase 0 — Make the gap measurable (`capability-coverage` v2)
- `core/CAPABILITIES.yaml`: one row per **public capability**, not per module. Target ≈ +40 rows for
  core-base (store 10→~22, designsystem 2→~10, ui 6→~14, security 3→~9, platform 6→~9, sync 2→~5,
  network 1→~5, common 1→~3). Each row keeps `need → module → entry → symbol → showcase(s) → status`.
- `capability-coverage.sh` **CAP-6**: every public top-level type/function under
  `core-base/*/src/commonMain` is claimed by a row's `symbol:` or `also_covers:` list, or by an
  explicit `core/CAPABILITIES.yaml#internal_surface:` glob (DI modules, actuals, KSP targets). Unclaimed
  → FAIL. **CAP-7**: `api-only` requires `reason:` + `planned_in:`; `planned_in` must name an open phase.
- New product-health check `core-base-utilization.sh`: the measurement above as a script
  (`--report` prints the table; `--check` fails if any `showcased` row's showcase file no longer
  references the symbol). Canary RED/GREEN.
- Docs: `docs/architecture/CAPABILITIES.md` regenerated; `PROJECT_TREE` unchanged.
- **Exit:** CAP-6 lists exactly the backlog above as `api-only + planned_in`; nothing silent.

### Phase 1 — Store mutation half (`core-base/store` + `core/store` + 3 demos)
| Capability | Home | End-to-end proof |
|---|---|---|
| ✅ `BatchSubmitHandler` (Independent) | **bills** — "Mark N bills paid" multi-select | slice 1 (PR #354) — per-item outcome toast; offline → outbox |
| ✅ `FormDraftRepository` + `FormDraftBanner` | **loans** — add loan form, Save & exit | slice 2 — resume-only DRAFT via `FormDraftSlot`; Resume / Discard banner |
| ✅ Conflict strategies + `ConflictInbox` + `ConflictReport` | **cloudtodo** | already showcased before P1 (row `conflict-inbox`) |
| ⏭ `PushStoreAdapter` + `PushEvent` + `PushMergeStrategy` | **cloudtodo** — realtime channel → `MutableStore` | moved to F8 Money Toolkit cloud sync (KMPPT-138); `push-store` stays `api-only` until then |
| ✅ `IdempotencyKey` + `DeleteSync` | **cloudtodo** update / delete | slice 4 — `Idempotency-Key` header, same key on offline replay; delete-sync with its own bookkeeper |
| ✅ `OwnerScopedStore` + `CurrentOwner` | **profile** Demo account card picks the owner; **cloudtodo** My todos list is owner-partitioned | slice 5 — `DemoAccountStore` → `DemoAccountRepository` → `provideCurrentOwner`; `@StoreProvider(scope = Owner)` list store |
| ✅ `FreshnessBands` + `DataFreshnessIndicator` | **rates** header | already showcased before P1 (row `freshness-bands`) |
| ✅ `ScreenWithMutationStream` | **watchlist** remove | slice 3 — `createScreenWithMutation(readStream = …)` overload; one `CombinedState` |
- **Exit:** every row above `showcased` (push-store deferred to F8 by design); store module tree Note updated; `CORE_BASE_STORE.md` surface anchors move on retrain.
- **Status 2026-12-25:** Phase 1 complete except the deferred push-store row — 9/10 rows showcased on PR #354 (slices 1–5).

### Phase 2 — UI half (`core-base/ui`)
| Capability | Home | Proof |
|---|---|---|
| ✅ `RefreshableScreenContent` | **currency-rates** rates list | P2 slice 1 (PR #354) — pull → `RatesAction.Refresh`; per-card banner suppressed; UI test swipes the list |
| ✅ `SubmitButton` (+ `enabled` gate, in-flight progress) | **loans · bills · alerts** forms | P2 slice 3 — hand-wired `Button` removed in all three; product-health `submit-button-usage.sh` SB-1 fails the hand-wiring class |
| ✅ `ScreenStateCta` | **macro** per-card empty → "Pick another country" | P2 slice 2 — framework `DefaultEmptyContent` slot with CTA to the picker |
| ✅ `DataFreshnessIndicator` | **rates** aggregate refreshing banner | P2 slice 4 — one banner over worst-of-4; per-card banners suppressed |
| ✅ `sharedElementModifier` + `KptSharedTransitionLayout` | **loans** row title → detail title | P2 slice 5 — host wraps the root NavHost; nav helpers provide the visibility scope |
| ✅ `KptConnectivityBanner` per screen | root shell (already showcased) | row `connectivity-banner` was already `showcased` |
| ✅ Gesture detectors | **bills** long-press (slice P1-1) | row `gestures` showcased in Phase 1 |
| ✅ `composableWith*Transitions` | every feature graph | already in use; now also provide `LocalAnimatedVisibilityScope` |
- **Exit:** `core-base/ui` unused-anywhere → 0 or retired.
- **Status 2026-12-25:** Phase 2 complete — every `core-base/ui` capability row is `showcased` (PR #354, slices P2-1..P2-5).

### Phase 3 — Designsystem: adaptive layouts + retire the component DSL
| Capability | Home | Proof |
|---|---|---|
| ✅ `AdaptiveListDetailPaneScaffold` | **loans** list hosts the detail pane on an expanded window (≥ 840dp); compact/medium still push the route | `PersonalLoansListScreenUiTest` in-pane selection (P3-2) |
| ✅ `AdaptiveNavigableSupportingPaneScaffold` | covered under `adaptive-panes` `also_covers` (macro keeps its independent-cards layout; a supporting pane added no information there) | — |
| ✅ `AdaptiveNavigationSuiteScaffold` | root shell: `KptRootScaffold` adopts it (bar ↔ rail ↔ drawer by width); hand-rolled bar/rail switch removed; `app-shell.yaml#bottom_navigation.adaptive` | `KptForkRootScaffoldUiTest` (P3-3) |
| ✅ `KptGrid` / `KptFlowRow` | **home** tools grid + **calculators** comparison scenarios (`KptGrid`, span 4 → 1/2/3 per row); rate-history + bills chips on `KptFlowRow` (+ new `rowSpacing`) | `KptFlowRowUiTest` row-spacing, home + comparison grid tests (P3-1) |
| — `KptLargeTopAppBar` / `KptCenterAlignedTopAppBar` | not a `CAPABILITIES.yaml` row (never api-only); left as-is | — |
| ✅ `BounceAnimation` / `RevealAnimation` / `KptAnimationSpecs` | **bills** summary hero bounces on total change; **loans** detail pane reveals per selection | bills hero UI test (P3-4) |
| ✅ Component DSL (`KptComponent` … `ComponentRegistry`) | **keep as a fork seam** (status `seam`): contract half = how a fork authors a component (CONSUMPTION §5); registry/renderer half = config-driven UI forks. Retiring = core-base public-signature removal (ARCH-VERSION-FREEZE) → deferred to a fork need / next major | `capability-coverage.sh` CAP-3 reason |
- **Exit:** every designsystem row resolved (4 showcased, 1 seam). `core-base-utilization` still WARNs on the remaining P4–P6 rows.
- **Status 2026-12-25:** Phase 3 complete (PR #354, slices P3-1..P3-4).

### Phase 4 — Security: applock rebuilt on core-base/security
- `feature/applock` consumes the primitives directly through `core/data/applock`: `PasscodeHasher`
  (replace any local hashing), `FailedAttemptTracker` + `AttemptLedger` → lockout countdown UI
  (`remainingLockoutMillis`), `SecureAuthManager` as the single entry (`onAuthSuccess`/`onAuthFailure`),
  `BiometricAuthenticator` + `BiometricKeyBinding` → "Unlock with biometrics" toggle, `SensitiveString`
  for the passcode buffer (`scrubMemory`), `SecurityState`/`LocalSecurityState` observed by the gate,
  `TamperDetector` surfaced in **Settings → Privacy** ("device compromised / debugger attached" notice),
  `SettingsVaultStore` as the vault.
- `SessionManager` timeout visible: **settings** "lock after N minutes" writes `SecurityPolicy`.
- Tests: desktopTest for lockout ladder, wipe-after-N, biometric fallback; goldens for lockout state.
- **Exit:** `feature/applock` imports `kpt.core.base.security.*`; security unused-anywhere → 0.
- **Status 2026-12-25:** P4-1 landed (PR #354) — `AppLockController` over `FailedAttemptTracker` + `SecureAuthManager` + `SecureWiper` + `SensitiveString`; lockout ladder with live countdown, wipe-after-N with a setup notice; `passcode-lockout` + `secure-wipe` → showcased. `PasscodeHasher` deliberately NOT adopted: the vault wraps the data key with the passcode (PBKDF2), a stored hash would weaken it. Session timeout already showcased by `SecurityGate` (`session` row). P4-2 landed — `core/data/security` `DeviceIntegrity` port (`TamperDeviceIntegrity` over `TamperDetector`, `@RepositoryBinding`), `SettingsViewModel.deviceIntegrity` snapshot, `PrivacySheet` `DeviceIntegrityNotice` (rooted / debugger, error container, 20 locales), `PrivacySheetUiTest`; `tamper-detection` → showcased. **Phase 4 complete** — every `core-base/security` row is showcased or deliberately declined (`PasscodeHasher`, see above).

### Phase 5 — Platform · sync · network · common
| Capability | Home | Proof |
|---|---|---|
| `ShareManager` (`shareText`/`shareFile`), `UrlLauncher`, `IntentManager.openAppSettings`, `MimeType` | **loans detail**: share schedule (text + CSV file), open lender URL; **settings → Privacy**: open app settings | loans detail is design-ledger-gated → land via `/kmp-implement` against its preview (KMPPT-121 left `share` api-only for this reason) |
| `AppReviewManager.promptForReview` | **bills** after the 3rd successful save (`core/datastore` counter) | test: prompt fires once |
| `AppUpdateManager.checkForAppUpdate` | **settings → About** "Check for updates" | `UpdateOutcome` rendered |
| `schedulePeriodic(+Data)`, `observeWork`, `cancelWork`, `WorkConstraints`, `Notifier` | **alerts**: periodic price-alert evaluation worker, status chip from `observeWork`, `notifyNow` on trigger | desktopTest with fake scheduler |
| `NetworkConfigRepository` + `NetworkConfigOverrides` + `DynamicBaseUrlPlugin` | **settings → Developer**: server picker (prod/staging/custom) switches the `main` access point at runtime | test: `effectiveUrl` changes, client re-targets |
| `AuthProviders` (basic / bearer / digest) | **fineract** demo endpoint gets a "Sign in to sandbox" card using `basicCredentialsProvider`; `CAPABILITIES#network-auth-header-showcase` → showcased | test |
| `HttpTimeouts` / `NetworkError` | surfaced through `ForkErrorMapper` copy | test |
| `Parcelize` | **calculators** loan-comparison wizard state survives process death (Android) | androidHostTest |
| base64 helpers | **profile** avatar as data URI in datastore | test; or retire if judged not template-worthy |
| `CrashReporter.recordMessage` / `setUser` | `onFirstContent` breadcrumbs in loans; `setUser` on profile switch | test via `RecordingCrashReporter` |
| `putJson`/`getJsonOrNull`, `flushNow` | **profile** preferences blob | test |
| `RawSqlConnection`, `FetchedAtEntity`, `hmac` | internal: claim under `internal_surface:` or retire | — |
- **Exit:** platform/sync/network/common/observability/datastore/database/crypto unused-anywhere → 0.
- **Status 2026-12-26:** Phase 5 (KMPPT-128) delivered as a debug-only Settings → Developer tools screen plus feature wiring. Showcased: `raw-sql` (`RoomDatabaseMaintenance`), `network-auth-header-showcase` (`SandboxFineractSession`), `runtime-network-config` (`NetworkConfigServerSwitcher` server picker), `system-intents` (Privacy → Open system settings), `share` (loan detail Share → `ShareManager.shareText`), `notifier` (`BillNotificationGateway` through the façade). Retired `base64-images` (`ImageExtension.kt` removed). Two reasoned remainders: `parcelize` stays api-only (the wizard's process-death resume is already met by the stronger `DraftSubmitHandler`, every calculator is VM-backed with no `SavedStateHandle`; a faithful `@Parcelize` showcase would duplicate `DraftSubmitHandler` or need a template-owned `SavedStateHandle` on `BaseViewModel` — see the sharpened `parcelize` reason), and `push-store` stays deferred to F8 (KMPPT-136, no live realtime source). All six showcases carry desktop tests; product-health 0 FAIL / 2 baseline WARN throughout; capability-coverage green.

### Phase 6 — Close the loop
- `core-base-utilization.sh --check` green; `capability-coverage.sh` CAP-1..7 green; zero `api-only`
  rows without a structural reason (`no login` is the only one expected to remain).
- `scripts/docs/refresh.sh` + `doc-audit.sh` complete; FEATURE_AUTHORING gains the recipes
  (batch submit · form-draft resume · conflicts · push · owner scope · adaptive panes · applock primitives).
- `/kmp-project-template-retrain` (plain, no dev pin) folds the corpus; TTD gates green.
- Forks: `/kmp-project-template-sync` field-officer, mifos-mobile, mbs forks (tracked outside this epic).
- **Status 2026-12-26 (KMPPT-129):** the in-PR half is complete — `capability-coverage` green (CAP-1..7; every `api-only` row carries a `planned_in`, so no bare gap), `core-base-utilization` down to the two reasoned/deferred rows (`parcelize` KMPPT-134, `push-store` KMPPT-136); `scripts/docs/refresh.sh` clean; `FEATURE_AUTHORING.md` gained the "Cross-cutting recipes" table (submit · form-draft resume · batch submit · conflicts · owner scope · push (pending) · adaptive panes · on-device security), each pointing at its `core-base/*/CONSUMPTION.md` and shipped demo. **Deferred to post-merge by design:** the `/kmp-project-template-retrain` plain fold anchors to the canonical merged ref (`upstream/dev`, RE2E-9) — it cannot certify this epic's code until the PR merges, so running it now would fold the wrong (unmerged) state; it runs once #354 lands. Fork syncs were always scoped outside this epic.

### Phase 7 — Clean build on every platform: zero warnings, zero `@Suppress` (KMPPT-130)
Inventory measured 2026-12-25 @ 08f9752d with `./gradlew --warning-mode all` (configuration phase) and a
grep over `*.kt` / `*.kts`:

**Configuration-phase warnings (every build, every platform)**
- `Unused Kotlin Source Sets` — "The Kotlin source set `androidDemo` was configured but not added to any
  Kotlin compilation", raised once per KMP module (15 modules). Source: the kmp-product-flavors plugin
  (`io.github.mobilebytelabs.kmp-product-flavors` 2.10.0) applied through `KMPFlavorsConventionPlugin`
  creates per-flavor Android source sets that no compilation depends on. Fix at the plugin (template-first:
  mobilebytelabs library), fall back to the convention plugin wiring `dependsOn` or not creating the set.
- `NPM dependencies are declared in Gradle dependency scopes` (KGP deprecation) —
  `core-base/database/build.gradle.kts` wraps `npm("sqlite-wasm-worker", …)` / `npm("sql-js-worker", …)` in
  `implementation(...)` for `jsMain` and `wasmJsMain` (4 lines). Fix: bare `npm(...)`.
- `ReportingExtension.file(String)` deprecated, removed in Gradle 10 — raised while configuring
  `:cmp-android`; caller is a plugin (trace with `-Dorg.gradle.deprecation.trace=true`), fix or bump it.
- `ReportingExtension.file` caller (traced): `io.gitlab.arturbosch.detekt.DetektPlugin.apply` — detekt
  1.23.8 via `DetektConventionPlugin`. Fix = bump detekt to a Gradle-10-ready release (2.x) and re-baseline
  `config/detekt/detekt.yml`; no template code change.
- Kotlin compile warnings, full multi-platform run (Android prodDebug + unit tests, desktop + tests, wasmJs,
  js, iosSimulatorArm64; BUILD SUCCESSFUL 4m45s, 3602 tasks): **14 sites**, each a code fix, never a
  `-Xsuppress`/`-nowarn` flag:
  - 9 × deprecated kermit `Logger.w/d(withTag, throwable, message)` tag-first overload → throwable-first +
    named `tag` — all in `core-base/security`: `DeepLinkValidator.kt:57`, `FailedAttemptTracker.kt:58,61`,
    `SecureVault.kt:278`, `SecureWiper.kt:35`, `SecurityGate.kt:80`, `SessionManager.kt:45,66,78`.
  - 5 × unused return value: `core-base/store/.../mutation/DefaultMutationGateway.kt:104` (`runCatching`),
    `core-base/store/.../submit/OfflineSubmitSyncer.kt:186` (`invoke`), `core/ui/.../input/RevealSwipe.kt:181,193`
    (`invoke` coerced to Unit), `feature/applock/.../ui/AppLockScreen.kt:99` (`runCatching` coerced to Unit).

**`@Suppress` sites: 79 files** — every one is removed by fixing the cause (or, for a detekt rule whose
threshold is genuinely wrong for the template, by changing `config/detekt/detekt.yml` once, documented):
`UNCHECKED_CAST` 22 · `@file:Suppress("MatchingDeclarationName")` 17 (+3 combined with
`ktlint:standard:filename`) · `unused` 10 · `UnusedParameter` 9 · `DEPRECATION` 5
(`core/ui/.../RevealSwipe.kt`, `core-base/security/.../BiometricAuthenticator.kt` androidMain,
`core-base/datastore/.../SecureSettingsFactory.kt` androidMain, `SecureSettingsMigrationTest.kt` ×2) ·
`UNUSED_PARAMETER` 3 · `SENSELESS_NULL_IN_WHEN`/`USELESS_CAST` 3 · `FunctionOnlyReturningConstant` 3 ·
detekt complexity (`LongMethod`, `CyclomaticComplexMethod`, `LongParameterList`, `ReturnCount`,
`NestedBlockDepth`, `MaxLineLength`, `TooManyFunctions`, `MagicNumber`) 12 · the rest 1–2 each
(`UnusedReceiverParameter`, `UnusedPrivateProperty`, `UNUSED_VARIABLE`, `ModifierComposable`,
`USELESS_IS_CHECK`, `UnstableApiUsage`, `TooGenericExceptionCaught`, `SwallowedException`,
`SpreadOperator`, `ExplicitGarbageCollectionCall`, `CAST_NEVER_SUCCEEDS`, `ktlint:standard:class-naming`).
Deprecated-API replacements (the 5 `DEPRECATION` sites) are the priority: each is a platform API the
template still calls after its replacement shipped.

**Lock it in**
- `warningsAsErrors=true` in CI (the convention plugin already reads the property;
  `build-logic/.../KotlinAndroid.kt`), so a new warning fails the Quality Gate.
- Product-health check `suppress-free.sh`: FAIL on any `@Suppress` / `@file:Suppress` in `core-base/**`,
  `core/**`, `feature/**`, `cmp-*/**`, `build-logic/**`, `tools/**` without a `// suppress-waiver: <reason>`
  on the line above; WARN on `-Xsuppress-warning`/`-nowarn` in any build file. Canary RED/GREEN.
- `scripts/ci/` or `Quality Gate` gains a "Clean build" job: `--warning-mode fail` for Gradle deprecations.
- **Exit:** `./gradlew --warning-mode fail assembleProdDebug compileKotlinDesktop compileKotlinWasmJs
  compileKotlinJs compileKotlinIosSimulatorArm64 <test compiles>` finishes with 0 `w:` lines and 0 Gradle
  deprecations; `grep -r '@Suppress' --include=*.kt` over the module trees returns only waivered lines.

### Phase 8 — The product: a professional fintech **Money Toolkit** (KMPPT-131..140)

The demos today are archetype proofs, not an app anyone would ship. The template's own description
("App Toolkit — a money toolkit: loans, bills, rates, calculators") is the product; this phase builds it
properly, and the product features become the HOMES for every capability in Phases 1–5 (the per-phase
"home" columns above are read through this map). Users are Mifos' financial-inclusion audience: people
managing cash, one or two loans, bills, a savings goal and a few FX/market numbers — on a phone, often
offline. Same offline-first contract, same `app-profile` white-labelling: a fork keeps the toolkit, rebrands
it, or deletes the features it does not need (each feature stays deletable as a package).

**Information architecture (5 tabs, `app-shell.yaml#bottom_navigation`, rail/drawer by width)**
Home · **Money** (accounts, transactions, budgets) · **Plan** (goals, debts & loans, bills & subscriptions)
· **Markets** (FX, rates, crypto, macro, watchlist, alerts) · **More** (profile & household, security,
sync & backup, settings). Existing features are re-homed, not rewritten: loans/amortization/emi/calculators
→ Plan·Debts; bills → Plan·Bills; crypto/currency-rates/rates/macro/watchlist/alerts → Markets;
cloudtodo → Sync & backup (generalised); profile/settings/applock → More; onboarding stays first-run.

| # | Feature (story) | What it is | New data | core-base it proves (Phase) |
|---|---|---|---|---|
| F1 | **Accounts & net worth** (KMPPT-131) | Manual accounts (cash · bank · mobile wallet · savings · loan), balances, net-worth card on Home with trend sparkline | `accounts`, `balance_snapshots` | `IndependentCardLayout` + `combineScreenStreams` 4-way on Home (read idiom); `FreshnessBands` + `DataFreshnessIndicator`; sparkline from `designsystem/chart` |
| F2 | **Transactions & budgets** (KMPPT-132) | Income/expense ledger with categories, search + filters, monthly budget per category with progress; quick-add from Home; recurring entries created from bills | `transactions`, `categories`, `budgets` | `PagingScreenContent` + search (`emptyIfContent`); `SubmitHandler` quick-add; `BatchSubmitHandler` (bulk categorise / mark cleared, both modes — P1); `SubmitButton`/`MutationAction` (P2); `KptLargeTopAppBar` |
| F3 | **Savings goals** (KMPPT-133) | Goals with target, date, contributions, projected completion; celebrate on reach | `goals`, `goal_contributions` | `FormDraftRepository` + draft prompt/resume banner on the goal form (P1); `AppReviewManager.promptForReview` on first goal reached (P5); `BounceAnimation` |
| F4 | **Debts & loan management** (KMPPT-134) | The existing loan tracker becomes real loan management: payment logging + history, next-due/overdue, snowball vs avalanche payoff planner, extra-payment what-if; amortization + EMI/affordability/comparison calculators live here | `loan_payments`, `payoff_plans` | pure `core/domain` calculators; `AdaptiveListDetailPaneScaffold` loans list+detail (P3); slide transitions list→detail (P2); `ShareManager`/`UrlLauncher` on loan detail (share schedule CSV, lender URL — P5, via `/kmp-implement` against the preview); `Parcelize` for the comparison wizard (P5) |
| F5 | **Bills & subscriptions** (KMPPT-135) | Bills gain a subscriptions view (monthly total, renewal calendar), multi-select mark-paid, reminder worker that fires on time | `subscriptions` (or `bill_reminders.kind`) | `BatchSubmitHandler` mark-N-paid (P1); `schedulePeriodic` + `WorkConstraints` + `Notifier.notifyNow` + `observeWork` status chip (P5); `KptGrid` calendar |
| F6 | **Markets** (KMPPT-136) | FX converter + rates + crypto + macro + watchlist + price alerts under one tab with consistent cards; live prices where the source streams | — | `PushStoreAdapter` for live crypto quotes (P1); `RefreshableScreenContent` pull-to-refresh (P2); `AdaptiveNavigableSupportingPaneScaffold` on macro (P3); `KptFlowRow` watchlist chips, long-press remove (P2); `ScreenStateCta` empty states |
| F7 | **Insights & reports** (KMPPT-137) | Monthly report: income vs expense, category donut, budget adherence, net-worth trend; export CSV + PDF and share | derived | `designsystem/chart` (`BarGeometry`, `DonutGeometry`, `SparklineGeometry`); `PdfManager` + `ShareManager.shareFile` + `MimeType` (P5); `onFirstContent` analytics (`CrashReporter.recordMessage` breadcrumbs — P5) |
| F8 | **Household & cloud sync** (KMPPT-138) | Multiple profiles (household members), per-owner data, optional cloud backup/sync of all records to the Mifos default Supabase project; cloudtodo generalised into the sync engine demo | `owner_id` on records; sync tables | `OwnerScopedStore` + `CurrentOwner` (P1); conflict strategies + `ConflictInbox` screen (P1); `IdempotencyKey` (P1); `DraftSubmitHandler` offline queue (exists); `KptConnectivityBanner` per screen (P2); `FieldEncryptor` for sensitive fields (exists in core) |
| F9 | **Security, privacy & documents** (KMPPT-139) | App lock on the real primitives (P4), biometric unlock, session timeout, tamper notice; a Documents vault for receipts / loan agreements attached to transactions and loans, encrypted at rest | `documents` | all of Phase 4; `PdfManager`/`MimeType`/`IntentManager.openAppSettings` (P5); `SecureSettingsFactory`; `DeepLinkValidator` on document deep links |
| F10 | **Professional shell & polish** (KMPPT-140) | The 5-tab IA, adaptive shell, consistent cards/typography/spacing from tokens only, every screen's loading/empty/error/offline state from `ScreenStateDefaults`, refreshed onboarding, demo data for screenshots, accessibility, all strings localized | — | `AdaptiveNavigationSuiteScaffold` in `KptRootScaffold` (P3); `KptCenterAlignedTopAppBar`; `composableWithRootPushTransitions` onboarding (P2); Settings → Developer server picker on `NetworkConfigRepository` + `DynamicBaseUrlPlugin` (P5); About → `AppUpdateManager` (P5) |

**Rules for the product work**
- Idea-first: each F-story is materialised as an idea-layer feature (`/idea-plan-add` → enrich → render)
  before `/kmp-implement`; the preview is the design SoT (RULE-UI-SOURCE-001), and loans detail already has one.
- No hardcoded colour/size/string in `feature/**` (tokens + `strings.xml`; `no-hardcoded-string` and the design-token
  checks stay green); every screen gets compact + expanded goldens, recorded on Linux.
- Each feature remains a deletable package: `module-packages.yaml` rows, `@FeatureDestination`/`@FeatureTab`
  registration, no cross-feature imports (FB-1..3).
- Demo flavour ships seeded data (`demo-data.yaml`) so store screenshots and goldens are meaningful.
- Mifos branding stays white-label: product name/colours from `app-profile`, "Powered by Mifos Initiative" fixed.

---

## Acceptance criteria (epic)

1. `capability-coverage.sh` CAP-6: 0 unclaimed public core-base symbols.
2. `core-base-utilization.sh --report`: "unused anywhere" = 0 for every core-base module; "used only by
   core/cmp" is allowed only for rows tagged `internal_surface`.
3. Every new showcase has desktopTest + golden + tree Note; Quality Gate (Detekt, Spotless,
   Dependency Guard, Kover, Goldens, Demo Convention, Derived files) and the four PR checks green.
4. `vm-stream-idiom.sh`, `feature-layer-boundary.sh`, `apk-size-hygiene.sh` stay green; APK per-device
   download does not grow more than the new demo code itself (re-measure with bundletool).
5. Corpus retrained; `framework-verify-template-training-drift.sh` TTD-1..15 PASS.
6. Clean build on all five platforms: zero Kotlin warnings, zero Gradle deprecations (`--warning-mode fail`),
   zero un-waivered `@Suppress`; `warningsAsErrors=true` in CI.
7. The Money Toolkit ships as a coherent product: 5-tab IA, F1–F10 implemented idea-first with previews, every
   screen with compact + expanded goldens and all four `ScreenState`s, demo data seeded, strings localized, each
   feature still deletable as a package.

## Out of scope
- Login / auth flows (the template has none; `app-server-config` stays `api-only` with that reason).
- Fork syncs (follow-up, per fork).
- Opt-in decisions on structural APK weight (Firebase / Lottie / postgrest / SQLCipher).

## Risks
- **Goldens:** every new/changed `@Preview` needs a Linux record (record-goldens workflow); budget one
  dispatch per phase PR.
- **Component DSL retirement** may be contested — Phase 0 review decides keep-with-consumer vs delete
  before Phase 3 starts.
- **Realtime in cloudtodo** depends on the Mifos default Supabase project (`lwmswhoxvvoagzkqxiyd`)
  having realtime enabled for the todo table; verify in Phase 1 before building on it.
