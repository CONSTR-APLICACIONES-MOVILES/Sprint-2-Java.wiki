here is the code for flutter team: https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-3-Flutter.git

here is the code for Java team: https://github.com/CONSTR-APLICACIONES-MOVILES/SPRINT-3-JAVA

here is the dashboard pipeline: https://parchapp-ee6cc.web.app/

> **Juan David Guzmán Casadiego (Java):** full explanation with screenshots, code and measurements in [[Sprint 3 JD Extra|Sprint-3-JD-Extra]].
>
> **Tatiana Pérez Suancha (Java):** [[Sprint 3 Tatiana Extra|Sprint-3-Tatiana-Extra]].
>
> **David Alfonso Pérez Rojas (Java):** [[Sprint 3 David Extra|Sprint-3-David-Extra]].
> 
> **Jhon Vega (Flutter):** [[Sprint 3 Jhon Vega|Sprint-3-Jhon-Vega]].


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
| **BQ9** Changed | Gabriel Polania | **Type 3. Feature Analysis** | What percentage of all schedule slots in ParchApp originate from the Google Calendar import feature? | By analyzing the source of schedule slots stored in Firebase Firestore, ParchApp can measure how much users rely on Google Calendar integration compared with other methods of creating schedule blocks. It is Type 3 because it aggregates data across users to evaluate feature adoption and support product decisions regarding future improvements to Schedule. |
| **BQ9** (Java) | Juan David Guzmán Casadiego | **Type 3. Feature Analysis** | How often is the Compare Availability feature used before creating an activity, and how does its use affect the percentage of activities that reach Confirmed status? | Compare Availability is the core of ParchApp, so we need to know if people really use it before planning and if it pays off: plans made after comparing should be confirmed more often. It is Type 3 because it is aggregated over all users and helps the team decide whether to keep investing in the feature. **How it is answered:** the app logs `activity_created` with `source = suggested_slot` (from a Compare Availability slot) or `comparison_id` (from a Schedule comparison with friends), and `activity_confirmed` when a plan reaches CONFIRMED. The backend counts both groups and their confirmation rate (`bq9_comparison_confirmation.sql`, and the BQ9 card of the team dashboard, which also uses the real activity status in Firestore). |
| **BQ7** (Java) | Tatiana Pérez Suancha | **Type 3. Feature Analysis** | At which step do most users abandon the activity creation process: group selection, category selection, date and time selection, location, activity details, or review? | Knowing where people leave the New Activity form shows which step is too complex and should be simplified. It is Type 3 because it is aggregated over all users to guide product decisions. The app logs each attempt and the steps it reaches (`CreationFlowTracker`) and the team dashboard shows the step where most attempts stop. Details: [[Sprint 3 Tatiana Extra|Sprint-3-Tatiana-Extra]]. |
| **BQ2** (Java) | David Alfonso Pérez Rojas | **Type 1. App Telemetry** | What percentage of activity creation requests fail or time out when users submit a new activity? | Failed or slow submissions stop users from making plans, so the team needs to see reliability problems. It is Type 1 because it measures the app's own behavior. Every entry point logs an attempt and its result with duration, success or failure and error code (`ActivityCreationTelemetry`). Details: [[Sprint 3 David Extra|Sprint-3-David-Extra]]. |
| **BQ6** (Java) | David Alfonso Pérez Rojas | **Type 2. Direct User Experience Improvement** | At what time after an invitation is sent are pending participants most likely to respond to a reminder? | It tunes reminder timing, so people are notified when they are most likely to answer and fewer useless reminders are sent. The app logs each delivered reminder with its strategy, sequence and delivery time (`ReminderTelemetry`). Details: [[Sprint 3 David Extra|Sprint-3-David-Extra]]. |
| **BQ2 (Flutter)** | Gabriel Pinto | **Type 1. App Telemetry** | What percentage of activity creation requests fail or time out when users submit a new activity? | Flutter records unique activity creation attempts, their outcomes, duration and errors. The backend calculates the failure/timeout percentage among uploaded attempts, and the dashboard reports unresolved attempts separately. This identifies reliability problems without treating missing telemetry as successful requests. |
| **BQ11 (Flutter)** | Jhon Vega | **Type 4. Benefits from Data** | Which time periods and campus areas concentrate the highest number of confirmed student activities? | We count the confirmed activities of the last 30 days by campus area and time of day. This shows where and when students meet the most, which is useful for the university, student groups and nearby businesses. It is Type 4 because the data is anonymous and helps people outside the app. The result is shown in the BQ11 card of the dashboard. |


### b. Features to be delivered in Sprint 3


#### Java team: features delivered in Sprint 3 (Sprint 2 features included)

Every member built a part of each required feature. All of them are in `develop` and were tested on a real phone (Xiaomi 25078RA3EL, Android 15) against the real Firebase project `parchapp-ee6cc`.

