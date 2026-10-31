This page explains what I built for Sprint 3 in the Flutter app. It complements the team page [[Sprint 3|Sprint-3]]. Screenshots were taken on a real iPhone with the app in release mode and the real Firebase project.

**Contents**

- [Summary](#summary)
- [Features](#features)
- [BQs](#bqs)
- [Eventual connectivity](#eventual-connectivity)
- [Local storage](#local-storage)
- [Multi-threading](#multi-threading)
- [Caching](#caching)
- [Viva: how to justify each strategy](#viva-how-to-justify-each-strategy)

---

## Summary

| Requirement | My implementation |
|---|---|
| Local storage | Weather forecast saved on the phone (SharedPreferences) and the Face ID account saved in the iOS Keychain. |
| Multi-threading | The weather data is read in a separate isolate (`compute`), and the weather loads after the groups without blocking. |
| Caching | Weather cache in memory and on the phone: fresh for 1 hour, usable offline for 24 hours. |
| Eventual connectivity | Weather keeps showing offline; camera and Face ID show a clear message when there is no internet. |
| BQs | BQ11 (Sprint 3), BQ5 (Sprint 2). |

---

## Features

| Required item | Feature | What it does |
|---|---|---|
| Uses a sensor | Profile photo with the camera | One "Take a picture" button to change the profile photo. |
| Answers a Type 2 BQ | Expected reply time (BQ5) | The group card shows how long groups like yours usually take to answer and warns when replies are slower than usual. |
| Context-aware | Upcoming activities first | Groups are ordered by the activity that starts soonest, with labels like "In 45 min" or "Tomorrow". |
| Smart feature | Better time suggestion | If rain or a storm is expected, the app suggests a nearby hour with better weather. |
| Authentication | Face ID sign in | The user can come back to the app with Face ID instead of the password. |
| External service | Weather forecast (Open-Meteo) | Each card shows the weather for the time and place of the activity. |

<img width="300" alt="jhon_vega_weather_connection" src="https://github.com/user-attachments/assets/bddfa619-8956-4c5c-9340-f0a0808d0986" />

---

## BQs

**BQ11 (Type 4. Benefits from Data):** Which time periods and campus areas concentrate the highest number of confirmed student activities?

We count the confirmed activities of the last 30 days by campus area and time of day. The result is updated every night and shown in the BQ11 card of the dashboard (https://parchapp-ee6cc.web.app). It is useful for the university, student groups and nearby businesses, and it is Type 4 because the data is anonymous and helps people outside the app.

**BQ5 (Type 2, Sprint 2):** How does the average time required for all participants to respond to an activity invitation vary by group size? The answer is shown to the organizer on the group card.

---

## Eventual connectivity

| Situation | What the app does |
|---|---|
| Weather without internet | Shows the last saved forecast (up to 24 h). If nothing was saved, the card shows without weather. |
| Profile photo without internet | Shows "You're offline. Connect to update your photo." and keeps the current photo. |
| Face ID without internet | Shows "Face ID sign-in needs an internet connection." and keeps the saved account. |

<img width="250" alt="jhon_vega_weather_message_no_connection" src="https://github.com/user-attachments/assets/3ceaf4ad-0438-4ae4-8425-3c032c05dfda" /> <img width="250" alt="jhon_vega_photo_no_connection" src="https://github.com/user-attachments/assets/f532ac42-1548-4ef3-bfb8-f302d8bd77ab" /> <img width="250" alt="jhon_vega_faceID_needs_connection" src="https://github.com/user-attachments/assets/2a55e821-2180-4b72-a3fb-29d6ddb17d85" />

---

## Local storage

- **SharedPreferences:** the weather forecast of each place, with the time it was downloaded. It is small data and lets the app work offline.
- **iOS Keychain:** the email and password for Face ID, only if the user turns it on. It is private data, so it is saved encrypted.

---

## Multi-threading

- The weather data has many hours, so it is read in a separate isolate with `compute`. This keeps the screen smooth.
- The groups are shown first and the weather loads after. If the weather fails, the groups still show.

---

## Caching

The weather uses a cache with the Decorator pattern: first memory, then the copy saved on the phone, and only then the internet. A forecast is reused for 1 hour, and without internet the saved one can be used for up to 24 hours. The weather changes slowly, so this avoids repeated calls and lets the app work offline.

---

## Viva: how to justify each strategy

- **Why cache the weather?** It changes slowly, so calling the internet every time is not needed, and it lets the card work offline.
- **Why the Keychain for Face ID?** The password is private, and the Keychain saves it encrypted by the phone.
- **Why an isolate?** Reading a lot of data on the main thread can make the screen freeze.
- **Why some things need internet?** Uploading a photo and signing in need the server, so the best option is to tell the user clearly instead of failing.