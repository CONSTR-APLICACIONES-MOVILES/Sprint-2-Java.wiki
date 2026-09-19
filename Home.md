# ParchApp Android Wiki


##VIDEO DE FUNCIONAMIENTO
[https://youtube.com/playlist?list=PLIambY0uc7Io&si=XtWiF_KQspTCbIws](https://youtube.com/playlist?list=PLIambY0uc7Io&si=XtWiF_KQspTCbIws)


## Overview

ParchApp is a native Android application that helps university students plan activities together. It lets a user share their live availability, see when friends and roommates are free, join or propose group plans, and confirm activities with a group in a few taps.

This wiki page documents the current state of the codebase: what it is built with, how the project is organized, how the screens connect to each other, the shared design system, an issue that was found and fixed during testing, and how to build and run the app locally.

## Tech Stack

* Language: Java (no Kotlin anywhere in the project).
* Platform: native Android SDK, no cross platform framework.
* UI toolkit: XML layouts with AndroidX AppCompat and Material Components libraries.
* Minimum SDK: 24 (Android 7.0).
* Target SDK: 37.
* Build system: Gradle, using a version catalog (`libs.versions.toml`).
* Data: static, in code demo data. There is no backend, no network layer, and no persistence yet.

## Project Structure

Source code lives under `app/src/main/java/com/example/parchapp` and is organized into two kinds of classes:

Full screen Activities:
* `MainActivity`, the Sign In screen and app entry point.
* `DashboardActivity`, the Home Dashboard hub.
* `GroupDetailActivity`, the group detail screen for Roomies Main St.
* `CreateGroupActivity`, the group creation form.
* `ActivityCreatedActivity`, the post creation confirmation screen.
* `AvailabilityActivity`, a legacy full screen version of the availability flow. It is no longer reachable from any screen (see the Known Limitations section) but it is still present in the codebase.

Modal screens, implemented as `BottomSheetDialogFragment`:
* `QuickStatusSheet`, edits the free until and next activity fields shown on the dashboard.
* `CalendarSheet`, shows the weekly calendar and synced free blocks.
* `PlanDetailsSheet`, shows details for a confirmed plan.
* `GroupDetailsSheet`, a reusable summary for any group, used both from the dashboard and from the all groups list.
* `AllGroupsSheet`, lists every group the user belongs to.
* `CompareAvailabilitySheet`, shows the best mutual free slot for a group.
* `CreateActivitySheet`, a short form to create a new activity, reused from both the dashboard and the group detail screen.
* `AvailabilityStatusSheet`, lets the user change their broadcast availability status.

Two small model classes, `UserProfile` and `UserSession`, hold the current demo user data.

Resources live under `app/src/main/res`: `layout` for screen and sheet XML files, `drawable` for vector icons and shape backgrounds, `values` for `colors.xml` and `strings.xml`, and `mipmap` for the launcher icon.

## Screens and Navigation

The general flow is: Sign In leads into the Home Dashboard, which is the central hub with its own bottom navigation bar (Home, Groups, Schedule) and a floating action button for creating a new activity. From the dashboard, several actions open one of the bottom sheets listed above instead of a new full screen, and one action pushes the Group Detail screen for Roomies Main St. From the group detail screen, proposing a plan pushes the Create Group form, which on submission leads to the Activity Created and Confirmed screen. That confirmation screen offers two exits: continue forward, or return all the way back to the dashboard.

For a full breakdown of each individual screen, including the specific UI and UX concepts applied on each one, see the separate Implemented Views wiki page.

## Design System

Colors are centralized in `colors.xml`. The primary brand color is a deep blue (`#003D9B`), complemented by a success green, a purple, a rose, and an amber accent used to color code group avatars, status badges, and category icons.

Icons are custom vector drawables built specifically for this project (roughly two dozen of them), since the original design mockups referenced a web icon font that native Android cannot load directly. Reusable shape drawables cover the recurring visual patterns across the app: rounded cards, selected and unselected chips, pill shaped buttons, circular avatars, and progress bars.

Typography uses the system default sans serif font, with weight and size varied per component. No custom font family has been bundled into the project yet.

## Known Issue That Was Found and Fixed

While testing on an emulator, every button in the app rendered in a generic purple color instead of the brand blue, even though each one had an explicit custom background drawable set in XML. The root cause was that the app theme extends `Theme.Material3`, which makes Android automatically replace every plain `Button` element with a `MaterialButton` at inflation time. `MaterialButton` ignores a manually set `android:background` and falls back to the Material 3 default seed color.

The fix applied across every layout in the project was to declare buttons explicitly as `androidx.appcompat.widget.AppCompatButton`, which is not intercepted by that automatic replacement and therefore respects the custom drawables. The same reasoning applies to toggle switches, which are declared as `androidx.appcompat.widget.SwitchCompat`.

## Building and Running

1. Open the project root in Android Studio.
2. Create a `local.properties` file pointing `sdk.dir` at your local Android SDK installation. This file is intentionally excluded from version control.
3. Build the debug APK from the command line with `./gradlew :app:assembleDebug`, or use the Run button inside Android Studio.
4. Install it on a connected device or emulator with `adb install app/build/outputs/apk/debug/app debug.apk`, or simply press Run in Android Studio with a device selected.
5. The app requires a device or emulator running Android 7.0 (API 24) or newer.

## Testing

All verification so far has been manual, done on an Android emulator by installing the debug build and exercising every screen and every bottom sheet by hand, including selection states, toggles, form submission, and navigation between screens. There are currently no automated unit tests or instrumentation tests in the project.

## Known Limitations and Next Steps

* No backend or network layer. Every list, status, and profile shown in the app is static demo data defined directly in the layouts and Java classes.
* No real authentication. The Sign In form does not validate any credentials.
* No persistence. Any change made during a session, such as an RSVP or a status update, is lost when the app process restarts.
* No automated tests.
* `AvailabilityActivity` and its layout `activity_availability.xml` are legacy code. They were superseded by `AvailabilityStatusSheet` and are no longer reachable from anywhere in the app, but they remain in the repository pending a decision on whether to remove them.
