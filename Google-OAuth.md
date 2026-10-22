# Google OAuth Setup

How to configure Google "Sign in with Google" for a project in Cloudflare Auth Service, and exactly what to put in the **Authorized redirect URIs** field in the Google Cloud Console.

---

## The short answer

**Put your *frontend application's* callback URL in `Authorized redirect URIs` — not the auth service URL.**

If your app lives at `https://app.example.com` and reads the OAuth code at `/auth/google/callback`, then:

```
https://app.example.com/auth/google/callback
```

> **Why not the auth service URL?**
> Cloudflare Auth's callback endpoint (`/api/auth/:projectId/oauth/:provider/callback`) returns **JSON**, not a browser redirect. Google sends the browser to the `redirect_uri` you register. If you point it at the auth service, the end user lands on a page of raw JSON and your frontend never receives the authorization code. The auth service URL is only ever an API endpoint your frontend calls *after* it has the code.

---

## How the flow actually works

The `redirect_uri` is supplied by your frontend at request time and is threaded through the auth service to **both** the Google authorization request and the Google token request. It is never hard-coded on the server.

**Step 1 — Your frontend asks the auth service for a Google authorization URL**

```http
GET https://auth.example.com/api/auth/{projectId}/oauth/google?redirect_uri=https://app.example.com/auth/google/callback&state={your_state}
```

The auth service returns a Google URL built with the provider's `client_id` and **your** `redirect_uri`:

```json
{
  "success": true,
  "data": {
    "authUrl": "https://accounts.google.com/o/oauth2/v2/auth?client_id=...&redirect_uri=https%3A%2F%2Fapp.example.com%2Fauth%2Fgoogle%2Fcallback&response_type=code&scope=email+profile+openid&state=...",
    "state": "..."
  }
}
```

**Step 2 — The browser visits Google, the user consents, Google redirects back to your frontend**

```
https://app.example.com/auth/google/callback?code=4/0AbCd...&state={your_state}
```

**Step 3 — Your frontend exchanges the code for tokens, via the auth service**

```http
GET https://auth.example.com/api/auth/{projectId}/oauth/google/callback?code=4/0AbCd...&redirect_uri=https://app.example.com/auth/google/callback
```

The auth service POSTs to `https://oauth2.googleapis.com/token` (using `client_id`, `client_secret` and **the same `redirect_uri`**), then fetches `https://www.googleapis.com/oauth2/v2/userinfo` and returns the user plus a JWT:

```json
{
  "success": true,
  "data": {
    "user": { "id": "...", "email": "user@gmail.com", "displayName": "Jane Doe" },
    "accessToken": "eyJhbGciOi...",
    "refreshToken": "..."
  }
}
```

> ⚠️ **The `redirect_uri` you send in Step 3 must be byte-for-byte identical to the one you sent in Step 1.** The auth service forwards it verbatim to Google's token endpoint, and Google rejects the exchange with `redirect_uri_mismatch` if it differs from the authorization request. This is the single most common cause of "the Google login works until the last step" failures.

---

## Step-by-step: Google Cloud Console

### 1. Create or pick a Google Cloud project

