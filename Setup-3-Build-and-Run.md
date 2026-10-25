# 3. Build and run

## Prerequisites

| Tool | Version | Used for |
|---|---|---|
| Android Studio | Recent stable | The Android app (`app/`). Install the SDK platform for `compileSdk` in `app/build.gradle.kts` when Android Studio asks |
| JDK | 17 or later (21 recommended) | Gradle. The Firebase emulators in recent Firebase CLI versions need Java 21 |
| Node.js | 20 | Cloud Functions (`functions/`) |
| Firebase CLI | Latest (`npm install -g firebase-tools`) | Emulators and deploy |

Before you build, finish [Firebase project setup](Setup-1-Firebase-Project) and [Local configuration](Setup-2-Local-Configuration).

## Build the Android app

From the repository root:

```bash
./gradlew assembleDebug        # Windows: gradlew.bat assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`. Or open the project in Android Studio and run it.

Unit tests:

```bash
./gradlew testDebugUnitTest
```

### Debug run modes

A debug build talks either to the local Firebase emulators or to fake in-memory data. Pick the mode from the run configuration drop-down next to the Run button in Android Studio:

| Run configuration | What the app talks to | Needs |
|---|---|---|
| **app (Emulator)** | The Firebase emulators on your PC | Emulators running (see below) |
| **app (Fake)** | Fake in-memory data, no network | Nothing. Good for UI work |

From the command line, pass the mode as a Gradle property:

```bash
./gradlew assembleDebug -PappContainer=fake      # or emulator (the default)
```

**Release builds** (`./gradlew assembleRelease`) always use your real Firebase project.

## Run the backend locally (Firebase emulators)

```bash
cd functions
npm install
npm run build
cd ..
firebase emulators:start --import=./emu_data --export-on-exit
```

- `--import` / `--export-on-exit` keep the emulator data in `emu_data/` (ignored by git) between runs. On the first run the folder doesn't exist yet. Leave out `--import` until it does.
- On Windows, `start_emulator.bat` runs the same command. It is ignored by git, so create it yourself if you want it:
  ```bat
  @echo off
  call firebase emulators:start --import=./emu_data --export-on-exit
  pause
  ```
- The Emulator UI is at the address the CLI prints when it starts.

With the emulators running, launch **app (Emulator)** on an Android emulator and sign up. Creating a user fires the backend's new-user function, which writes the default settings for that user.

> [!NOTE]
> Google sign-in against the Auth emulator shows the emulator's fake account picker. Email/password sign-up is the simplest way to test.

## Backend tests

Run these from `functions/`:

```bash
npm test                    # unit tests, needs nothing else
npm run typecheck           # type-check src and tests
npm run test:integration    # needs the emulators running (Firestore 5002, Realtime Database 9000, Auth 9099)
npm run test:live           # real Gmail API, read-only; skipped without .env.local credentials
```

The integration tests use the project ID `householdexpenses2` unless you set `GCLOUD_PROJECT`. If your emulators run under your own project ID, which they do after `firebase use`, set it to the same value:

```bash
GCLOUD_PROJECT=<project-id> npm run test:integration            # macOS / Linux / Git Bash
$env:GCLOUD_PROJECT="<project-id>"; npm run test:integration    # PowerShell
```

See [`functions/test/README.md`](https://github.com/GakuAkita/HouseholdExpenses/blob/main/functions/test/README.md) for more, and [Test command](Test-command) to try the monthly recurring expense job by hand.

---

Next (optional): [4. Gmail integration](Setup-4-Gmail-Integration)
