# Sprint 4: ParchApp (Java & Flutter)

This page is the index of Sprint 4. It follows points 2, 3, 4 and 5 of the Sprint 4 description and links to the section of each teammate. The content of each Java section is available in `docs/` of the [SPRINT-3-JAVA repository](https://github.com/CONSTR-APLICACIONES-MOVILES/SPRINT-3-JAVA/tree/main/docs)

**Flutter code:** [Sprint-4-Flutter](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter)

**Java code:** [SPRINT-4-JAVA](https://github.com/CONSTR-APLICACIONES-MOVILES/SPRINT-4-JAVA)

**Backend code:** [Backend](https://github.com/CONSTR-APLICACIONES-MOVILES/Backend)

**Dashboard:** [parchapp-ee6cc.web.app](https://parchapp-ee6cc.web.app)

| Teammate | Page |
|---|---|
| Juan David Guzmán Casadiego | [Sprint 4 JD Extra](Sprint-4-JD-Extra) and [Schedule like Flutter, friends hidden offline, and Andes Events](Sprint-4-JD-Schedule-and-Andes-Events) |
| David Alfonso Pérez Rojas | [Sprint 4 David Extra](Sprint-4-David-Extra) |
| Tatiana Pérez Suancha | [Sprint 4 Tatiana Extra](Sprint-4-Tatiana-Extra) |
| Gabriel Polania Olarte (Flutter) | [Sprint 4 Gabriel polania](Sprint-4-Gabriel-polania) |
| Gabriel Pinto (Flutter) | [Sprint 4 Gabriel Pinto](Sprint-4-Gabriel-Pinto) |
| Jhon Vega (Flutter) | [Sprint 4 Jhon Vega Extra](Sprint-4-Jhon-Vega-Extra) |

---

## 2. Value proposition

University students lose time and plans coordinating schedules through chat, and ParchApp finds the time that works for everyone and turns it into a confirmed plan.

### One-line version
> **ParchApp turns "when can we all meet?" into a confirmed plan in seconds: it finds the free time everyone shares, without exposing anyone's private calendar, and it keeps working on campus with bad signal.**

### 1. Problem
Group plans at Uniandes die in the chat: "when are you free?", 40 messages later nothing is confirmed. Every student's schedule changes by the week (classes, monitorías, labs, gym), and nobody wants to share their whole calendar.

### 2. Target user
Uniandes students organizing study groups, project meetings and social plans with friends. These are busy, irregular schedules, and the campus has spotty connectivity.

### 3. What makes it different (each point is something the app already does)

| Value | Backing feature |
|---|---|
| **Finds the common slot for you** | The F4 best-slot recommender compares everyone's availability and ranks the slots, with a "Recommended" badge (BQ3). |
| **Privacy by design** | Friends only see "busy from X to Y", never titles or places. The Google Calendar import keeps busy periods only. |
| **From slot to plan in one flow** | Compare Availability -> create activity -> RSVPs and confirmation. The slot can also be shared in the group chat. |
| **Built for campus life** | Andes Events adds university events to your schedule. Context-aware plan cards show travel time and "you won't make it on time". |
| **Works offline** | Schedule, plans and chat open without network, and actions sync when the connection returns. |
| **Fast** | The Schedule render went from 63 ms to 24 ms in the profiled test, and the dashboard is ready in 1.84 s. |
| **Efficient cross-platform experience** | Flutter Schedule simplifies redundant widget hierarchies. DevTools profiling showed UI average frame time of 5.29 ms before and 4.90 ms after, and UI P95 of 14.09 ms before and 12.59 ms after. These are preliminary observations from separate profiling captures. |
| **Preserves incomplete plans** | Flutter My drafts saves multiple private activity ideas locally and lets students select one to continue in Details. Pending draft changes synchronize when the backend is reachable; saving a draft does not publish an activity. [Gabriel Pinto](Sprint-4-Gabriel-Pinto#2-contribution-to-the-value-proposition). |
| **Plans that fit the weather** | Flutter group cards show the forecast for the time and place of each activity, and suggest a nearby hour with better weather when rain is expected. Offline, the card keeps the saved forecast and says how old it is. [Jhon Vega](Sprint-4-Jhon-Vega-Extra) |
| **Learn from past plans** | Flutter Activity history shows your past activities and tells you when and where your groups meet the most. It works offline. [Jhon Vega](Sprint-4-Jhon-Vega-Extra#4-new-view-activity-history) |

### 4. Evidence from our own data
- **BQ9:** activities created after using Compare Availability reach Confirmed at a higher rate than those created without it (`insights/bq9_compare_usage` in the dashboard). That is the strongest proof that the core feature creates value.
- **BQ1:** the engine stays fast even for large groups.
- Each teammate's BQs and features cover their own angle:
  - David: drafts and responses by status, which means fewer abandoned plans.
  - Tatiana: Help offline, which means less friction.
  - Gabriel Polania (Flutter): Google Calendar import adoption can be evaluated through the percentage of Schedule slots originating from Google Calendar (Flutter BQ9). The Schedule implementation also supports private availability comparison and offline access.
  - Gabriel Pinto (Flutter): a controlled profile-mode benchmark with 60 active drafts recorded My drafts' mean opening interval decreasing from 55.484 ms to 28.984 ms with lazy card construction. These are emulator performance observations, not production adoption or revenue evidence. The new draft-history question returns a suggestion to the individual user; its profiling fixtures do not establish real-user impact. [Measurements and scope](Sprint-4-Gabriel-Pinto#3-micro-optimizations-my-drafts).
  - Jhon Vega (Flutter): BQ5 shows organizers how long groups of their size usually take to answer an invitation, so they know when to send a reminder. BQ11 shows which campus areas and times concentrate the most confirmed activities, in the BQ11 card of the dashboard.

### 5. Against the alternatives
- **WhatsApp groups:** they only let you talk; they don't compute availability.
- **Google Calendar sharing:** it exposes too much, and it doesn't rank slots or create plans.
- **When2meet or Doodle:** they need manual input every time, they have no social layer and no campus events, and they don't work offline.

---

## 3. Micro-optimization strategies (with profiling before and after)

| Teammate | Where | Section |
|---|---|---|
| Juan David | `ScheduleActivity`: renders only what changed (Perfetto: `Schedule.render` median 63.0 ms -> 24.1 ms) | [3. Micro-optimization: Schedule renders only what changed](Sprint-4-JD-Extra#3-micro-optimization-schedule-renders-only-what-changed) |
| David | `ActivityDraftsActivity`: renders the list only when it changed (Perfetto: total 158.47 ms -> 79.07 ms) | [3. Micro-optimization: My drafts renders the list only when it changed](Sprint-4-David-Extra#3-micro-optimization-my-drafts-renders-the-list-only-when-it-changed) |
| Tatiana | `GroupsActivity`: the Groups list (Perfetto: `Groups.bindGroups` 193.8 ms -> 28.7 ms) | [3. Micro-optimization: the Groups list](Sprint-4-Tatiana-Extra#3-micro-optimization-the-groups-list) |
| Gabriel Polania (Flutter) | `ScheduleView`: simplifies unnecessary nested layouts in the timeline and schedule lanes (Flutter DevTools: UI average 5.29 ms -> 4.90 ms; UI P95 14.09 ms -> 12.59 ms; preliminary before/after profiling) | [3. Micro-optimization: Simplifying nested layouts in Schedule](Sprint-4-Gabriel-polania#3-micro-optimization-simplifying-nested-layouts-in-schedule) |
| Gabriel Pinto (Flutter) | `My drafts`: RAM snapshot reuse, lazy card construction and skipping unchanged autosaves. Controlled profile-mode emulator results: mean opening interval 55.484 ms → 28.984 ms; clean-form SQLite saves 20 → 0. Comparison memoization was evaluated without an observed speed benefit. | [3. Micro-optimizations: My drafts](Sprint-4-Gabriel-Pinto#3-micro-optimizations-my-drafts) |
| Jhon Vega (Flutter) | `ProfileView`: the profile photo is decoded only once and the 30 second refresh was replaced by one timer that fires when the status expires (Flutter DevTools Memory, 70 s idle on Profile: 3 garbage collections -> 0) | [3. Micro-optimization: Profile photo and status timer](Sprint-4-Jhon-Vega-Extra#3-micro-optimization-profile-photo-and-status-timer) |

---


## 4. New view per teammate

| Teammate | New view | Section |
|---|---|---|
| Juan David | Group Chat (House Chat and direct chats) | [4. New view: Group Chat (House Chat and direct chats)](Sprint-4-JD-Extra#4-new-view-group-chat-house-chat-and-direct-chats) |
| David | Activity drafts | [4. New feature: Activity drafts](Sprint-4-David-Extra#4-new-feature-activity-drafts) |
| Tatiana | Help (contextual help that works offline) | [4. New view: Help (contextual help that works offline)](Sprint-4-Tatiana-Extra#4-new-view-help-contextual-help-that-works-offline) |
| Gabriel Polania (Flutter) | Andes Events (university events integrated into Schedule) | [4. New view: Andes Events](Sprint-4-Gabriel-polania#4-new-view-andes-events) |
| Gabriel Pinto (Flutter) | My drafts: list, select and continue multiple incomplete activities; temporary comparison and personal history | [4. New view: My drafts](Sprint-4-Gabriel-Pinto#4-new-view-my-drafts) |
| Jhon Vega (Flutter) | Activity history: past activities with a map of each place and a summary, works offline | [4. New view: Activity history](Sprint-4-Jhon-Vega-Extra#4-new-view-activity-history) |


---


## 5. Features, BQs and strategies by sprint

| Item | Juan David | David | Tatiana | Gabriel Polania (Flutter) | Gabriel Pinto (Flutter) | Jhon Vega (Flutter) |
|---|---|---|---|---|---|---|
| a. Features | [a. Features](Sprint-4-JD-Extra#a-features) | [a. Features](Sprint-4-David-Extra#a-features) | [a. Features](Sprint-4-Tatiana-Extra#a-features) | [a. Features](Sprint-4-Gabriel-polania#a-features) | [a. Features](Sprint-4-Gabriel-Pinto#a-features) | [a. Features](Sprint-4-Jhon-Vega-Extra#a-features) |
| b. Business questions | [b. Business questions](Sprint-4-JD-Extra#b-business-questions) | - | [b. Business questions](Sprint-4-Tatiana-Extra#b-business-questions) | [b. Business questions](Sprint-4-Gabriel-polania#b-business-questions) | [b. Business questions](Sprint-4-Gabriel-Pinto#b-business-questions) | [b. Business questions](Sprint-4-Jhon-Vega-Extra#b-business-questions) |
| c. Eventual connectivity | [c. Eventual connectivity](Sprint-4-JD-Extra#c-eventual-connectivity) | [c. Eventual connectivity](Sprint-4-David-Extra#c-eventual-connectivity) | [c. Eventual connectivity](Sprint-4-Tatiana-Extra#c-eventual-connectivity) | [c. Eventual connectivity](Sprint-4-Gabriel-polania#c-eventual-connectivity) | [c. Eventual connectivity](Sprint-4-Gabriel-Pinto#c-eventual-connectivity) | [c. Eventual connectivity](Sprint-4-Jhon-Vega-Extra#c-eventual-connectivity) |
| d. Local storage | [d. Local storage](Sprint-4-JD-Extra#d-local-storage) | [d. Local storage](Sprint-4-David-Extra#d-local-storage) | [d. Local storage](Sprint-4-Tatiana-Extra#d-local-storage) | [d. Local storage](Sprint-4-Gabriel-polania#d-local-storage) | [d. Local storage](Sprint-4-Gabriel-Pinto#d-local-storage) | [d. Local storage](Sprint-4-Jhon-Vega-Extra#d-local-storage) |
| e. Multithreading | [e. Multithreading](Sprint-4-JD-Extra#e-multithreading) | [e. Multithreading](Sprint-4-David-Extra#e-multithreading) | [e. Multithreading](Sprint-4-Tatiana-Extra#e-multithreading) | [e. Multithreading](Sprint-4-Gabriel-polania#e-multithreading) | [e. Multithreading and concurrency](Sprint-4-Gabriel-Pinto#e-multithreading-and-concurrency) | [e. Multithreading](Sprint-4-Jhon-Vega-Extra#e-multi-threading--concurrency-strategy) |
| f. Caching | [f. Caching](Sprint-4-JD-Extra#f-caching) | [f. Caching](Sprint-4-David-Extra#f-caching) | [f. Caching](Sprint-4-Tatiana-Extra#f-caching) | [f. Caching](Sprint-4-Gabriel-polania#f-caching) | [f. Caching](Sprint-4-Gabriel-Pinto#f-caching) | [f. Caching](Sprint-4-Jhon-Vega-Extra#f-caching-strategies) |

Sprint 2 and Sprint 3 rows: Juan David lists them in the same tables ([5. Features and strategies by sprint (Juan David)](Sprint-4-JD-Extra#5-features-and-strategies-by-sprint-juan-david)); for Tatiana they are in [[Sprint 3 Tatiana Extra|Sprint-3-Tatiana-Extra]]. Gabriel Polania's Flutter contributions from Sprints 2 and 3 are documented in [Sprint 4 Gabriel polania](Sprint-4-Gabriel-polania#5-features-and-strategies-by-sprint-gabriel-polania).

Gabriel Pinto's [personal page](Sprint-4-Gabriel-Pinto#5-features-and-strategies-by-sprint) separates the existing activity flow from the new Sprint 4 draft functionality. It documents revisions to BQ2/BQ3/BQ14 and a new user-facing Type 2 draft suggestion, temporarily named **Business question nueva** until the team assigns its number.

Jhon Vega's Sprint 2 and Sprint 3 features and strategies are in the same tables of [his page](Sprint-4-Jhon-Vega-Extra#5-features-and-strategies-by-sprint), with a Sprint column. In Sprint 4 he also added the House Chat to the Flutter app, the same chat the Java app has, and made the location picker work on iPhone.

## 6. Ethics Video Reflection

https://youtu.be/e-L3O9RAzCU
