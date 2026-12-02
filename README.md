# BookSphere 📚
### A digital marketplace connecting independent authors and readers

BookSphere is an Android application developed as part of our group's **entrepreneurship project**. The idea is to make digital publishing more accessible to independent authors while giving readers one place to discover, preview, and read books.

Instead of treating authors only as content suppliers, BookSphere is designed around a direct relationship between creators and readers: authors can bring their work to the platform, and readers can explore books before deciding to unlock the complete reading experience.

> **Project status:** Completed academic entrepreneurship project and Android application prototype. This repository contains the implementation created for the project.

[![Platform](https://img.shields.io/badge/Platform-Android-green?logo=android)](https://developer.android.com/)
[![Language](https://img.shields.io/badge/Language-Kotlin-purple?logo=kotlin)](https://kotlinlang.org/)
[![UI](https://img.shields.io/badge/UI-Jetpack%20Compose-blue)](https://developer.android.com/compose)
[![Backend](https://img.shields.io/badge/Backend-Supabase-3ECF8E?logo=supabase)](https://supabase.com/)

---

## The idea

Independent authors can face barriers when trying to publish and reach readers. At the same time, readers need a convenient way to discover new books and decide whether a book is worth reading.

BookSphere explores a simple solution: **a reader-and-author marketplace built around digital books, in-app previews, and a dedicated reading experience.**

### Who it serves

- **Readers** who want to discover books, preview content, and keep their reading in one library.
- **Independent authors** who want to publish their work and manage their books through a dedicated author space.

## What BookSphere offers

The following capabilities are represented in the Android project:

### For readers
- **Discover books:** Browse a catalogue and open individual book details.
- **Preview before unlocking:** View preview content before gaining access to the complete manuscript.
- **In-app PDF reader:** Read the actual uploaded PDF pages in a paginated reading interface.
- **Personal library:** Access books associated with the reader's library.
- **Reading progress:** Save and restore reading progress.
- **Reading lists and profile:** Organise reading interests and manage profile information.
- **Reading controls:** Use reader controls such as page navigation and light/dark reading modes.

### For authors
- **Author Studio:** A dedicated space for author-facing publishing workflows.
- **Publish books:** Enter book information and submit a manuscript through the publishing flow.
- **PDF manuscript workflow:** Select and upload PDF content for the book.
- **Book management:** View and manage author book information.
- **Author profile:** Maintain author-facing profile details and verification request flows.
- **Earnings and circulation interface:** View author-oriented sales and circulation metrics presented in the app.

### Platform and account capabilities
- Email-based sign-up and sign-in flows.
- Google sign-in integration through Android Credential Manager components.
- Supabase-backed authentication, database access, and file storage integration.
- Local data persistence for responsive app experiences.
- Validation and error-handling paths around publishing and reading.

*Note: The repository contains application workflows and UI for purchases, author revenue, and related metrics. Actual payment-gateway settlement, real-world author payouts, and production DRM should not be assumed from those screens alone.*

---

## Technology

| Layer | Technologies |
| --- | --- |
| Android development | Kotlin, Android SDK |
| UI | Jetpack Compose, Material 3 |
| Architecture | ViewModel, repository pattern, Kotlin Coroutines and Flow |
| Backend | Supabase |
| Backend services | Supabase Auth, Postgres/PostgREST, Storage |
| Local data | Room, Preferences DataStore |
| Networking | Ktor, OkHttp, Retrofit, Moshi |
| Images | Coil |
| Authentication integration | Android Credential Manager, Google ID |
| Build and dependencies | Gradle Kotlin DSL, Version Catalog, KSP |
| Testing | JUnit, Robolectric, Compose UI testing, Roborazzi |
| CI | GitHub Actions APK build workflow |

## Application structure

The code is organised by responsibility:

```text
BookSphere/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/
│   │   │   │   ├── data/
│   │   │   │   │   ├── local/        # Room entities, DAOs and database
│   │   │   │   │   ├── remote/       # Supabase client and DTOs
│   │   │   │   │   └── repository/   # Data, account and book workflows
│   │   │   │   ├── model/            # Application models and UI states
│   │   │   │   ├── ui/
│   │   │   │   │   ├── components/   # Reusable Compose components
│   │   │   │   │   ├── screens/      # Reader, discovery, library and author UI
│   │   │   │   │   └── theme/        # App theme, colour and typography
│   │   │   │   ├── util/             # PDF, validation and helper utilities
│   │   │   │   └── MainActivity.kt
│   │   │   └── AndroidManifest.xml
│   │   ├── test/                     # Unit and integration-style tests
│   │   └── androidTest/              # Android instrumentation tests
│   └── build.gradle.kts
├── gradle/
│   └── libs.versions.toml
├── supabase/
│   └── migrations/                   # Database and security-policy migrations
├── .github/workflows/
│   └── build-apk.yml                 # Automated debug APK build
├── .env.example                      # Local configuration template
├── build.gradle.kts
└── settings.gradle.kts
```

## Run the Android app

### Prerequisites

- Android Studio
- JDK 17
- Android SDK matching the project's configured compile SDK
- A Supabase project for remote features
- Google OAuth configuration if you intend to test Google sign-in

### 1. Clone the repository

```bash
git clone https://github.com/Jaiswaran/BookSphere.git
cd BookSphere
```

### 2. Open in Android Studio

Open the project folder in Android Studio and allow Gradle to sync.

### 3. Configure environment values

The project uses the Secrets Gradle Plugin. Create a local `.env` file in the repository root using `.env.example` as a reference.

Example:

```properties
SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
SUPABASE_PUBLISHABLE_KEY=YOUR_SUPABASE_PUBLISHABLE_KEY
WEB_CLIENT_ID=YOUR_GOOGLE_OAUTH_WEB_CLIENT_ID
```

Use credentials from your own Supabase and Google Cloud projects. Do not commit your local `.env` file, service-role keys, signing keys, or other private credentials.

### 4. Set up Supabase

1. Create a Supabase project.
2. Review the SQL migration files in `supabase/migrations/`.
3. Apply the migrations to your project in the intended order.
4. Configure the required database tables, Storage buckets, authentication providers, Row Level Security policies, and Storage policies.
5. Confirm that your Supabase schema and policies match the app's data models before testing remote operations.

A successful local Android build does not, by itself, confirm that the remote backend is configured correctly.

### 5. Build

**Windows (PowerShell):**

```powershell
.\gradlew.bat assembleDebug
```

**macOS / Linux:**

```bash
./gradlew assembleDebug
```

You can also select an emulator or connected Android device in Android Studio and run the app configuration.

## Tests

Run unit tests with:

**Windows:**

```powershell
.\gradlew.bat :app:testDebugUnitTest
```

**macOS / Linux:**

```bash
./gradlew :app:testDebugUnitTest
```

For tests that require a connected emulator or device:

```bash
./gradlew :app:connectedDebugAndroidTest
```

The repository includes tests around repository behaviour, publishing, previews, reading entitlements, security and application stability. Test outcomes depend on the local Android environment and any required backend configuration.

## APK builds

A GitHub Actions workflow is available at `.github/workflows/build-apk.yml`. It can be triggered manually or by relevant source/build-file changes. The workflow builds a **debug APK** and uploads it as a workflow artifact.

To download an artifact, open the repository's **Actions** tab, select a successful **Build BookSphere APK** run, and download **BookSphere-debug-APK**.

## Project background

BookSphere began as our group's entrepreneurship idea: create value for both sides of the reading ecosystem by giving independent authors a publishing channel and readers a simple digital reading experience.

The Android app in this repository is the implementation of that idea. It represents the product work completed for the academic project, including the reader experience, author-facing workflows, PDF handling, application architecture, and backend integration.

## Team and acknowledgement

Built as a group entrepreneurship project.

The repository owner and project implementation: **[Jaiswaran](https://github.com/Jaiswaran)**.

## Repository

[https://github.com/Jaiswaran/BookSphere](https://github.com/Jaiswaran/BookSphere)

---

**BookSphere — Creating value for both authors and readers.**