| # | Required item | Feature | Responsible | Juan David Guzmán Casadiego | Tatiana Pérez Suancha | David Alfonso Pérez Rojas |
|---|---|---|---|---|---|---|
| F1 | Uses a sensor | Automatic *Commuting* status | David | Live status card in the Dashboard (*Motion sensor*) | Campus area check with the Fused Location Provider | `StatusService` with the accelerometer and the suggestion |
| F2 | Answers a Type 2 BQ | Recommended slot, BQ3 | Tatiana | *Recommended* badge in Compare Availability | `slot_selected` event, BQ3 query and its answer in the app | `was_modified` flag in Activity Created |
| F3 | Context-aware | Context-aware plan card | Tatiana | Card in Today's Plans of the Dashboard | Card in Group Details with travel time and late warning | `ConnectivityMonitor` and the offline banner |
| F4 | Smart feature | Best-slot recommender | Juan David | `AvailabilityEngine` and `OverlapRanking` | `PreferenceRanking` (preferred hours) | `SoonestRanking` (earliest start) |
| F5 | Authentication | Sign in with Firebase Auth | Juan David | Email, password and **Google Sign-In** | *Continue as* with the saved session | Log out |
| F6 | External service, backend | Groups, activities and RSVPs in Firestore | Tatiana | Dashboard reads groups and today's plans | Create Group with invitations, Group Details in real time | Activity Created and its reminder |
| F7 | External service | Travel time from Google Maps | David | Travel time per activity, reused only nearby | Travel time in the Group Details card | Travel-time client with 8 s timeout and walking fallback, and its cache |


#### Flutter team: features delivered in Sprint 3 (Sprint 2 features included)


| # | Required item | Feature | Responsible | Contribution |
|---|---|---|---|---|
| F1 | Uses a sensor | GPS Location Tracking | Gabriel Polania | Implemented GPS-based location tracking to obtain the user's real-time geographic coordinates. |
| F2 | Answers a Type 2 BQ | Personalized Slot Recommendation | Gabriel Polania | Implemented personalized time-slot recommendations based on user preferences and shared availability. |
| F3 | Context-aware | Nearby Friends Recommendation | Gabriel Polania | Developed context-aware friend recommendations based on the user's current location and geographic proximity. |
| F4 | Authentication | Google Sign-In | Gabriel Polania | Integrated Google OAuth authentication to securely authorize access to the user's Google Calendar. |
| F5 | External service | Google Calendar Integration | Gabriel Polania | Integrated the Google Calendar API to import calendar availability and synchronize private events and shared busy/free slots with Firebase Firestore. |
| F6 | Answers a Type 2 BQ | Recommendation acceptance tracking — BQ3 | Gabriel Pinto | Recorded whether organizers accept suggested time slots unchanged and integrated the acceptance indicator into the analytics dashboard. This supports evaluating how closely recommendations match users' choices. |
| F7 | Smart feature / Type 5 BQ | History-aware slot ranking — BQ13 | Gabriel Pinto | Extended recommendation ranking with attributable historical confirmation outcomes for similar groups. Uses historical results only when freshness and sample requirements are met; otherwise retains the default ranking. |
| F8 | External service | Google Maps / Places activity location | Gabriel Pinto | Integrated Google Places autocomplete and place details into activity creation so organizers can search for and select a location using the Google Maps Platform. |
| F9 | Authentication | Firebase Auth session restoration | Gabriel Pinto | Restored authenticated sessions after app restart and distinguished temporary connectivity failures from invalid credentials. |
| F10 | External service / backend | Social coordination through Firebase | Gabriel Pinto | Connected usernames, public profiles, consent-based friendships and typed share codes to Firebase callable functions and Firestore, with server-side access checks. |
| F11 | Shared activity management | Participants and editable attendance | Gabriel Pinto | Implemented organizer invitations and participant removal, member joining and editable attendance responses, with backend membership and permission checks. |
| F12 | Context-aware | Connectivity-aware content and actions | Gabriel Pinto | Adapted supported screens and operations to connectivity conditions: cached content uses Offline copy, unavailable content shows Offline, and supported attendance responses and alert-read operations are retained for replay. |
| F13 | Profile and coordination | Availability status | Gabriel Pinto | Connected user-selected availability status to backend persistence and displayed it in profile and coordination flows. This is a manually selected status, not a sensor-derived measurement. |
| F14 | Notifications | Friendship notifications | Gabriel Pinto | Implemented actionable friendship requests, acceptance notices and persistent read/dismiss state. |
| F15 | App telemetry / Type 1 BQ | Activity creation reliability — BQ2 | Gabriel Pinto | Instrumented activity creation attempts, outcomes, duration and errors, and connected them to the backend reliability aggregate and dashboard card. |
| F16 | Multiple purposes / Type 5 BQ | Reminder-policy analysis — BQ14 | Gabriel Pinto | Integrated reminder-policy observations and dashboard comparisons of confirmation delay and notification volume by group size, explicitly reporting insufficient samples. || F17 | Uses a sensor | Profile photo with the camera | Jhon Vega | The user takes a new profile photo with one "Take a picture" button. |
| F17 | Uses a sensor | Profile photo with the camera | Jhon Vega | The user takes a new profile photo with one "Take a picture" button. |
| F18 | Answers a Type 2 BQ | Expected reply time (BQ5) | Jhon Vega | The group card shows how long groups like yours usually take to answer and warns when replies are slower than usual. |
| F19 | Context-aware | Upcoming activities first | Jhon Vega | Groups are ordered by the activity that starts soonest, with labels like "In 45 min" or "Tomorrow". |
| F20 | Smart feature | Better time suggestion | Jhon Vega | If rain or a storm is expected at the activity time, the app suggests a nearby hour with better weather. |
| F21 | Authentication | Face ID sign in | Jhon Vega | The user can sign in again with Face ID instead of typing the password. |
| F22 | External service | Weather forecast (Open-Meteo) | Jhon Vega | Each group card shows the weather for the time and place of the activity. |


