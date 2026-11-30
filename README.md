# MediaTracker

**Android media-tracking prototype | ICS 342 individual course project**

MediaTracker is an Android application prototype for organizing books, movies, and TV shows. The application explores personal media libraries, discovery, social activity, user profiles, and saved quotes. It was developed as an individual course project with feedback and code review from classmates in a pod.

**Status:** Coursework completed; application remains a prototype. Some screens use sample data, and backend integration was not fully finished. The current repository has not been re-tested on an emulator or device for this portfolio review.

## Project origin and attribution

This project was **forked from the [ICS 342 course starter repository by Benjamin Cassidy](https://github.com/benjamincassidymetro/media-tracker-android)**. The starter provided the application's initial structure and sample screens/data. I extended the fork during the course; it is not an application built entirely from scratch.

[View changes made in this fork](https://github.com/mmoua02/media-tracker-android/compare/c83caaf9b76cc6f8f8ea1b74355c4fb8fea7177a...main)

## My development work

Among the changes developed in my fork:

- **Media detail experience:** Refactored media detail UI components and connected screen rendering to ViewModel-managed loading, success, and error states.
- **Search and API handling:** Worked on search views and networking models. Diagnosed JSON response parsing issues and configured Kotlin serialization to tolerate unknown API fields.
- **Authentication interfaces:** Worked on login and registration screens, UI state, and API integration.
- **Saved quotes feature:** Added quote-related screens, data models, repository functions, and ViewModel state handling as a course bonus feature.
- **Application UI:** Refined Compose screens, reusable components, styling, and navigation.
- **Testing and reflection:** Added ViewModel tests and documented technical decisions and lessons learned.

These items reflect development recorded in the repository and course reflections; they are not claims that all features are production-ready.

## Features and current limitations

| Feature area | Project scope and status |
| --- | --- |
| Personal library | Screens and models for Want To, In Progress, and Finished states; sample data exists |
| Media discovery and details | Search and detail UI with API integration work; complete runtime behavior unverified |
| Social activity | Feed and connection interfaces, with prototype/sample data |
| User accounts | Login and registration UI and networking code; end-to-end behavior unverified |
| Saved quotes | Additional UI, repository, and ViewModel code; validation and error handling need improvement |
| Cross-device synchronization | Future work; not completed |

## Technical stack

- **Language and UI:** Kotlin, Jetpack Compose, Material 3
- **Architecture and asynchronous state:** MVVM-style ViewModels, Coroutines, StateFlow
- **Networking:** Retrofit, OkHttp, Kotlin Serialization
- **Storage and services:** DataStore Preferences; Firebase Firestore dependency is declared, but integration is not confirmed
- **Images and build tools:** Coil, Gradle, Android Studio

### Architecture overview

```text
Jetpack Compose screens
        |
  ViewModels / UI state
        |
 Repositories and models
    /           \
Sample data   Network services
```

Several modules still use `FakeMediaRepository`; not all screens are connected to live services.

## Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/mmoua02/media-tracker-android.git
   ```
2. Open the repository in Android Studio.
3. Install the Android SDK and a compatible Java 22 toolchain. The Gradle configuration currently specifies compile SDK 36, target SDK 37, and minimum SDK 26.
4. Sync Gradle and inspect `local.properties` for any required local API configuration.
5. Try the `app` run configuration on an emulator or Android device.

**Note:** Build and launch instructions have not been revalidated. Some functionality may require unavailable class API services or local credentials. Never commit API secrets or local configuration files.

## Challenges and lessons learned

- Learned to separate Compose rendering from data and lifecycle-aware UI state.
- Debugged API deserialization errors when optional and extra fields differed from local models.
- Practiced organizing feature code around repositories, ViewModels, and reusable UI components.
- Identified improvements needed for saved quote error handling and fuller editing functionality.

## Future improvements

- Re-test builds and capture screenshots on an emulator or device.
- Finish and verify backend integrations and improve offline persistence.
- Improve quote validation, editing, deletion, and error feedback.
- Review API credential handling and disable verbose network-body logging for production use.
- Expand automated testing and confirm accessibility.

## Screenshots

Screenshots will be added after the application is accessible for testing.

---

**Author:** Mai Moua  
**Academic context:** Metropolitan State University, ICS 342  
**Starter project credit:** [Benjamin Cassidy — MediaTracker course repository](https://github.com/benjamincassidymetro/media-tracker-android)
