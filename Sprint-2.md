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
## 2. Implemented Business Questions
| ID | Implemented by | Type | Business Question | Rationale |
|---|---|---|---|---|
| **BQ1** | Juan David Guzmán Casadiego | Type 1. App Telemetry | What is the average response time of the availability engine when calculating common time slots for groups of different sizes? | The availability engine is the core of ParchApp. Measuring its latency by group size shows whether large groups slow down the experience. It is Type 1 because it measures a technical resource, it uses internal telemetry and the answer is not shown to the user. |
| **BQ3** | Tatiana Perez Suancha | Type 2. Direct User Experience Improvement | What percentage of the time slots suggested by the recommendation engine are accepted by the organizer without being changed? | Knowing which suggestions organisers accept helps the app show better options. It is Type 2 because it is based on the user's own interactions and the answer returns to the user: the slot position that groups usually accept is marked as *Recommended*, feature F2. |
| **BQ8** | David Alfonso Pérez Rojas | Type 3. Feature Analysis | Which core coordination functionalities are used least frequently during the process of organizing an activity? | Comparing how often Groups, Compare Availability, Schedule, Invitations and Alerts are opened shows which features give value and which need a redesign. It is Type 3 because it measures features that are not used over time and the answer affects adding, removing or updating them. It is not shown to the user. |
---
## 3. Analytics Pipeline
**1. Data source.** Every event goes through one class, `AnalyticsTracker`. The views never call Firebase directly, so event names and parameters stay the same across the app. Business data, such as groups and activities, is written to Firestore.

**2. Ingestion.** Events wait in a local queue and are sent in batches when the phone is online. This protects the data when a student loses signal, for example inside TransMilenio, and it saves battery.

**3. Storage.** Telemetry events live in Firebase Analytics and business data lives in Cloud Firestore. Both are exported every day to BigQuery, so analytical data is separated from the data the app uses to work.

**4. Processing.** One scheduled SQL query per Business Question aggregates the raw events. No heavy calculation runs on the phone.

**5. Presentation.** BQ1 and BQ8 are shown in a Looker Studio dashboard for the team. BQ3 is written back to a Firestore document that the app reads, so the answer changes what the user sees. This is the Type 2 feedback loop.

**Privacy.** No event includes calendar titles, places or attendees. Only free and busy blocks, group sizes and timestamps are logged, and user IDs are anonymised before the export. This follows the privacy decisions made since MS3.

## 3. Architecture Design

### 3.1 Architecture: overall structure and components

<<Imagen: página "2 Architecture" de parchapp-sprint2-diagrams.drawio>>

**Rationale.** At system level ParchApp follows a **client-server** style. The Android app is the client, and Firebase and Google Maps provide authentication, storage, analytics and travel times. Heavy and shared work stays outside the phone.

Inside the app we use a **layered architecture**. Controllers never talk to Firebase or to the sensors directly:

- The **presentation layer** keeps the **MVC adapted to Android** pattern from MS7. XML layouts are the Views, and Activities and bottom sheets are the Controllers. We kept it because the prototype was already built this way.
- The **domain layer** holds the logic that must be testable without Android: slot calculation, slot ranking and status inference.
- The **data layer** hides where the data comes from. Changing Firestore for another backend would only change the repositories.

Each member built one layer:

| Architectural pattern | Layer | Member | What they built |
|---|---|---|---|
| MVC adapted to Android | Presentation | Tatiana Pérez Suancha | Controllers of Group Details and Create Group connected to the domain and data layers |
| Layered architecture | Domain | David Alfonso Pérez Rojas | `StatusService` and the domain models used by the engine |
| Layered architecture | Data | Juan David Guzmán Casadiego | Repositories and the Firestore offline cache |

### 3.2 Architecture design: how the components interact

**Sequence 1: Compare availability and create an activity**



**Rationale.** This is the main flow of the app, from comparing availability to creating an activity. The slot calculation runs on a background thread with `ExecutorService` and returns its result through a callback, so the UI thread never waits.

The repository reads the cache first, so the comparison still works offline with the last known data. The BQ1 and BQ3 events are logged at the exact moment the time is measured or the slot is chosen, which keeps the data accurate.

**Sequence 2: Sign in**



**Rationale.** The app never stores passwords. Firebase keeps the token and restores the session on the next launch, so returning users skip the form. This is the *Continue as* behaviour designed in MS6.

### 3.3 Design patterns


| Design pattern | Where in the code | Responsible | Why |
|---|---|---|---|
| **Repository** | `AuthRepository`, `GroupRepository`, `ActivityRepository` | Juan David Guzmán Casadiego | One access point per entity that hides whether the data comes from the cache or from Firestore. |
| **Strategy** | `SlotRanker` with `OverlapRanking`, `PreferenceRanking` and `SoonestRanking` | Juan David Guzmán Casadiego | The ranking criterion can change, for example after the BQ3 results, without touching `AvailabilityEngine`. |
| **Observer** | `GroupListener`, Firestore snapshot listeners, `QuickStatusSheet.Listener` | Tatiana Pérez Suancha | Group Details reacts to new RSVPs and status changes in real time, without asking the server again and again. |
| **Singleton + Facade** | `AnalyticsTracker` | David Alfonso Pérez Rojas | One shared instance for analytics and one simple method, `track(event, params)`, that hides batching, the offline queue and Firebase. |

**Rationale.** The class diagram shows how the patterns work together. Repositories only offer asynchronous methods with a `Callback`, which is the contract the controllers depend on.

`GroupDetailActivity` implements `GroupListener`, so the repository notifies it when the group changes. `AnalyticsTracker` controls its single instance. `AvailabilityEngine` depends on the `SlotRanker` interface, not on one ranking, and this is what makes the Strategy easy to change.

### 3.4 Architectural tactics

Each tactic answers one of the [quality scenarios defined in Sprint 1](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/wiki/Sprint-1#9-quality-scenarios).

| Tactic | Quality attribute | Sprint 1 scenario | Where in the code | Responsible |
|---|---|---|---|---|
| Background execution | Performance | 9.1 and 9.12 | `ExecutorService` for slot calculation and I/O | Juan David Guzmán Casadiego |
| Authenticate actors | Security | 9.11 | Firebase Authentication before any data access | Juan David Guzmán Casadiego |
| Maintain a local copy of data | Availability | 9.2 | Firestore offline persistence and the local event queue | Tatiana Pérez Suancha |
| Timeout and fallback | Availability, graceful degradation | 9.9 | Distance Matrix client with an 8 second timeout and a fallback message | Tatiana Pérez Suancha |
| Batching and adaptive sensor sampling | Energy efficiency | 9.4 | `AnalyticsTracker` and `StatusService` | David Alfonso Pérez Rojas |
| Data minimisation | Privacy | 9.5 | Only free and busy blocks are stored, never event titles | Whole team |

