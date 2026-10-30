> **Juan David Guzmán Casadiego (Java):** full explanation with screenshots, code and measurements in [[Sprint 3 JD Extra|Sprint-3-JD-Extra]].
>
> **Tatiana Pérez Suancha (Java):** [[Sprint 3 Tatiana Extra|Sprint-3-Tatiana-Extra]].
>
> **David Alfonso Pérez Rojas (Java):** [[Sprint 3 David Extra|Sprint-3-David-Extra]].

## 1. Business Questions

The following Business Questions (BQs) define the information and knowledge that can be obtained from ParchApp's data through an analytics engine. 

| ID | Type | Business Question | Justification |
|---|---|---|---|
| **BQ1** | **Type 1. App Telemetry** | What is the average response time of the availability engine when calculating common time slots for groups of different sizes? | The availability engine is one of ParchApp's core technical components. Measuring its response time helps detect performance problems and determine whether larger groups significantly affect calculation time. |
| **BQ2** | **Type 1. App Telemetry** | What percentage of activity creation requests fail or time out when users submit a new activity? | The prototype includes a complete activity creation flow. Monitoring failed or delayed submissions allows the development team to identify reliability problems that could prevent users from successfully creating plans. |
| **BQ3** | **Type 2. Direct User Experience Improvement** | What percentage of the time slots suggested by the recommendation engine are accepted by the organizer without being changed? | Understanding which recommendations users accept allows ParchApp to improve future suggestions and present alternatives that are better aligned with the actual behavior of groups. |
| **BQ4** | **Type 2. Direct User Experience Improvement** | How often are activity invitations accepted when one or more participants are marked as busy during the proposed time slot? | The prototype distinguishes between available and busy users. This information helps determine whether a busy calendar block should always be treated as a strict restriction or whether some users still accept activities during those periods. |
| **BQ5** | **Type 2. Direct User Experience Improvement** | How does the average time required for all participants to respond to an activity invitation vary by group size? | Groups of different sizes may require different amounts of time to reach a decision. This information can help ParchApp adapt how pending responses and expected coordination times are presented to organizers. |
| **BQ6** | **Type 2. Direct User Experience Improvement** | At what time after an invitation is sent are pending participants most likely to respond to a reminder? | This information can improve reminder timing so that users receive notifications when they are most likely to respond, reducing unnecessary notifications while helping groups reach decisions faster. |
| **BQ7** | **Type 3. Feature Analysis** | At which step do most users abandon the activity creation process: group selection, category selection, date and time selection, location, activity details, or review? | The prototype contains several inputs during activity creation. Identifying where users abandon the process can reveal unnecessary complexity and indicate which parts of the creation flow should be simplified or redesigned. |
| **BQ8** | **Type 3. Feature Analysis** | Which core coordination functionalities are used least frequently during the process of organizing an activity? | Comparing the use of features such as Groups, Compare Availability, Schedule, Invitations, and Alerts helps determine which functionalities provide value and which may need to be redesigned, made more visible, or removed. |
| **BQ9** | **Type 3. feature Analysis** | How often is the Compare Availability feature used before creating an activity, and how does its use affect the percentage of activities that reach Confirmed status? | Compare Availability is one of the central features represented in the prototype. This question evaluates whether users actually use it and whether activities supported by availability comparison are more likely to reach confirmation. |
| **BQ10** | **Type 3. Feature Analysis** | Which activity categories, study, sports, social, or other, are selected most and least frequently, and what percentage of activities in each category reach Confirmed status? | The activity-creation prototype includes a category selector. Analyzing its usage can help determine whether the current categories are useful, whether some should be prioritized, and whether new categories should be introduced. |
| **BQ11** | **Type 4. Benefits from Data** | Which time periods and campus areas concentrate the highest number of confirmed student activities? | Aggregated and anonymized activity patterns could provide useful information to universities, student organizations, and nearby businesses when deciding when and where to provide activities, services, or promotions. |
| **BQ12** | **Type 4. Benefits from Data** | Which combinations of activity category, group size, and time period concentrate the highest number of confirmed activities? | Aggregated demand patterns could help restaurants, activity providers, student organizations, and other partners understand what types of plans student groups organize, when they organize them, and the typical size of those groups. |
| **BQ13** | **Type 5. Multiple Purposes** | Which recommended time slots achieve the highest confirmation rate, and how can these patterns be used to improve future time recommendations for similar groups? | This question combines direct user experience improvement and feature analysis. Better historical knowledge can improve future recommendations while also measuring the effectiveness of the recommendation engine. |
| **BQ14** | **Type 5. Multiple Purposes** | Which reminder strategy leads groups to confirm activities faster while requiring the fewest notifications, and how does this vary by group size? | This question combines direct user experience improvement and feature analysis. It helps ParchApp identify reminder strategies that reduce the time needed to confirm an activity while avoiding unnecessary notifications. The result can improve the user experience by making reminders less intrusive and can also help the development team evaluate and refine the notification feature according to group size. |

