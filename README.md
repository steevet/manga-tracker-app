# MangaApp — Android Manga Reader

![Java](https://img.shields.io/badge/Java-8-ED8B00?logo=openjdk&logoColor=white) ![Android](https://img.shields.io/badge/Android-API%2021%2B-3DDC84?logo=android&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-7.2-02303A?logo=gradle&logoColor=white) ![MangaDex](https://img.shields.io/badge/API-MangaDex-F58220) ![JUnit](https://img.shields.io/badge/Testing-JUnit%204-25A162?logo=junit5&logoColor=white)

## Overview

MangaApp is a native Android application for discovering and reading manga through the MangaDex API. Users can browse manga, search by title, explore series information, select English-language chapters and navigate individual chapter pages directly within the application.

The project demonstrates mobile application development, REST API consumption, JSON parsing, object-oriented design, image streaming and activity-based navigation. It separates API communication and domain models from the Android user interface.

## Features

- **Manga discovery:** Browse a selection of manga on the home screen using the Romance tag.
- **Title search:** Search the MangaDex catalogue and display matching titles and cover images.
- **Series details:** View the title, author, creation date, description and cover artwork.
- **Chapter selection:** Retrieve English-language chapters with pagination and display them in a selectable list.
- **Chapter reader:** Retrieve and render individual chapter images with previous/next controls and a page counter.
- **In-memory caching:** Reuse downloaded cover and chapter image bytes; cache author and scanlation group lookups.
- **Theme options:** Preview dark, ocean blue and hot colour schemes on the theme screen.
- **Navigation:** Access the home, search, reader, favourites, themes and credits screens through a shared toolbar.

> The favourites screen is a UI scaffold; saving favourites and persistent reading progress are not implemented. Theme changes are local to the theme screen rather than persistent application-wide settings.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java 8 | Application logic and domain models |
| Android SDK | Native mobile development (min SDK 21, compile/target SDK 32) |
| XML, ConstraintLayout | Screen layouts and UI components |
| AndroidX AppCompat, Material Components | Android UI support |
| MangaDex API | Manga metadata, cover and chapter discovery |
| HttpURLConnection | HTTPS requests |
| json-simple 4.0.1 | JSON deserialization |
| Java NIO, BitmapFactory | Image streaming and rendering |
| Gradle 7.2 / Android Gradle Plugin 7.1.2 | Build and dependency management |
| JUnit 4, AndroidX Test, Espresso | Testing tools |

## System Architecture

The application uses an activity-based interface, a dedicated API client and serializable domain models. Custom list adapters bind model data to Android list views.

```mermaid
flowchart TD
    H[MainActivity: Browse] --> D[DetailActivity]
    S[SearchActivity: Search] --> D
    D --> R[ChapterActivity: Reader]
    H --> A[MangaDex API client]
    S --> A
    D --> A
    R --> A
    A --> J[JSON parsing and domain models]
    A --> API[MangaDex REST API]
    A --> IMG[Cover and chapter image hosts]
    J --> M[Manga / MangaCover / MangaChapter]
    M --> UI[Custom list adapters and image views]
```

### Application Components

| Component | Responsibility |
| --- | --- |
| `MainActivity` | Home screen and tag-based manga discovery |
| `SearchActivity` | Search intent handling and title-based results |
| `DetailActivity` | Manga information and chapter selection |
| `ChapterActivity` | Chapter image retrieval, display and page navigation |
| `MangaDex` | HTTP requests, JSON parsing, metadata lookups and image streaming |
| `Manga` | Series metadata, associated covers and chapters |
| `MangaCover` | Cover metadata and cached image bytes |
| `MangaChapter` | Chapter metadata, page ordering and cached page bytes |
| `MangaAdapter`, `MangaChapterAdapter` | Bind manga and chapter data to list views |
| `ThemeActivity`, `FavouritesActivity`, `CreditsActivity` | Auxiliary screens and navigation |

### Domain Model

```mermaid
classDiagram
    class Manga {
        +getId()
        +getTitle()
        +getAuthor()
        +getDescription()
        +getCovers()
        +getChapters()
    }
    class MangaCover {
        +getMangaId()
        +getFileName()
        +getCoverBytes()
    }
    class MangaChapter {
        +getChapterNumber()
        +getTranslatedLanguage()
        +getPages()
        +getPageBytes()
    }
    class MangaDex {
        +searchManga()
        +searchByTag()
        +getCoverInfo()
        +getChapterInfo()
        +getPagesInfo()
        +getPageBytes()
    }
    Manga "1" --> "0..*" MangaCover
    Manga "1" --> "0..*" MangaChapter
    MangaDex ..> Manga
    MangaDex ..> MangaCover
    MangaDex ..> MangaChapter
```

## API Integration

The `MangaDex` class performs HTTPS requests and converts JSON responses into Java model objects.

| Request | Purpose |
| --- | --- |
| `GET /manga` | Search manga by title or tag |
| `GET /manga/tag` | Retrieve available tags |
| `GET /cover` | Retrieve cover metadata for manga IDs |
| `GET /chapter` | Retrieve paginated English-language chapters |
| `GET /at-home/server/{chapterId}` | Retrieve chapter hash and page filenames |
| `GET /author/{id}`, `GET /group/{id}` | Resolve author and scanlation group metadata |

The reader downloads image bytes on demand and decodes them into Android bitmaps. Chapter pages are kept in insertion order using a `LinkedHashMap`. Chapter queries request up to 100 records per page and advance the offset until all returned records have been retrieved.

The current chapter image downloader constructs URLs using its configured download host. Updating it to use the `baseUrl` returned by MangaDex@Home is a recommended improvement for compatibility with the external service.

## Project Structure

```text
MangaApp/
├── app/
│   ├── build.gradle
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/example/mangareaderapp/
│       │   │   ├── MainActivity.java
│       │   │   ├── SearchActivity.java
│       │   │   ├── DetailActivity.java
│       │   │   ├── ChapterActivity.java
│       │   │   ├── MangaDex.java
│       │   │   ├── Manga.java
│       │   │   ├── MangaCover.java
│       │   │   ├── MangaChapter.java
│       │   │   ├── MangaAdapter.java
│       │   │   ├── MangaChapterAdapter.java
│       │   │   ├── FavouritesActivity.java
│       │   │   ├── ThemeActivity.java
│       │   │   └── CreditsActivity.java
│       │   └── res/
│       │       ├── layout/
│       │       ├── drawable/
│       │       ├── values/
│       │       └── xml/
│       ├── test/
│       └── androidTest/
├── gradle/wrapper/
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
└── README.md
```

## Getting Started

### Prerequisites

- Android Studio with support for the project's Gradle and Android Gradle Plugin versions
- JDK 11 (for the existing Android Gradle Plugin 7.1.2 build)
- Android SDK Platform 32
- Android emulator or physical device running Android 5.0 (API 21) or later
- Internet access to retrieve dependencies and MangaDex content

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/steevet/MangaApp.git
   cd MangaApp
   ```

2. Open the project directory in Android Studio.
3. Allow Android Studio to configure the local SDK path and synchronize Gradle dependencies. Replace the existing `local.properties` SDK path if necessary.
4. Select an emulator or connected Android device.
5. Run the `app` configuration.

To build a debug APK from the command line on macOS/Linux:

```bash
chmod +x gradlew
./gradlew assembleDebug
```

On Windows, use `gradlew.bat assembleDebug`. The expected debug APK output is `app/build/outputs/apk/debug/app-debug.apk`.

The project uses older Android build tooling and a dynamic car-ui dependency; compatibility with newer SDKs, build environments and current API responses may require updates.

## Usage

1. Open the application to browse the home catalogue.
2. Use the search bar to find a manga by title.
3. Select a result to view its information and available chapters.
4. Choose a chapter to open the reader.
5. Use the arrow controls to navigate pages and track the current page number.

## Testing

The repository includes sample unit and instrumentation tests, as well as `TestMangaDex`, a set of network-dependent integration checks for search, covers, chapter/page downloads, tags and metadata lookups.

```bash
./gradlew testDebugUnitTest
./gradlew connectedDebugAndroidTest
```

The second command requires a connected emulator or device. The live API checks require internet access and may write downloaded image files to the test working directory. Several checks print results rather than asserting them; they should not be interpreted as comprehensive automated coverage.

## Future Improvements

- [ ] Move network requests off the main UI thread using background executors or a modern networking layer.
- [ ] Add loading, empty-result, retry and error states.
- [ ] Use the dynamic MangaDex@Home download URL and handle unavailable/external chapters.
- [ ] Correct keyboard page-navigation boundary conditions.
- [ ] Implement persistent favourites and reading progress using Room or local preferences.
- [ ] Persist the selected theme across activities and app restarts.
- [ ] Add pagination for manga searches and cover retrieval.
- [ ] Add mocked API tests, UI tests and a GitHub Actions build workflow.
- [ ] Update Android SDK and dependencies; replace dynamic dependency versions.
- [ ] Add screenshots of the home, details and reading screens.

## Acknowledgements

- [MangaDex](https://mangadex.org/) — manga metadata and content service.
- [MangaDex API documentation](https://api.mangadex.org/docs/) — API reference.
- [Android Developers](https://developer.android.com/) — Android development resources.

Manga artwork and chapter content belong to their respective rights holders. This application is an API client, not an official MangaDex application.
