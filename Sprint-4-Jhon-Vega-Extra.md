**Platform:** Flutter / Dart
**Repository:** [Sprint-4-Flutter](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter)

---

## 3. Micro-optimization: Profile photo and status timer

### Problem

I found two things in Profile that were making the app work for nothing.

The first one was the profile photo. The photo is saved as base64 text, and every time the screen was rebuilt, the app split that text, decoded it and created a new `MemoryImage`. Flutter saw a new object, so it processed the same photo again.

The second one was a timer that rebuilt the whole screen every 30 seconds, just in case the user's status expired. It ran even if the user had no status with an expiry.

**Strategy:** *Avoid creating unnecessary objects* and *use the lifecycle methods properly to avoid memory and energy leaks*.

**Target files:** [profile_cards.dart](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/profile/presentation/widgets/profile_cards.dart) and [profile_view.dart](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-4-Flutter/blob/main/ParchApp-Flutter/lib/features/profile/presentation/views/profile_view.dart)

### Optimization A: Decode the photo once

**Before:**

<img width="501" height="199" alt="before_microoptimization1" src="https://github.com/user-attachments/assets/c19c783e-8a3e-4b05-9c8f-2741ddc17292" />


**After:**

<img width="480" height="589" alt="after_microoptimization2" src="https://github.com/user-attachments/assets/8e783d55-891a-42c2-8d58-ad3081285fca" />

**Why:** the photo only changes when the user takes a new one. So now I keep the decoded image and reuse it until the photo changes.

### Optimization B: One timer instead of a refresh every 30 seconds

**Before:**

<img width="413" height="208" alt="before_microoptimization2" src="https://github.com/user-attachments/assets/35127fb7-6b9a-4d69-9a8d-459511975547" />

**After:**

<img width="399" height="553" alt="after_microoptimization1" src="https://github.com/user-attachments/assets/84fb7222-e067-48c7-801a-29ac1c8bf888" />

**Why:** now there is only one timer, and it fires when the status really expires. If the user has no expiry, no timer runs. I also remove the listener in `dispose`. The user sees the same thing, the status still changes to Offline on time.

### Before/after profiling evidence

**Profiler:** Flutter DevTools, Memory tab, profile build on my iPhone. In both cases I stayed 70 seconds on Profile without touching anything.

**Before:**

<img width="1276" height="790" alt="before_memory" src="https://github.com/user-attachments/assets/ec2d199e-3809-4336-8145-999d33c23d86" />

**After:**

<img width="1274" height="693" alt="after_memory" src="https://github.com/user-attachments/assets/22328b5c-aa9b-4567-ba84-47f0ddd5e007" />

| Metric | BEFORE | AFTER |
|---|---:|---:|
| Garbage collections in 70 s | 3 (one every 30 s) | 0 |

**Interpretation:** before, the purple triangles show the app cleaning memory every 30 seconds, even with the screen idle. After the change there are none, because the screen does not create anything while nothing changes.

---

## 4. New view: Activity history

### Problem and objective

In ParchApp there was no place to see the activities you already did with your groups. So I made Activity history. It shows your past activities with a small map of the place, and a summary on top: how many activities you had, how many were confirmed, how many this month, and when and where you meet the most. You open it from Profile.

### Implemented interface

<img width="738" height="1600" alt="activity_history_online" src="https://github.com/user-attachments/assets/1f01b3bf-ff99-4db5-bf24-be4af5143310" />

<img width="738" height="1600" alt="activity_history_offline" src="https://github.com/user-attachments/assets/e5e543f3-96c7-4241-a519-060a339c3534" />

The view includes:
- the list of past activities with date, place, people and status
- a small map image for each place
- a summary calculated in the background
- pull to refresh
- an offline message with the date when the history was saved

### c. Eventual connectivity

The view uses **prefetch with a local fallback**. When you open Profile with internet, the app downloads your history and the map images before you need them. So if you lose the connection later, the history is already on the phone.

#### Scenario 1: Opening Activity history with internet

| Field | Value |
|---|---|
| **Title** | Loading the history online |
| **Event** | The user opens Activity history with internet. |
| **System response** | The app downloads the past activities, saves them on the phone and shows the list. The summary shows a moment later. |
| **Antipatterns avoided** | Showing an empty screen while the data loads. |
| **Caching strategy** | Network first, and the saved copy is updated every time. |
| **Storage type** | Local JSON file and image cache. |
| **Data type** | Title, place, date, status, number of people and coordinates of each activity. |

