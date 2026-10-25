# Troubleshooting

### `File google-services.json is missing`
Download it from your Firebase project and put it in `app/`. See [Local configuration](Setup-2-Local-Configuration#appgoogle-servicesjson).

### `No matching client found for package name 'gaku.original.myapplication'`
The Android app in your Firebase project was registered with a different package name. Register it as `gaku.original.myapplication`, or change `applicationId` in `app/build.gradle.kts` to match. Then download `google-services.json` again.

### Google sign-in fails or the account picker closes straight away
- `WEB_CLIENT_ID` in `local.properties` must be the **Web** client ID, not the Android one.
- Add your debug (and release) SHA-1 to the Android app in Firebase, then download `google-services.json` again.
- Rebuild after changing `local.properties`. The value is baked in at build time.

### The app can't reach the Realtime Database, or data shows up in the wrong place
`REALTIME_DATABASE_URL` in `FirebaseEmulatorAppContainer.kt` still has the maintainer's URL. Replace it with yours. See [Firebase project setup](Setup-1-Firebase-Project#realtime-database).

### The debug app can't connect to the emulators
- Check that the emulators are running (`firebase emulators:start`).
- On a real phone, put your PC's IP address in `emulator_host.txt`, set `"host": "0.0.0.0"` for the emulators in `firebase.json`, and allow the ports through your firewall. See [emulator_host.txt](Setup-2-Local-Configuration#emulator_hosttxt).

### `firebase emulators:start` complains about Java
Recent Firebase CLI versions need JDK 21 for the Firestore and Realtime Database emulators. Install it and make sure `java -version` shows it.

### `Could not start ... port taken`
Another process, or an old emulator run, is using the port. Stop it, or change that port in `firebase.json`. Keep 9099 / 5002 / 9000 unless you also change the app and the test config.

### Integration tests can't find any data, or fail on project ID
Set `GCLOUD_PROJECT` to the project ID your emulators run as. See [Build and run](Setup-3-Build-and-Run#backend-tests).

### OAuth: `redirect_uri_mismatch`
The redirect URI must be exactly the same in the OAuth client, in `REDIRECT_URI` in `local.properties` and in `redirectUri` in the `GOOGLE_OAUTH2` secret.

### OAuth: "Access blocked: app has not completed the Google verification process"
Add your Gmail address as a **test user** on the OAuth consent screen.

### Callback page shows "OAuth token exchange failed."
Check the `handleOAuthCallback` logs (`firebase functions:log`). Common causes:
- The functions can't read the `GOOGLE_OAUTH2` secret. Grant **Secret Manager Secret Accessor**, see [Gmail integration](Setup-4-Gmail-Integration#let-the-functions-read-the-secret).
- The secret JSON is missing a field (`Incomplete secret fields.`).
- You allowed access with a different Gmail address than the one you signed in with.

### Mail jobs stopped picking up new emails after about a week
Refresh tokens expire after 7 days while the OAuth app is in Testing status. Reconnect from **Settings → Mailbox Connection → Reconnect**.
