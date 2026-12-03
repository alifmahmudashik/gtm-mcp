# gtm-mcp-server

Google Tag Manager MCP server for Claude's custom-connector flow. It runs on Vercel, stores sessions in Supabase, and signs users in with Google OAuth. Access is limited by `ALLOWED_EMAILS` (a comma-separated list, or `*` for any Google account).

## Tools (21)
One tool per GTM API v2 resource with an `action` argument (list/get/create/update/delete/revert + resource-specific verbs):
`gtm_account, gtm_container, gtm_workspace, gtm_tag, gtm_trigger, gtm_variable, gtm_built_in_variable, gtm_folder, gtm_template, gtm_client, gtm_transformation, gtm_zone, gtm_gtag_config, gtm_environment, gtm_version, gtm_version_header, gtm_destination, gtm_user_permission`
plus `gtm_publish_workspace` (preview -> create version -> publish), `gtm_api_request` (raw v2 passthrough) and `gtm_auth_status`.
Web and server-side (sGTM) containers are both covered (clients, transformations, zones).

## How it fits together

```
Claude  --(OAuth 2.1 + PKCE)-->  this server (Vercel)  --(Google OAuth)-->  Google / Tag Manager API
                                        |
                                        +--> Supabase (clients, users, encrypted Google tokens)
```

Claude registers itself with this server, the user signs in with Google, and the server keeps the Google tokens. Claude only ever receives this server's own tokens.

---

## Setup guide (from zero to a working connector)