**New in Sprint 3**

- **Juan David:** Schedule with the Flutter design (Google Calendar import, common slots, planning from a slot or after comparing friends), Compare Availability full screen, Groups list, BQ9, and the strategies in sections c to f.
- **Tatiana:** Groups, Group Details and Create Group views, shared top header and app icon, analytics events sent to Firestore for the team dashboard, BQ3 answer in Compare Availability, BQ7, the Create Group draft in Room and Group Details offline.
- **David:** Set Availability Status, Activity Created, Alerts and reminders, Profile, Privacy and Settings views, Flutter features ported to Java (Suggested Times, RSVP telemetry, expected reply time), BQ2, BQ6, and the status sync with the backend.

Full detail with screenshots and code: [[Sprint 3 JD Extra|Sprint-3-JD-Extra]], [[Sprint 3 Tatiana Extra|Sprint-3-Tatiana-Extra]] and [[Sprint 3 David Extra|Sprint-3-David-Extra]].

#### Changes from Sprint 2 and its feedback (Java team)

| Before (Sprint 2) | Now (Sprint 3) | Why | By |
|---|---|---|---|
| The app ran against the local Firebase emulators | Connected to the real Firebase project `parchapp-ee6cc` (Auth, Firestore, Functions) | A real backend shared by both apps | Juan David |
| Google Sign-In showed *Configure the Firebase OAuth client* | Google Sign-In works (OAuth client and SHA fingerprints registered) | F5 was incomplete | Juan David |
| Travel time used the Distance Matrix API | Uses the **Routes API** (`computeRouteMatrix`), same 8 s timeout and walking fallback | Google no longer enables the legacy API on new projects | Juan David |
| The Java Schedule had its own design | Same design as the Flutter Schedule, keeping the Java features | Both apps look and behave the same | Juan David |
| Offline, Sign In opened Google and said *Email or password is incorrect* | Offline banner, Google is not opened, honest messages, *Continue as* works offline | Eventual connectivity antipatterns | Juan David |
| The Dashboard waited for the network, one read after the other | Cache, then network, both reads in parallel, refresh on reconnect | Faster first screen (1.84 s vs 3.33 s), never empty | Juan David |
| Several screens had no offline behavior | Every functionality has a strategy (table in section c) | Rubric point 8 | Juan David |
| Bottom buttons hidden by the 3-button navigation bar on Android 15+ | Every screen keeps clear of the system bars and the keyboard | Bug found on a real phone | Juan David |
| The Create Group form was lost when the app closed | Draft saved in Room on every change and restored | Do not lose what the user wrote | Tatiana |
| Group Details was empty or old offline without saying so | Saved copy with *Offline - showing the saved copy* and its sync time | Eventual connectivity | Tatiana |
| The BQ3 answer only lived in the backend | Shown inside Compare Availability, cached in memory and in a file | The BQ answer changes what the user sees | Tatiana |
| The availability status stayed on the phone | Published to the group; offline changes saved and sent later (latest only), with expiry | Friends see the real status | David |
| The travel time was measured every time | LRU cache of 100 entries, 15 minutes, same destination and nearby origin | Fewer Routes API calls | David |

Flutter