<img width="738" height="1600" alt="activity_history_online" src="https://github.com/user-attachments/assets/1bf7bb36-bfe8-4999-b675-58f36ea92956" />

#### Scenario 2: Opening Activity history without internet

| Field | Value |
|---|---|
| **Title** | Showing the saved history offline |
| **Event** | The user opens Activity history in airplane mode. |
| **System response** | The app reads the saved file and shows "You are offline. This history was saved on this phone on (date)". The map images still show. |
| **Antipatterns avoided** | Showing an empty screen; showing old data as if it were new. |
| **Caching strategy** | Prefetch from Profile and local fallback. |
| **Storage type** | Local JSON file and image cache. |
| **Data type** | Saved activities and the date they were saved. |

<img width="738" height="1600" alt="activity_history_offline" src="https://github.com/user-attachments/assets/030d0b8f-73e1-4fc1-b107-61827ff7db0e" />

#### Scenario 3: No saved history and no internet

| Field | Value |
|---|---|
| **Title** | First time without internet |
| **Event** | The user never opened Profile or the history with internet, and now has no connection. |
| **System response** | The app says the history is not saved on the phone yet and that it needs internet once. There is a Try again button. |
| **Antipatterns avoided** | Loading forever; showing a generic error. |
| **Caching strategy** | No copy yet, so a clear message. |
| **Storage type** | None. |
| **Data type** | None. |

#### Scenario 4: Recovering internet connectivity

| Field | Value |
|---|---|
| **Title** | Updating the history when the connection returns |
| **Event** | The connection comes back after the user saw the saved history. |
| **System response** | With pull to refresh, or the next time Profile opens, the app downloads the history again, replaces the saved file and the offline message goes away. |
| **Antipatterns avoided** | Keeping the old copy forever; forcing the user to restart the app. |
| **Caching strategy** | Saved copy replaced after a new download. |
| **Storage type** | Local JSON file and image cache. |
| **Data type** | Updated past activities. |

### d. Local storage

I save the history in a **local JSON file** on the phone, using `path_provider`. There is one file per user. I chose a file because the history is always read and written complete, so I don't need a database. The file stays after closing the app.

### e. Multi-threading / concurrency strategy

The summary is calculated in a **worker isolate** made with `Isolate.spawn` and ports. The isolate is created once and reused every time the summary is calculated. This is different from `compute`, which I used in Sprint 3 and creates a new isolate each time. The list shows first and the summary arrives after, so the screen does not freeze. When you leave the view, the isolate is closed in `dispose`.

### f. Caching strategies

The map image of each activity comes from OpenStreetMap, and I save it with **`cached_network_image`**. The images are downloaded during the prefetch, so they show even offline, and the app does not download them again every time you open the view.

---

## 5. Features and strategies by sprint

### a. Features

| Sprint | Feature | Description and purpose |
|---|---|---|
| **Sprint 2** | Profile photo with the camera | One "Take a picture" button to change the profile photo. It uses the camera sensor. |
| Sprint 2 | Expected reply time (BQ5) | The group card shows how long groups like yours usually take to answer an invitation. |
| Sprint 2 | Upcoming activities first | Groups are ordered by the next activity, with labels like "In 45 min" or "Tomorrow". |
| Sprint 2 | Better time suggestion | If rain or a storm is expected, the app suggests a nearby hour with better weather. |
| Sprint 2 | Face ID sign in | The user can come back to the app with Face ID instead of the password. |
| Sprint 2 | Weather forecast | Each group card shows the weather for the time and place of the activity (Open-Meteo). |
| **Sprint 3** | Offline weather | Without internet the card shows the saved forecast and how old it is. |
| Sprint 3 | Offline photo and Face ID messages | Clear messages when the camera or Face ID need internet. |
| Sprint 3 | BQ11 dashboard card | Shows the campus areas and times with more confirmed activities. |
| **Sprint 4** | Activity history | New view with your past activities, map images and a summary. It works offline. |
| Sprint 4 | House Chat | Group chat, the same one the Java app has. Messages written offline are sent when the connection returns. |
| Sprint 4 | Location picker on iOS | Before it only worked on Android. Now the map and the place search work on iPhone too. |
| Sprint 4 | Profile micro-optimizations | The photo is decoded once and there is only one status timer. |