---
## 2. Implemented Business Questions Sprint 2

| ID | Implemented by | Type | Business Question | Rationale |
|---|---|---|---|---|
| **BQ1** | Juan David Guzmán Casadiego | Type 1. App Telemetry | What is the average response time of the availability engine when calculating common time slots for groups of different sizes? | The availability engine is the core of ParchApp. Measuring its latency by group size shows whether large groups slow down the experience. It is Type 1 because it measures a technical resource, it uses internal telemetry and the answer is not shown to the user. |
| **BQ3** | Tatiana Perez Suancha | Type 2. Direct User Experience Improvement | What percentage of the time slots suggested by the recommendation engine are accepted by the organizer without being changed? | Knowing which suggestions organisers accept helps the app show better options. It is Type 2 because it is based on the user's own interactions and the answer returns to the user: the slot position that groups usually accept is marked as *Recommended*, feature F2. |
| **BQ3** | Gabriel Enrique Rodríguez Pinto |Type 2. Direct User Experience Improvement |What percentage of the time slots suggested by the recommendation engine are accepted by the organizer without being changed?|It measures how often users accept recommended slots unchanged, helping improve future suggestions based on their interactions. |
| **BQ4** Changed | Gabriel Polania | Type 2. Direct User Experience Improvement | How often do users use the quick meeting-duration slots available in the Schedule screen?| We want to improve the Schedule experience by evaluating whether allowing users to personalize their quick meeting-duration options provides a better user experience than requiring everyone to use the same predefined durations. |
| **BQ5** | Jhon Vega | Type 2. Direct User Experience Improvement | How does the average time required for all participants to respond to an activity invitation vary by group size? | Groups of different sizes need different amounts of time to reach a decision. The Flutter app logs `rsvp_submitted` every time a member answers, and a nightly Cloud Function turns those events into the expected time until everyone replies for each group size. It is Type 2 because it comes from the users' own answers and the result goes back to them: the Active Groups roster card shows organisers how long groups like theirs usually take and warns them when replies are taking longer than usual. |
| **BQ8** | David Alfonso Pérez Rojas | Type 3. Feature Analysis | Which core coordination functionalities are used least frequently during the process of organizing an activity? | Comparing how often Groups, Compare Availability, Schedule, Invitations and Alerts are opened shows which features give value and which need a redesign. It is Type 3 because it measures features that are not used over time and the answer affects adding, removing or updating them. It is not shown to the user. |
| **BQ13** | Gabriel Enrique Rodríguez Pinto | Type 5. Multiple Purposes |Which recommended time slots achieve the highest confirmation rate, and how can these patterns be used to improve future time recommendations for similar groups? | It evaluates which recommended slots are most often confirmed and uses those results to improve future suggestions. It is Type 5 because it combines feature analysis with direct user experience improvement. |

## 3. Implemented Business Questions Sprint 3

