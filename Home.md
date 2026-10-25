# Household Expenses wiki

Household Expenses is an Android expense tracker. A Firebase backend reads purchase and billing emails from Gmail and turns them into expense entries. See the [README](https://github.com/GakuAkita/HouseholdExpenses#readme) for the feature list and architecture.

This wiki shows you how to build and run the project from your own clone. Settings that belong to a particular Firebase project are not committed, so you need **your own Firebase project** and a few local config files.

## Setup guide

Do the pages in this order:

1. [Firebase project setup](Setup-1-Firebase-Project): create the Firebase project the app talks to
2. [Local configuration](Setup-2-Local-Configuration): the config files you create (`google-services.json`, `firebase.json`, `local.properties`, `.env.local`)
3. [Build and run](Setup-3-Build-and-Run): build the app, start the local emulators, run the tests
4. [Gmail integration](Setup-4-Gmail-Integration) *(optional)*: Google OAuth, Secret Manager and deploying the backend, so expenses are read from your Gmail

How far you need to go:

| Goal | Pages |
|---|---|
| Compile the Android app | 1 (Android app only), 2 |
| Run the app against local emulators | 1, 2, 3 |
| Run the backend unit and integration tests | 3 (Node.js and the Firebase CLI only) |
| Read expenses from your real Gmail | 1 to 4 |

## Other pages

- [Troubleshooting](Troubleshooting)
- [CI secrets](CI-Secrets): the GitHub Actions secrets the build and deploy workflows need
- [Test command](Test-command): check the monthly recurring expense job on the emulator
