# Sprint 4: Gabriel Polania (Flutter)

**Platform:** Flutter / Dart  
**Repository:** [Sprint-4-Flutter](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter)  
**Implementation branches:** [Schedule and Andes Events (`sch-back`)](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/tree/sch-back) · [Micro-optimization branch (`perf/micro-optimizations`)](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/tree/perf/micro-optimizations)

This page documents Gabriel Polania's Flutter contributions to ParchApp, following the same Sprint 4 structure as the Java teammates. It distinguishes implemented source code from profiling observations and evidence still required for final acceptance.

**Contents:** [2. Value proposition](#2-value-proposition) · [3. Micro-optimization](#3-micro-optimization-simplifying-nested-layouts-in-schedule) · [4. New view: Andes Events](#4-new-view-andes-events) · [5. Features and strategies](#5-features-and-strategies-by-sprint-gabriel-polania)

---

## 2. Value proposition

ParchApp reduces the friction of coordinating university plans by showing availability, identifying compatible times and connecting those times to activities. My Flutter contributions focus on making this workflow private, accessible and relevant to the Uniandes campus.

| Value delivered | Flutter implementation and evidence |
|---|---|
| Less manual scheduling | [Schedule view](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/schedule/presentation/views/schedule_view.dart) presents personal and friends' availability; [availability service](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/domain/services/availability_service.dart) supports comparisons. |
| Calendar privacy | [Schedule block model](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/domain/entities/schedule_block.dart) and [Firebase schedule repository](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/data/repositories/firebase_schedule_repository.dart) separate personal events from friends' availability. Private details should not be revealed to peers. |
| Less manual input | [Google Calendar import use case](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/domain/use_cases/import_google_calendar.dart) and [Schedule ViewModel](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/presentation/view_models/schedule_view_model.dart). |
| Campus-specific discovery | [Andes Events view](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/presentation/views/andes_events_view.dart) lists university events and supports saving them or adding them to Schedule. |
| Intermittent connectivity | [Andes Events cache](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/sqlite_andes_events_cache.dart), [saved-event storage](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/sqlite_saved_andes_events_repository.dart), and [persistent schedule outbox](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/sqlite_schedule_outbox.dart). |
| More efficient rendering | Targeted simplification of Schedule widget hierarchies; the measured UI frame times are discussed in [Section 3](#3-micro-optimization-simplifying-nested-layouts-in-schedule). |

**Comparison with the original proposition.** The original proposition emphasized turning shared free time into actual plans while preserving privacy. The final Flutter work extends this proposition by adding university-event discovery and explicitly handling connectivity loss. It does not replace the central availability-comparison workflow. The team's revenue-model assumptions and measured conversion data must be linked from the shared [Sprint 4 index](Sprint-4) before this section can be considered a complete response to point 2.

**Business-question contribution.** My BQ9 measures the percentage of Schedule slots originating from Google Calendar imports. This is an *integration-adoption* measure; it does **not**, by itself, establish that activities are confirmed more often. The Java team's BQ9 about Compare Availability and activity confirmation is a **different question**, so the two should not be conflated.

---

## 3. Micro-optimization: Simplifying nested layouts in Schedule

### Problem

The Schedule timeline repeatedly builds hour lines and arranges the personal and friends' columns. Its earlier Flutter layout contained wrappers that were unnecessary for the desired output: `Row` and `Expanded` around a single one-pixel line; a general-purpose `Container` used only to paint a line; and a nested `Row`/`Expanded` pair around two schedule lanes. Repeated, unnecessary layout nodes can add framework work, especially during timeline rebuilds.

**Strategy:** *Avoid deeply nested layouts*. This is a local structural optimization—not a change to the availability algorithm, Firebase, caching or application architecture.

**Target file:** [schedule_view.dart](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/schedule/presentation/views/schedule_view.dart). The BEFORE structures are also visible in the [repository's `perf/micro-optimizations` branch](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/perf/micro-optimizations/ParchApp-Flutter/lib/features/schedule/presentation/views/schedule_view.dart). The optimized snippets below were reviewed from the local Codex changes; **their publication in the linked remote branch is not yet verified**.

### Optimization A: Hour grid lines

**Before** — `Positioned → SizedBox → Row → Expanded → Container`:

```dart
Positioned(
  top: (hour - _startHour) * 60.0,
  left: 0,
  right: 0,
  child: SizedBox(
    height: 1,
    child: Row(
      children: [
        Expanded(
          child: Container(
            height: 1,
            color: const Color(0xFFE2E8F0),
          ),
        ),
      ],
    ),
  ),
)
```

**After** — `Positioned → SizedBox → ColoredBox`:

```dart
Positioned(
  top: (hour - _startHour) * 60.0,
  left: 0,
  right: 0,
  child: const SizedBox(
    height: 1,
    child: ColoredBox(color: Color(0xFFE2E8F0)),
  ),
)
```

**Why:** `Positioned(left: 0, right: 0)` already constrains width; the additional horizontal flex layout brings no benefit. This removes two widget nodes per hour line and uses `ColoredBox` solely for painting.

### Optimization B: Lines inside schedule lanes

**Before:**

```dart
Positioned(
  top: index * 60.0,
  left: 0,
  right: 0,
  child: Container(height: 1, color: const Color(0xFFE8EDF5)),
)
```

**After:**

```dart
Positioned(
  top: index * 60.0,
  left: 0,
  right: 0,
  height: 1,
  child: const ColoredBox(color: Color(0xFFE8EDF5)),
)
```

**Why:** The line height belongs to the positioning constraints; `ColoredBox` paints the required background. This simplifies responsibilities without claiming that the widget count decreases (both variants use two widget nodes).

### Optimization C: Schedule column hierarchy

**Before:**

```dart
Row(
  children: [
    _buildTimeColumn(),
    Expanded(
      child: Row(
        children: [
          Expanded(child: _buildMyScheduleLane(state)),
          Expanded(child: _buildFriendsLane(state)),
        ],
      ),
    ),
  ],
)
```

**After:**

```dart
Row(
  children: [
    _buildTimeColumn(),
    Expanded(child: _buildMyScheduleLane(state)),
    Expanded(child: _buildFriendsLane(state)),
  ],
)
```

**Why:** Two redundant wrapper nodes are removed, giving both lanes constraints directly from the parent flex row. This must be checked against the original layout for identical lane widths and hour-grid alignment.

### Before/after profiling evidence

**Profiler:** Flutter DevTools 2.60.0 · Flutter 3.47.0 · iOS physical device · Profile mode · 60 Hz.

The following values were calculated from the exported `performance.flutterFrames` records. UI and raster durations are in milliseconds; smaller is better.

| Metric | BEFORE | AFTER | Interpretation |
|---|---:|---:|---|
| Recorded frames | 884 | 1,441 | Different sample sizes |
| Mean UI frame time | 5.29 ms | 4.90 ms | 7.3% lower |
| Median UI frame time | 4.46 ms | 4.48 ms | Approximately unchanged |
| UI P95 | 14.09 ms | 12.59 ms | 10.7% lower |
| Maximum UI frame time | 37.18 ms | 45.17 ms | Higher extreme |
| Mean raster time | 0.63 ms | 0.92 ms | Higher |
| Raster P95 | 1.38 ms | 2.17 ms | Higher |
| UI frames > 16.67 ms | 11/884 (1.24%) | 15/1,441 (1.04%) | Lower proportion; higher absolute count |

**Calculation:** `(AFTER − BEFORE) / BEFORE × 100`.

**Interpretation:** The AFTER trace has a lower UI mean and P95, which is compatible with reduced UI-side work after simplifying widget hierarchies. The median is essentially unchanged, and raster timings became slower. The two recordings have different numbers of frames and may contain different amounts of activity, so they do **not** independently establish a causal improvement or an isolated layout benchmark. Report them as observed results, not guaranteed speedups.

**Profiling artifacts — upload to the Wiki and link here:**

- BEFORE DevTools JSON: `dart_devtools_2026-11-27_16_39_52.326.json` (**upload/link pending**).
- AFTER DevTools JSON: `dart_devtools_2026-11-27_16_58_30.243.json` (**upload/link pending**).
- BEFORE and AFTER Flutter DevTools Performance screenshots (**upload/link pending**).
- Code diff of the optimized widget hierarchy (**publish and link pending**).

**Suggested controlled verification:** Use the same physical iPhone, profile build, initial Schedule date, account, dataset, number of date switches and scroll gestures, and tracing options in both builds; exclude warm-up and report three or more comparable trials. Check that text, grid lines and lane widths remain visually identical. If available, record Layout tracing to isolate the hypothesized source of the improvement.

---

## 4. New view: Andes Events

### Problem and objective

Students often discover campus activities in separate channels and then manually recreate them in a personal calendar. Andes Events brings university event discovery into ParchApp, allowing students to inspect an event and express interest or request its addition to Schedule from a single view.

### Implemented interface

**Source:** [AndesEventsView](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/presentation/views/andes_events_view.dart) · [AndesEventsViewModel](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/presentation/view_models/andes_events_view_model.dart).

The view includes an event catalog, category filtering and text search; event details showing title, description, date, time and location; an **All Events / Saved** selection; bookmarking; an **Add to Schedule** action with a removal path; and connectivity/synchronization feedback. It uses the project's shared app bar, navigation bar and theme colors.

The published catalog is read from Firestore using [FirebaseAndesEventsRepository](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/firebase_andes_events_repository.dart). Event data is represented by [AndesEvent](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/domain/entities/andes_event.dart).

### Interface and technical architecture

```text
AndesEventsView
    ↓ (user input / view state)
AndesEventsViewModel
    ├── Firestore repository: authoritative published catalog
    ├── SQLite catalog cache: rolling next-15-day offline snapshot
    ├── SQLite Saved Events: durable user bookmarks
    └── SQLite Schedule outbox + Firestore transaction sender
```

### Offline behavior and truthful status

On opening, the view launches the local cache read and remote request concurrently. Cached events can become visible while the full catalog loads. The online list includes all valid future published events; the **offline cache intentionally stores only events intersecting the next 15 Bogotá calendar days**. Expired cache records are pruned by time, not by least-recently-used order. The app labels offline data as potentially stale and displays the last confirmed synchronization time when available.

Saved bookmarks use a **separate** SQLite database scoped to Firebase project and user ID. They survive catalog-cache pruning and application restarts, but are local to the device and may become stale. Saving an event is not the same as adding it to Schedule.

A persistent SQLite outbox records **Add to Schedule** intentions before synchronization. Entries can be `pending`, `syncing`, `confirmed`, or `failed`; interrupted work can resume when the application runs again. A server-only Firestore transaction verifies authoritative event information and performs the required private Schedule and availability writes. The UI does **not** show `Added` until confirmation. There is no guarantee of synchronization while the application is terminated. Removing an event from Schedule requires connectivity.

### Evidence and acceptance

| Requirement | Repository evidence |
|---|---|
| New Flutter view, search and filtering | [andes_events_view.dart](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/presentation/views/andes_events_view.dart) and [andes_events_view_model.dart](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/presentation/view_models/andes_events_view_model.dart) |
| Firestore event catalog | [firebase_andes_events_repository.dart](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/firebase_andes_events_repository.dart) |
| Offline rolling cache | [sqlite_andes_events_cache.dart](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/sqlite_andes_events_cache.dart) |
| User bookmarks | [sqlite_saved_andes_events_repository.dart](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/sqlite_saved_andes_events_repository.dart) |
| Durable Add to Schedule | [sqlite_schedule_outbox.dart](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/sqlite_schedule_outbox.dart) and [firebase_schedule_intent_sender.dart](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/firebase_schedule_intent_sender.dart) |
| Automated tests in source | [Andes Events tests](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/tree/sch-back/ParchApp-Flutter/test/features/andes_events) |
| Source design notes | [Andes Events documentation](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/docs/andes_events_viva_voce4.md) |

**Screenshots and end-to-end demonstration:** insert actual screenshots for the online catalog, event details, Saved tab, offline banner and pending/confirmed Add to Schedule. Tests are present in the branch, but execution outcomes and physical-device acceptance are not inferred merely from their existence.

---

## 5. Features and strategies by sprint (Gabriel Polania)

### a. Features

| Sprint | Feature / contribution | Implementation evidence |
|---|---|---|
| Sprint 2 | Personal Schedule, selected-day timeline, friend busy intervals and common availability | [Schedule view](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/presentation/views/schedule_view.dart) · [availability service](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/domain/services/availability_service.dart) |
| Sprint 2 / 3 | Google Calendar authorization and import | [import use case](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/domain/use_cases/import_google_calendar.dart) · [ViewModel](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/presentation/view_models/schedule_view_model.dart) |
| Sprint 3 | Schedule offline recovery and local synchronization metadata | [Schedule ViewModel](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/presentation/view_models/schedule_view_model.dart) · [cache metadata](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/data/repositories/local_schedule_cache_metadata_repository.dart) |
| Sprint 3 | Local Schedule preferences | [SharedPreferences repository](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/data/repositories/local_schedule_preferences_repository.dart) |
| Sprint 4 | New Andes Events view and saved events | [Andes Events implementation](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/tree/sch-back/ParchApp-Flutter/lib/features/andes_events) |
| Sprint 4 | Cached event discovery and offline Add to Schedule outbox | [cache/outbox design notes](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/docs/andes_events_viva_voce4.md) |
| Sprint 4 | Schedule widget layout micro-optimization | [Section 3](#3-micro-optimization-simplifying-nested-layouts-in-schedule); optimized diff publication pending |

*Sprint labels are based on the development history discussed in the project; confirm precise milestone ownership against the submitted Sprint 2 and 3 versions if required by the instructor.*

### b. Business questions

**BQ9 — Percentage of Schedule slots imported from Google Calendar**  
**Responsible:** Gabriel Polania  
**Type:** Confirm against the Sprint 1 approved BQ list before submission.

**Question:** *What percentage of a user's Schedule slots originated from a Google Calendar import?*

**Rationale:** Calendar importing is part of the value proposition because it minimizes repeated manual data entry. Measuring the share of imported slots shows how widely that integration is used, though it is not a direct measure of activity confirmation or retention.

**Metric:** `100 × (Google Calendar-imported Schedule slots / eligible Schedule slots)`. The exact denominator, event-source tagging and aggregation scope must match the implemented backend definition.

**Implementation background:** In the backend project, this insight is associated with the Schedule import aggregation and refresh functions. Link the final deployed function, dashboard query and a real BQ9 result here; **do not substitute the Java BQ9 confirmation-conversion metric**.

**Evidence pending:** approved BQ type, live metric value, exact backend source link and dashboard screenshot.

### c. Eventual connectivity

**Where:** [AndesEventsViewModel](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/presentation/view_models/andes_events_view_model.dart), [catalog repository](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/firebase_andes_events_repository.dart), [schedule outbox](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/sqlite_schedule_outbox.dart); earlier [Schedule ViewModel](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/presentation/view_models/schedule_view_model.dart).

**Why:** Campus connectivity is intermittent. An available network interface does not guarantee that Firestore is reachable; the app must distinguish cached information, pending local intent and server-confirmed results.

**Implementation:** Cache-first catalog read with server refresh; fallback to last cached near-term list; explicit offline/reconnecting/error banners; automatic refresh on reconnection or app resume; persistent pending Add-to-Schedule operations with retry and authenticated, transactional server confirmation. Google Calendar import is not assumed to work offline.

**Limitations:** No background worker runs after process termination; unseen events cannot be fabricated offline; errors such as permission denial are distinct from temporary connectivity failures.

### d. Local storage

| Mechanism | What is stored | Why |
|---|---|---|
| [SharedPreferencesAsync — Schedule preferences](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/data/repositories/local_schedule_preferences_repository.dart) | Quick duration and related Schedule preferences | Preserve user choices across restarts |
| [SharedPreferencesAsync — Schedule cache metadata](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/schedule/data/repositories/local_schedule_cache_metadata_repository.dart) | Date-specific last-updated information | Communicate freshness |
| [SQLite — Saved Events](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/sqlite_saved_andes_events_repository.dart) | User-bookmarked event snapshots, scoped to project/UID | Persistent, offline-readable Saved tab |
| [SQLite — Andes catalog cache](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/sqlite_andes_events_cache.dart) | Rolling 15-day event snapshot and confirmed synchronization metadata | Fast local display and offline discovery |
| [SQLite — Schedule outbox](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/sqlite_schedule_outbox.dart) | Pending event-to-Schedule intentions, status and retry metadata | Survive app restarts without falsely claiming remote success |

SQLite namespaces are used for data separation, not encryption. Saved snapshots may become stale and are not synchronized between devices merely because they exist locally.

### e. Multithreading

**Mechanism:** Dart `Future`, `async`/`await` and `StreamSubscription` are used for **concurrent asynchronous I/O**, rather than creating additional Dart isolates.

**Where:** [AndesEventsViewModel.load/onResume](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/presentation/view_models/andes_events_view_model.dart).

```dart
final remote = networkAvailable != false
    ? refresh()
    : Future<void>.value();
final local = _showCache();
await Future.wait([local, remote]);
```

**Why:** Local SQLite reads and remote Firestore queries need not wait for each other. Each operation can complete and update the interface independently. Generation counters guard against stale responses; a single-flight remote request avoids duplicate requests; and a serialized cache-write tail avoids overlapping database replacements.

**Profiling/test evidence from project documentation:** A synthetic test with approximately 80 ms local and 160 ms network delays reported authoritative data at **250 ms sequential** versus **168 ms concurrent** in one run. It also reported one network request despite three simultaneous triggers. These are **controlled test-environment measurements**, not proof of a production-device speedup.

**Evidence:** [concurrency tests](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/test/features/andes_events/concurrency_test.dart) · [performance test](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/test/features/andes_events/concurrency_performance_test.dart) · [technical notes](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/docs/andes_events_viva_voce4.md).

*Technical distinction:* asynchronous concurrency is not CPU parallel execution. No isolate-based speedup is claimed for this feature.

### f. Caching

**Strategy:** *Cache then network*, with **time-based eviction** for near-term campus events.

**Where:** [SqliteAndesEventsCache](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/data/repositories/sqlite_andes_events_cache.dart) and [AndesCacheWindow](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/andes_events/domain/repositories/andes_events_cache.dart).

The cache stores only previously fetched events overlapping the next **15 Bogotá calendar days**, including events already underway. The online Firestore catalog can show valid future events beyond this window. A successful server fetch atomically replaces eligible cached records and updates the last-confirmed-sync timestamp; a failed request retains local data. Expired events are pruned on opening/resuming and other appropriate lifecycle transitions.

**Why time-based eviction instead of LRU:** An event's usefulness primarily depends on its start/end time, not its viewing frequency. An expired event should not survive just because it was opened recently.

**Boundaries:** Offline discovery is limited to already-cached near-term events; Saved Events are separate durable bookmarks; cached information is not authoritative proof of an event's current details. The catalog cache is not a universal offline store for the entire application.

---

## Final evidence checklist

- [ ] Publish or link the final optimized Schedule diff (the currently inspected remote `perf/micro-optimizations` file still contains BEFORE structures).
- [ ] Attach the two actual Flutter DevTools JSON exports and before/after screenshots to the Wiki.
- [ ] Reproduce matched profiling interactions and visually verify unchanged lane sizing.
- [ ] Add real iOS screenshots: Andes Events catalog, details, Saved, offline, and pending/confirmed states.
- [ ] Confirm all feature tests and device acceptance outcomes.
- [ ] Link the actual deployed Flutter BQ9 aggregation, approved BQ type and measured dashboard result.
- [ ] Connect the shared revenue model and original Sprint 1 value proposition to point 2.

**Internal Wiki navigation:** [Return to Sprint 4 index](Sprint-4) · [Micro-optimization](#3-micro-optimization-simplifying-nested-layouts-in-schedule) · [Andes Events](#4-new-view-andes-events) · [Strategies](#5-features-and-strategies-by-sprint-gabriel-polania)
