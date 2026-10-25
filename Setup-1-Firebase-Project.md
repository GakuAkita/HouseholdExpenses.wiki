# 1. Firebase project setup

The app and the backend both need a Firebase project. Create one for yourself. Don't reuse the maintainer's project: its config files are not in the repository.

Throughout this wiki, `<project-id>` is your Firebase **Project ID** (for example `my-household-expenses`). You can find it in the Firebase console under **Project settings → General**.

## 1. Create the project

1. Open the [Firebase console](https://console.firebase.google.com/) and click **Create a project**.
2. Pick a name and note the **Project ID** it generates.
3. Google Analytics is not used, so you can turn it off.

### Pricing plan

| Plan | What you can do |
|---|---|
| Spark (free) | Build the app, use Authentication, Firestore and Realtime Database, run everything locally on the emulators |
| Blaze (pay as you go) | Also deploy Cloud Functions and use Secret Manager. Needed only for [Gmail integration](Setup-4-Gmail-Integration) |

A personal project normally stays inside Blaze's free quota, but you should set a budget alert anyway.

## 2. Register the Android app

1. In **Project settings → General → Your apps**, click **Add app → Android**.
2. **Android package name**: `gaku.original.myapplication`
   This must match `applicationId` in `app/build.gradle.kts`. If you want a different package name, change `applicationId` too.
3. **Debug signing certificate SHA-1**: Google sign-in needs this. Get it from the project root with:
   ```bash
   ./gradlew signingReport
   ```
   Copy the `SHA1` from the `debug` variant. Or read it directly from the debug keystore:
   ```bash
   keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
   ```
   If you later sign a release APK, add that key's SHA-1 too.
4. Download **`google-services.json`** and put it in `app/`. See [Local configuration](Setup-2-Local-Configuration#appgoogle-servicesjson).

## 3. Turn on Authentication

**Build → Authentication → Get started → Sign-in method**, and enable:

- **Email/Password**
- **Google**. Choose a support email and save. Then open the Google provider again and expand **Web SDK configuration**. Copy the **Web client ID**. This is `WEB_CLIENT_ID` in [local.properties](Setup-2-Local-Configuration#localproperties).

## 4. Create the databases

The app stores expenses in Firestore and settings in the Realtime Database, so it needs both.

### Cloud Firestore

**Build → Firestore Database → Create database**. Pick a location close to you. You can't change it later.

### Realtime Database

**Build → Realtime Database → Create database**. When it is created, copy the database URL shown at the top of the data view, for example:

```
https://<project-id>-default-rtdb.asia-southeast1.firebasedatabase.app
```

> [!IMPORTANT]
> The app currently has the maintainer's Realtime Database URL written in the source code. Replace it with yours in
> `app/src/main/java/gaku/original/myapplication/di/appContainer/FirebaseEmulatorAppContainer.kt`:
> ```kotlin
> val REALTIME_DATABASE_URL =
>     "https://<project-id>-default-rtdb.<region>.firebasedatabase.app"
> ```
> Both debug and release builds use this value. Don't commit the change if you plan to send a pull request.

### Security rules

The rules are not in the repository, so set them in the console. Each user's data lives under `users/<uid>` in both databases. These rules let each signed-in user read and write only their own data:

**Firestore** (Firestore Database → Rules):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

**Realtime Database** (Realtime Database → Rules):

```json
{
  "rules": {
    "users": {
      "$uid": {
        ".read": "auth != null && auth.uid === $uid",
        ".write": "auth != null && auth.uid === $uid"
      }
    }
  }
}
```

Cloud Functions use the Admin SDK, which bypasses these rules.

## 5. Install the Firebase CLI and select your project

You need [Node.js 20](https://nodejs.org/) for the backend.

```bash
npm install -g firebase-tools
firebase login
```

The repository's `.firebaserc` points at the maintainer's project. From the repository root, point the CLI at yours:

```bash
firebase use --add      # choose <project-id>, alias: default
```

This edits `.firebaserc`. Keep that change out of your commits.

---

Next: [2. Local configuration](Setup-2-Local-Configuration)
