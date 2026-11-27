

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



### d. Local storage


The Andes Events feature uses **SQLite for persistent local storage** due to Andes Events requires structured records for saved events, offline catalog information, and pending Schedule operations.

SQLite was selected because these records contain multiple attributes, require persistent identifiers, and must survive application restarts.

Three separate databases support different responsibilities.

#### 1. Saved Events — Persistent user bookmarks

Users can save university events they are interested in and access them later through the Saved tab. These bookmarks are stored locally, independently of the live Firestore catalog. It does not automatically add the event to Schedule or write to Firestore. The records can be restored after restarting the application. However, they are device-local and do not automatically synchronize between devices.

#### 2. Offline Event Catalog

The application stores a subset of the previously retrieved university event catalog. Unlike saved bookmarks, catalog entries are temporary and can be removed when they fall outside the applicable cache window.

#### 3. Pending Schedule Operations

Andes Events also persists user actions that cannot immediately be confirmed by the backend. Persisting an operation before reporting Pending sync allows the application to recover unfinished work after reopening.


### e. Multi-threading / concurrency strategy


The Andes Events feature implements **asynchronous I/O concurrency using Dart Futures and async/await**.

This strategy allows the application to retrieve locally cached information and request the authoritative Firestore catalog concurrently instead of waiting for one operation to finish before starting the other.


#### Problem

The Andes Events screen requires information from two independent sources:

1. SQLite, which provides locally cached events.
2. Firebase Firestore, which provides the latest university event catalog.

Executing these operations sequentially would introduce unnecessary waiting.

For example, if the application waited for the cache read to finish before requesting Firestore, the total completion time could approach the sum of both operations.


#### Race condition prevention

Concurrent operations introduce a risk: a delayed cache read could overwrite more recent information retrieved from Firestore. To avoid this problem, the ViewModel uses generation identifiers and the `serverConfirmed` state. These checks prevent obsolete responses from replacing newer confirmed information.


### f. Caching strategies


The Andes Events view implements a **persistent cache-then-network strategy with a rolling 15-day cache and time-based eviction**.

The objective is to provide access to recently retrieved university events during connectivity interruptions while preventing expired information from accumulating indefinitely.

This strategy is appropriate because university events are time-sensitive. Events that have already ended should not remain in the active offline catalog simply because the user accessed them recently.


#### Cache-then-network behavior

When the user opens Andes Events, the application attempts to load the local cache while requesting a fresh catalog from Firestore. The locally stored information can be displayed immediately after its read completes.The Firestore response then replaces this provisional information when successful.


#### Time-based eviction

The cache uses a rolling window starting at midnight in Bogotá and ending at midnight 15 calendar days later. An event is eligible for the local cache when it overlaps the active window and has not ended.


#### Why time-based eviction instead of LRU?

A traditional Least Recently Used (LRU) cache removes the items that have not been accessed recently. However, event information has a natural expiration time. An event that took place yesterday is no longer relevant for the upcoming-events catalog, even if it was accessed moments ago. Conversely, an event scheduled for tomorrow may still be relevant even if it has not been viewed recently. For this reason, time-based eviction better matches the behavior of Andes Events.


---

## 5. Features and strategies by sprint


## 5. Features and strategies by sprint (Gabriel Polania)

### a. Features

The following table identifies the features delivered throughout the three sprints, their purpose, and their contribution to ParchApp.

| Sprint | Feature | Description and purpose |
|---|---|---|
| **Sprint 2** | Schedule | Displays the user's personal calendar, supports navigation between days, and represents events as time blocks. |
| Sprint 2 | Compare Availability | Compares availability with selected friends and identifies common free time slots for planning activities. |
| Sprint 2 | Meeting Duration Preferences | Provides quick meeting-duration options to help users find suitable available periods. |
| **Sprint 3** | Google Calendar Integration | Integrates Google OAuth and the Google Calendar API to import real calendar events instead of relying on simulated information. |
| Sprint 3 | Firebase Schedule Synchronization | Stores private calendar events and shared busy/free availability in Firebase Firestore, allowing friends to compare schedules without exposing private event details. |
| Sprint 3 | GPS Location Tracking | Uses the device's GPS sensor to retrieve the user's geographic coordinates and support location-based features. |
| Sprint 3 | Nearby Friends | Identifies nearby friends based on geographic proximity, providing context-aware recommendations. |
| Sprint 3 | Personalized Slot Recommendations | Suggests suitable meeting times based on user preferences and overlapping availability. |
| Sprint 3 | Offline Schedule | Preserves previously retrieved Schedule information and refreshes it after connectivity is restored. |
| Sprint 3 | Local Duration Preferences | Uses SharedPreferences to save customized quick meeting durations and restore them across application sessions. |
| **Sprint 4** | Andes Events | Introduces a new view where students can discover university events, search by text, filter by categories, and review event details. |
| Sprint 4 | Saved Andes Events | Allows users to bookmark university events and access their saved information locally, including during connectivity interruptions. |
| Sprint 4 | Add to Schedule | Allows students to add university events to their personal Schedule and preserves pending operations when synchronization cannot be completed immediately. |
| Sprint 4 | Offline Andes Events | Provides offline access to previously retrieved upcoming events using a persistent SQLite cache with a rolling 15-day window. |