| Before (Sprint 2) | Now (Sprint 3) | Why | By |
|---|---|---|---|
| Schedule used mock Google Calendar events instead of real user data. | Integrated Google Sign-In and the Google Calendar API to retrieve real calendar availability. | Replace simulated events with actual user schedules. | Gabriel Polania |
| Imported calendar events were not persisted in a shared backend. | Integrated Firebase Firestore to store private schedule blocks and shared busy/free availability. | Preserve user privacy while allowing friends to compare schedules. | Gabriel Polania |
| Schedule did not use the device's real GPS location. | Integrated device GPS to retrieve the user's current geographic coordinates. | Support location-based functionality using a physical sensor. | Gabriel Polania |
| The app could not recommend friends based on geographic proximity. | Implemented Nearby Friends using GPS coordinates, Firestore locations, and distance calculations. | Provide context-aware recommendations based on the user's surroundings. | Gabriel Polania |
| Schedule availability was not personalized using user preferences. | Added personalized availability recommendations based on preferred slot durations and overlapping free time. | Help users identify suitable meeting slots based on their preferences. | Gabriel Polania |
| Friend availability was not retrieved concurrently from Firestore. | Implemented asynchronous queries using `Future.wait` to load multiple friends' busy blocks concurrently. | Reduce sequential waiting time and improve Schedule responsiveness. | Gabriel Polania |
| Schedule relied on local or simulated data during development. | Connected Schedule to the real Firebase project `parchapp-ee6cc`. | Allow real users to access shared schedule information across devices. | Gabriel Polania |
| Groups could remain loading after connectivity was lost. | Added bounded loading, cached content and explicit offline states. | Avoid indefinite waiting and preserve previously retrieved information. | Gabriel Pinto |
| Friendship and profile discovery flows were incomplete. | Added usernames, friendship actions and profile/group share codes. | Support consent-based discovery and invitations. | Gabriel Pinto |
| Activity attendance did not cover changes of plans. | Added editable responses and organizer participant management. | Allow members to change their attendance and organizers to manage invitations. | Gabriel Pinto |
| Friendship notices could reappear after acknowledgement. | Persisted notification read/dismiss state. | Respect the user's acknowledgement across reloads. | Gabriel Pinto |
| Availability updates and session reopening required integration fixes. | Connected status persistence and restored authenticated sessions. | Preserve profile consistency and session continuity. | Gabriel Pinto |
| Flutter analytics required additional instrumentation and dashboard integration. | Implemented BQ2 telemetry, extended BQ13 and added BQ14 aggregates and cards. | Answer the business questions using recorded outcomes and explicit sample limits. | Gabriel Pinto |
| The camera had two options to choose a photo. | One simple "Take a picture" button. | Make the sensor use clear and simple. | Jhon Vega |
| The reply time estimate (BQ5) was hidden. | It is always visible and says "Reply estimate coming soon" while there is no data. | The user always sees the answer of the BQ. | Jhon Vega |
| Group cards did not show the weather. | Each card shows the forecast and suggests a better hour if it will rain. | Help groups plan with the weather in mind. | Jhon Vega |
| Signing in again always needed the password. | Face ID sign in. | Faster and safe way to come back to the app. | Jhon Vega |
| The iOS app used an old Firebase project. | iOS now uses the same Firebase project as the team. | Everyone sees the same data. | Jhon Vega |
| The app had the default Flutter icon. | The ParchApp logo is the app icon. | The app looks like a real product. | Jhon Vega |


### c. Eventual connectivity strategies

### Flutter

Gabriel Polania

The Schedule follows an **online-first strategy with local fallback**. When the device has connectivity, the application retrieves the most recent schedule and availability information from Firebase. When connectivity is unavailable, the application attempts to keep previously available schedule information visible instead of immediately blocking the user with an error screen.

The application also monitors connectivity changes. When the device recovers its internet connection, the Schedule automatically requests fresh information again, replacing the previously displayed offline data.

Some operations are intentionally treated as online-only. For example, importing new events from Google Calendar requires an internet connection because the application must communicate with the Google Calendar API. In this case, the application detects the offline state before executing the operation and displays an explanatory message instead of allowing the request to fail unexpectedly.


### Scenario 1: Opening Schedule with Internet Connection

| Field | Value |
|---|---|
| Title | Loading Schedule while online |
| Event | The user opens Schedule while the device has an active internet connection. |
| System response | The application retrieves the user's schedule and selected friends' availability from Firebase Firestore. The latest available information is displayed, allowing the user to compare schedules and identify common free time slots. |
| Antipatterns avoided | Displaying outdated information without attempting to retrieve current data; loading friends' availability sequentially when concurrent queries are possible. |
| Caching strategy | Online-first retrieval, using previously available Firestore data as a fallback when necessary. |
| Storage type | Firebase Firestore local persistence and the Schedule's in-memory state. |
| Data type | Personal schedule blocks, friends' busy/free availability, and calculated common time slots. |

<img width="300" height="700" alt="IMG_9200" src="https://github.com/user-attachments/assets/9ab6acb9-c57f-47ed-af97-bf92eb0f1233" />

### Scenario 2: Opening Schedule Offline with Previously Available Data

| Field | Value |
|---|---|
| Title | Accessing previously loaded Schedule information while offline |
| Event | The user loses internet connectivity after previously loading Schedule information. |
| System response | The application attempts to preserve previously available schedule information instead of immediately replacing the interface with an error screen. An offline indication informs the user that the displayed availability may be outdated. |
| Antipatterns avoided | Clearing previously available information when the network is unavailable; showing an indefinite loading indicator; presenting cached availability as guaranteed current information. |
| Caching strategy | Local fallback using previously loaded information and Firestore's offline persistence when the required documents are cached. |
| Storage type | Firebase Firestore local cache and in-memory Schedule state. |
| Data type | Previously retrieved personal schedule blocks, friends' availability, and calculated time slots. |