<img width="738" height="1600" alt="chat_online" src="https://github.com/user-attachments/assets/6ed123fb-b36f-4c88-8f40-88d36911b0d6" />

<img width="738" height="1600" alt="chat_offline" src="https://github.com/user-attachments/assets/6de4d70b-efa3-4bd0-acd2-7032ec601ac0" />

<img width="738" height="1600" alt="chat_recovered_connection" src="https://github.com/user-attachments/assets/493511af-ff25-4797-8b2b-4d40c9f118f9" />

---

### b. Business questions

| Sprint | Business Question | Responsible | Type | Rationale |
|---|---|---|---|---|
| **Sprint 2** | **BQ5:** How does the average time required for all participants to respond to an activity invitation vary by group size? | Jhon Vega | **Type 2** | The organizer sees on the group card how long a reply usually takes, and a warning when it is slower than usual. |
| **Sprint 3** | **BQ11:** Which time periods and campus areas concentrate the highest number of confirmed student activities? | Jhon Vega | **Type 4** | The data is anonymous and can help the university, student groups and nearby businesses. It is shown on the team dashboard. |

My BQ5 and BQ11 were already complete, so I did not add a new BQ in Sprint 4.

### c. Eventual connectivity strategies

| Sprint | Feature | Strategy | Where it was applied | Why it was necessary |
|---|---|---|---|---|
| **Sprint 3** | Weather | Saved copy for up to 24 h with "saved N h ago" | Group cards in Active Groups | The card stays useful offline and the user knows the data is not new. |
| Sprint 3 | Profile photo | Check the connection first and show a message | Change photo in Profile | Uploading a photo needs the server. The current photo is kept. |
| Sprint 3 | Face ID sign in | Check the connection first and show a message | Sign In | Signing in needs the server. The saved account is kept. |
| **Sprint 4** | Activity history | Prefetch from Profile and local fallback | Activity history view | The history is ready on the phone before the user loses the connection. |
| Sprint 4 | House Chat | Pending messages with "Sending..." that are sent later | Group chat | A chat must let you write even without network. |

---

### d. Local storage strategies

| Sprint | Feature | Local storage strategy | Where it was applied | Why it was necessary |
|---|---|---|---|---|
| **Sprint 3** | Weather | SharedPreferences | Forecast of each place | Small data that has to stay after closing the app. |
| Sprint 3 | Face ID account | iOS Keychain (flutter_secure_storage) | Saved account for Face ID | It is private data, so it is saved encrypted. |
| **Sprint 4** | Activity history | Local JSON file | Past activities of each user | The history is read and written complete, so a file is enough. |
| Sprint 4 | House Chat | Firestore offline persistence | Saved and pending messages | The chat opens offline and pending messages are not lost. |

---

### e. Multi-threading / concurrency strategies

| Sprint | Feature | Concurrency strategy | Where it was applied | Why it was necessary |
|---|---|---|---|---|
| **Sprint 3** | Weather | `compute` isolate | Reading seven days of hourly forecast | A big JSON could freeze the screen. |
| Sprint 3 | Active Groups | Future with async/await and try/catch | Groups first, weather after | The user sees the groups without waiting for the weather. |
| **Sprint 4** | Activity history | Worker isolate with `Isolate.spawn` and ports | Summary of the history | The summary is calculated off the main thread with an isolate that is reused. |
| Sprint 4 | House Chat | Firestore Stream | New messages | Messages arrive in real time without blocking the screen. |

---

### f. Caching strategies

| Sprint | Feature | Caching strategy | Where it was applied | Why it was necessary |
|---|---|---|---|---|
| **Sprint 3** | Weather | Decorator cache: memory, then phone, then internet | Open-Meteo forecast | The weather changes slowly, so a forecast is reused for 1 hour. |
| **Sprint 4** | Activity history | Image cache with `cached_network_image` | Map image of each activity | The images are downloaded once and they also show offline. |
| Sprint 4 | House Chat | Only the last 100 messages (`limitToLast`) | Group chat | An old chat does not load everything. |