---

### b. Business questions

The following Business Questions were associated with the Schedule functionality throughout the project.

| Sprint | Business Question | Responsible | Type | Rationale |
|---|---|---|---|---|
| **Sprint 2** | **BQ4 (Modified):** How often do users use the quick meeting-duration slots available in the Schedule screen? | Gabriel Polania | **Type 2 — Direct User Experience Improvement** | Evaluates the use of quick meeting-duration options and helps determine whether personalized durations improve the Schedule experience compared with fixed default values. |
| **Sprint 3** | **BQ9 (Modified):** What percentage of all schedule slots in ParchApp originate from the Google Calendar import feature? | Gabriel Polania | **Type 3 — Feature Analysis** | Measures adoption of Google Calendar integration by identifying the proportion of Schedule slots originating from imported events. This information helps evaluate the feature's contribution and guide future improvements. |

For Sprint 4, Juan Diego clarified that we only needed to complete or revise our previously implemented Business Questions if they were incomplete or required improvements.

Since we originally defined 14 Business Questions in Sprint 1, and only two remained unimplemented, neither of which was related to the Schedule feature, I did not implement an additional Business Question for this sprint.

Furthermore, my two previously implemented Business Questions (BQ4 and BQ9) were already completed and met the requirements, so no further changes were necessary.


### c. Eventual connectivity strategies


| Sprint | Feature | Strategy | Where it was applied | Why it was necessary |
|---|---|---|---|---|
| **Sprint 3** | Schedule | Online-first with local fallback | Personal calendar and friends' availability | Allow users to consult previously retrieved schedule information during connectivity interruptions instead of displaying an empty calendar. |
| Sprint 3 | Google Calendar Import | Online-only operation with explicit connectivity feedback | Google Calendar synchronization | Importing events requires an external API. When offline, the application informs the user and preserves previously retrieved information. |
| Sprint 3 | Schedule Reconnection | Automatic refresh after connectivity recovery | Schedule and availability information | Ensure previously cached availability is updated when connectivity returns without requiring the user to restart the application. |
| **Sprint 4** | Andes Events Catalog | Cache-then-network with offline fallback | University events catalog | Allow students to browse previously retrieved university events when the Firestore service is unavailable. |
| Sprint 4 | Andes Events Search and Filters | Local functionality during connectivity loss | Event search, category filters, and event details | Keep useful interactions available offline using previously retrieved information. |
| Sprint 4 | Saved Andes Events | Offline-first local bookmarks | Saved Events tab | Allow users to save, remove, and consult bookmarked events without depending on internet connectivity. |
| Sprint 4 | Add to Schedule | Persistent pending-operation queue with eventual synchronization | Adding university events to the personal Schedule | Preserve user actions during connectivity interruptions and synchronize them after the backend becomes available. |
| Sprint 4 | Andes Events Reconnection | Automatic refresh and pending-operation synchronization | Event catalog and Add to Schedule actions | Recover updated information and complete pending operations when connectivity returns. |
| Sprint 4 | Connectivity Feedback | Explicit offline and synchronization states | Andes Events interface | Clearly distinguish cached information, pending actions, connection recovery, and confirmed server operations. |

---

### d. Local storage strategies


