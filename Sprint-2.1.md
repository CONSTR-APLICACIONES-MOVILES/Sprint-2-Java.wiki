<html>
<body>
<!--StartFragment--><html><head></head><body>&lt;!--
BORRADOR – ParchApp Android (Java). Estos comentarios NO se ven en la wiki.
Antes de publicar, verificar contra el código:
  1. Responsables (Juan David / Tatiana / David) de cada BQ, feature, view y patrón.
  2. Nombres de clases y paquetes (sección 3) = los que existan en el repo.
  3. Backend asumido: Firebase (Auth, Firestore, Cloud Messaging, Analytics) + BigQuery + Looker Studio. Cambiar si usan otro.
  4. Reemplazar cada &lt;&lt;...&gt;&gt; por el link/imagen/valor real y borrar filas de lo que NO se implemente
     (la rúbrica dice que lo no implementado no se considera).
--&gt;
<h1>Sprint 2 – ParchApp Android (Java)</h1>
<p><strong>Team (Android Java):</strong> Juan David Guzmán Casadiego · Tatiana Pérez Suancha · David Alfonso Pérez Rojas
<strong>Repository:</strong> <a href="https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java">CONSTR-APLICACIONES-MOVILES/Sprint-2-Java</a>
<strong>Demo video:</strong> &lt;&lt;link al video del Sprint 2&gt;&gt;</p>
<h2>Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/e09246df-fc3c-4e7d-8901-46ef63642d36#1-implemented-business-questions">Implemented Business Questions</a></li>
<li><a href="https://claude.ai/chat/e09246df-fc3c-4e7d-8901-46ef63642d36#2-analytics-pipeline">Analytics Pipeline</a></li>
<li><a href="https://claude.ai/chat/e09246df-fc3c-4e7d-8901-46ef63642d36#3-architecture-design">Architecture Design</a></li>
<li><a href="https://claude.ai/chat/e09246df-fc3c-4e7d-8901-46ef63642d36#4-implemented-features">Implemented Features</a></li>
<li><a href="https://claude.ai/chat/e09246df-fc3c-4e7d-8901-46ef63642d36#5-implemented-views">Implemented Views</a></li>
<li><a href="https://claude.ai/chat/e09246df-fc3c-4e7d-8901-46ef63642d36#6-repository-and-collaboration-practices">Repository and Collaboration Practices</a></li>
</ol>
<hr>
<h2>1. Implemented Business Questions</h2>
<p>Each member implemented one Business Question taken from the list submitted in Sprint 1. All three are answered by the analytics pipeline described in section 2.</p>

ID | Implemented by | Type | Business Question | Rationale
-- | -- | -- | -- | --
BQ1 | Juan David Guzmán Casadiego | Type 1. App Telemetry | What is the average response time of the availability engine when calculating common time slots for groups of different sizes? | The availability engine is ParchApp's core component. Measuring its latency by group size shows whether larger groups degrade the experience and tells us when the calculation should move off the device or be cached.
BQ4 | Tatiana Pérez Suancha | Type 2. Direct User Experience Improvement | How often are activity invitations accepted when one or more participants are marked as busy during the proposed time slot? | If users frequently accept plans during blocks marked as busy, those blocks are not strict restrictions. The answer feeds back into the app: the comparison view shows these slots as soft conflicts instead of discarding them (feature F5).
BQ6 | David Alfonso Pérez Rojas | Type 2. Direct User Experience Improvement | At what time after an invitation is sent are pending participants most likely to respond to a reminder? | Reminders sent at the wrong moment are ignored or feel intrusive. The answer is used to schedule the next reminder at the interval with the highest response rate (feature F6).

</body></html><!--EndFragment-->
</body>
</html><!--
BORRADOR – ParchApp Android (Java). Estos comentarios NO se ven en la wiki.
Antes de publicar, verificar contra el código:
  1. Responsables (Juan David / Tatiana / David) de cada BQ, feature, view y patrón.
  2. Nombres de clases y paquetes (sección 3) = los que existan en el repo.
  3. Backend asumido: Firebase (Auth, Firestore, Cloud Messaging, Analytics) + BigQuery + Looker Studio. Cambiar si usan otro.
  4. Reemplazar cada <<...>> por el link/imagen/valor real y borrar filas de lo que NO se implemente
     (la rúbrica dice que lo no implementado no se considera).
