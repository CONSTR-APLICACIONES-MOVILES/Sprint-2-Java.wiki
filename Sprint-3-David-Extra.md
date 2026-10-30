# Sprint 3 David Extra (David Alfonso Pérez Rojas, Java team)

This page explains, with screenshots, code and its reasons, what David built for Sprint 3 in the Java app (`SPRINT-3-JAVA`). It complements the team page [[Sprint 3|Sprint-3]] and was prepared from his pull requests (#55, #57, #62, #65, #74, #77 to #79, #86, #89, #91, #95, #97, #99, #101, #110, #114, #117, #118 and #124).

Screenshots marked *phone* were taken on a real Xiaomi 25078RA3EL (Android 15); the rest on the Android emulator. All of them run against the real Firebase project `parchapp-ee6cc`. Code images are the real code in `develop`, with their line numbers.

**Contents**

- [Summary](#summary)
- [Features: Sprint 2 parts and Sprint 3 work](#features-sprint-2-parts-and-sprint-3-work)
- [BQs](#bqs)
- [Eventual connectivity](#eventual-connectivity)
- [Local storage](#local-storage)
- [Multi-threading](#multi-threading)
- [Caching](#caching)
- [Viva: how to justify each strategy](#viva-how-to-justify-each-strategy)

---

## Summary

| Requirement | David's implementation | PR |
|---|---|---|
| Local storage | **Availability status on the phone** (SharedPreferences, per account): status, duration, *free until*, *next activity*, motion flag, revision and sync state | #55, #124 |
| Multi-threading | **Serial queue** `parch-presence-sync` that publishes the status to the backend; the Routes API call on its own executor | #118, #124 |
| Caching | **LRU travel-time cache** (`TravelTimeCache`): 100 entries, 15 minutes, reused only for the same destination and a nearby origin | #79, #118 |
| Eventual connectivity | Status changes offline are **saved and published later** (only the latest revision); travel time falls back to a walking estimate; offline banner | #77, #117, #124 |
| BQs | **BQ2** and **BQ6** (Sprint 3), **BQ8** (Sprint 2) | #93, #99, #114 |

---

## Features: Sprint 2 parts and Sprint 3 work

| # | Feature | David's part |
|---|---|---|
| F1 | Automatic *Commuting* status | `StatusService` with accelerometer sampling and the suggestion in Set Availability Status (#55) |
| F2 | Recommended slot, BQ3 | `was_modified` flag saved when the activity is confirmed in Activity Created (#65) |
| F3 | Context-aware plan card | `ConnectivityMonitor` and the offline banner (#77) |
| F4 | Best-slot recommender | `SoonestRanking`, which breaks ties by the earliest start (#78) |
| F5 | Sign in with Firebase Auth | Log out, which clears `UserSession` and returns to Sign In (#57) |
| F6 | Groups, activities and RSVPs in Firestore | Activity Created reads and writes the activity and its reminder setting (#62) |
| F7 | Travel time from Google Maps | The travel-time client with the 8 s timeout and the walking fallback, and the cache (#79, #118) |

**Views:** Set Availability Status (#86), Activity Created and Confirmed (#89), Alerts and reminders (#91), Profile, Privacy and Settings (#95). **Sprint 3:** Flutter features ported to Java (#110: Suggested Times, RSVP telemetry, expected reply time), F1 aligned with Flutter (#101), status sync with the backend and status expiry (#124).

<img src="images/david/R-18-status-sheet-motion-detection.png" width="190"> <img src="images/david/R-19-commute-suggestion-real-sensor.png" width="190"> <img src="images/david/R-20-dashboard-commuting-motion-sensor.png" width="190">

*Phone, F1 with the real accelerometer: detection active while the sheet is open, the suggestion after shaking the phone, and the status set by the motion sensor.*

<img src="images/david/04-compare-soonest-ranking.png" width="190"> <img src="images/david/05-profile.png" width="190"> <img src="images/david/09-logged-out-sign-in.png" width="190"> <img src="images/david/06-privacy-and-settings.png" width="190">

*Phone: F4 Soonest ranking (8:00 AM first), Profile with Log out, Sign In after logging out (F5, no saved session left), Privacy and settings.*

<img src="images/david/F2-2-activity-created-decision-saved.png" width="190"> <img src="images/david/F6-7-reminder-30-min-saved.png" width="190">

*Emulator: Activity Created with the recommendation decision (F2) and the reminder saved (F6).*

<img src="images/david/07-alerts-and-reminders.png" width="190"> <img src="images/david/08-suggested-times.png" width="190"> <img src="images/david/F6-9-invitation-before-rsvp.png" width="190"> <img src="images/david/F6-10-rsvp-accepted.png" width="190">

*Phone: Alerts and reminders, Suggested Times. Emulator: an invitation and its RSVP.*

---

## BQs

| ID | Implemented by | Type | Business question | Rationale |
|---|---|---|---|---|
| **BQ2** (Sprint 3) | David Alfonso Pérez Rojas | **Type 1. App Telemetry** | What percentage of activity creation requests fail or time out when users submit a new activity? | The creation flow is central; failed or slow submissions stop users from making plans, so the team needs to see reliability problems. It is Type 1 because it measures the app's own behavior. |
| **BQ6** (Sprint 3) | David Alfonso Pérez Rojas | **Type 2. Direct User Experience Improvement** | At what time after an invitation is sent are pending participants most likely to respond to a reminder? | It tunes reminder timing, so people get notified when they are most likely to answer and fewer useless reminders are sent. |
| **BQ8** (Sprint 2) | David Alfonso Pérez Rojas | **Type 3. Feature Analysis** | Which core coordination functionalities are used least frequently during the process of organizing an activity? | It shows which features the team should improve or promote. |

**How BQ2 is answered.** Every creation entry point logs `activity_create_attempt` and then `activity_create_result` with the same session id, the duration in milliseconds, *success* or *failure*, and an error code. The share of failures and slow results comes from `bq2_activity_creation_failures.sql`, and the team dashboard has a BQ2 card.

<img src="images/david/D-BQ2-activity-creation-telemetry.png" width="700">

**How BQ6 is answered.** When a reminder is delivered, the app logs it with its strategy, sequence, delay and the delivery time measured by the server (`ReminderTelemetry`), and `bq6_reminder_response_timing.sql` relates each reminder to when people answered.

<img src="images/david/D-BQ6-reminder-telemetry.png" width="700">

---

## Eventual connectivity

### Changing the availability status without network

| Field | Value |
|---|---|
| Title | Status saved on the phone, published later |
| Event | The user changes their availability status (manually or from the motion sensor) without internet |
| System response | The status changes at once on the phone and on the Dashboard. The sheet says *Saved here - waiting to sync with your groups. Tap to retry.* Several changes offline are **coalesced**: only the latest revision is published, when the network is back while the app is open or the next time the app starts. A status whose duration already expired is not published |
| Antipatterns avoided | Blocking the change because there is no network; sending stale statuses in order after reconnecting; silent failure |
| Caching strategy | Local first, background sync (queue of one: the latest revision) |
| Storage type | SharedPreferences (per account) |
| Data type | Availability status, its duration and expiry, revision and sync state |

<img src="images/david/01-status-saved-offline-pending-sync.png" width="190"> <img src="images/david/02-status-sheet-waiting-to-sync.png" width="190">

<img src="images/david/03-status-sheet-synced-online.png" width="190">

*Phone, offline: the status changes to Deep Focus at once, and the sheet says it is waiting to sync. Then, opening the app with internet, it was published: "Synced to your privacy settings until 11:57 AM".*

<img src="images/david/D-EC-2-status-sync-finish.png" width="700">

<img src="images/david/D-EC-1-status-expiry.png" width="640">

### Travel time without network (F7) and offline banner (F3)

Without network or when Google takes more than 8 seconds, the card shows a walking estimate instead of an error (*≈ 19 min walking to Mario Laserna Building - estimate*). `ConnectivityMonitor` shows the offline banner.

<img src="images/david/F3-2-offline-banner-and-F7-fallback.png" width="190"> <img src="images/david/06-suggested-times-offline.png" width="190">

*Offline banner and walking estimate; Suggested Times offline says it needs the server and loads by itself when the network returns.*

---

## Local storage

**Availability status** (`StatusService`, SharedPreferences, keys per account). It keeps the status, its duration, *free until*, *next activity*, whether it came from the motion sensor, and in Sprint 3 a **revision number** and the **sync state** (pending, error, expired). It is persistent, so the status survives closing the app and the sync knows what is left to publish. SharedPreferences fits because it is a few small values read by key.

<img src="images/david/D-LS-1-status-saved-locally.png" width="700">

---

## Multi-threading

1. **Status sync queue** (`AvailabilityStatusSyncCoordinator`, thread `parch-presence-sync`). Publishing the status is a network call, so it runs off the main thread. It is a serial queue and only one publication is in flight at a time; when it finishes it checks whether a newer revision appeared and publishes that one, so the backend ends with the latest status. Shared state is protected with a lock. It starts with the app and also listens to connectivity changes.
2. **Routes API call** on its own executor (`DistanceMatrixClient`), with the 8 s timeout, so the plan card never freezes.

<img src="images/david/D-MT-1-status-sync-start.png" width="640">

<img src="images/david/D-MT-1b-status-sync-latest-on-worker.png" width="760">

<img src="images/david/D-MT-2-routes-client-executor.png" width="760">

---

## Caching

**Travel time, LRU** (`TravelTimeCache`). A `LinkedHashMap` in access order, at most **100** entries, each valid for **15 minutes** (traffic changes). A time is reused only for the **same destination** and a **nearby origin**, so moving across the city measures again. The methods are `synchronized` because the answer arrives on a worker thread while the card reads from the main thread. It avoids calling the Routes API every time a plan card is drawn.

<img src="images/david/D-CA-1-travel-cache-near-origin.png" width="700">

<img src="images/david/D-CA-2-travel-cache-put.png" width="700">

---

## Viva: how to justify each strategy

- **Why local first for the status:** the status is the user's own data and must change instantly, even on the bus; publishing can wait.
- **Why only the latest revision is published:** after five changes offline, the group only needs the current status; sending all of them in order would show stale statuses.
- **Why a serial queue with one publication in flight:** it keeps the order and avoids two publications racing; the lock protects the shared state.
- **Why an LRU for travel time:** the card is drawn often, the Routes API costs time and quota, and memory stays bounded at 100 entries; 15 minutes because traffic changes.
- **Why the walking fallback:** the card always shows a useful time and the user can continue.
- **Why expiry is checked before publishing:** a status for one hour that is published three hours later would be false.