<img width="300" height="700" alt="IMG_9201" src="https://github.com/user-attachments/assets/55b75cf5-bb90-4e69-83aa-cb1bf09a462f" />


### Scenario 3: Opening Schedule Offline Without Cached Data

| Field | Value |
|---|---|
| Title | Opening Schedule without connectivity or previously available data |
| Event | The user opens Schedule without an internet connection and no relevant schedule information is available locally. |
| System response | The application displays an offline state explaining that the requested schedule information cannot currently be retrieved. The user is instructed to reconnect and retry rather than being presented with an unexplained empty schedule. |
| Antipatterns avoided | Displaying an empty schedule as if the user had no events; showing generic Firebase errors; waiting indefinitely for a network response. |
| Caching strategy | Cache-first availability check with an explicit offline fallback when no usable information exists. |
| Storage type | Firebase Firestore local cache and Schedule state management. |
| Data type | Cache availability status and previously persisted schedule information, if any. |

### Scenario 4: Importing Google Calendar Without Internet

| Field | Value |
|---|---|
| Title | Attempting to import Google Calendar events while offline |
| Event | The user taps Import Google Calendar while the device has no internet connection. |
| System response | The application detects the offline state and informs the user that importing Google Calendar requires an internet connection. The import operation is not executed, and previously stored schedule information remains available. |
| Antipatterns avoided | Starting Google authentication or Calendar API requests without connectivity; indefinite loading indicators; replacing previously imported events with an empty result caused by a failed request. |
| Caching strategy | Network-only for Google Calendar imports, with previously stored schedule information retained locally when available. |
| Storage type | Google Calendar API for remote events, Firebase Firestore for synchronized schedule blocks, and local Firestore persistence for cached data. |
| Data type | Google Calendar events, private schedule blocks, and shared busy/free availability. |


<img width="300" height="700" alt="IMG_9202" src="https://github.com/user-attachments/assets/91d0b4e3-529f-4650-8d26-b89f403358df" />

### Scenario 5: Recovering Internet Connectivity

| Field | Value |
|---|---|
| Title | Automatically refreshing Schedule after reconnection |
| Event | The device reconnects to the internet after Schedule was operating with unavailable or previously cached information. |
| System response | The ConnectivityMonitor detects the connection change and triggers a new retrieval of the user's schedule and friends' availability from Firebase. The interface is updated with the latest retrieved information, replacing outdated data when the request succeeds. |
| Antipatterns avoided | Requiring the user to restart the application; leaving stale schedule information visible indefinitely; failing to recover automatically after a temporary connection loss. |
| Caching strategy | Online-first synchronization after reconnection, retaining existing data until refreshed information is available. |
| Storage type | Firebase Firestore remote database, local Firestore persistence, and in-memory Schedule state. |
| Data type | Updated personal schedules, friends' availability, and recalculated common free time slots. |



#### Flutter: additional connectivity scenarios

| Feature | Offline behavior | Strategy | Responsible |
|---|---|---|---|
| Groups | Displays previously retrieved groups with **Offline copy**; without cached data, shows an explicit offline state instead of indefinite loading. | Bounded network/cache requests and Firestore cache fallback. | Gabriel Pinto |
| Profile, friends, alerts and activities | Supported reads use the current account's saved responses when connectivity is unavailable. | Persistent account-scoped snapshots. | Gabriel Pinto |
| Activity attendance | Retains supported response changes locally and replays them when connectivity allows. | Persistent pending-operation queue with conflict handling. | Gabriel Pinto |
| Mark alerts read | Saves the supported operation for later replay. | Deferred write queue. | Gabriel Pinto |
| Group/activity creation, friendship and participant changes | Requires connectivity; does not report a successful server update while offline. | Online-only mutations outside the supported replay queue. | Gabriel Pinto |
| Session restoration | Reopens the saved authenticated session; temporary network failure does not automatically sign out. | Firebase Auth session persistence. | Gabriel Pinto |

### Scenario 6: Opening Groups Offline

| Field | Value |
|---|---|
| Title | Accessing Groups without connectivity |
| Event | The user opens Groups after losing internet connectivity. |
| System response | Previously retrieved groups are displayed with **Offline copy**. If no usable cache exists, an explicit offline state is shown. Loading ends within bounded waits. |
| Antipatterns avoided | Infinite loading, treating missing cache as an empty account, and presenting saved data as fresh. |
| Caching strategy | Network retrieval with Firestore cache fallback. |
| Storage type | Firestore SDK-managed local persistence. |
| Data type | Previously retrieved groups and related group content. |

### Scenario 7: Changing Attendance Offline

| Field | Value |
|---|---|
| Title | Retaining an attendance response during a connection loss |
| Event | The user changes an activity invitation response while offline. |
| System response | The supported operation is retained locally and replayed when connectivity allows. A stale response is handled as a conflict instead of silently overwriting newer state. |
| Antipatterns avoided | Losing the user's response, claiming immediate server confirmation and overwriting a newer response. |
| Caching strategy | Persistent snapshot and restricted deferred-write queue. |
| Storage type | Account-scoped SQLite storage. |
| Data type | Cached invitation state and pending response operation. |