| Sprint | Feature | Local storage strategy | Where it was applied | Why it was necessary |
|---|---|---|---|---|
| **Sprint 3** | Personalized Meeting Durations | SharedPreferences | Schedule quick-duration selector | Preserve each user's customized meeting-duration options without requiring Firebase requests or resetting preferences after restarting the application. |
| Sprint 3 | Schedule Synchronization Metadata | SharedPreferences | Last successful Schedule update information | Preserve synchronization timestamps so the application can indicate when locally available Schedule information was last updated. |
| **Sprint 4** | Saved Andes Events | Persistent SQLite database | Saved Events tab | Preserve bookmarked events across application restarts and allow offline access independently of the live university event catalog. |
| Sprint 4 | Andes Events Catalog | Persistent SQLite database | Previously retrieved university events | Store structured event information locally so users can browse the eligible event catalog when disconnected. |
| Sprint 4 | Pending Schedule Operations | Persistent SQLite outbox | Add to Schedule functionality | Prevent unconfirmed user actions from being lost after connectivity interruptions or application restarts. |

**Storage mechanisms:** Sprint 3 primarily used SharedPreferences for lightweight preferences and synchronization metadata. Sprint 4 introduced dedicated SQLite databases for structured event records and persistent pending operations.

---

### e. Multi-threading / concurrency strategies



| Sprint | Feature | Concurrency strategy | Where it was applied | Why it was necessary |
|---|---|---|---|---|
| **Sprint 3** | Schedule Availability Retrieval | Concurrent asynchronous requests | Retrieving personal schedule data and selected friends' availability | Reduce cumulative network waiting time by requesting independent information concurrently rather than sequentially. |
| Sprint 3 | Multiple Friends' Availability | Future-based concurrent retrieval | Loading busy/free information for multiple selected friends | Allow independent availability requests to overlap and improve responsiveness when comparing several schedules. |
| **Sprint 4** | Andes Events Loading | Concurrent SQLite and Firestore requests using `Future.wait` | Initial event catalog loading | Allow cached events to be displayed independently while the complete authoritative catalog is retrieved from Firestore. |
| Sprint 4 | Andes Events Refresh | Single-flight asynchronous requests | Manual refresh, reconnection, and automatic catalog updates | Prevent several simultaneous triggers from producing unnecessary duplicate Firestore requests. |
| Sprint 4 | Andes Events State Management | Generation validation and stale-response protection | Cache loading, Firestore responses, and connectivity changes | Prevent delayed or outdated asynchronous results from replacing newer confirmed event information. |
| Sprint 4 | Andes Events Cache Synchronization | Serialized asynchronous cache writes | SQLite catalog replacement | Prevent conflicting operations from overwriting newer cached data and preserve consistency between event records and synchronization metadata. |
| Sprint 4 | Add to Schedule Synchronization | Serialized asynchronous operation processing | Persistent Schedule outbox | Coordinate pending operations, prevent overlapping synchronization attempts, and maintain consistent operation states. |

**Concurrency clarification:** These strategies use asynchronous I/O concurrency rather than manually created CPU threads or Dart isolates.

**Sprint 4 performance evidence:** In a controlled synthetic test, the concurrent Andes Events loading strategy reduced the time required for the authoritative result from approximately 250 ms to 168 ms, representing a 32.8% reduction. These results are from simulated I/O delays, not production Firebase measurements.

---

### f. Caching strategies



| Sprint | Feature | Caching strategy | Where it was applied | Why it was necessary |
|---|---|---|---|---|
| **Sprint 3** | Schedule Information | Firebase Firestore local persistence | Previously retrieved personal calendar blocks | Allow previously accessed Schedule information to remain available during temporary connectivity interruptions. |
| Sprint 3 | Friends' Availability | Reuse of previously retrieved availability information | Schedule comparison with selected friends | Preserve previously loaded busy/free information when remote services cannot be reached. |
| Sprint 3 | Schedule Cache Freshness | Persistent last-updated metadata | Schedule offline status | Distinguish previously retrieved information from newly synchronized data and communicate its age to the user. |
| **Sprint 4** | Andes Events Catalog | Cache-then-network | University events discovery | Display locally cached information while requesting the latest complete event catalog from Firestore. |
| Sprint 4 | Offline University Events | Persistent SQLite cache with a rolling 15-day window | Andes Events catalog | Retain relevant upcoming events for offline consultation without storing the complete historical catalog. |
| Sprint 4 | Expired Event Removal | Time-based cache eviction | Andes Events local catalog | Remove events that no longer fall within the eligible time window instead of retaining irrelevant records. |
| Sprint 4 | Cache Synchronization | Atomic cache replacement after successful server retrieval | SQLite event records and synchronization metadata | Keep cached event information consistent and avoid replacing valid offline data when network requests fail. |
| Sprint 4 | Cache Freshness | Last successful synchronization timestamp | Andes Events offline interface | Inform users when the cached catalog was last updated and prevent outdated information from being presented as current. |