-->

# Sprint 2 – ParchApp Android (Java)

**Team (Android Java):** Juan David Guzmán Casadiego · Tatiana Pérez Suancha · David Alfonso Pérez Rojas
**Repository:** [[CONSTR-APLICACIONES-MOVILES/Sprint-2-Java](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java)](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java)
**Demo video:** <<link al video del Sprint 2>>

## Contents

1. [[Implemented Business Questions](https://claude.ai/chat/e09246df-fc3c-4e7d-8901-46ef63642d36#1-implemented-business-questions)](#1-implemented-business-questions)
2. [[Analytics Pipeline](https://claude.ai/chat/e09246df-fc3c-4e7d-8901-46ef63642d36#2-analytics-pipeline)](#2-analytics-pipeline)
3. [[Architecture Design](https://claude.ai/chat/e09246df-fc3c-4e7d-8901-46ef63642d36#3-architecture-design)](#3-architecture-design)
4. [[Implemented Features](https://claude.ai/chat/e09246df-fc3c-4e7d-8901-46ef63642d36#4-implemented-features)](#4-implemented-features)
5. [[Implemented Views](https://claude.ai/chat/e09246df-fc3c-4e7d-8901-46ef63642d36#5-implemented-views)](#5-implemented-views)
6. [[Repository and Collaboration Practices](https://claude.ai/chat/e09246df-fc3c-4e7d-8901-46ef63642d36#6-repository-and-collaboration-practices)](#6-repository-and-collaboration-practices)

---

## 1. Implemented Business Questions

Each member implemented one Business Question taken from the list submitted in Sprint 1. All three are answered by the analytics pipeline described in section 2.

| ID | Implemented by | Type | Business Question | Rationale |
|---|---|---|---|---|
| **BQ1** | Juan David Guzmán Casadiego | Type 1. App Telemetry | What is the average response time of the availability engine when calculating common time slots for groups of different sizes? | The availability engine is ParchApp's core component. Measuring its latency by group size shows whether larger groups degrade the experience and tells us when the calculation should move off the device or be cached. |
| **BQ4** | Tatiana Pérez Suancha | Type 2. Direct User Experience Improvement | How often are activity invitations accepted when one or more participants are marked as busy during the proposed time slot? | If users frequently accept plans during blocks marked as busy, those blocks are not strict restrictions. The answer feeds back into the app: the comparison view shows these slots as *soft conflicts* instead of discarding them (feature F5). |
| **BQ6** | David Alfonso Pérez Rojas | Type 2. Direct User Experience Improvement | At what time after an invitation is sent are pending participants most likely to respond to a reminder? | Reminders sent at the wrong moment are ignored or feel intrusive. The answer is used to schedule the next reminder at the interval with the highest response rate (feature F6). |

**Changes after Sprint 1 feedback:** <<Si recibieron retroalimentación sobre las BQs, explicar aquí qué cambió y por qué. Si no hubo cambios, escribir: "No changes were made to the BQs after Sprint 1.">>

<details>
<summary>Full list of Business Questions defined in Sprint 1 (reference)</summary>

| ID | Type | Business Question |
|---|---|---|
| BQ1 | Type 1. App Telemetry | What is the average response time of the availability engine when calculating common time slots for groups of different sizes? |
| BQ2 | Type 1. App Telemetry | What percentage of activity creation requests fail or time out when users submit a new activity? |
| BQ3 | Type 2. Direct User Experience Improvement | What percentage of the time slots suggested by the recommendation engine are accepted by the organizer without being changed? |
| BQ4 | Type 2. Direct User Experience Improvement | How often are activity invitations accepted when one or more participants are marked as busy during the proposed time slot? |
| BQ5 | Type 2. Direct User Experience Improvement | How does the average time required for all participants to respond to an activity invitation vary by group size? |
| BQ6 | Type 2. Direct User Experience Improvement | At what time after an invitation is sent are pending participants most likely to respond to a reminder? |
| BQ7 | Type 3. Feature Analysis | At which step do most users abandon the activity creation process? |
| BQ8 | Type 3. Feature Analysis | Which core coordination functionalities are used least frequently during the process of organizing an activity? |
| BQ9 | Type 3. Feature Analysis | How often is the Compare Availability feature used before creating an activity, and how does its use affect the percentage of activities that reach Confirmed status? |
| BQ10 | Type 3. Feature Analysis | Which activity categories are selected most and least frequently, and what percentage of activities in each category reach Confirmed status? |
| BQ11 | Type 4. Benefits from Data | Which time periods and campus areas concentrate the highest number of confirmed student activities? |
| BQ12 | Type 4. Benefits from Data | Which combinations of activity category, group size, and time period concentrate the highest number of confirmed activities? |
| BQ13 | Type 5. Multiple Purposes | Which recommended time slots achieve the highest confirmation rate, and how can these patterns be used to improve future time recommendations for similar groups? |
| BQ14 | Type 5. Multiple Purposes | Which reminder strategy leads groups to confirm activities faster while requiring the fewest notifications, and how does this vary by group size? |

</details>

---

## 2. Analytics Pipeline

```mermaid
flowchart LR
    subgraph APP["ParchApp Android (Java)"]
        UI["Views / Controllers"] --> AT["AnalyticsTracker<br/>(Facade + Singleton)"]
        AT --> Q["Local event queue<br/>(offline buffer)"]
    end

    subgraph COLLECT["Collection"]
        FA["Firebase Analytics<br/>custom events"]
        FS["Cloud Firestore<br/>activities · invitations · reminders"]
    end

    subgraph PROCESS["Storage and processing"]
        BQX["BigQuery<br/>daily export"]
        SQ["Scheduled SQL queries<br/>BQ1 · BQ4 · BQ6"]
        RES["Aggregated results<br/>(bq_results)"]
    end

    subgraph CONSUME["Consumption"]
        DASH["Looker Studio dashboard<br/>(team / analytics persona)"]
        RC["Firestore config document<br/>read back by the app"]
    end

    Q -->|"batched upload when online"| FA
    UI -->|"domain writes"| FS
    FA --> BQX
    FS -->|"export"| BQX
    BQX --> SQ --> RES
    RES --> DASH
    RES --> RC
    RC -->|"Type 2 feedback loop"| APP
```

**Rationale.** The pipeline has four stages: collection, storage, processing and consumption.

- **Collection.** Every event goes through one `AnalyticsTracker`. The views never call Firebase directly, so the event names and parameters stay consistent across the app. Events are buffered locally and sent in batches, which protects the data when a student loses signal (for example on TransMilenio) and saves battery.
- **Storage and processing.** Telemetry events (BQ1) go to Firebase Analytics. Business data (invitations, responses, reminders for BQ4 and BQ6) already lives in Firestore. Both are exported to BigQuery so that a single SQL layer answers the questions and no heavy aggregation runs on the phone.
- **Consumption.** Type 1 and Type 3 results are shown in a Looker Studio dashboard for the team. The Type 2 results (BQ4 and BQ6) are written back to a Firestore config document that the app reads. This closes the loop: the answer to the question changes what the user sees.
- **Privacy.** No event includes the titles, places or attendees of calendar entries. Only free/busy blocks, group sizes and timestamps are logged, which is consistent with the privacy decisions made in MS6.

### Events and queries per BQ

| BQ | Event / data source | Key fields | Processing | Output |
|---|---|---|---|---|
| BQ1 | `availability_computed` (Firebase Analytics) | `group_size`, `duration_ms`, `slots_found` | `AVG(duration_ms)` and p95 grouped by `group_size` | Dashboard chart: latency vs. group size |
| BQ4 | `invitations` collection (Firestore) | `activity_id`, `user_id`, `was_busy`, `response` | Acceptance rate where `was_busy = true` vs. `false` | `soft_conflict_acceptance_rate` in the config document, used by F5 |
| BQ6 | `reminders` collection (Firestore) | `sent_at`, `hours_after_invite`, `responded_at` | Response rate per `hours_after_invite` bucket | `best_reminder_offset_hours` in the config document, used by F6 |

<<Opcional: captura del dashboard de Looker Studio con los resultados.>>

---

## 3. Architecture Design

### 3.1 Architecture: overall structure and components

```mermaid
flowchart TB
    subgraph PRES["Presentation layer (MVC adapted to Android)"]
        V["Views<br/>XML layouts + bottom sheets"]
        C["Controllers<br/>Activities / BottomSheetDialogFragments"]
    end

    subgraph DOM["Domain layer"]
        AE["AvailabilityEngine<br/>common-slot calculation"]
        SR["SlotRanker<br/>(Strategy)"]
        SS["StatusService<br/>context + sensors"]
    end

    subgraph DATA["Data layer"]
        AR["AuthRepository"]
        GR["GroupRepository"]
        ACR["ActivityRepository"]
        TR["AnalyticsTracker"]
        CACHE["Local cache<br/>(Firestore offline persistence)"]
    end

    subgraph EXT["External services"]
        FAUTH["Firebase Auth / Google Sign-In"]
        FSTORE["Cloud Firestore"]
        FCM["Firebase Cloud Messaging"]
        FAN["Firebase Analytics"]
        MAPS["Google Maps Distance Matrix API"]
    end

    subgraph DEV["Device"]
        SEN["Accelerometer · GPS (Fused Location)"]
    end

    V <--> C
    C --> AE & SS
    C --> AR & GR & ACR & TR
    AE --> SR
    AE --> GR
    SS --> SEN
    AR --> FAUTH
    GR & ACR --> CACHE --> FSTORE
    ACR --> MAPS
    ACR --> FCM
    TR --> FAN
```

**Rationale.** The app keeps the **MVC adapted to Android** pattern from the MS7 prototype in the presentation layer: XML layouts are the Views, and Activities and bottom sheets are the Controllers. We did not change it because the prototype was already built that way and a rewrite would not add value in this sprint.

What changes in Sprint 2 is what sits behind the controllers. We added a **layered architecture** in which controllers never talk to Firebase or to the sensors directly:

- The **domain layer** holds the logic that must be testable without Android: slot calculation, slot ranking, and status inference.
- The **data layer** hides where the data comes from. Swapping Firestore for another backend would only change the repositories.
- **External services** are reached only from the data layer. This centralizes error handling, timeouts and offline behaviour.

### 3.2 Architecture design: how the components interact

**Sequence 1 – Compare availability and create an activity**

```mermaid
sequenceDiagram
    actor U as User
    participant C as CompareAvailabilitySheet
    participant AE as AvailabilityEngine
    participant GR as GroupRepository
    participant TR as AnalyticsTracker
    participant ACR as ActivityRepository
    participant FS as Firestore

    U->>C: Select group and duration
    C->>GR: getMembersFreeBusy(groupId)
    GR->>FS: query (cache first, then server)
    FS-->>GR: free/busy blocks
    GR-->>C: callback onResult(blocks)
    C->>AE: computeSlots(blocks, duration)
    AE-->>C: ranked slots (+ soft conflicts)
    C->>TR: log availability_computed(group_size, duration_ms)
    U->>C: Pick a slot → Create
    C->>ACR: createActivity(activity)
    ACR->>FS: write activity + invitations
    FS-->>ACR: ok / error
    ACR-->>C: callback (success → ActivityCreatedActivity)
```

**Rationale.** The slot calculation runs on a background thread (`ExecutorService`) and hands its result back to the controller through a callback. This way the UI thread never waits on the network or on the calculation. The repository reads from the cache first, so the comparison still works offline with the last known data. The telemetry event is logged at the exact point where the latency is measured, which is what BQ1 needs.

**Sequence 2 – Sign in**

```mermaid
sequenceDiagram
    actor U as User
    participant M as MainActivity
    participant AR as AuthRepository
    participant FA as Firebase Auth
    U->>M: Email + password / Continue with Google
    M->>AR: signIn(credentials)
    AR->>FA: signInWithEmailAndPassword / signInWithCredential
    FA-->>AR: FirebaseUser or error
    AR-->>M: onSuccess(user) / onError(message)
    M->>M: Save UserSession, open DashboardActivity
```

**Rationale.** Credentials are never stored by the app. Firebase keeps the token and restores the session on the next launch, so returning users skip the form. That is the "Continue as…" behaviour designed in MS6.

### 3.3 Design patterns and architectural tactics

| Pattern / tactic | Type | Where in the code | Responsible | Why |
|---|---|---|---|---|
| MVC adapted to Android | Architectural pattern | Activities / sheets + XML layouts | Whole team | Kept from MS7. It separates the layout from the interaction logic. |
| Layered architecture (presentation · domain · data) | Architectural pattern | `ui/`, `domain/`, `data/` packages | Whole team (each member built the layer pieces of their features) | Isolates Firebase and sensors from the UI, and keeps the domain logic testable. |
| **Repository** | Design pattern | `AuthRepository`, `GroupRepository`, `ActivityRepository` | Juan David Guzmán Casadiego | A single access point per entity that hides whether the data comes from the cache or from Firestore. |
| **Observer** | Design pattern | Listener interfaces (`QuickStatusSheet.Listener`, repository callbacks, Firestore snapshot listeners) | Tatiana Pérez Suancha | Screens react to data changes (RSVPs, group status) without polling. |
| **Singleton + Facade** | Design pattern | `AnalyticsTracker`, `FirebaseProvider` | David Alfonso Pérez Rojas | One shared instance for the Firebase clients, and one simple interface (`track(event, params)`) over Analytics, the batching and the offline queue. |
| **Strategy** | Design pattern | `SlotRanker` (`OverlapRanking`, `PreferenceRanking`) | <<responsable>> | The ranking criterion can change (for example after BQ results) without touching the engine. |
| Offline cache | Tactic (availability) | Firestore offline persistence + local event queue | Tatiana Pérez Suancha | The app stays usable without a network, a common case for commuting students. |
| Timeout and retry with backoff | Tactic (availability) | Repositories, Maps API client | Juan David Guzmán Casadiego | A slow provider must not block the flow. The user sees cached or estimated data instead. |
| Background execution | Tactic (performance) | `ExecutorService` for slot calculation and I/O | Juan David Guzmán Casadiego | Keeps the UI thread free and avoids ANRs. |
| Batching of events and adaptive sensor sampling | Tactic (energy efficiency) | `AnalyticsTracker`, `StatusService` | David Alfonso Pérez Rojas | Fewer network wake-ups, and sensors are only sampled while the status feature is active. |
| Data minimization | Tactic (security / privacy) | Free/busy only, no event titles stored | Whole team | Implements the privacy commitment made since MS3. |

```mermaid
classDiagram
    class AnalyticsTracker {
        -static AnalyticsTracker instance
        -List~Event~ queue
        +getInstance(Context) AnalyticsTracker
        +track(String name, Bundle params)
        -flush()
    }
    class ActivityRepository {
        +createActivity(Activity, Callback)
        +getActivity(String id, Callback)
    }
    class GroupRepository {
        +getMembersFreeBusy(String groupId, Callback)
        +observeGroup(String groupId, Listener)
    }
    class Callback~T~ {
        <<interface>>
        +onSuccess(T result)
        +onError(String message)
    }
    class SlotRanker {
        <<interface>>
        +rank(List~Slot~) List~Slot~
    }
    class OverlapRanking
    class PreferenceRanking
    class AvailabilityEngine {
        -SlotRanker ranker
        +computeSlots(blocks, duration) List~Slot~
    }
    SlotRanker <|.. OverlapRanking
    SlotRanker <|.. PreferenceRanking
    AvailabilityEngine --> SlotRanker
    ActivityRepository ..> Callback
    GroupRepository ..> Callback
```

**Rationale.** The class diagram shows how the design patterns fit together:

- The repositories only expose asynchronous methods with callbacks. That is the Observer contract the controllers depend on.
- `AnalyticsTracker` controls its single instance, and `track()` is its entire public surface.
- `AvailabilityEngine` depends on the `SlotRanker` interface, not on a concrete ranking, which is what makes the Strategy swappable.

---

## 4. Implemented Features

| # | Required item | Feature | Description | Responsible | Contributors |
|---|---|---|---|---|---|
| F1 | e. Authentication | Sign in / sign up with Firebase Auth | Email and password sign-in and registration with validation. "Continue with Google" through Google Sign-In. The session persists between launches. Log out clears the session. | Juan David Guzmán Casadiego | <<...>> |
| F2 | a. Sensor | Automatic "Commuting" status | The accelerometer detects sustained movement and GPS (Fused Location) detects the user leaving the campus area. When both agree, the app suggests switching the status to *Commuting / In transit*. | David Alfonso Pérez Rojas | <<...>> |
| F3 | c. Context-aware | Context-aware plan card | Using the user's current location and the time, the plan card in Group Details shows the estimated travel time to the venue. It warns *"You won't make it on time"* when the plan starts before the user can arrive. It shows an offline banner when there is no connection. | Tatiana Pérez Suancha | <<...>> |
| F4 | d. Smart feature | Best-slot recommender | The availability engine intersects the members' free/busy blocks for the chosen duration. It then ranks the slots by number of fully available members and by each member's preferred hours, and marks the top one as *Recommended*. | Juan David Guzmán Casadiego | <<...>> |
| F5 | b. Type 2 BQ (BQ4) | Soft-conflict slots | Slots where a member is busy are not discarded. When the acceptance rate measured by BQ4 exceeds the configured threshold, they are shown as *"Possible – 1 soft conflict"*. | Tatiana Pérez Suancha | <<...>> |
| F6 | b. Type 2 BQ (BQ6) | Adaptive reminders | Pending invitations get a push reminder (FCM) at the interval with the best response rate according to BQ6 (`best_reminder_offset_hours`), with a maximum of one reminder per invitation. | David Alfonso Pérez Rojas | <<...>> |
| F7 | f. External service (backend) | Groups, activities and RSVPs in Firestore | Groups, invitations and responses are read from and written to Cloud Firestore. Group Details updates in real time when someone confirms. | Tatiana Pérez Suancha | <<...>> |
| F8 | f. External service | Travel time from Google Maps | The Distance Matrix API provides the estimated travel time used by F3, with a timeout and a fallback message when the API does not respond. | <<responsable>> | <<...>> |

<!-- La rúbrica pide que cada integrante contribuya a UNA funcionalidad de CADA ítem (a–f). Llenar la columna Contributors con quién aportó qué, y que el historial de commits/issues lo respalde. -->

---

## 5. Implemented Views

Each member implemented at least two views in Java / Android SDK (AppCompat + Material Components). The UI keeps the visual identity defined in MS6 (primary blue `#003D9B`, Inter-like sans-serif typography, custom vector icons).

| View | Responsible | Navigation pattern |
|---|---|---|
| Sign In | Juan David Guzmán Casadiego | Root entry point, forward-only stack navigation (`startActivity`) into the dashboard |
| Home Dashboard | Juan David Guzmán Casadiego | Hub with persistent bottom navigation (Home / Groups / Schedule) plus modal bottom sheets for secondary tasks |
| Group Details | Tatiana Pérez Suancha | Pushed onto the back stack from the dashboard; reuses the dashboard's `CompareAvailabilitySheet` and `CreateActivitySheet` |
| Create Group | Tatiana Pérez Suancha | Linear, wizard-style forward navigation with an explicit Cancel / Back path |
| Activity Created & Confirmed | David Alfonso Pérez Rojas | Terminal screen; exits forward to Schedule or back to Home with `finishAffinity()` |
| Set Availability Status | David Alfonso Pérez Rojas | Modal `BottomSheetDialogFragment` launched from the dashboard, with no back-stack entry |

### 5.1 Sign In
**Implemented by:** Juan David Guzmán Casadiego

The Sign In view is the entry point of ParchApp. It shows the brand emblem, a "Continue as" card for returning users, the Google option and the email/password form. In Sprint 2 it is connected to Firebase Auth (F1). It shows inline validation errors and a loading state while authenticating. Buttons are declared as `AppCompatButton` so the brand color is respected despite the Material 3 theme.

**UI/UX concepts applied:**
- Visual hierarchy between the quick "Continue as" path and the manual form.
- Primary vs. secondary call-to-action.
- The alternative authentication path (Google) is placed above the form to reduce friction.
- Inline validation and error feedback.

<<captura de Sign In con Firebase>>

### 5.2 Home Dashboard
**Implemented by:** Juan David Guzmán Casadiego

This is the central hub. The greeting, invite card, live status card, today's plans and active groups scroll independently from the fixed header, the FAB and the bottom navigation. Secondary tasks (edit availability, view calendar, compare availability, plan details, group details, all groups, create activity) open as bottom sheets over the dimmed dashboard, so the user never loses context. In Sprint 2 the plans and groups come from Firestore, and the status card reflects F2.

**UI/UX concepts applied:**
- Information hierarchy across cards.
- Progressive disclosure through bottom sheets.
- Live status indicators.
- A FAB for the main creation action.
- Persistent bottom navigation.

<<captura de Home Dashboard>>

### 5.3 Group Details
**Implemented by:** Tatiana Pérez Suancha

This view shows a group's shared context:
- a hero banner with the synchronization status,
- the next group plan with its RSVP progress bar,
- the live roster,
- quick coordination actions,
- a recent activity log.

It reuses the dashboard's bottom sheets, which shows componentization across screens. In Sprint 2 it listens to Firestore in real time (F7) and hosts the context-aware plan card (F3).

**UI/UX concepts applied:**
- Social presence indicators.
- RSVP progress visualization.
- Component reuse across screens.
- Role signaling (the LEADER badge).
- Chronological activity feed.

<<captura de Group Details>>

### 5.4 Create Group
**Implemented by:** Tatiana Pérez Suancha

This is a full-screen form with:
- group name, date and time,
- three invitation methods (link, QR code, email chips),
- a list of pending invitations.

The link is copied through the Android clipboard API, and the QR block is collapsible to keep the form short. In Sprint 2 the group is persisted in Firestore.

**UI/UX concepts applied:**
- Structured form with required-field marking.
- Progressive disclosure of the QR code.
- Multiple invitation modalities.
- Dynamic chips for invitees.
- Clear action hierarchy.

<<captura de Create Group>>

### 5.5 Activity Created & Confirmed
**Implemented by:** David Alfonso Pérez Rojas

This confirmation screen:
- summarizes the activity that was created,
- lists the invited friends with their RSVP state,
- offers calendar sync (`SwitchCompat`) and the reminder setting, which in Sprint 2 uses the adaptive interval from F6,
- ends with two exits: *View in Schedule* or *Back to Home*.

**UI/UX concepts applied:**
- Success feedback pattern.
- Recap card that closes the loop.
- Social proof through per-person status pills.
- Fast-share affordances.
- Clear final actions.

<<captura de Activity Created>>

### 5.6 Set Availability Status
**Implemented by:** David Alfonso Pérez Rojas

This modal bottom sheet has:
- five mutually exclusive states (Available now, In Class, Deep Focus, Busy/Personal, Commuting),
- a duration chip group,
- an auto-sync toggle.

In Sprint 2 the *Commuting* state can be suggested automatically by the sensor feature (F2).

**UI/UX concepts applied:**
- Single-selection list with an explicit selected state.
- Icon-coded categories.
- Chip-based duration selection.
- An automation toggle.
- Toast feedback on save.

<<captura de Set Availability Status>>

---

## 6. Repository and Collaboration Practices

| Practice | Evidence |
|---|---|
| Milestone for Sprint 2 | <<link al milestone>> |
| Issues per feature / view / BQ, assigned to their owner | <<link a issues filtrados>> |
| Kanban board (GitHub Projects) | <<link al project board>> |
| Feature branches + pull requests with review and squash & merge | <<link a PRs cerrados>> |
| Descriptive commit messages | <<link al historial de commits>> |