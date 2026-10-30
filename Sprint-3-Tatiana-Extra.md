# Sprint 3 Tatiana Extra (Tatiana Pérez Suancha, Java team)

This page explains, with screenshots, code and its reasons, what Tatiana built for Sprint 3 in the Java app (`SPRINT-3-JAVA`). It complements the team page [[Sprint 3|Sprint-3]] and was prepared from her pull requests (#63 to #73, #75, #76, #90, #98, #102, #105, #107, #109, #111, #119, #121 and #123).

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

| Requirement | Tatiana's implementation | PR |
|---|---|---|
| Local storage | **Room database** (SQLite) for the Create Group draft, in two related tables; **JSON file** with the last BQ3 result; last sync time of each group in SharedPreferences | #119, #121, #123 |
| Multi-threading | **Serial queue** `parch-draft` for every draft read and write; **tasks inside a task** to open Group Details (`parch-group-open` and `parch-group-read`); file queue `parch-insight-file` | #121, #123 |
| Caching | **LRU in memory** of the groups opened last (`GroupMemoryCache`, 20 groups); BQ3 result in memory, then Firestore, then the file | #121, #123 |
| Eventual connectivity | **Create Group** keeps the draft and turns the button off and back on; **Group Details** shows the saved copy with its sync time | #119 |
| BQs | **BQ7** (Sprint 3) and **BQ3** (Sprint 2), shown in the team dashboard and in Compare Availability | #66, #107, #109, #111 |

---

## Features: Sprint 2 parts and Sprint 3 work

| # | Feature | Tatiana's part |
|---|---|---|
| F1 | Automatic *Commuting* status | Campus area check with the Fused Location Provider and the runtime location permission (#63, #64) |
| F2 | Recommended slot, BQ3 | `slot_selected` event and the BQ3 query; in Sprint 3 the answer is shown inside Compare Availability (#66, #107, #109) |
| F3 | Context-aware plan card | Plan card in Group Details with the travel time and the late warning (#68) |
| F4 | Best-slot recommender | `PreferenceRanking`, by each member's preferred hours (#70) |
| F5 | Sign in with Firebase Auth | *Continue as* card that restores the session with `getCurrentUser()` (#71) |
| F6 | Groups, activities and RSVPs in Firestore | Create Group writes the group and its invitations; Group Details listens in real time (#72, #90) |
| F7 | Travel time from Google Maps | Travel time in the Group Details plan card with the timeout and fallback (#73) |

**Views:** Groups screen and shared bottom navigation (#76), Group Details (#75, #90), Create Group with input rules (#90, #102), shared top header, calendar logo and app icon (#98). **Team dashboard:** the app sends its analytics events to Firestore (#105).

<img src="images/tatiana/01-groups-list.png" width="190"> <img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/main/img/S3_Create_Group_Typing.png" width="190"> <img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/main/img/S3_Group_Details_Owner_Share_Link.png" width="190"> <img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/main/img/S3_Group_Details_Members.png" width="190">

*Phone: Groups list, Create Group with an invite, and the members of Group Details listening in real time. Emulator: the new group with its pending invite.*

<img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/main/img/S3_Group_Details_Online.png" width="190"> <img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/main/img/S3_Group_Details_Online.png" width="190"> <img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/main/img/S3_Group_Details_Late.png" width="190"> <img src="images/tatiana/10-compare-preferred-hours-and-bq3.png" width="190">

*Phone: Group Details online (synced just now, F1 off campus with the phone's GPS, F3/F7 travel time from Google Maps) and F4 ranking by preferred hours with the BQ3 answer. Emulator: F1 on campus and the F3 late warning.*

<img src="images/tatiana/07-continue-as-session-restored.png" width="190">

*Phone: F5 Continue as with the saved session.*

---

## BQs

| ID | Implemented by | Type | Business question | Rationale |
|---|---|---|---|---|
| **BQ7** (Sprint 3) | Tatiana Pérez Suancha | **Type 3. Feature Analysis** | At which step do most users abandon the activity creation process: group selection, category selection, date and time selection, location, activity details, or review? | The creation form has several inputs. Knowing where people leave shows which part is too complex and should be simplified. It is Type 3 because it is aggregated over all users to guide product decisions. |
| **BQ3** (Sprint 2) | Tatiana Pérez Suancha | **Type 2. Direct User Experience Improvement** | What percentage of the time slots suggested by the recommendation engine are accepted by the organizer without being changed? | It measures whether the recommender is useful, and the answer changes what the user sees: the most accepted position is marked *Recommended*. |

**How BQ7 is answered.** `CreationFlowTracker` gives each opening of the New Activity form an id (`flow_id`) and logs `creation_started`, `creation_step_viewed` (with the step index) and `creation_finished`. The backend groups the events by attempt, takes the highest step reached by each abandoned attempt, and the team dashboard shows the step where most people leave (`insights/bq7_creation_abandonment`).

<img src="images/tatiana/T-BQ7-creation-flow-tracker.png" width="640">

---

## Eventual connectivity

### Create Group without network

| Field | Value |
|---|---|
| Title | Creating a group while offline |
| Event | The user fills Create Group, or loses the connection while filling it |
| System response | The draft is saved on every change. Offline, the *Create Group* button turns off and a notice says *You are offline. Your draft is saved and you can create the group when the connection comes back.*. When the network returns the button turns on by itself. Closing or killing the app does not lose the draft |
| Antipatterns avoided | Losing what the user wrote; a button that fails without explanation; a button that stays disabled after reconnecting |
| Caching strategy | Network only to create; local draft |
| Storage type | Room (SQLite) |
| Data type | Group name, date, time and invited emails (persistent until the group is created) |

<img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/main/img/S3_Create_Group_Typing.png" width="190"> <img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/main/img/S3_Create_Group_Draft_Restored.png" width="190"> <img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/main/img/S3_Group_Invite_Prompt.png" width="190"> <img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/main/img/S3_Create_Group_Offline.png" width="190">

*Phone: the form being filled; after killing the app and opening it again the name and the invite come back from Room; offline the button turns off and the notice explains why.*

<img src="images/tatiana/T-EC-1-create-group-connectivity.png" width="640">

### Group Details without network

| Field | Value |
|---|---|
| Title | Group Details from the saved copy |
| Event | The user opens a group without internet |
| System response | The group shows from the phone with *Offline - showing the saved copy*, the time of its last sync, the campus check and the travel time estimate |
| Antipatterns avoided | Empty screen; old data shown as if it were fresh |
| Caching strategy | LRU in memory, then Firestore cache, then network |
| Storage type | Firestore offline persistence + SharedPreferences (last sync time) |
| Data type | Group, members and plans (shared, change often) |

<img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java/main/img/S3_Group_Details_Offline.png" width="190">

*Phone, offline: saved copy, campus check and walking estimate.*

---

## Local storage

1. **Create Group draft in Room** (`ParchDatabase`, `GroupDraftDao`, `GroupDraftStore`). A draft has many invites, so it lives in two related tables (`group_drafts` and `draft_invites`) instead of one text with all the emails. Each account has its own draft. Saving the draft and its emails is one transaction, so they change together or not at all, and deleting the draft removes its emails through the foreign key.
2. **Last BQ3 result in a JSON file** (`SlotAcceptanceFile`). It is one small document always read whole, so a file is enough. It is written to a temporary file first, so a closed app never leaves half a result, and it survives when Firestore clears its own cache.
3. **Last sync time of each group** (`GroupSyncStore`, SharedPreferences), so Group Details can say how old its data is even when the app opens offline.

<img src="images/tatiana/T-LS-1-room-database.png" width="640">

<img src="images/tatiana/T-LS-2-draft-dao-save.png" width="700">

<img src="images/tatiana/T-LS-3-slot-acceptance-file-save.png" width="700">

---

## Multi-threading

1. **Draft queue** (`GroupDraftStore`, thread `parch-draft`). Room does not allow database work on the main thread, and it is I/O. One serial queue for the whole app means reads and writes run in the order they were sent: the last draft always wins and a read never sees half a write. The answer is posted to the main thread.
2. **Opening Group Details: tasks inside a task** (`GroupOpenLoader`). A parent task (`parch-group-open`, one thread, so two openings answer in order) starts one child per read (`parch-group-read`, two threads) and waits for both. The reads do not depend on each other, so together they take as long as the slower one. The children run in another pool, because a parent waiting inside its own pool could block it with nobody left to run them. A read that fails does not lose the other.
3. **BQ3 file** on its own queue (`parch-insight-file`).

<img src="images/tatiana/T-MT-1-draft-store-save.png" width="700">

<img src="images/tatiana/T-MT-2-draft-store-load.png" width="700">

<img src="images/tatiana/T-MT-3-group-open-loader.png" width="700">

---

## Caching

1. **Groups opened last, LRU in memory** (`GroupMemoryCache`, Android `LruCache`, 20 groups, key with the account). Group Details draws at once from memory and Firestore replaces it when it answers, so there is no time limit. When it is full the group not used for the longest time goes first. `LruCache` is synchronized inside, so screens can use it from any thread.
2. **BQ3 result: cache, falling back to network.** First the result in memory (10 minutes), then the Firestore document, then the file on the phone when Firestore has no copy and there is no connection.

<img src="images/tatiana/T-CA-1-group-memory-cache.png" width="640">

<img src="images/tatiana/T-CA-2-insights-cache-network.png" width="700">

---

## Viva: how to justify each strategy

- **Why Room for the draft and not SharedPreferences:** the draft has a one-to-many relation (a draft, many invites); two tables with a foreign key and a transaction keep them consistent.
- **Why a file for BQ3:** one small document read whole, the same for every account; it does not need a table, and it outlives Firestore's cache.
- **Why a serial queue for the draft:** database I/O off the main thread, and the order of saves is kept, so the last one wins without locks.
- **Why tasks inside a task in Group Details:** two independent reads at the same time, and a separate pool for the children to avoid blocking the parent's pool.
- **Why an LRU for groups:** the screen draws instantly from memory with bounded memory (20 groups), and Firestore keeps it fresh.
- **Why Create Group turns the button off offline:** creating sends invitations through the backend; the draft keeps the work, and the button comes back by itself.