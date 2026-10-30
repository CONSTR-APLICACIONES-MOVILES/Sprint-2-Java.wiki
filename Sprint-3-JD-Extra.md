# Sprint 3 JD Extra (Juan David Guzmán Casadiego, Java team)

This page explains, with screenshots, code and measurements, everything Juan David built for Sprint 3 in the Java app (`SPRINT-3-JAVA`). It complements the team page [[Sprint 3|Sprint-3]].

The existing app screenshots were taken on the Android emulator or on the real phone described in *Test on a real device*, against the real Firebase project `parchapp-ee6cc`. The refreshed Profile screenshot was taken on Android Studio's `Medium_Phone` emulator with the local `demo-parchapp` Firebase emulators. Code, log and measurement images show the original development tooling; every code image is the real code from `develop` (or from the PR that adds it), with its line numbers.

**Contents**

- [Summary](#summary)
- [Sprint 2 features and changes from the feedback](#sprint-2-features-and-changes-from-the-feedback)
- [a. Features delivered in Sprint 3](#a-features-delivered-in-sprint-3)
- [b. BQ9](#b-bq9)
- [Eventual connectivity: scenarios and behavior (15 points)](#eventual-connectivity-scenarios-and-behavior-15-points)
- [Eventual connectivity in every functionality](#eventual-connectivity-in-every-functionality)
- [c. Eventual connectivity strategies](#c-eventual-connectivity-strategies)
- [d. Local storage strategy](#d-local-storage-strategy)
- [e. Multi-threading strategy](#e-multi-threading-strategy)
- [f. Caching strategy](#f-caching-strategy)
- [Test on a real device](#test-on-a-real-device)
- [Tests and how to reproduce](#tests-and-how-to-reproduce)
- [Viva: justifying the strategies of Tatiana and David](#viva-justifying-the-strategies-of-tatiana-and-david)

---

## Summary

| Requirement | Juan David's implementation | PR / issue |
|---|---|---|
| Multi-threading | The Dashboard loads groups and plans **in parallel** on two worker threads. `AvailabilityEngine` computes the slots on a **serial queue** | #115 / #34 |
| Local storage | **Saved copy of the Schedule** on the phone (SharedPreferences, JSON per user, at most 30 days, shows when it was saved) | #120 |
| Eventual connectivity | **Sign In**, **Dashboard** (cache, then network) and **Compare Availability** offline; **Schedule** with its saved copy | #116 / #43, #120 |
| Caching | **LRU in memory of the Schedule days** (14 days, 5 minutes), in front of the network and the saved copy | #120 / #46 |
| BQ9 | Compare Availability use before creating an activity and its confirmation rate | #112, Backend #7 / #40 |

---

## Sprint 2 features and changes from the feedback

In Sprint 2 Juan David was responsible for **F4 Best-slot recommender** and **F5 Sign in with Firebase Auth**, plus his parts in F1, F2, F3, F6 and F7. All of them are still in the app. This is what changed:

| Before (Sprint 2) | Now (Sprint 3) | Why |
|---|---|---|
| The app ran against the local Firebase emulators | Connected to the real project `parchapp-ee6cc` (Auth, Firestore, Cloud Functions) | A real backend shared by both apps |
| Google Sign-In showed *Configure the Firebase OAuth client* | Google Sign-In works (OAuth client and SHA fingerprints registered) | F5 was incomplete |
| Travel time used the Distance Matrix API | Uses the **Routes API** (`computeRouteMatrix`), with the same 8 s timeout and walking fallback | Google no longer enables the legacy Distance Matrix API on new projects |
| The Java Schedule had its own design | Same design as the Flutter Schedule, keeping the Java features | Both apps look and behave the same |
| Offline, Sign In opened Google and said *Email or password is incorrect* | Offline banner, Google is not opened, honest messages, *Continue as* works offline | Eventual connectivity antipatterns |
| The Dashboard waited for the network and did one read after the other | Cache, then network; both reads in parallel; refresh when the network returns | Faster first screen and never empty |
| The offline banner only appeared if the app started offline | Appears and hides while the app is open | Bug found while testing |
| A saved travel time was reused after moving across the city | Reused only within 300 m of where it was measured | Wrong travel times |

<img src="images/jd-extra/F5-6-google-account-picker.png" width="200"> <img src="images/jd-extra/01-sign-in-online-continue-as.png" width="200"> <img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/main/img/S3_Profile_With_Logout.png" width="200">

*Google Sign-In and Continue as from the existing captures. The refreshed Profile image shows the current profile with Log out on `Medium_Phone` using local demo data.*

---

## a. Features delivered in Sprint 3

| # | Feature | Juan David's part |
|---|---|---|
| F1 | Automatic *Commuting* status | Live status card in the Dashboard (*Commute / In Transit - Motion sensor*) |
| F2 | Recommended slot, BQ3 | *★ Recommended* badge in Compare Availability |
| F3 | Context-aware plan card | The card in Today's Plans of the Dashboard: travel time, *You won't make it on time*, offline banner |
| **F4** | **Best-slot recommender** | **`AvailabilityEngine` and `OverlapRanking`**, off the main thread, works offline |
| **F5** | **Sign in with Firebase Auth** | **Email and password, Google Sign-In, Continue as, Log out, offline handling** |
| F6 | Groups, activities and RSVPs in Firestore | Dashboard reads groups and today's plans (in parallel, cache then network) |
| F7 | Travel time from Google Maps | Travel time cached per activity, reused only nearby |

**New in Sprint 3:** Schedule with the Flutter design (Google Calendar import, timeline, common slots, duration stepper, planning from a slot or without one after comparing), the full Compare Availability screen, the Groups list, BQ9, and the four strategies below.

<img src="images/jd-extra/02-dashboard-online.png" width="200"> <img src="images/jd-extra/03-dashboard-plan-card-and-groups.png" width="200"> <img src="images/jd-extra/04-groups-list.png" width="200">

*Dashboard (F1 status card, F3 plan card with travel time from Google Maps), and Groups list.*

<img src="images/jd-extra/05-compare-availability-online.png" width="200"> <img src="images/jd-extra/06-compare-ranking-preferred-hours.png" width="200"> <img src="images/jd-extra/07-schedule-online-common-slots.png" width="200">

*F4 Compare Availability (Most free and Preferred hours rankings, ★ Recommended), and Schedule with 14 common slots.*

---

## b. BQ9

| ID | Implemented by | Type | Business question | Rationale |
|---|---|---|---|---|
| **BQ9** | Juan David Guzmán Casadiego | **Type 3. Feature Analysis** | How often is the Compare Availability feature used before creating an activity, and how does its use affect the percentage of activities that reach Confirmed status? | Compare Availability is the core of ParchApp, so the team needs to know whether people use it before planning and whether it pays off: plans made after comparing should be confirmed more often. It is Type 3 because it is aggregated over all users and helps decide whether to keep investing in the feature. It comes from the Sprint 1 list (row BQ9). |

**How it is answered**

1. When an activity is created, the app logs `activity_created`. It says the plan was made **after comparing** when it came from a Compare Availability slot (`source = suggested_slot`) or from a Schedule comparison with friends (`comparison_id`).
2. When the app sees a plan in `CONFIRMED`, it logs `activity_confirmed` once.
3. The backend counts both groups and their confirmation rate (`bq9_comparison_confirmation.sql`, and `buildComparisonConfirmation` for the team dashboard, which also reads the real status of each activity in Firestore).

<img src="images/jd-extra/BQ9-1-made-after-comparing.png" width="700">

<img src="images/jd-extra/BQ9-2-activity-created-event.png" width="760">

When the plan comes from a Schedule comparison, `publishActivity` also receives the comparison evidence, so the backend's own BQ9 measure counts it (same fields as the Flutter app):

<img src="images/jd-extra/BQ9-3-put-attribution.png" width="760">

Backend: one row per activity, split by comparison use, with the confirmation rate of each group:

<img src="images/jd-extra/BQ9-4-backend-build-comparison-confirmation.png" width="760">

---

## Eventual connectivity: scenarios and behavior (15 points)

**Approach.** ParchApp is **online-first for data other people share** (groups and plans are edited by the whole group, so the backend is the source of truth) and **offline-first for what is already on the phone** (Firestore keeps a local copy of every document the app read, and Schedule keeps its own saved copy). The app always shows something useful, says clearly when it is offline, and turns actions back on by itself when the network returns.

**How the app knows.** `ConnectivityMonitor` listens to the default network (`registerDefaultNetworkCallback`) and every screen subscribes to it. When the default network is lost it goes offline at once (asking for the active network at that moment can still return the lost one):

<img src="images/jd-extra/EC-6-connectivity-monitor-lost.png" width="760">

### Scenario 1: Sign In without network (F5)

| Field | Value |
|---|---|
| Title | Signing in while offline |
| Event | The user opens Sign In, or taps *Continue with Google*, *Sign in* or *Forgot password?*, without internet |
| System response | A banner says signing in needs internet and the saved session still works. Google is **not opened**. The message says *You're offline. Connect to sign in with Google, or use Continue as Juan*. Email sign-in and password reset say the device is offline. **Continue as** opens the app offline with the session Firebase saved on the phone |
| Antipatterns avoided | Redirecting to Google without checking the connection; *Email or password is incorrect* when the real problem is the network; an infinite spinner |
| Caching strategy | Network only for signing in; the restored session is local |
| Storage type | Firebase Auth's session, persisted on the device by the SDK |
| Data type | Credentials and session token (persistent, sensitive) |

<img src="images/jd-extra/10-sign-in-offline-banner.png" width="200"> <img src="images/jd-extra/11-google-offline-message.png" width="200"> <img src="images/jd-extra/12-email-sign-in-offline-message.png" width="200">

*Offline banner; tapping Google; signing in with email. In all cases the app stays on Sign In and points to Continue as.*

<img src="images/jd-extra/EC-2-sign-in-google-click.png" width="640">

<img src="images/jd-extra/EC-1-sign-in-is-offline.png" width="760">

### Scenario 2: Opening the Dashboard with no or slow network (F6, Juan David's part)

| Field | Value |
|---|---|
| Title | Dashboard: cache, then network |
| Event | The user opens the app or comes back to the Dashboard with no connection or a slow one |
| System response | The groups and today's plans show at once from the phone, then the network answer replaces them. Offline, a banner says the data is saved. When the network returns the banner hides and the Dashboard **reloads by itself** |
| Antipatterns avoided | Empty screen while waiting; stale data that never refreshes after reconnecting; no explanation of why the data may be old |
| Caching strategy | **Cache, then network** (`Source.CACHE`, then `Source.DEFAULT`) + refresh on reconnect |
| Storage type | Firestore offline persistence (SQLite managed by the SDK) |
| Data type | Groups and planned activities (shared, change often) |

<img src="images/jd-extra/13-dashboard-offline-from-cache.png" width="200"> <img src="images/jd-extra/14-dashboard-back-online-refreshed.png" width="200">

*Offline: saved groups and plans with the banner (the travel time falls back to the walking estimate, F7). Back online: banner gone, travel time from Google Maps again.*

Why *cache first* matters, measured offline: the saved plans were on screen in **86 ms**, while Firestore took **9.7 s** to give up on the network. Without the cache step the user would have waited almost ten seconds:

<img src="images/jd-extra/LOG-2-dashboard-cache-then-network-offline.png" width="640">

Refresh when the connection comes back:

<img src="images/jd-extra/EC-5-dashboard-reconnect-refresh.png" width="760">

### Scenario 3: Compare Availability without network (F4)

| Field | Value |
|---|---|
| Title | Best-slot recommender offline |
| Event | The user opens Compare Availability, or loses the connection while comparing |
| System response | The group and its members' busy blocks come from the phone and `AvailabilityEngine` computes and ranks the slots locally, so the recommendation still works. Planning needs the backend, so the button says **Connect to plan • time** and is off; it turns back into **Schedule Plan** by itself when the network returns |
| Antipatterns avoided | Blocking the whole screen because one action needs the network; a button that stays disabled after reconnecting; a publish that fails without explanation |
| Caching strategy | Cache for the data (Firestore), local computation; network only for publishing |
| Storage type | Firestore offline persistence |
| Data type | Group members and their busy blocks |

<img src="images/jd-extra/15-compare-offline-connect-to-plan.png" width="200"> <img src="images/jd-extra/16-compare-back-online-schedule-plan.png" width="200">

<img src="images/jd-extra/EC-3-compare-update-button.png" width="700">

<img src="images/jd-extra/EC-4-compare-connectivity-listener.png" width="640">

### Scenario 4: Schedule without network

| Field | Value |
|---|---|
| Title | Schedule from the saved copy |
| Event | The user opens Schedule or changes the day without internet |
| System response | The week shows from the copy saved on the phone, with *Offline - showing your schedule saved from 11:59 AM. Planning needs a connection.* |
| Antipatterns avoided | Empty timeline (loss of context); old data shown as if it were fresh |
| Caching strategy | Memory to network to saved copy (see d and f) |
| Storage type | SharedPreferences (JSON per user) |
| Data type | Free/busy minutes of me and my friends (never event titles) |

<img src="images/jd-extra/17-schedule-offline-saved-copy.png" width="200">

---

### Eventual connectivity in every functionality

The rubric asks for a strategy in **each** functionality. This is the full list of the Java app, with who built each part. The screens marked *new* got their strategy in PR #122 (Juan David).

| Functionality | Without internet | Strategy | By |
|---|---|---|---|
| Welcome | Works the same | Always offline (static screen) | Team |
| Sign In (F5) | Banner, Google is not opened, honest messages, *Continue as* works | Network only to sign in, local session | Juan David |
| Create Account (*new*) | Banner, Google is not opened, the form is kept | Network only | Juan David |
| Dashboard (F6 part, F1 card, F3 card) | Saved groups and plans at once, banner, reload when the network returns | Cache, then network | Juan David |
| Set Availability Status, Quick status (F1) | Works the same, the status is saved on the phone | Always offline (SharedPreferences) | David |
| Travel time (F3, F7) | Walking estimate | Cache (LRU), then Routes API, then walking fallback | David, Tatiana |
| Groups list (*new*) | Banner, groups and next plans from the phone, honest text when plans can not load, reload | Network, falling back to cache | Juan David |
| Group Details (F6) | Saved group with *last synced* time | Firestore cache + saved sync time | Tatiana |
| Create Group | The draft is kept, the button turns off and back on by itself | Local draft + network only to create | Tatiana |
| Compare Availability (F4, F2) | Slots computed from the saved group, *Connect to plan* | Cached data, local computation | Juan David, Tatiana (BQ3 in memory) |
| New Activity (*new*) | *Connect to the internet to create the activity. Your form stays as you left it.* | Network only to publish | Juan David |
| Activity Created (*new*) | Banner, honest error, loads again when the network returns; reminder checks the network | Network only + automatic retry | Juan David |
| Suggested Times (*new*) | *Suggested times need the server; they will load when you are back online*, then loads by itself | Network only + automatic retry | Juan David |
| Schedule | Saved week with its time; import checks the network first (*new*) | Memory, network, saved copy | Juan David |
| Alerts (*new*) | Saved alerts with their time; answering and reminders check the network | Network, falling back to saved copy | Juan David |
| Profile, photo, Privacy settings | Photo and settings kept on the phone | Local storage | David |

**Shared pieces.** `OfflineGuard` checks the network before an action that needs the server and gives one honest message; the check runs on every tap, so nothing stays disabled after reconnecting. `ConnectivityWatcher` shows the banner and reloads the screen when the network comes back.

<img src="images/jd-extra/EC-7-offline-guard-block.png" width="700">

<img src="images/jd-extra/EC-8-offline-guard-network-error.png" width="700">

<img src="images/jd-extra/EC-9-connectivity-watcher.png" width="600">

**Alerts saved on the phone.** Each alert list the backend answers is saved (SharedPreferences, JSON per user, with its time); without network the saved list is shown instead of an empty screen:

<img src="images/jd-extra/EC-10-offline-alerts-get.png" width="700">

<img src="images/jd-extra/01-groups-list-offline.png" width="200"> <img src="images/jd-extra/02-alerts-offline-saved-copy.png" width="200"> <img src="images/jd-extra/04-schedule-import-offline-message.png" width="200"> <img src="images/jd-extra/05-new-activity-offline-form-kept.png" width="200">

*Groups list, Alerts from the saved copy, Schedule import and New Activity, all without internet.*

<img src="images/jd-extra/06-suggested-times-offline.png" width="200"> <img src="images/jd-extra/07-suggested-times-back-online.png" width="200"> <img src="images/jd-extra/08-create-account-offline-google.png" width="200">

*Suggested Times offline and loading by itself when the network returns; Create Account offline.*

---

## c. Eventual connectivity strategies

| Where | Strategy | Why there |
|---|---|---|
| Sign In | Network only for signing in, local session for *Continue as* | Signing in must be checked by Firebase; the session already on the phone is enough to enter |
| Dashboard | Cache, then network + refresh on reconnect | It is the first screen: it must never be empty, and groups and plans are shared data that must end up fresh |
| Compare Availability | Cached data, local computation, network only to publish | The recommendation is computed on the phone, so it can work offline; publishing a plan involves other people and the backend |
| Schedule | Network, falling back to the saved copy (with memory in front) | The user often checks the week on the move; the copy says how old it is |

---

## d. Local storage strategy

**Saved copy of the Schedule** (`OfflineScheduleRepository`). Every answer of `getScheduleFriends` and `getScheduleDay` is saved on the phone in **SharedPreferences, as JSON, one copy per signed-in user**. Only free/busy minutes are saved, never event titles.

- **Persistent, not transient:** the copy survives closing the app and restarting the phone, which is the point: Schedule still shows the week on the bus without signal.
- **Age of the data:** each day is saved with the time it was saved, and offline Schedule tells the user.
- **Storage limit:** at most **30 days per user**. An index in save order removes the oldest day when a new one is saved, because SharedPreferences is loaded whole into memory and must not grow forever.
- **Why SharedPreferences and not a database:** the data is small (a few busy blocks per day), read by key (user + day + friends) and never queried, so a key-value store is enough.

<img src="images/jd-extra/LS-1-save-day.png" width="760">

<img src="images/jd-extra/LS-2-trim-index.png" width="640">

---

## e. Multi-threading strategy

### 1. Dashboard: groups and today's plans in parallel

The Dashboard needs two Firestore reads that do not depend on each other. `DashboardLoader` sends both to an `ExecutorService` (fixed pool of 2 threads named `parch-dashboard`, background priority). Each read waits for Firestore with `Tasks.await`, which is only allowed off the main thread, and posts its result to the main thread with `MainThread.post` as soon as it is ready. The main thread only draws, so the groups show without waiting for the plans.

*Why:* both reads are network I/O, the classic cause of a blocked main thread. Doing them at the same time cuts the wait to the slower of the two instead of their sum.

The pools: named threads (easy to find in the profiler) with background priority, so drawing the screen always goes first:

<img src="images/jd-extra/MT-1-background-threads.png" width="700">

Both reads sent to the pool at the same time:

<img src="images/jd-extra/MT-3-dashboard-loader-load.png" width="760">

Each read on its worker thread: cache first, then network, and the answer posted to the main thread:

<img src="images/jd-extra/MT-2-dashboard-loader-submit.png" width="760">

The blocking read, only called from a worker:

<img src="images/jd-extra/MT-5-blocking-load-groups.png" width="700">

**Measured** (4 cold opens against the real project; a Perfetto system trace confirms both reads run on `parch-dashboard` threads and the frames that draw the data stay under 16 ms):

| | Groups | Plans | Dashboard ready (parallel) | One after the other |
|---|---|---|---|---|
| Average | 1497 ms | 1836 ms | **1839 ms** | 3333 ms |

About **45% less waiting**.

<img src="images/jd-extra/LOG-1-dashboard-parallel-measured.png" width="680">

### 2. AvailabilityEngine: slots computed off the main thread (F4)

Intersecting and ranking every member's busy blocks is CPU work, so `findCommonSlotsAsync` runs it on a **single-thread executor** (`parch-availability`) and delivers the ranked slots on the main thread. One thread works as a **serial queue**: if the user switches the ranking quickly (Most free -> Preferred hours -> Soonest), the answers arrive in the same order, so an old result never overwrites a new one. That avoids a race condition without locks. Each calculation logs its duration for BQ1 and is marked with a Trace section for the profiler.

<img src="images/jd-extra/MT-4-availability-engine-async.png" width="760">

---

## f. Caching strategy

**Schedule days in memory, LRU** (`ScheduleDayCache`). Every tap on a day of the Schedule week called the backend (`getScheduleDay`), even for a day seen seconds before. Now a day is read in three layers: **memory -> network -> saved copy on the phone**.

| Question | Answer |
|---|---|
| What is cached | The busy blocks of me and the compared friends for one day (key: user + date + friends) |
| Why | Avoid a network call (latency, data) when moving between days of the same week |
| Where | RAM, an **LRU**: `LinkedHashMap` in access order; `get` and `put` are O(1) |
| How much | 14 days (the two weeks the selector shows); when full, the least recently used day goes |
| How long | 5 minutes per day (TTL), because a friend can change their calendar |
| Invalidation | Cleared after importing my Google Calendar, because my busy blocks changed |
| Without network | Memory still answers for 5 minutes, then the saved copy on the phone |
| When the network returns | The next tap on an expired day goes to the network and refreshes memory and phone |

`get`: expired entries are removed and treated as missing. `synchronized`, because answers arrive on Firebase threads while the screen reads from the main thread:

<img src="images/jd-extra/CA-1-schedule-day-cache-get.png" width="600">

`put`: when there are more than 14 days, the least recently used one goes:

<img src="images/jd-extra/CA-2-schedule-day-cache-put.png" width="600">

The three layers:

<img src="images/jd-extra/CA-3-schedule-get-day-three-layers.png" width="760">

**Measured:** the first time each day comes from the network (247–352 ms); after that it comes from memory in 0 ms:

<img src="images/jd-extra/LOG-3-schedule-memory-vs-network.png" width="520">

---

## Test on a real device

Everything below was run on Juan David's phone: **Xiaomi 25078RA3EL, Android 15 (HyperOS), 3-button navigation**, against the real Firebase project. Offline means airplane mode **and** Wi-Fi off (HyperOS keeps Wi-Fi on in airplane mode).

| What | Result on the phone |
|---|---|
| Google Sign-In (F5) | Works with the account of the phone |
| Travel time (F7) | Real GPS of the phone and Routes API: *250 min to Mario Laserna Building - Google Maps* |
| Compare Availability (F4, F2) | Ranked slots and *Recommended* |
| Schedule caching | First time from the network (201 ms), then from memory (0 ms) |
| F1 with the real accelerometer | Shaking the phone shows *Movement detected*; accepting it sets *Commute / In Transit - Motion sensor* |
| Offline: Sign In, Dashboard, Compare, Schedule, Groups, Alerts | Banner, saved data, honest messages, *Connect to plan* |
| Network back | The Dashboard reloads by itself and the banner hides |

**Two bugs found only on the real phone, both fixed (PR #122):**

1. **Bottom buttons hidden by the navigation bar.** The app targets Android 15+, where screens are drawn behind the system bars. On a phone with the 3-button bar it covered *I already have an account* and the bottom tabs. `SystemBarsInsets` now keeps every screen clear of the system bars and the keyboard.
2. **Groups list offline.** The plans line stayed empty while Firestore waited for the network. It now uses the same cache-then-network loader as the Dashboard.

<img src="images/jd-extra/real/01-welcome-buttons-above-nav-bar.png" width="180"> <img src="images/jd-extra/real/04-dashboard-google-signed-in.png" width="180"> <img src="images/jd-extra/real/05-dashboard-plan-card-travel-time.png" width="180"> <img src="images/jd-extra/real/06-compare-availability.png" width="180">

*Welcome with the buttons above the navigation bar, Google Sign-In, real travel time, Compare Availability.*

<img src="images/jd-extra/real/18-status-sheet-motion-detection.png" width="180"> <img src="images/jd-extra/real/19-commute-suggestion-real-sensor.png" width="180"> <img src="images/jd-extra/real/20-dashboard-commuting-motion-sensor.png" width="180"> <img src="images/jd-extra/real/07-schedule.png" width="180">

*F1 with the real accelerometer: detection active, suggestion, and the Dashboard showing Motion sensor. Schedule.*

<img src="images/jd-extra/real/10-sign-in-offline.png" width="180"> <img src="images/jd-extra/real/11-google-offline-message.png" width="180"> <img src="images/jd-extra/real/12-dashboard-offline-cache.png" width="180"> <img src="images/jd-extra/real/13-compare-offline-connect-to-plan.png" width="180">

<img src="images/jd-extra/real/14-schedule-offline-saved-copy.png" width="180"> <img src="images/jd-extra/real/15-groups-offline.png" width="180"> <img src="images/jd-extra/real/16-alerts-offline-saved-copy.png" width="180"> <img src="images/jd-extra/real/17-dashboard-back-online.png" width="180">

*Offline on the phone: Sign In, Google message, Dashboard from cache, Compare, Schedule saved copy, Groups, Alerts saved copy, and back online.*

---

## Tests and how to reproduce

| Test | What it checks |
|---|---|
| `BackgroundThreadsTest` | Threads are named after their pool; the serial queue keeps the order of 50 tasks; the pool of two runs both reads at the same time |
| `ScheduleDayCacheTest` | TTL of 5 minutes, LRU eviction, clear after import, the saved copy keeps the newest days |
| `CreateActivitySheetTest`, `ComparisonEvidenceTest`, `FirebaseActivityAttributionTest` | Which plans count as made after comparing (BQ9) and the fields sent to `publishActivity` |
| `teamInsights.test.js` (Backend) | BQ9 grouping and confirmation rate |

**Reproduce the measurements**

```
adb logcat -s ParchPerf            # Dashboard and Schedule timings
adb shell cmd connectivity airplane-mode enable    # offline scenarios
adb shell cmd connectivity airplane-mode disable   # network returns
```

For the profiler: Android Studio -> Profiler -> CPU --> System Trace, then look for the `Dashboard.load` and `AvailabilityEngine.findCommonSlots` sections on the `parch-dashboard` and `parch-availability` threads.

---

## Viva: justifying the strategies of Tatiana and David

**Tatiana Pérez Suancha**

- **Local storage, Create Group draft** (`GroupDraftStore`, SharedPreferences, one draft per account). The draft is saved on every change, restored when the screen opens and deleted when the group is created. *Why SharedPreferences:* small key-value data of one screen, so no database is needed. *Why persistent:* if Android kills the app, nothing written is lost.
- **Connectivity, Create Group:** offline the button turns off and a notice says the draft is saved; when the network returns it turns on by itself.
- **Connectivity, Group Details:** `GroupSyncStore` remembers when each group last came from the server, so the screen says how old the data is even when the app opens offline.
- **Multi-threading:** the travel time of the Group Details card is computed on a worker thread (single-thread executor in the Routes client) and the location is read asynchronously, so the screen never freezes.

**David Alfonso Pérez Rojas**

- **Caching, travel time** (`TravelTimeCache`): an LRU (`LinkedHashMap` in access order), at most 100 entries, 15 minutes each, reused only for the same destination and a nearby origin, `synchronized`. *Why:* it avoids calling the Routes API every time the card is drawn, and expires because traffic changes.
- **Local storage, availability status** (`StatusService`, SharedPreferences): status, duration, *free until*, *next activity* and whether the status came from the motion sensor. It persists, so the status survives closing the app.
- **Connectivity:** F7 falls back to a walking estimate when Google does not answer in 8 seconds or there is no network. F1 works offline because the status is local.