| ID | Implemented by | Type | Business Question | Rationale |
|---|---|---|---|---|
| **BQ9** Changed| Gabriel Polania | **Type 3. Feature Analysis**  | How often are activities created from the Schedule screen compared with other activity-creation entry points in ParchApp?| Knowing how many activities originate from Schedule helps evaluate whether the availability-planning experience is being used as a starting point for creating activities. It is Type 3 because the information is aggregated across users and is intended to help the product team understand feature usage and make future product decisions |
| **BQ9** (Java) | Juan David Guzmán Casadiego | **Type 3. Feature Analysis** | How often is the Compare Availability feature used before creating an activity, and how does its use affect the percentage of activities that reach Confirmed status? | Compare Availability is the core of ParchApp, so we need to know if people really use it before planning and if it pays off: plans made after comparing should be confirmed more often. It is Type 3 because it is aggregated over all users and helps the team decide whether to keep investing in the feature. **How it is answered:** the app logs `activity_created` with `source = suggested_slot` (from a Compare Availability slot) or `comparison_id` (from a Schedule comparison with friends), and `activity_confirmed` when a plan reaches CONFIRMED. The backend counts both groups and their confirmation rate (`bq9_comparison_confirmation.sql`, and the BQ9 card of the team dashboard, which also uses the real activity status in Firestore). |
| **BQ7** (Java) | Tatiana Pérez Suancha | **Type 3. Feature Analysis** | At which step do most users abandon the activity creation process: group selection, category selection, date and time selection, location, activity details, or review? | Knowing where people leave the New Activity form shows which step is too complex and should be simplified. It is Type 3 because it is aggregated over all users to guide product decisions. The app logs each attempt and the steps it reaches (`CreationFlowTracker`) and the team dashboard shows the step where most attempts stop. Details: [[Sprint 3 Tatiana Extra|Sprint-3-Tatiana-Extra]]. |
| **BQ2** (Java) | David Alfonso Pérez Rojas | **Type 1. App Telemetry** | What percentage of activity creation requests fail or time out when users submit a new activity? | Failed or slow submissions stop users from making plans, so the team needs to see reliability problems. It is Type 1 because it measures the app's own behavior. Every entry point logs an attempt and its result with duration, success or failure and error code (`ActivityCreationTelemetry`). Details: [[Sprint 3 David Extra|Sprint-3-David-Extra]]. |
| **BQ6** (Java) | David Alfonso Pérez Rojas | **Type 2. Direct User Experience Improvement** | At what time after an invitation is sent are pending participants most likely to respond to a reminder? | It tunes reminder timing, so people are notified when they are most likely to answer and fewer useless reminders are sent. The app logs each delivered reminder with its strategy, sequence and delivery time (`ReminderTelemetry`). Details: [[Sprint 3 David Extra|Sprint-3-David-Extra]]. |

### b. Features to be delivered in Sprint 3

Features for schedule view:

- Google Calendar import into the Schedule module. (external service and auth)
- Schedule timeline visualization with the user’s imported events.
- Comparison of availability between the current user and selected friends.
- Calculation and display of common available time slots.
- Nearby Friends functionality based on the user’s current location. (context aware) GPS is used as a sensor
- Manual meeting-duration selection.
- Customizable quick meeting-duration slots. (type 2)
- Activity creation from the Schedule screen.

#### Java team: features delivered in Sprint 3 (Sprint 2 features included)

| # | Required item | Feature | Responsible | Juan David Guzmán Casadiego's part |
|---|---|---|---|---|
| F1 | Uses a sensor | Automatic *Commuting* status | David Alfonso Pérez Rojas | Live status card in the Dashboard that changes to *Commute / In Transit to Motion sensor* when the suggestion is accepted |
| F2 | Answers a Type 2 BQ | Recommended slot, BQ3 | Tatiana Pérez Suancha | *★ Recommended* badge in Compare Availability, read from `insights/bq3_slot_acceptance` |
| F3 | Context-aware | Context-aware plan card | Tatiana Pérez Suancha | Same card in Today's Plans of the Dashboard: travel time, *You won't make it on time* and offline banner |
| F4 | Smart feature | Best-slot recommender | **Juan David Guzmán Casadiego** | `AvailabilityEngine` and `OverlapRanking`, computed off the main thread; works offline with the saved group |
| F5 | Authentication | Sign in with Firebase Auth | **Juan David Guzmán Casadiego** | Email and password, **Google Sign-In** (working on the real project `parchapp-ee6cc`), *Continue as* with the saved session, and offline handling |
| F6 | External service, backend | Groups, activities and RSVPs in Firestore | Tatiana Pérez Suancha | Dashboard reads my groups and today's plans, in parallel and cache-then-network |
| F7 | External service | Travel time from Google Maps | David Alfonso Pérez Rojas | Travel time cached per activity, reused only near where it was measured |

**New in Sprint 3 by Juan David Guzmán Casadiego**