You need: a Google account with access to the GTM containers you want to manage, a GitHub account, and free accounts on [Supabase](https://supabase.com) and [Vercel](https://vercel.com). A custom domain is optional; the default `*.vercel.app` URL works too.

Throughout this guide, `https://YOUR-DOMAIN` means the public URL of your deployment, for example `https://gtm-mcp.alifmahmud.com` or `https://gtm-mcp-xyz.vercel.app`.

### Step 1: Create a Google Cloud project

1. Go to <https://console.cloud.google.com> and sign in with your Google account. Accept the terms of service if this is your first time.
2. In the project picker at the top, click **New Project**.
3. Give it a name (for example `gtm-mcp`), pick an organization if you have one, and click **Create**.
4. Make sure the new project is selected in the project picker before you continue.

No billing account is needed; the Tag Manager API is free.

### Step 2: Enable the Tag Manager API

1. Open **APIs & Services > Library** (or go to <https://console.cloud.google.com/apis/library>).
2. Search for **Tag Manager API**.
3. Open it and click **Enable**.

### Step 3: Configure the OAuth consent screen (branding)

Google now groups this under **Google Auth Platform** (left menu: **APIs & Services > OAuth consent screen**).

1. Click **Get started** if the project has no consent screen yet.
2. **App information**: enter an app name (for example `GTM MCP`) and choose your email as the user support email.
3. **Audience**: choose **External** (pick **Internal** only if you are on Google Workspace and only users in your organization will sign in).
4. **Contact information**: enter your email address.
5. Agree to the user data policy and click **Create**.
6. Open **Branding** and fill in:
   - **Application home page**: `https://YOUR-DOMAIN`
   - **Authorized domains**: your root domain (for example `alifmahmud.com`, or `vercel.app` if you use the default Vercel URL)
   - Optionally a privacy policy link and a logo. Uploading a logo triggers Google's brand review, so skip it unless you need it.
7. Click **Save**.

If you do not know your final URL yet, you can come back to the Branding page after Step 6.

### Step 4: Add the Tag Manager scopes (data access)

1. Open **Data Access** and click **Add or remove scopes**.
2. Add these scopes. You can paste them into the **Manually add scopes** box, one per line:

   ```
   openid
   https://www.googleapis.com/auth/userinfo.email
   https://www.googleapis.com/auth/tagmanager.readonly
   https://www.googleapis.com/auth/tagmanager.edit.containers
   https://www.googleapis.com/auth/tagmanager.edit.containerversions
   https://www.googleapis.com/auth/tagmanager.delete.containers
   https://www.googleapis.com/auth/tagmanager.publish
   https://www.googleapis.com/auth/tagmanager.manage.accounts
   https://www.googleapis.com/auth/tagmanager.manage.users
   ```

3. Click **Update**, then **Save**.

The Tag Manager scopes are marked as sensitive. That is fine for your own use; see Step 9 for what it means when you publish.

### Step 5: Create the OAuth client (you will finish it in Step 8)

1. Open **Clients** and click **Create client**.
2. **Application type**: **Web application**. Name it, for example `gtm-mcp-web`.
3. Leave the redirect URIs empty for now if you don't know your Vercel URL yet. If you already know it, add it now (see Step 8).
4. Click **Create** and copy the **Client ID** and **Client secret**. Keep them somewhere safe; you will paste them into Vercel.

### Step 6: Create the Supabase database

1. Go to <https://supabase.com/dashboard> and sign in (GitHub sign-in works).
2. Click **New project**, pick an organization, enter a name (for example `gtm-mcp`), set a database password, choose a region close to your Vercel region, and click **Create new project**. Wait a minute or two for it to start.
3. Open **SQL Editor > New query**, paste the full contents of [supabase/schema.sql](supabase/schema.sql), and click **Run**. It should finish with "Success. No rows returned".
4. Check **Table Editor**: you should see `mcp_clients`, `oauth_pending`, `users`, `auth_codes` and `tokens`.
5. Open **Project Settings > Data API** (or **API**) and copy the **Project URL**. This is `SUPABASE_URL`.
6. Open **Project Settings > API Keys** and copy the **service_role** secret key (on newer projects, a **Secret key** `sb_secret_...`). This is `SUPABASE_SERVICE_ROLE_KEY`. Never put it in client-side code or commit it.

### Step 7: Deploy to Vercel

1. Fork or push this repository to your GitHub account.
2. Go to <https://vercel.com/new>, sign in with GitHub, and **Import** the repository.
3. In the import screen:
   - **Framework Preset**: **Other**
   - **Root Directory**: leave as `./`
   - **Build and Output Settings**: leave the defaults. There is no build script on purpose; Vercel deploys [api/index.ts](api/index.ts) as a serverless function (Node 22).
4. Open **Environment Variables** and add these (see [.env.example](.env.example)):

   | Name | Value |
   |---|---|
   | `BASE_URL` | `https://YOUR-DOMAIN` (no trailing slash) |
   | `GOOGLE_CLIENT_ID` | Client ID from Step 5 |
   | `GOOGLE_CLIENT_SECRET` | Client secret from Step 5 |
   | `ALLOWED_EMAILS` | Your email, a comma-separated list, or `*` for anyone |
   | `SUPABASE_URL` | Project URL from Step 6 |
   | `SUPABASE_SERVICE_ROLE_KEY` | service_role / secret key from Step 6 |
   | `TOKEN_ENC_KEY` | 32 random bytes, base64. Generate with `openssl rand -base64 32` |

   On Windows without OpenSSL, you can generate `TOKEN_ENC_KEY` with:
   `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"`

5. Click **Deploy**.
6. **Custom domain (optional)**: open **Settings > Domains**, add your domain (for example `gtm-mcp.alifmahmud.com`), and create the DNS record Vercel shows you (usually a `CNAME` to `cname.vercel-dns.com`) at your DNS provider.
7. If you didn't know the URL in step 4, set `BASE_URL` now under **Settings > Environment Variables**, then **Deployments > ... > Redeploy** so the new value takes effect.
8. Check it: opening `https://YOUR-DOMAIN/` should show `gtm-mcp-server: connect via /mcp`, and `https://YOUR-DOMAIN/.well-known/oauth-authorization-server` should return JSON.

Keep `TOKEN_ENC_KEY` the same once users have signed in. If you change it, the stored Google tokens can't be decrypted and everyone has to reconnect.

### Step 8: Allow your server in the Google Cloud Console

Now that you know your URL, give Google the redirect URI.

1. Back in the Google Cloud Console, open **Google Auth Platform > Clients** and click the web client from Step 5.
2. Under **Authorized redirect URIs**, click **Add URI** and enter exactly:

   ```
   https://YOUR-DOMAIN/api/oauth/google/callback
   ```

3. Optionally, under **Authorized JavaScript origins**, add `https://YOUR-DOMAIN`.
4. Click **Save**. Changes can take a few minutes to apply.
5. Open **Branding** and make sure the home page and authorized domain match your final domain (Step 3).

The redirect URI must match `BASE_URL` exactly (same scheme, host, no trailing slash). A mismatch gives Google's `redirect_uri_mismatch` error.

### Step 9: Publish the app (move it out of Testing)

New apps start in **Testing** status. In Testing, only listed test users can sign in, and Google refresh tokens expire after 7 days, so the connector would stop working every week.

1. Open **Google Auth Platform > Audience**.
2. Under **Publishing status**, click **Publish app**, then **Confirm**. The status changes to **In production**.
3. You do not need to submit for verification for your own use. Because the Tag Manager scopes are sensitive, users will see a **"Google hasn't verified this app"** screen on sign-in. Click **Advanced > Go to (app name) (unsafe)** to continue. An unverified app is capped at 100 users.
4. If you want to stay in Testing instead, add each Google account under **Audience > Test users**, and expect to reconnect every 7 days.

To remove the warning screen and the 100-user cap, submit the app for verification from **Verification Center**. That needs a privacy policy, a verified domain, and a demo video of the scope usage.

### Step 10: Connect it to Claude

1. In Claude (claude.ai or the desktop app), open **Settings > Connectors**.
2. Click **Add custom connector**.
3. Enter a name (for example `Tag Manager`) and the URL:

   ```
   https://YOUR-DOMAIN/mcp
   ```

4. Click **Add**, then **Connect**.
5. A Google sign-in window opens. Choose the account that has access to your GTM containers, continue past the unverified-app screen if shown, and approve all the Tag Manager permissions.
6. You're sent back to Claude and the connector shows as connected.
7. Test it by asking Claude: *"Use gtm_auth_status to check the connection, then list my GTM accounts."*

### Connecting more than one Google account

Each connector in Claude signs in with one Google account. To use another one at the same time, add the server again with an `account` label in the URL (Claude won't accept the same URL twice):

```
https://YOUR-DOMAIN/mcp              -> e.g. "GTM - Main"
https://YOUR-DOMAIN/mcp?account=2    -> e.g. "GTM - Client X"
https://YOUR-DOMAIN/mcp?account=3    -> ...
```

The label can be any short value made of letters, digits, `-` or `_` (for example `?account=clientx`). Click **Connect** on the new connector and pick the other Google account in Google's account chooser. Each connector keeps its own sign-in, so you can switch accounts by choosing which connector to use instead of disconnecting. Every Google email still has to pass `ALLOWED_EMAILS`. If two connectors are on at once, tell Claude which one to use (for example "use GTM - Client X").

Before linking another account, check whether that GTM account can simply add your main Google email under **Admin > User Management**. Then a single connector reaches both.

On Team and Enterprise plans, an owner may need to add the connector under **Organization settings > Connectors** first; each member then clicks **Connect** to sign in with their own Google account.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `redirect_uri_mismatch` from Google | The URI in Step 8 must be exactly `BASE_URL` + `/api/oauth/google/callback`. Check for `http` vs `https`, `www`, or a trailing slash. |
| `Access blocked: app has not completed verification` / `access_denied` | The app is still in Testing and the account isn't a test user. Publish it (Step 9) or add the account under **Test users**. |
| "This Google account is not allowed to use this server." | Add that email to `ALLOWED_EMAILS` in Vercel (or use `*`) and redeploy. |
| Works for a week, then fails | The app is in Testing, so Google refresh tokens expire after 7 days. Publish it (Step 9) and reconnect. |
| `permission denied for table ...` (42501) | Re-run [supabase/schema.sql](supabase/schema.sql). The `grant` lines at the end give `service_role` access to the tables. |
| `Missing environment variable X` / `FUNCTION_INVOCATION_FAILED` | An env var is missing in Vercel. Add it and redeploy; env changes only apply to new deployments. |
| `TOKEN_ENC_KEY must be 32 bytes` | Generate a new key with `openssl rand -base64 32`. |
| `403` from the Tag Manager API | The Tag Manager API isn't enabled (Step 2), or the Google account has no access to that GTM account/container. |
| `409` on an update | Someone else changed the entity. Get it again for the new `fingerprint` and retry. |
| "Sign-in session expired" | Start the connection again from Claude's Connectors page. |

## Local development
1. `npm install`
2. Copy `.env.example` to `.env` and fill it in. Set `BASE_URL=http://localhost:3000` and add `http://localhost:3000/api/oauth/google/callback` as an extra redirect URI on the Google OAuth client.
3. `npx tsx --env-file=.env src/dev.ts` serves on :3000 with the `.env` loaded (`npm run dev` alone does not read `.env`; it expects the variables to already be in your shell).

Other scripts: `npm run typecheck` type-checks; `npm run smoke` runs an in-process test with the GTM API and Supabase stubbed.

## Notes
- With `ALLOWED_EMAILS=*`, each person signs in with their own Google account and only reaches their own GTM accounts; their tokens are stored per user.
- Google refresh/access tokens are AES-256-GCM encrypted at rest; Claude only ever holds this server's own tokens (1h access, 30d rotating refresh).
- Updates need the entity's current `fingerprint` (pass as `query.fingerprint`); a 409 means re-get and retry.
- Expired rows in `tokens`/`auth_codes`/`oauth_pending` are harmless; cleanup SQL is at the bottom of the schema.
