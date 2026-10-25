# 2. Local configuration

These files hold settings for your own Firebase project and your credentials. They are in `.gitignore`, so you create them yourself after cloning. **Never commit them.**

| File | Needed for | Required? |
|---|---|---|
| [`app/google-services.json`](#appgoogle-servicesjson) | Building the Android app | Yes |
| [`local.properties`](#localproperties) | Google sign-in and Gmail connection in the app | Yes (Android Studio creates the file; you add the keys) |
| [`firebase.json`](#firebasejson) | Firebase CLI: emulators, Functions deploy, Hosting | Yes, for emulators and deploy |
| [`.env.local`](#envlocal-repository-root) (repository root) | Live Gmail tests and the Gmail dry-run script | Optional |
| [`functions/.env.local`](#functionsenvlocal) | Running the Gmail jobs on the Functions emulator | Optional |
| [`emulator_host.txt`](#emulator_hosttxt) | Running the debug app on a real phone against the emulators | Optional |

## `app/google-services.json`

Download it from **Firebase console → Project settings → General → Your apps → (your Android app) → google-services.json** and save it as `app/google-services.json`.

The Gradle build fails without it, even if you only want the offline "Fake" mode.

## `local.properties`

Android Studio creates this file in the repository root and writes `sdk.dir` into it. Add these keys below it:

```properties
sdk.dir=<written by Android Studio>

# Web client ID (Firebase console → Authentication → Sign-in method → Google → Web SDK configuration)
WEB_CLIENT_ID=123456789012-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com

# Where Google sends the user back after they allow Gmail access (see Gmail integration)
REDIRECT_URI=https://<project-id>.web.app/callback
```

| Key | What it is | Used for |
|---|---|---|
| `WEB_CLIENT_ID` | The OAuth **Web** client ID (not the Android one) | Google sign-in, and the Gmail connection screen |
| `REDIRECT_URI` | The Gmail OAuth callback URL on your Firebase Hosting site | Gmail connection screen only |
| `USE_FIREBASE_EMULATOR` | Not read by the app yet. Debug builds always use the emulators (or Fake mode); release builds always use your real Firebase project | Nothing for now |

The values go into `BuildConfig` at build time. If they are missing, the app still compiles, but Google sign-in and Gmail connection won't work. `REDIRECT_URI` only matters once you set up [Gmail integration](Setup-4-Gmail-Integration). Until then you can leave the placeholder.

## `firebase.json`

The Firebase CLI config. Create it in the repository root with this content, replacing `<project-id>` with your Hosting site name (usually your Project ID):

```json
{
  "functions": [
    {
      "source": "functions",
      "codebase": "default",
      "ignore": [
        "node_modules",
        ".git",
        "firebase-debug.log",
        "firebase-debug.*.log",
        "*.local"
      ],
      "predeploy": [
        "npm --prefix \"$RESOURCE_DIR\" run build"
      ]
    }
  ],
  "emulators": {
    "functions": { "port": 5001 },
    "ui": { "enabled": true, "port": 5001 },
    "singleProjectMode": true,
    "firestore": { "port": 5002 },
    "auth": { "port": 9099 },
    "hosting": { "port": 5003 },
    "database": { "port": 9000 }
  },
  "hosting": {
    "public": "public",
    "site": "<project-id>",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "rewrites": [
      { "source": "/callback", "function": "handleOAuthCallback" },
      { "source": "**", "destination": "/index.html" }
    ]
  }
}
```

Keep these emulator ports. The app connects to Auth on `9099`, Firestore on `5002` and the Realtime Database on `9000`, and the integration tests expect the same ports.

The `/callback` rewrite sends Google's OAuth redirect to the `handleOAuthCallback` function. That's why `REDIRECT_URI` points at your Hosting site.

## `.env.local` (repository root)

Credentials for tools that call the **real** Gmail API from your machine:

- `npm run test:live`: live Gmail tests (read-only)
- `npm run gmail:dryrun`: see what each mail job would pick up from your Gmail, without saving anything

Neither is needed to build the app or run the unit and integration tests. Live tests are skipped when these values are missing.

```dotenv
# The same JSON you store in Secret Manager as GOOGLE_OAUTH2, on one line
GOOGLE_OAUTH_SECRETS={"clientId":"...apps.googleusercontent.com","clientSecret":"...","redirectUri":"https://<project-id>.web.app/callback","encryptionKey":"<base64 32-byte key>"}

# Your Gmail refresh token, encrypted with encryptionKey
ENCRYPTED_REFRESH_TOKEN=<iv-hex>:<ciphertext-hex>
```

| Key | Where to get it |
|---|---|
| `GOOGLE_OAUTH_SECRETS` | The secret JSON you create in [Gmail integration → Store the secrets](Setup-4-Gmail-Integration#4-store-the-secrets-in-secret-manager) |
| `ENCRYPTED_REFRESH_TOKEN` | After you connect Gmail in the app against your real project, copy it from the Realtime Database: `users/<uid>/mailbox_extraction/gmail_tokens/<your-email>/refreshToken` |

## `functions/.env.local`

Only needed if you want the Gmail jobs to run **on the Functions emulator** (for example after a scheduled job is triggered from the Emulator UI). The Functions emulator reads `.env.local` from the `functions/` folder, not from the repository root. `functions/.gitignore` already ignores `*.local`.

```dotenv
# The Gmail address whose token the emulator uses
MY_GMAIL=you@gmail.com

# Same value as GOOGLE_OAUTH_SECRETS in the root .env.local
GOOGLE_OAUTH_SECRETS={"clientId":"...","clientSecret":"...","redirectUri":"...","encryptionKey":"..."}
```

On the emulator, these environment variables replace Secret Manager. `FUNCTIONS_EMULATOR` is set by the emulator itself, so you don't add it.

## `emulator_host.txt`

The address the **debug** app uses to reach the emulators on your PC. Without the file the app uses `10.0.2.2`, which is how the Android emulator reaches your PC.

To use a real phone on the same Wi-Fi network, create `emulator_host.txt` in the repository root containing only your PC's IP address:

```
192.168.1.23
```

The emulators listen only on `127.0.0.1` by default. To reach them from a phone, add `"host": "0.0.0.0"` to the `auth`, `firestore` and `database` entries in `firebase.json`.

## Tip: keeping the files across worktrees

Ignored files stay where they are when you switch branches. They don't exist in a new `git worktree`, though. If you use worktrees, keep a master copy outside the repository and copy it in with a `post-checkout` hook. For example, `.git/hooks/post-checkout`:

```sh
#!/bin/sh
SRC="$HOME/household-expenses-config"
[ -f app/google-services.json ] || cp "$SRC/google-services.json" app/ 2>/dev/null
[ -f firebase.json ]            || cp "$SRC/firebase.json" .          2>/dev/null
exit 0
```

---

Next: [3. Build and run](Setup-3-Build-and-Run)