- **Schedule screen** with the Flutter team's design, ported to Java, keeping the Java features: Google Calendar import (free/busy, 56 days), timeline of my busy blocks and my friends', common slots, hours/minutes duration stepper, and planning from a slot or, after comparing friends, without one.
- **Compare Availability full screen** (issue #29) and **Groups list** (issue #28).
- **BQ9** tracking in the app (`activity_created` with `source` / `comparison_id`, `activity_confirmed`) and its card in the team dashboard.
- **Eventual connectivity** for Sign In, Dashboard and Compare Availability, and **multithreading** for the Dashboard (sections c and e).

#### Changes from Sprint 2 and its feedback (Juan David Guzmán Casadiego)

| Before (Sprint 2) | Now (Sprint 3) | Why |
|---|---|---|
| The app ran against the local Firebase emulators | Connected to the real Firebase project `parchapp-ee6cc` (Auth, Firestore, Functions) | A real, shared backend for both apps |
| Google Sign-In showed *Configure the Firebase OAuth client* | Google Sign-In works (OAuth client and SHA fingerprints registered) | F5 was incomplete |
| Travel time used the Distance Matrix API | Uses the **Routes API** (`computeRouteMatrix`), with the same 8 s timeout and walking fallback | Google no longer enables the legacy Distance Matrix API on new projects |
| The Java Schedule had its own design | Same design as the Flutter Schedule, keeping the Java features | Both apps look and behave the same |
| Offline, Sign In opened Google and said *Email or password is incorrect* | Offline banner, Google is not opened, honest messages, *Continue as* works offline | Eventual connectivity antipatterns |
| The Dashboard waited for the network and loaded one read after the other | Cache, then network, both reads in parallel, refresh on reconnect | Faster first screen (1.84 s vs 3.33 s) and never empty |
| The offline banner only appeared if the app started offline | It appears and hides when the connection changes while the app is open | Bug found while testing |
| The saved travel time was reused after moving across the city | Reused only within 300 m of where it was measured | Wrong travel times |

### c. Eventual connectivity strategies

> **Juan David Guzmán Casadiego (Java):** full explanation with screenshots, code and measurements in [[Sprint 3 JD Extra|Sprint-3-JD-Extra]].


The Schedule follows an **online-first strategy with local fallback**. When the device has connectivity, the application retrieves the most recent schedule and availability information from Firebase. When connectivity is unavailable, the application attempts to keep previously available schedule information visible instead of immediately blocking the user with an error screen.

Three main connectivity scenarios are handled:

- **Online:** the application retrieves current data from Firebase and displays the most recent schedule and availability information.
- **Offline with previously available data:** the Schedule remains usable with locally available information and indicates that the displayed data may not be up to date.
- **Offline without previously available data:** the application displays a specific offline state and asks the user to reconnect and retry.

The application also monitors connectivity changes. When the device recovers its internet connection, the Schedule automatically requests fresh information again, replacing the previously displayed offline data.

Some operations are intentionally treated as online-only. For example, importing new events from Google Calendar requires an internet connection because the application must communicate with the Google Calendar API. In this case, the application detects the offline state before executing the operation and displays an explanatory message instead of allowing the request to fail unexpectedly.

This strategy was added to Schedule because users should still be able to access useful planning information when connectivity is temporarily unavailable, while operations that inherently require a remote service remain clearly identified as online-only.

#### Java app: eventual connectivity in every functionality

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

Screenshots and code: [[Sprint 3 JD Extra|Sprint-3-JD-Extra]].

#### Java team: Juan David Guzmán Casadiego: F5 Sign In, F6 Dashboard, F4 Compare Availability

ParchApp Java is **online-first for anything other people share** (plans and groups are edited by the whole group, so the backend is the source of truth) and **offline-first for what is already on the phone**. Firestore keeps a local copy of every document the app read, and `ConnectivityMonitor` (`registerDefaultNetworkCallback`) tells each screen when the connection is lost or comes back. Code: PR #116, issue #43.

**Scenario 1: Sign In without network (F5)**

| Field | Value |
|---|---|
| Title | Signing in while offline |
| Event | The user opens Sign In, or taps Continue with Google, Sign in or Forgot password, without internet |
| System response | A banner says signing in needs internet and the saved session still works. Google is not opened; a message says *You're offline. Connect to sign in with Google, or use Continue as Juan*. Email sign-in and password reset say the device is offline. **Continue as** opens the app offline with the session Firebase saved on the phone |
| Antipatterns avoided | Redirecting to Google without checking the connection; the misleading *Email or password is incorrect* when the real problem is the network; an infinite spinner |
| Caching strategy | Network only for signing in; the restored session is local |
| Storage type | Firebase Auth's local session store (persisted by the SDK on the device) |
| Data type | Credentials and session token (persistent, sensitive) |

<img src="images/juan-david/EC-1-sign-in-offline-banner.png" width="210"> <img src="images/juan-david/EC-2-google-offline-message.png" width="210">

**Scenario 2: Opening the Dashboard with no or slow network (F6, Juan David part)**

| Field | Value |
|---|---|
| Title | Dashboard: cache, then network |
| Event | The user opens the app (or comes back to the Dashboard) with no connection or a slow one |
| System response | My groups and today's plans show at once from the phone; the network answer then replaces them. Offline, a banner says the data is saved. When the connection returns, the banner hides and the Dashboard reloads by itself, without reopening |
| Antipatterns avoided | Empty screen while waiting; stale data that never refreshes after reconnecting; no feedback about why the data may be old |
| Caching strategy | **Cache, then network** (two reads: `Source.CACHE`, then `Source.DEFAULT`) + refresh on reconnect |
| Storage type | Firestore offline persistence (SQLite on the device, managed by the SDK) |
| Data type | Groups and planned activities (shared, change often) |

Measured on the emulator in airplane mode: 6 groups from the cache in 114 ms and 5 plans in 148 ms. Back online: refreshed from the network in 781 ms / 1144 ms.

<img src="images/juan-david/EC-4-dashboard-offline-from-cache.png" width="210"> <img src="images/juan-david/EC-5-dashboard-back-online-refreshed.png" width="210">

**Scenario 3: Compare Availability without network (F4)**

| Field | Value |
|---|---|
| Title | Best-slot recommender offline |
| Event | The user opens Compare Availability, or loses the connection while comparing |
| System response | The group and its members' busy blocks come from the phone, and `AvailabilityEngine` computes and ranks the slots locally, so the recommendation still works. Planning needs the backend, so the button says **Connect to plan • time** and is disabled; it turns back into **Schedule Plan** by itself when the network returns |
| Antipatterns avoided | Blocking the whole screen because one action needs the network; a button that stays disabled after reconnecting; a publish that fails without explanation |
| Caching strategy | Cache for the data (Firestore), local computation; network only for publishing |
| Storage type | Firestore offline persistence |
| Data type | Group members and their busy blocks |

<img src="images/juan-david/EC-6-compare-offline-slots-from-saved-data.png" width="210"> <img src="images/juan-david/EC-7-compare-back-online-plan-enabled.png" width="210">

### d. Local storage strategies

Local storage is used for information that belongs to the user's personal interface configuration and does not need to be synchronized with the backend. The main local-storage strategy is the persistence of **custom quick meeting-duration slots** using `SharedPreferences`.

Users can personalize the quick-duration buttons displayed in Schedule by adding, editing, or removing preferred values. These preferences are stored locally on the device and associated with the authenticated user's identifier. When the user returns to Schedule, the application restores the saved configuration instead of resetting the interface to the default durations.

For example, while the default configuration may contain values such as 30, 45, 60, and 120 minutes, a user may replace them with durations that better match their own scheduling habits.

Local storage was selected for this functionality because these values are lightweight UI preferences, do not require collaboration with other users, and do not need to be stored remotely in Firebase. This reduces unnecessary network operations while preserving the personalized Schedule experience between sessions on the same device.

#### Java team: Juan David Guzmán Casadiego: saved copy of the Schedule

`OfflineScheduleRepository` saves every answer of `getScheduleFriends` and `getScheduleDay` on the phone, in **SharedPreferences as JSON, one copy per signed-in user** (another account on the same phone never sees it). Only free/busy minutes are saved, never event titles. When the backend cannot be reached, Schedule shows the saved copy instead of an error.

- **Persistent, not transient:** the copy survives closing the app and restarting the phone, which is the point: the user opens Schedule on the bus without signal and still sees the week.
- **Age of the data:** each day is saved with its time, and offline Schedule says *Offline - showing your schedule saved from 11:45 AM. Planning needs a connection.*
- **Storage limit:** at most **30 days per user**. An index in save order removes the oldest day when a new one is saved, because SharedPreferences is loaded whole into memory and must not grow forever.
- **Why SharedPreferences and not a database:** the data is small (a few busy blocks per day), read by key (user + day + friends) and never queried; a key-value store is enough. Code: PR #120.

<img src="images/juan-david/CACHE-1-schedule-offline-saved-copy-with-time.png" width="210">

### e. multi-threading/concurrency strategy

The Schedule feature applies asynchronous concurrency to independent I/O operations during availability comparison. Personal schedule data and friends’ busy-time data are retrieved at the same time instead of sequentially. In addition, availability requests for multiple selected friends are executed concurrently.

This strategy was appropriate because these operations are independent, network-bound tasks. Running them concurrently reduces cumulative waiting time and improves responsiveness, while the common availability calculation is performed only after all required data has been collected.

#### Java team: Juan David Guzmán Casadiego: Dashboard loading and the availability engine

**1. Dashboard: groups and today's plans in parallel** (issue #34, PR #115). The Dashboard needs two Firestore reads that do not depend on each other. `DashboardLoader` sends both to an `ExecutorService` (fixed pool of 2 threads named `parch-dashboard`, background priority). Each read uses `Tasks.await`, which is only allowed off the main thread, and posts its result to the main thread with `MainThread.post` as soon as it is ready. The main thread only draws, so the groups show without waiting for the plans and nothing blocks the UI.

*Why:* both reads are network I/O, the classic cause of a blocked main thread; doing them at the same time cuts the wait to the slower of the two instead of their sum.

*Measured* (4 cold opens on the emulator against the real project, `ParchPerf` logs):

| | Groups | Plans | Dashboard ready (parallel) | One after the other |
|---|---|---|---|---|
| Average | 1497 ms | 1836 ms | **1839 ms** | 3333 ms |

About **45% less waiting**. A Perfetto system trace (CPU profiler to System Trace) shows both `Dashboard.load` sections on the `parch-dashboard` threads. The frames that draw the data stay under 16 ms; the only long frame (88.8 ms) is the first draw of the screen after inflating the layout, before any data arrives.

**2. AvailabilityEngine: slots computed off the main thread (F4).** Intersecting and ranking every member's busy blocks is CPU work, so `findCommonSlotsAsync` runs it on a **single-thread executor** (`parch-availability`) and delivers the ranked slots on the main thread. One thread works as a **serial queue**: if the user switches the ranking (Most free -> Preferred hours -> Soonest) quickly, the answers arrive in the same order, so an old result never overwrites a new one. That avoids the race condition without locks. Each calculation logs its duration (it feeds BQ1) and is marked with a Trace section for the profiler.

Tests (`BackgroundThreadsTest`): threads are named after their pool, the serial queue keeps the order of 50 tasks, and the pool of two really runs both reads at the same time.

### f. Caching strategies

Caching is used for remote Schedule information that may still be useful when temporary connectivity problems occur.

The application relies on Firestore local persistence to retain previously retrieved Firebase data on the device. This allows schedule-related information that has already been accessed to remain available when the network becomes temporarily unavailable.

In addition, the application stores metadata indicating the time of the last successful Schedule update. This allows the interface to distinguish between current online information and previously retrieved information being used as a fallback.

Caching makes sense in the Schedule module because schedules and availability data are remote information that users may still need to consult during short periods without connectivity. Instead of replacing the entire screen with an error, the application can preserve useful information and later synchronize again when connectivity returns.

#### Java team: Juan David Guzmán Casadiego: Schedule days in memory (LRU)

Every tap on a day of the Schedule week called the backend (`getScheduleDay`, 0.4-1 s), even for a day seen seconds before. `ScheduleDayCache` keeps those answers **in memory**, so a day is read in three layers: **memory to network to phone** (the saved copy above).

| Question | Answer |
|---|---|
| What is cached | The busy blocks of me and the compared friends for one day (key: user + date + friends) |
| Why | Avoid a network call (latency, data) when moving between days of the same week |
| Where | RAM, an **LRU**: `LinkedHashMap` in access order; `get` and `put` are O(1) |
| How much | 14 days (the two weeks the selector shows); when full, the least recently used day goes |
| How long | 5 minutes per day (TTL), because a friend can change their calendar; after that the network is asked again |
| Invalidation | Cleared after importing my Google Calendar, because my busy blocks changed |
| Without network | Memory still answers for 5 minutes; then the saved copy on the phone |
| When the network returns | The next tap on an expired day goes to the network and refreshes memory and phone |

*Measured on the emulator:* Tuesday from the network in **436 ms**; switching Friday <-> Tuesday afterwards from memory in **0 ms**. The methods are `synchronized` because answers arrive on Firebase threads while the screen reads from the main thread. Code: PR #120, issue #46.

