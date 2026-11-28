**Responsible:** Gabriel Enrique Rodríguez Pinto  
**Platform:** Flutter / Dart  
**Repository:** [Sprint-4-Flutter](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter)  
**Related Java implementation:** [David's Activity drafts](Sprint-4-David-Extra#4-new-feature-activity-drafts)

This page documents My drafts, its local persistence and synchronization strategies, and the before/after evaluation of four optimization strategies. Source implementation, measurements on an Android emulator, and physical-device acceptance are identified separately.

<!-- The three screenshots are stored in the wiki's img/ directory and use seeded test data. -->

## 2. Contribution to the value proposition

ParchApp helps students turn an idea into a coordinated activity. My drafts addresses the earlier step: students may start a plan before knowing its final date, group or location, or while campus connectivity is unavailable.

Students can preserve multiple incomplete plans, select one from a dedicated list, and continue editing it in the existing Details flow. Saving a draft does not publish an activity or invite participants. This separates a private planning intention from a confirmed action that affects other people.

The implementation also reduces avoidable local work when displaying a long list or leaving an unchanged form. The measurements below establish the effects in a controlled test dataset; they do not measure adoption, revenue, reduced abandonment or production-wide performance.

---

## 3. Micro-optimizations: My drafts

### Method and scope

| Experimental condition | Recorded setup |
|---|---|
| Build mode | Flutter `--profile` |
| Device | Android emulator `emulator-5554`, Pixel_10_Pro / `sdk_gphone16k_x86_64`, Android 17 API 37 |
| Dataset | 60 active drafts and 15 published-history records |
| Data isolation | Separate `parchapp-drafts-profiling.sqlite` database; namespace `demo-parchapp/qa-profiler` |
| Network | No production Firebase requests in the measured local scenarios |
| Measurement tools | Dart VM Service Timeline, Flutter `FrameTiming`, `getMemoryUsage` and `getAllocationProfile` |
| Variants | Eight executions: a baseline and an optimized build for each of four strategies |
| Repetitions inside each execution | Snapshot: 10 cold and 100 warm reads; comparison: 10 batches of 400 calls; list: 10 openings with scrolling; autosave: 10 unchanged-form cycles |

The baselines are controlled variants selected using `--dart-define`; they are not presented as historical releases. Each comparison changes the strategy under evaluation. Repeated operations within one execution are not independent device-level trials.

The essential before/after measurements are reported in the table below. Profiler charts and raw exports are retained separately for review and are not embedded in this page. The three screenshots in section 4 illustrate the benchmark interface and the autosave scenario with seeded test data; they do not replace the underlying performance records.

### Results

| Strategy / metric | Baseline | Optimized | Interpretation |
|---|---:|---:|---|
| RAM snapshot: mean warm `load(refresh: false)`, 100 reads | 6.95691 ms | 0.00191 ms | Avoids SQLite queries and JSON decoding on cache hits. This is a repository-read measurement, not total screen loading time. |
| Comparison cache: mean batch of 400 comparisons, 10 batches | 0.7476 ms | 0.7642 ms | No speed improvement observed; retained for temporary interaction state and result reuse. |
| Lazy list: card-build invocations over the recorded scenario | 1,560 | 198 | 87.31% fewer card-build calls; these are cumulative calls, not unique cards. |
| Lazy list: mean opening interval across the initial two frames, 10 openings | 55.484 ms | 28.984 ms | 47.76% lower in the recorded scenario. This is not a first-frame-only measurement. |
| Lazy list: UI build-duration P95 during opening | 22.232 ms | 4.825 ms | Less UI build work in the captured frames; does not by itself establish total frame latency. |
| Lazy list: final live `Card` objects | 62 | 29 | Fewer live card widgets in the captured allocation profiles. |
| Lazy list: final Dart heap usage | 15.47 MiB | 12.83 MiB | One memory snapshot per variant, not a steady-state guarantee. |
| Unchanged-form guard: SQLite saves across 10 clean cycles | 20 | 0 | Prevents unnecessary persistence when the user made no edits. |
| Unchanged-form guard: mean `requestExit()` duration | 24.520 ms | 14.862 ms | 39.39% lower in the recorded scenario. |

The snapshot result concerns warm local reads only. The lazy-list result reflects cumulative widget-build calls and repeated openings; 92 baseline and 72 optimized UI frames were recorded during opening. Memory figures are point-in-time observations. The comparison cache did not improve the measured batch time, and the forced-autosave baseline intentionally changes behavior. These boundaries are retained when interpreting the results.

### Optimization 1: Reuse the local snapshot in RAM

**Source:** `ParchApp-Flutter/lib/features/activities/data/repositories/sqlite_activity_drafts_repository.dart` — `load`, `_cache`.

**Baseline:** `DRAFTS_BYPASS_CACHE=true` makes each read query SQLite and reconstruct the snapshot. **Optimized:** `DRAFTS_BYPASS_CACHE=false` permits reuse when the read does not explicitly request a refresh.

```dart
const bypassCache = bool.fromEnvironment('DRAFTS_BYPASS_CACHE');
if (!refresh && !bypassCache && _cache != null) {
  Timeline.instantSync('activity_drafts.cache_hit');
  return _cache!;
}
```

The database remains the durable source of drafts. This snapshot is an additional in-memory optimization, invalidated after changes; it does not survive process termination.

**Observed limitation:** Opening My drafts also starts background synchronization. Its repository notification can trigger `_readLocal(refresh: true)`, including when no remote request is attempted. Consequently, the first read may use the snapshot while a later background read still accesses SQLite. The warm-read result must not be described as an equivalent reduction in every screen-opening operation.

### Optimization 2: Reuse comparisons by draft ID and revision

**Source:** `ParchApp-Flutter/lib/features/activities/domain/entities/draft_comparison_cache.dart` — `compare`, `_results`, `reconcile`.

**Baseline:** `DRAFTS_BYPASS_COMPARISON_CACHE=true` recomputes results. **Optimized:** the default variant looks up the result using both IDs and revisions, retaining no more than eight results.

```dart
final key = _key(a, b);
final cached = _results.remove(key);
if (cached != null) {
  _results[key] = cached;
  return result = cached;
}
```

The Timeline confirms result reuse, but the computation itself is already very small. The measured batch is slightly slower with caching, so this evaluation does not demonstrate a CPU or frame-time benefit. The functional justification is preserving the temporary selection and comparison result while returning to My drafts inside the same editor session. Changes to revisions invalidate obsolete results.

### Optimization 3: Build draft cards on demand

**Source:** `ParchApp-Flutter/lib/features/activities/presentation/views/activity_drafts_view.dart` — `build`, `_buildListItem`.

The following excerpts summarize the two instrumented branches; supporting arguments are omitted.

```dart
// Baseline: DRAFTS_EAGER_LIST=true
SingleChildScrollView(
  child: Column(children: List.generate(itemCount, itemBuilder)),
);

// Optimized: DRAFTS_EAGER_LIST=false
ListView.builder(
  itemCount: itemCount,
  itemBuilder: (context, index) => itemBuilder(index),
);
```

The baseline constructs the complete list of cards eagerly. The optimized variant requests cards as needed for the viewport and scrolling. All draft records are still loaded: this is widget construction on demand, not database pagination.

The final memory snapshots recorded 62 versus 29 live `Card` objects and approximately 15.47 versus 12.83 MiB of Dart heap usage. These are point-in-time observations affected by allocation and garbage collection; they do not establish a steady-state memory reduction across all devices.

### Optimization 4: Skip autosave when the form is unchanged

**Source:** `ParchApp-Flutter/lib/features/activities/presentation/widgets/activity_form.dart` — `_needsSave`, `_savedFingerprint`, `requestExit`, lifecycle observer.

```dart
const bypassFingerprint =
    bool.fromEnvironment('DRAFTS_BYPASS_FINGERPRINT');
if (bypassFingerprint) {
  Timeline.instantSync('activity_drafts.autosave_forced_baseline');
  return true;
}
final dirty = Timeline.timeSync('activity_drafts.fingerprint_check',
    () => _savedFingerprint != _fingerprint());
if (!dirty) {
  Timeline.instantSync('activity_drafts.autosave_skipped_clean');
}
return dirty;
```

The normal branch checks whether the form differs from its last saved state before autosaving on exit or backgrounding. In the clean-form scenario it avoids writes and preserves the existing snapshot.

**Baseline limitation:** Disabling the guard intentionally changes behavior: it also creates 10 empty draft records in this scenario. The comparison demonstrates the value of the unchanged-form guard against forced autosave, not a speedup between two behaviorally identical algorithms or evidence that a historical release had this defect.

### Reproduction and evidence

Executable tools, relative to `ParchApp-Flutter/`:

- `tool/profile_mis_borradores.dart`: isolated fixtures and automated scenarios.
- `tool/export_vm_profile.dart`: VM Timeline and memory export.
- `tool/run_profiling_suite.ps1`: baseline/optimized executions.

```powershell
.\tool\run_profiling_suite.ps1
```

The supplied runner uses machine-specific SDK paths and `emulator-5554`. Adapt those paths and the device ID when reproducing on another machine or a physical phone. Preserve emulator results separately when collecting new measurements.

Supporting material retained separately: eight `*_timeline.json` traces, sixteen `*_app.json` / `*_vm.json` files, comparison charts, and `codigo/instrumentacion_profiling.patch`. They are not attached to this page. The snapshot flag is `DRAFTS_BYPASS_CACHE`; the other flags are `DRAFTS_BYPASS_COMPARISON_CACHE`, `DRAFTS_EAGER_LIST`, and `DRAFTS_BYPASS_FINGERPRINT`. Normal builds leave all four false.

**Acceptance boundary:** These are measurements on one Android emulator. The dataset contains repeated test operations, not production activity. Physical-device operation and demonstration remain a separate acceptance check; no physical-device performance gain is claimed here.

---

## 4. New view: My drafts

### Problem and objective

Previously, the activity-creation flow focused on completing and publishing a plan. My drafts adds a separate list for incomplete private plans, so users can preserve more than one idea and choose exactly which one to continue.

### Implemented interface

- Access from New Activity / Details rather than a separate Profile section.
- Save as draft without requiring a publishable activity.
- New draft preserves the previous plan rather than overwriting a single global draft.
- Select a draft and continue using the existing Details flow.
- Delete a selected draft, inspect category history, and compare two active drafts temporarily.
- Suggested for you highlights an eligible pending draft when personal publication history has a unique leading category.
- Header refresh reloads the list and requests synchronization. No separate Sync drafts button is needed; reconnection also triggers synchronization automatically.

<img src="https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/raw/ac98518bd10f45e6598677f2bba72ede7e75e2e9/img/opt1_snapshot_optimized_emulator.png" alt="My drafts" width="350">

*Benchmark build with seeded data; not proof of production Firebase synchronization or the latest UI wording.*

<img src="https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/raw/ac98518bd10f45e6598677f2bba72ede7e75e2e9/img/opt4_fingerprint_baseline_emulator.png" alt="Unchanged-form autosave: baseline benchmark" width="350">

*Baseline benchmark with the unchanged-form guard disabled.*

<img src="https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/raw/ac98518bd10f45e6598677f2bba72ede7e75e2e9/img/opt4_fingerprint_optimized_emulator.png" alt="Unchanged-form autosave: optimized benchmark" width="350">

*Optimized benchmark with the unchanged-form guard enabled. Both screenshots use controlled test data.*

---

## 5. Features and strategies by sprint

### a. Features

| Delivery stage | Feature | Scope |
|---|---|---|
| Existing baseline from Sprints 2 and 3 | Activity Details, review and publication | Reused creation flow; this is not presented as a new Sprint 4 screen. The original sprint pages retain their historical attribution. |
| Existing baseline from Sprints 2 and 3 | Activity participation and coordination analytics | Existing functionality and BQ definitions are retained; Sprint 4 improvements are distinguished below. |
| Sprint 4 | My drafts | New list of independently saved incomplete plans, selection, continuation and deletion. |
| Sprint 4 | Draft persistence and eventual synchronization | SQLite records, pending-operation metadata and app-wide synchronization coordination. |
| Sprint 4 | Compare drafts | Temporary comparison by category, place, duration and schedule overlap. |
| Sprint 4 | Personal draft history and suggestion | Category counts and a user-facing suggestion based on acknowledged publications. |
| Sprint 4 | BQ2/BQ3/BQ14 dashboard improvements | Interactive period selection, temporal grouping, applicable segment filters and corrected missing-data states. Backend deployment is a separate verification step. |
| Sprint 4 | Profiling | Four controlled optimization comparisons, including one without an observed speed benefit. |

### b. Business questions

**Responsible:** Gabriel Enrique Rodríguez Pinto.

| Question | Sprint 4 contribution | Interpretation |
|---|---|---|
| Existing BQ2: activity-creation reliability | Date range, day/week grouping, failure/timeout rates, volume and duration P95. | Helps examine when creation reliability changes instead of showing one fixed indicator. |
| Existing BQ3: suggested-slot acceptance | Applicable category, group-size and suggested-position filters; unchanged/modified selections and missing-data handling. | Unknown positions are not treated as valid recommendations or converted into `NaN`. |
| Existing BQ14: reminder-strategy comparison | Compare 30/60-minute strategies over eligible temporal cohorts; confirmation, time and alerts per plan. | Distinguishes insufficient evidence from sufficient evidence without a winning strategy. Comparisons are observational, not causal. |

The original wording and assigned types of BQ2, BQ3 and BQ14 belong to the team's approved BQ definitions. These are revisions to existing BQs, not three new Sprint 4 questions. The dashboard source is implemented separately in the backend; this profiling suite does not validate its production deployment or production metrics.

**Business question nueva — Type 2:** Which pending draft should this student continue, considering the categories of drafts they previously published?

**Rule:** Count acknowledged draft publications by category. Require at least three publications and a unique leading category. When an active, non-conflicting draft in that category exists, highlight one in My drafts as Suggested for you. With insufficient history, a tie or no eligible draft, do not invent a suggestion.

**Why Type 2:** The student's own interaction history changes a suggestion shown directly in their interface. The answer is used during their planning flow, rather than only being displayed as an organizational dashboard statistic. It is a descriptive rule, not a prediction or proof that recommendations cause more publications. The BQ remains named Business question nueva until the team assigns its number and confirms it against the approved list.

### c. Eventual connectivity

| Scenario | Response | Why / boundary |
|---|---|---|
| Save or edit offline | Commit locally to SQLite with pending-operation metadata. | Preserve incomplete work without claiming remote success. |
| Open My drafts | Read locally first; attempt synchronization in the background. | A network round trip does not block access to saved drafts. |
| Connection returns | App-wide coordinator requests synchronization even outside the editor. | Avoid requiring a separate Sync button. Network-interface availability is not proof of Firebase reachability. |
| Temporary failure | Retain pending work; periodically retry eligible operations while the app process is active and a network interface is available. | Process termination stops the timer; startup/resume can retry later. |
| Lost response or concurrent edit | Stable operation IDs and expected remote versions coordinate retries and conflict detection. | Do not silently overwrite a newer local or remote revision. |
| Conflict | Offer Use cloud version or Keep local as new draft. | Preserve an explicit user choice instead of automatically choosing by device timestamp. |
| Publish activity | Use the existing validated publication flow and its stable request ID. | Saving/synchronizing drafts does not automatically publish or invite participants. |

**Evidence boundary:** Repository and widget tests cover offline retention, reconnection, automatic list updates and response-loss handling. The local profiling harness uses no real Firebase traffic, so its screenshots are not evidence of a production synchronization round trip. Remote synchronization requires the deployed callables and a valid account.

### d. Local storage

| Stored locally | Mechanism | Why this choice / alternative not used |
|---|---|---|
| Draft content, ID, revision, category and local state | SQLite through `sqflite` | Structured multi-record storage and transactional updates; not a single preferences value containing every draft. |
| Remote version, stable operation ID, pending/error state and publication metadata | Same account/project-scoped SQLite records | Preserve synchronization intent across restarts; a RAM-only queue would lose pending changes. |
| Category history | Queries over locally persisted draft/history records | Reconstruct the descriptive counts after restarting the app. |

SQLite content survives process termination. Removing app data removes unsynchronized local work; only remotely acknowledged data can be recovered from the account after reinstalling. This is durable local storage, not the RAM-only comparison cache.

### e. Multithreading and concurrency

| Technique implemented | Purpose | Alternative not implemented / reason |
|---|---|---|
| `async` / `await` for database and remote I/O | Wait for operations without synchronous blocking of the UI's wait path. | An isolate was not added to perform small comparison calculations; no CPU-bound workload with a demonstrated benefit was identified. |
| `_ordered` Future chain and SQLite transactions | Order local read/modify/write operations and enforce revision checks. | Concurrent uncoordinated writes could overwrite newer state. |
| `_syncing` and `_syncAgain` | Coalesce overlapping synchronization triggers and retain a necessary additional pass. | Launching a separate independent sync for every trigger would duplicate work and complicate consistency. |
| Read-generation validation and repository change stream | Refresh the visible state and discard obsolete local-read completions. | Accepting every late response could replace newer screen state. |

These are asynchronous I/O and coordination strategies, not a claim that `await` creates extra CPU threads. Concurrency correctness and measured micro-optimization benefits are reported separately.

### f. Caching

| Cached information | Location and lifetime | Invalidation / justification | Not used |
|---|---|---|---|
| `DraftsSnapshot` | Repository RAM; process/session instance lifetime | Reuse allowed reads; invalidate after local or synchronized changes, or bypass for explicit refresh. | No second persistent copy is required for this snapshot; the durable records already exist in SQLite. |
| Comparison selection and results | `DraftComparisonCache` inside the editor; maximum eight results | Key by both IDs and revisions; reconcile edited/deleted records. Reopening My drafts within that editor can reuse state. Closing the editor or killing the process removes it. | No SQLite, SharedPreferences or Firebase persistence of comparison selection/results. |

**Demonstration of the distinction:** Save two drafts, compare them, leave My drafts and return within the same editor. The temporary comparison can remain. Close the editor or terminate the process and reopen: the saved drafts are reconstructed from SQLite, while the comparison state is gone. Repeating a calculation using persisted input is not restoration of the former RAM cache.

