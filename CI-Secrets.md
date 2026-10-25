# CI secrets

Both GitHub Actions workflows are started by hand (**Actions → Run workflow**). To run them in your fork, add these under **Settings → Secrets and variables → Actions**.

| Secret | Used by | Value |
|---|---|---|
| `GOOGLE_SERVICES_JSON` | Build apk, Deploy functions | `app/google-services.json`, base64-encoded |
| `FIREBASE_JSON` | Build apk, Deploy functions | `firebase.json`, base64-encoded |
| `WEB_CLIENT_ID` | Build apk | Same as in `local.properties` |
| `REDIRECT_URI` | Build apk | Same as in `local.properties` |
| `SIGNING_KEY` | Build apk | Your release keystore (`.jks`), base64-encoded |
| `KEY_ALIAS` | Build apk | Key alias in the keystore |
| `KEYSTORE_PASSWORD` | Build apk | Keystore password |
| `KEY_PASSWORD` | Build apk | Key password (optional: the keystore password is used if it's empty) |
| `FIREBASE_TOKEN` | Deploy functions | A Firebase CLI token (`firebase login:ci`) |

To base64-encode a file:

```bash
base64 -w 0 app/google-services.json          # Linux / Git Bash
base64 -i app/google-services.json            # macOS
[Convert]::ToBase64String([IO.File]::ReadAllBytes("app\google-services.json"))   # PowerShell
```

The Deploy functions workflow deploys to the `default` project in `.firebaserc`. In your fork, change it to your Project ID.

To create a release keystore:

```bash
keytool -genkeypair -v -keystore release.jks -alias release -keyalg RSA -keysize 2048 -validity 10000
```

Add its SHA-1 (`keytool -list -v -keystore release.jks -alias release`) to your Firebase Android app so Google sign-in works in release builds. `*.jks` files are ignored by git.