The general replay queue supports `respondToActivityInvitation` and `markAlertsRead`. Notification-event dismissal is not part of that queue. Offline labels are **Offline** and **Offline copy**.

### Scenario 8: Weather on the group cards without internet

| Field | Value |
|---|---|
| Title | Seeing the weather on Active Groups while offline |
| Event | The user opens Active Groups without internet after having opened it online before. |
| System response | The cards keep showing the last saved forecast. If it is one hour old or more, the card says "saved N h ago". If nothing was saved, the card shows without weather, with no error. |
| Antipatterns avoided | Empty cards, endless loading, showing an old forecast as if it were new. |
| Caching strategy | Use the saved forecast if it is recent, otherwise ask the internet, and if there is no internet use the saved one (up to 24 h). |
| Storage type | Memory and SharedPreferences. |
| Data type | Hourly weather forecast. |

<img width="300" alt="jhon_vega_weather_message_no_connection" src="https://github.com/user-attachments/assets/3ceaf4ad-0438-4ae4-8425-3c032c05dfda" />

### Scenario 9: Changing the profile photo without internet

| Field | Value |
|---|---|
| Title | Taking a profile photo while offline |
| Event | The user taps "Take a picture" without internet. |
| System response | The app shows "You're offline. Connect to update your photo." and the current photo stays the same. |
| Antipatterns avoided | Upload that never ends, strange Firebase errors, losing the current photo. |
| Caching strategy | Internet only, checking the connection first. |
| Storage type | Firebase (remote). |
| Data type | Profile photo. |

<img width="300" alt="jhon_vega_photo_no_connection" src="https://github.com/user-attachments/assets/f532ac42-1548-4ef3-bfb8-f302d8bd77ab" />

### Scenario 10: Face ID sign in without internet

| Field | Value |
|---|---|
| Title | Signing in with Face ID while offline |
| Event | The user logged out and taps "Sign in with Face ID" without internet. |
| System response | The app shows "Face ID sign-in needs an internet connection." The saved account is kept, so it works again when internet comes back. |
| Antipatterns avoided | Asking for Face ID and then failing, deleting the saved account, generic error messages. |
| Caching strategy | Internet only to sign in, account saved on the phone. |
| Storage type | iOS Keychain (secure storage). |
| Data type | Saved email and password. |

<img width="300" alt="jhon_vega_faceID_needs_connection" src="https://github.com/user-attachments/assets/2a55e821-2180-4b72-a3fb-29d6ddb17d85" />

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

#### Java team: Tatiana Pérez Suancha: Create Group and Group Details

| Field | Create Group | Group Details |
|---|---|---|
| Event | The user fills the form, or loses the connection while filling it | The user opens a group without internet |
| System response | The draft is saved on every change; offline the *Create Group* button turns off with *You are offline. Your draft is saved and you can create the group when the connection comes back.*; it turns on by itself; closing the app does not lose the draft | The group shows from the phone with *Offline - showing the saved copy*, its last sync time, the campus check and the walking estimate |
| Antipatterns avoided | Losing what was written; a button that fails silently or stays disabled | Empty screen; old data shown as fresh |
| Caching strategy | Network only to create, local draft | LRU in memory, Firestore cache, then network |
| Storage type | Room (SQLite) | Firestore offline persistence + SharedPreferences (sync time) |
| Data type | Name, date, time, invited emails | Group, members and plans |

Screenshots and code: [[Sprint 3 Tatiana Extra|Sprint-3-Tatiana-Extra]].

#### Java team: David Alfonso Pérez Rojas: availability status and travel time

| Field | Availability status | Travel time (F7) |
|---|---|---|
| Event | The user changes the status (manually or from the motion sensor) without internet | No network, or Google takes more than 8 seconds |
| System response | The status changes at once; the sheet says *Saved here - waiting to sync with your groups. Tap to retry.*; only the latest change is published when the network is back or the app opens again, unless it already expired | The card shows a walking estimate instead of an error |
| Antipatterns avoided | Blocking the change; sending stale statuses in order; silent failure | Empty card; endless loading |
| Caching strategy | Local first, background sync of the latest revision | LRU cache, then Routes API, then walking fallback |
| Storage type | SharedPreferences (per account) | Memory |
| Data type | Status, duration, expiry, revision, sync state | Minutes per activity |

Screenshots and code: [[Sprint 3 David Extra|Sprint-3-David-Extra]].

### d. Local storage strategies

## Flutter

 Gabriel Polania

The local-storage strategy in the schedule view is the persistence of **custom quick meeting-duration slots** using `SharedPreferences`. Users can personalize the quick-duration buttons displayed in Schedule by adding, editing, or removing preferred values. These preferences are stored locally on the device and associated with the authenticated user's identifier. When the user returns to Schedule, the application restores the saved configuration instead of resetting the interface to the default durations.

For example, while the default configuration may contain values such as 30, 45, 60, and 120 minutes, a user may replace them with durations that better match their own scheduling habits. 

