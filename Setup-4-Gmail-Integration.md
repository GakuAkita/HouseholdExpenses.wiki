# 4. Gmail integration (optional)

This part lets the backend read purchase emails from your Gmail on a schedule and save them as expenses. You need the **Blaze plan** (see [Firebase project setup](Setup-1-Firebase-Project#pricing-plan)).

How it works:

1. In the app, you open **Settings → Mailbox Connection** and tap **Connect**. The app opens Google's consent page for the Gmail read-only scope.
2. Google redirects to `REDIRECT_URI` (`https://<project-id>.web.app/callback`). Firebase Hosting forwards that request to the `handleOAuthCallback` function.
3. The function swaps the code for a refresh token, checks that the Gmail address matches your sign-in address, encrypts the token and saves it in the Realtime Database.
4. Scheduled functions read new emails with that token and add expenses.

The OAuth client secret and the encryption key are kept in **Secret Manager**, never in the repository.

Your Firebase project is also a Google Cloud project with the same Project ID. Do the steps below in the [Google Cloud console](https://console.cloud.google.com/) with that project selected.

## 1. Enable the APIs

**APIs & Services → Library**, and enable:

- **Gmail API**
- **Secret Manager API**

## 2. Configure the OAuth consent screen

**APIs & Services → OAuth consent screen** (shown as **Google Auth Platform** in newer consoles):

1. User type: **External**.
2. Fill in the app name and the support and developer emails.
3. **Data access / Scopes**: add `.../auth/userinfo.email` and `https://www.googleapis.com/auth/gmail.readonly`.
4. **Audience / Test users**: add every Gmail address that will connect.

Leave the app in **Testing** status. `gmail.readonly` is a restricted scope, so publishing the app requires Google's verification.

> [!WARNING]
> In Testing status, Google expires refresh tokens after **7 days**. When the scheduled jobs stop finding mail, reconnect from **Settings → Mailbox Connection → Reconnect**.

## 3. Set up the OAuth client

**APIs & Services → Credentials**. Open the **Web client (auto created by Google Service)**. Its client ID is the `WEB_CLIENT_ID` you already put in `local.properties`.

1. Under **Authorized redirect URIs**, add:
   ```
   https://<project-id>.web.app/callback
   ```
2. Copy the **Client secret**.

Use exactly the same redirect URI in three places: here, `REDIRECT_URI` in `local.properties`, and `redirectUri` in the secret below.

## 4. Store the secrets in Secret Manager

Generate a 32-byte encryption key, which is used to encrypt refresh tokens:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

Create a secret named **`GOOGLE_OAUTH2`** (**Security → Secret Manager → Create secret**). The value is this JSON:

```json
{
  "clientId": "<web client ID>",
  "clientSecret": "<web client secret>",
  "redirectUri": "https://<project-id>.web.app/callback",
  "encryptionKey": "<the base64 key you generated>"
}
```

Or with the gcloud CLI:

```bash
gcloud secrets create GOOGLE_OAUTH2 --project=<project-id> --data-file=google_oauth2.json
```

Keep the encryption key safe. If you change it, saved tokens can no longer be decrypted, and every user has to reconnect Gmail.

### Let the functions read the secret

On the secret's **Permissions** tab, give the role **Secret Manager Secret Accessor** to the service accounts the functions run as:

- `<project-number>-compute@developer.gserviceaccount.com` (scheduled functions)
- `<project-id>@appspot.gserviceaccount.com` (OAuth callback and new-user functions)

Your project number is in Firebase console → Project settings → General.

## 5. Deploy

From the repository root:

```bash
firebase deploy --only functions,hosting
```

The first deploy asks to enable a few APIs (Cloud Functions, Cloud Build, Artifact Registry, Cloud Scheduler). Say yes. This deploys:

| Function | When it runs |
|---|---|
| `onUserCreate` | A user signs up. Writes the default settings |
| `handleOAuthCallback` | Google redirects back after Gmail access is allowed |
| `mailboxExtractionJob_*` | On a schedule (Asia/Tokyo). Reads new mails and adds expenses |
| `monthly_repeatAddJob` | 1st of each month, 01:00 Asia/Tokyo. Adds recurring expenses |

## 6. Connect Gmail in the app

1. Build and install a **release** APK, signed with your own key, and add that key's SHA-1 to your Firebase Android app. Debug builds sign in to the Auth emulator, and the deployed callback function can't verify that sign-in.
2. Sign in with Google using the Gmail address you added as a test user.
3. Open **Settings → Mailbox Connection** and tap **Connect**, then allow access.
4. The page shows "Process finished" when the token is saved. Close it and go back to the app.

To try the Gmail jobs from your PC instead, copy the encrypted token into `.env.local` (see [Local configuration](Setup-2-Local-Configuration#envlocal-repository-root)) and run:

```bash
cd functions
npm run gmail:dryrun -- list          # the available jobs
npm run gmail:dryrun -- all --days 30 # what every job would pick up, nothing is saved
```

---

Back to [Home](Home) · [Troubleshooting](Troubleshooting)