Go to [console.cloud.google.com](https://console.cloud.google.com) → project picker → **New Project**.

### 2. Configure the OAuth consent screen

Go to **Google Auth platform → Branding** (or **APIs & Services → OAuth consent screen**).

- **App name** — the name users see on the consent screen. Pick something your users will recognise.
- **User support email** — required.
- **Audience** — **Internal** if the Google accounts live in the same Workspace domain as your Cloud project; otherwise **External**.
- **Contact information** — required.
- Accept the **Google API Services User Data Policy**.

Then go to **Audience → Test users** and add the Google accounts you need to sign in with while the app is in **Testing** mode.

> **Testing vs. In production.** While the consent screen is in *Testing*, only listed test users can sign in, Google shows an extra "unverified app" warning, and refresh tokens expire after 7 days. Click **Publish app** to move to **In production** once you're ready.
>
> The scopes this service requests — `email`, `profile`, `openid` — are **non-sensitive**, so they do not require Google's verification review. No need to submit for verification.

### 3. Create the OAuth client

Go to **Google Auth platform → Clients** → **Create client**.

| Field | Value |
|---|---|
| **Application type** | **Web application** |
| **Name** | e.g. `My App — Google Sign-In` |
| **Authorized JavaScript origins** | Leave empty unless you use Google Identity Services client-side (see below) |
| **Authorized redirect URIs** | Your frontend callback URL(s) — see next section |

Click **Create**, then copy the **Client ID** and **Client Secret**.

### 4. Add the credentials to the admin panel

In the Cloudflare Auth admin UI: **Project → OAuth tab → Add OAuth Provider**.

| Field | Value |
|---|---|
| **Provider** | `google` |
| **Client ID** | from Google Cloud Console |
| **Client Secret** | from Google Cloud Console |
| **Enabled** | ✅ |

The auth service fills in Google's endpoints and scopes for you:

| Setting | Value |
|---|---|
| Authorization URL | `https://accounts.google.com/o/oauth2/v2/auth` |
| Token URL | `https://oauth2.googleapis.com/token` |
| UserInfo URL | `https://www.googleapis.com/oauth2/v2/userinfo` |
| Scopes | `email`, `profile`, `openid` |

The client secret is encrypted at rest with your `ENCRYPTION_KEY` before it is written to D1.

---

## What goes in `Authorized redirect URIs`

Add **one entry per environment / per frontend origin** that will start a Google login.

```
# Production
https://app.example.com/auth/google/callback

# Staging
https://staging.app.example.com/auth/google/callback

# Local development — HTTP is allowed for localhost
http://localhost:5173/auth/google/callback
```

### The rules that bite

Google enforces these strictly:

- **Exact match only.** No wildcards, no prefix matching. `https://app.example.com/auth/google/callback` does **not** cover `https://app.example.com/auth/google/callback/` (trailing slash), `https://app.example.com/auth/google/Callback` (case), or `https://app.example.com/auth/google/callback?x=1` (query).
- **Scheme, host, port and path must all match.** `http://` ≠ `https://`. `localhost:5173` ≠ `localhost:3000` ≠ `127.0.0.1:5173`.
- **`*` is not allowed.** You cannot register `https://*.example.com/auth/google/callback`.
- **HTTPS required**, except for `localhost` / `127.0.0.1` URIs.
- **Query strings and fragments are not allowed** in a registered URI.
- **One URI per callback endpoint.** Registering `https://app.example.com/auth/google/callback` does not authorise `https://app.example.com/auth/microsoft/callback` — register that one separately if you need it.

> **Migrating between environments?** Register the new URI *before* you deploy, then switch the app over. Google validates the `redirect_uri` against the registered list at the moment of the authorization request, so an unregistered value fails instantly with `redirect_uri_mismatch`.

### About `Authorized JavaScript origins`

You can leave this **empty** for the standard flow. In Cloudflare Auth, your frontend never talks to Google directly — it receives a code and the *backend* exchanges it. Your frontend origin is therefore not a JavaScript API caller.

Only fill this in if you use **Google Identity Services** (the One Tap / FedCM button) directly in the browser, or call Google APIs from client-side JavaScript. In that case add the frontend origin without a path:

```
https://app.example.com
```

---

## Two ways to wire this up

### Option A — one Google OAuth client per project (recommended)

Each of your tenants creates their own OAuth client in their own Google Cloud project and pastes their own Client ID / Secret into the admin panel for their project.

The auth service stores credentials **per project** (`project_oauth_providers` is unique on project + provider), so this works out of the box with no code changes.

**Why this is the better default:**

- The consent screen shows *your tenant's* app name and branding, not the service operator's.
- Tenant onboarding is self-service — they never have to ask you to edit a shared Google client.
- No unbounded list of redirect URIs in one console.
- Revoking one tenant's access doesn't affect the others.

**Trade-off:** each tenant has to create their own Google Cloud project, which is a bit of friction for non-technical tenants.

### Option B — one shared Google OAuth client owned by the service operator

You create a single OAuth client and register every tenant's frontend callback URI in it.

**Trade-offs:**

- Every tenant's redirect URI must be added to your Google client — and Google has no wildcard, so the list grows linearly with tenants.
- The consent screen shows **your** branding to all tenants.
- Removing a tenant means editing the Google client.
- You are now the custodian of every tenant's Google credentials, which is a meaningful responsibility.

> Whichever you choose, remember the rule from the top of this page: **the registered URI is always the frontend's callback URL.** The auth service URL never appears in Google's console.

---

## Frontend integration

```typescript
const AUTH_BASE = 'https://auth.example.com';
const PROJECT_ID = 'my_project';
// Must match a URI registered in Google's Authorized redirect URIs, exactly.
const REDIRECT_URI = 'https://app.example.com/auth/google/callback';

// 1. Generate and keep a CSRF state value.
const state = crypto.randomUUID();
sessionStorage.setItem('oauth_state', state);

// 2. Ask the auth service for the Google authorization URL.
const params = new URLSearchParams({ redirect_uri: REDIRECT_URI, state });
const { data } = await fetch(
  `${AUTH_BASE}/api/auth/${PROJECT_ID}/oauth/google?${params}`
).then((r) => r.json());

// 3. Send the user to Google.
window.location.href = data.authUrl;

// --- Later, on your callback page (/auth/google/callback) ---

// 4. Verify state matches what you stored in step 1.
const code = new URLSearchParams(window.location.search).get('code');
const returnedState = new URLSearchParams(window.location.search).get('state');
if (returnedState !== sessionStorage.getItem('oauth_state')) {
  throw new Error('CSRF check failed');
}

// 5. Exchange the code. Send the SAME redirect_uri you used in step 2.
const callbackParams = new URLSearchParams({ code: code!, redirect_uri: REDIRECT_URI });
const result = await fetch(
  `${AUTH_BASE}/api/auth/${PROJECT_ID}/oauth/google/callback?${callbackParams}`
).then((r) => r.json());

// result.data.accessToken is the JWT to use for authenticated requests.
```

> **Tip:** treat the redirect URI as a **string constant**, never build it at runtime from `window.location.origin`. Runtime construction is the #1 source of trailing-slash and trailing-space mismatches against Google's exact-match rule.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Error 400: redirect_uri_mismatch` on the Google consent screen | The `redirect_uri` you sent isn't in the Authorized redirect URIs list | Register it exactly. Check scheme, host, port, path, trailing slash and case. |
| `Error 400: redirect_uri_mismatch` **after** the consent screen (at the code exchange) | The `redirect_uri` sent to `/callback` differs from the one sent to `/oauth/google` | Send the identical string in both requests. |
| `Error 400: invalid_request` at the token exchange | `redirect_uri` omitted or empty at the callback step | The auth service defaults a missing `redirect_uri` to `""`, which Google rejects. Always send it. |
| Google shows "Access blocked: app not verified" | Consent screen is in *Testing* and the user isn't a test user | Add the Google account under **Audience → Test users**, or publish the consent screen. |
| Google shows "This app isn't verified" warning | Consent screen is in *Testing* / External audience | Expected while unverified. Harmless for the `email`/`profile`/`openid` scopes. Use your own branded consent screen (or a Google-branded one) as per Google's branding rules. |
| Login works, but no user is created / "Email already registered" | The Google account's email already has a password account in that project | Sign in with the password first, then link. See [Known limitations](#known-limitations). |
| Works in production, fails locally | `localhost` URI not registered, or wrong port | Register `http://localhost:5173/auth/google/callback` with the exact port. `localhost` and `127.0.0.1` are different hosts. |
| `redirect_uri_mismatch` right after a deploy | New environment's URI wasn't registered yet | Register first, then deploy. |

---

## Known limitations

These are current behaviours of the OAuth implementation, worth knowing before you rely on it:

- **`state` is not validated server-side.** The auth service generates a random UUID if you don't pass one, but it neither stores nor verifies it. **Your frontend must generate the state, persist it, and verify it on return** — that's the only CSRF protection in this flow.
- **The `redirect_uri` is not validated against an allowlist.** The auth service will build an authorization URL for any `redirect_uri` you ask for. Google's own exact-match check is what actually prevents abuse, but there is no server-side enforcement layer.
- **`refreshToken` is a placeholder.** The OAuth callback returns the literal string `refresh_token_placeholder`, not a usable refresh token. Use the password-login flow for refresh, or treat OAuth sessions as access-token-only.
- **OAuth users can't be linked to existing accounts.** If the Google email already exists as a password user, the callback returns `Email already registered. Please login with password first.` There is no account-linking flow yet.
- **Users created via OAuth have no password.** The `password` column is set to an empty string.

---

## Related pages

- **[API Reference](API)** — full endpoint reference
- **[Admin Panel Guide](Admin-Panel)** — configuring projects and providers
- **[Installation](Installation)** — deploying the service