Local storage was selected for this functionality because these values are lightweight UI preferences, do not require collaboration with other users, and do not need to be stored remotely in Firebase. This reduces unnecessary network operations while preserving the personalized Schedule experience between sessions on the same device.
<img width="300" height="700" alt="IMG_9205" src="https://github.com/user-attachments/assets/510fa961-62de-499e-8937-a4b1e4bd7c03" />
<img width="300" height="700" alt="IMG_9204" src="https://github.com/user-attachments/assets/5a37d830-6d10-4b78-b89c-0e0507334a5b" />



#### Flutter: local storage summary

| Where | What is stored | How | Why | Responsible |
|---|---|---|---|---|
| Supported API reads | Cached responses and freshness metadata, separated by Firebase project and user. | SQLite through `SqliteOfflineStore`. | Keep previously retrieved content available after process termination and during connectivity loss. | Gabriel Pinto |
| Supported offline mutations | Pending attendance responses and alert-read operations. | SQLite pending-operation table, written transactionally with cached state. | Preserve operation order and a consistent persisted snapshot for replay. | Gabriel Pinto |
| Authentication | Restored authenticated session. | Firebase Auth SDK-managed persistence. | Avoid requiring a new login after closing and reopening the app. | Gabriel Pinto |
| Weather on group cards | The hourly forecast of each place and the time it was downloaded. | SharedPreferences. | It is small data and lets the app show the weather without internet. | Jhon Vega |
| Face ID sign in | The email and password of the saved account, only if the user turns on Face ID. | iOS Keychain (secure storage). | It is private data, so it must be saved encrypted. | Jhon Vega |

SQLite separates account namespaces, cached responses and pending operations into related tables. Transactions preserve consistent writes; account scoping prevents reuse of another account's responses. The implementation is in `lib/core/data/sqlite_offline_store.dart` and is covered by `test/core/sqlite_offline_store_test.dart`.

#### Java team: local storage summary

| Where | What is stored | How | Why | By |
|---|---|---|---|---|
| Schedule | Free/busy days of me and my friends, per user, at most 30 days, with the time saved | SharedPreferences (JSON) | Show the week offline and say how old it is | Juan David |
| Alerts | The last alert list, per user, with the time saved | SharedPreferences (JSON) | Show the alerts offline instead of an empty screen | Juan David |
| Create Group | The draft and its invites | **Room** (two related tables, one transaction) | Do not lose the form; one draft has many invites | Tatiana |
| BQ3 answer | The last result | JSON file (written to a temporary file first) | Survives when Firestore clears its cache | Tatiana |
| Group Details | Last sync time of each group | SharedPreferences | Say how old the data is offline | Tatiana |
| Availability status | Status, duration, expiry, revision, sync state | SharedPreferences (per account) | The status changes instantly and the sync knows what is left to publish | David |
| Profile and privacy | Profile photo and privacy settings | File and SharedPreferences | Available offline | David |

#### Java team: Juan David Guzmán Casadiego: saved copy of the Schedule

`OfflineScheduleRepository` saves every answer of `getScheduleFriends` and `getScheduleDay` on the phone, in **SharedPreferences as JSON, one copy per signed-in user** (another account on the same phone never sees it). Only free/busy minutes are saved, never event titles. When the backend cannot be reached, Schedule shows the saved copy instead of an error.

- **Persistent, not transient:** the copy survives closing the app and restarting the phone, which is the point: the user opens Schedule on the bus without signal and still sees the week.
- **Age of the data:** each day is saved with its time, and offline Schedule says *Offline - showing your schedule saved from 11:45 AM. Planning needs a connection.*
- **Storage limit:** at most **30 days per user**. An index in save order removes the oldest day when a new one is saved, because SharedPreferences is loaded whole into memory and must not grow forever.
- **Why SharedPreferences and not a database:** the data is small (a few busy blocks per day), read by key (user + day + friends) and never queried; a key-value store is enough. Code: PR #120.

<img src="images/juan-david/CACHE-1-schedule-offline-saved-copy-with-time.png" width="210">

### e. multi-threading/concurrency strategy


#### Flutter team: 

Gabriel Polania

The Schedule feature applies asynchronous concurrency to independent I/O operations during availability comparison. Personal schedule data and friends’ busy-time data are retrieved at the same time instead of sequentially. In addition, availability requests for multiple selected friends are executed concurrently. This strategy was appropriate because these operations are independent, network-bound tasks. Running them concurrently reduces cumulative waiting time and improves responsiveness, while the common availability calculation is performed only after all required data has been collected.

<img width="971" height="144" alt="concurrencySchedule" src="https://github.com/user-attachments/assets/93c0b4ee-b21f-4418-847e-23a7d35e776c" />

#### Flutter: additional concurrency strategies

