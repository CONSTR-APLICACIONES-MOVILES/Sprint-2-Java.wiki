

**Platform:** Flutter / Dart  
**Repository:** [Sprint-4-Flutter](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter)  


This page documents Gabriel Polania's Flutter contributions to ParchApp, following the same Sprint 4 structure as the Java teammates. It distinguishes implemented source code from profiling observations and evidence still required for final acceptance.


---


## 3. Micro-optimization: Simplifying nested layouts in Schedule

### Problem

The Schedule timeline repeatedly builds hour lines and arranges the personal and friends' columns. Its earlier Flutter layout contained wrappers that were unnecessary for the desired output: `Row` and `Expanded` around a single one-pixel line; a general-purpose `Container` used only to paint a line; and a nested `Row`/`Expanded` pair around two schedule lanes. Repeated, unnecessary layout nodes can add framework work, especially during timeline rebuilds.

**Strategy:** *Avoid deeply nested layouts*. 

**Target file:** [schedule_view.dart](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/sch-back/ParchApp-Flutter/lib/features/schedule/presentation/views/schedule_view.dart). The BEFORE structures are also visible in the [repository's `perf/micro-optimizations` branch](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/perf/micro-optimizations/ParchApp-Flutter/lib/features/schedule/presentation/views/schedule_view.dart). 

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

**Why:** Two redundant wrapper nodes are removed, giving both lanes constraints directly from the parent flex row. 

### Before/after profiling evidence


**Profiler:** Flutter DevTools 2.60.0 

<img width="900" height="600" alt="Captura de pantalla 2026-11-27 a la(s) 4 40 35 p m" src="https://github.com/user-attachments/assets/3ce9b454-69fb-4252-bf7d-49484922dc0f" />

The following values were calculated from the exported `performance.flutterFrames` records. UI and raster durations are in milliseconds; smaller is better.

| Metric | BEFORE | AFTER | Interpretation |
|---|---:|---:|---|
| Recorded frames | 884 | 1,441 | Different sample sizes |
| Mean UI frame time | 5.29 ms | 4.90 ms | 7.3% lower |
| Median UI frame time | 4.46 ms | 4.48 ms | Approximately unchanged |
| UI P95 | 14.09 ms | 12.59 ms | 10.7% lower |
| Mean raster time | 0.63 ms | 0.92 ms | Higher |
| Raster P95 | 1.38 ms | 2.17 ms | Higher |


**Interpretation:** The AFTER trace has a lower UI mean and P95, which is compatible with reduced UI-side work after simplifying widget hierarchies. The median is essentially unchanged, and raster timings became slower. 


**Suggested controlled verification:** Use the same physical iPhone, profile build, initial Schedule date, account, dataset, number of date switches and scroll gestures, and tracing options in both builds; exclude warm-up and report three or more comparable trials. 

---

## 4. New view: Andes Events

### Problem and objective

Students often discover campus activities in separate channels and then manually recreate them in a personal calendar. Andes Events brings university event discovery into ParchApp, allowing students to inspect an event and express interest or request its addition to Schedule from a single view.

### Implemented interface
<img width="500" height="1000" alt="IMG_9238" src="https://github.com/user-attachments/assets/92a47366-1613-4f82-87a8-8bbe0fafbb75" /> <img width="500" height="1000" alt="IMG_9240" src="https://github.com/user-attachments/assets/65899a76-6ba1-4641-9ef6-886b61114955" />

The view includes:
- an event catalog, category filtering and text search. 
- event details showing title, description, date, time and location
- an **All Events / Saved** selection
- bookmarking
- an **Add to Schedule** action with a removal path


### c. Eventual connectivity


The Andes Events view implements a **cache-then-network strategy with eventual synchronization of pending Schedule operations**. This allows students to continue discovering previously retrieved university events, searching, filtering, and saving events locally when internet connectivity is unavailable.

This strategy was necessary because students may experience unstable connectivity across campus. Completely blocking event discovery whenever the network fails would reduce the usefulness of ParchApp.

The implementation distinguishes between two types of operations:

1. **Reading events:** previously cached events remain available offline, while Firestore provides the complete, authoritative catalog when connectivity is available.
2. **Adding events to Schedule:** the user's intention is stored in a persistent SQLite outbox. The operation is synchronized with Firestore when the backend becomes available, without claiming success before server confirmation.


#### Scenario 1: Opening Andes Events with an internet connection

| Field | Value |
|---|---|
| **Title** | Loading Andes Events online |
| **Event** | The user opens Andes Events with an internet connection. |
| **System response** | The application starts reading the locally stored catalog and requesting the latest published university events from Firestore. Cached information can appear first, while a successful server response replaces it with the complete upcoming catalog. |
| **Antipatterns avoided** | Unnecessarily waiting for a network response before displaying already available information; showing an empty screen during a slow request. |
| **Caching strategy** | Cache then network, with Firestore as the authoritative data source. |
| **Storage type** | SQLite local cache and Firebase Firestore. |
| **Data type** | Event IDs, titles, descriptions, categories, locations, dates, times, and synchronization metadata. |

<img width="500" height="1000" alt="IMG_9240" src="https://github.com/user-attachments/assets/65899a76-6ba1-4641-9ef6-886b61114955" />


#### Scenario 2: Opening Andes Events without internet

| Field | Value |
|---|---|
| **Title** | Browsing cached university events offline |
| **Event** | The user opens Andes Events after previously loading the catalog, but the device has lost connectivity. |
| **System response** | The application reads previously cached events from SQLite. The user can search, filter, open event details, and consult saved events. An offline banner explains that the catalog is limited to locally available information for the next 15 days and that event details may have changed. |
| **Antipatterns avoided** | Displaying a completely empty screen; discarding previously downloaded information; presenting outdated events as current information. |
| **Caching strategy** | Local SQLite fallback with a rolling 15-day event window. |
| **Storage type** | SQLite persistent database. |
| **Data type** | Cached event information and last successful synchronization timestamp. |

<img width="500" height="1000" alt="IMG_9241" src="https://github.com/user-attachments/assets/3c9b2ece-2482-4f43-878c-503a329c126c" />


#### Scenario 3: Adding an event to Schedule while offline

| Field | Value |
|---|---|
| **Title** | Preserving Add to Schedule actions during connectivity loss |
| **Event** | The user taps Add to Schedule while the backend cannot be reached. |
| **System response** | The application records the operation in a persistent SQLite outbox and shows Pending sync. When connectivity becomes available, the application attempts synchronization. The event is marked as Added only after Firestore confirms the transaction. |
| **Antipatterns avoided** | Losing the user's action; reporting an unsuccessful remote write as successful; creating duplicate Schedule events after retries. |
| **Caching strategy** | Durable offline operation queue with eventual synchronization. |
| **Storage type** | SQLite outbox and Firebase Firestore. |
| **Data type** | Event snapshot, user and project identifiers, operation status, timestamps, retry count, and error information. |


<img width="500" height="1000" alt="IMG_9242" src="https://github.com/user-attachments/assets/7e1e3046-3b9d-41a9-93c7-143f7318b387" />



#### Scenario 4: Recovering internet connectivity

| Field | Value |
|---|---|
| **Title** | Refreshing Andes Events and synchronizing pending operations |
| **Event** | Internet connectivity returns after the user browsed cached events or queued an Add to Schedule operation. |
| **System response** | The view starts a new authoritative Firestore request, refreshes the catalog, and attempts to synchronize eligible pending operations. The interface displays the reconnection state and removes the offline warning after confirmation. |
| **Antipatterns avoided** | Requiring the user to restart the application; leaving cached data unchanged indefinitely; silently ignoring pending operations. |
| **Caching strategy** | Cache then network, automatic refresh, and deferred synchronization. |
| **Storage type** | Firebase Firestore, SQLite catalog cache, and SQLite operation outbox. |
| **Data type** | Updated university events and pending Schedule operations. |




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