| Where | Strategy | Execution | Why | Responsible |
|---|---|---|---|---|
| Offline JSON serialization | Flutter `compute` for decoding payloads of at least 32,768 characters and qualifying encoding workloads. | Separate isolate on native platforms. | Move larger CPU workloads away from the UI isolate while avoiding unnecessary overhead for small payloads. | Gabriel Pinto |
| Offline cache and pending operations | Serialized asynchronous access through `OfflineMobileApi._locked`. | Ordered asynchronous queue. | Prevent interleaving shared-state updates and preserve operation order. | Gabriel Pinto |
| Weather forecast | Flutter `compute` to read the weather data from the internet. | Separate isolate. | The forecast has many hours of data, so reading it apart keeps the screen smooth. | Jhon Vega |
| Active Groups loading | The groups are shown first and the weather loads after, without blocking. | Asynchronous (Future). | The user sees their groups right away, and if the weather fails the groups still show. | Jhon Vega |

The implementation is in `lib/core/data/offline_document_codec.dart` and `lib/core/data/offline_mobile_api.dart`. An asynchronous serial queue coordinates state; it is not itself a background thread. Web `compute` does not provide native background-isolate execution.

#### Java team: multi-threading summary

| Where | Strategy | Thread | Why | By |
|---|---|---|---|---|
| Dashboard | Groups and plans read **in parallel** (pool of 2), answers on the main thread | `parch-dashboard` | Two independent network reads: 1.84 s instead of 3.33 s | Juan David |
| Compare Availability | Slots computed on a **serial queue** | `parch-availability` | CPU work off the main thread; answers arrive in order, no race condition | Juan David |
| Create Group draft | **Serial queue** for every Room read and write | `parch-draft` | Database I/O off the main thread; the last draft always wins | Tatiana |
| Group Details | **Tasks inside a task**: a parent waits for two child reads in another pool | `parch-group-open`, `parch-group-read` | Two independent reads at once without blocking the parent's pool | Tatiana |
| BQ3 file | Serial queue | `parch-insight-file` | File I/O off the main thread | Tatiana |
| Availability status | **Serial queue**, one publication in flight, then the newest revision | `parch-presence-sync` | Network off the main thread, order kept, shared state under a lock | David |
| Travel time | Routes API call on its own executor with an 8 s timeout | single executor | The plan card never freezes | David |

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


#### Flutter team: 

Gabriel Polania


The application relies on Firestore local persistence to retain previously retrieved Firebase data on the device. This allows schedule-related information that has already been accessed to remain available when the network becomes temporarily unavailable.

In addition, the application stores metadata indicating the time of the last successful Schedule update. This allows the interface to distinguish between current online information and previously retrieved information being used as a fallback.

Caching makes sense in the Schedule module because schedules and availability data are remote information that users may still need to consult during short periods without connectivity. Instead of replacing the entire screen with an error, the application can preserve useful information and later synchronize again when connectivity returns.


#### Flutter: additional caching strategies

| Where | What | Structure | Limits | Why | Responsible |
|---|---|---|---|---|---|
| Supported callable reads | Profile, friends, alerts, activities and schedule responses. | LRU response cache backed by persistent offline snapshots. | Default capacity of 64 entries, scoped to Firebase project and account. | Reuse retrieved responses and preserve useful content during connectivity loss. | Gabriel Pinto |
| Groups | Previously retrieved group content. | Firestore SDK-managed local cache. | Bounded server/cache waits; availability depends on previously retrieved documents. | Display saved content without indefinite network loading. | Gabriel Pinto |
| Weather on group cards | Hourly forecast for each place. | Memory first, then saved copy on the phone, then internet (Decorator pattern). | Fresh for 1 hour, usable without internet for up to 24 hours. | The weather changes slowly, so we avoid repeated calls and it works offline. | Jhon Vega |

Freshness metadata is retained internally, while fallback content uses **Offline copy**. Eligible connectivity failures can use saved responses; authorization failures must not become successful cached access. The LRU capacity limits entry count rather than total bytes. The implementation is in `lib/core/data/offline_mobile_api.dart`, with verification in `test/core/offline_mobile_api_test.dart` and `test/features/groups/groups_offline_test.dart`.

#### Java team: caching summary

| Where | What | Structure | Limits | Why | By |
|---|---|---|---|---|---|
| Schedule | Days answered by the backend | LRU (`LinkedHashMap` in access order) | 14 days, 5 minutes, cleared after importing the calendar | Moving between days without calling the backend (436 ms to 0 ms) | Juan David |
| Dashboard | Groups and plans | Firestore offline cache, read first | Managed by Firestore | The first screen is never empty (86 ms vs 9.7 s offline) | Juan David |
| Group Details | Groups opened last | Android `LruCache` | 20 groups per account | Draw at once; Firestore replaces it when it answers | Tatiana |
| BQ3 answer | The last result | Memory, then Firestore, then file | 10 minutes in memory | The badge and the answer without waiting | Tatiana |
| Travel time | Minutes per activity | LRU (`LinkedHashMap` in access order) | 100 entries, 15 minutes, same destination and nearby origin | Fewer Routes API calls; traffic changes | David |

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
### Ethics Video Reflection
https://youtu.be/OnHkmOb_PZA