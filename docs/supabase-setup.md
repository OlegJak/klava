# Setting up Supabase for Klava

This is needed once, so the site can keep your modules, progress and images in the cloud and show them on both a phone and a computer.
Everything is done in the browser and takes about 20 minutes. Button locations in the Supabase and Google dashboards change over time:
if something has a different name, look for the closest match.

What you get at the end: the **project URL** (`https://xxxx.supabase.co`) and the **public key** (anon / publishable key).
These are safe to share: they end up in the site's code anyway, and protection comes from the access rules in `supabase/schema.sql`.
**Never share** the database password or the Google secret (Client secret).

## 1. Supabase project

1. Go to https://supabase.com and sign in (signing in with GitHub is convenient).
2. **New project**:
   - Name: `klava`
   - Database password: create one and save it in a password manager (the site does not need it)
   - Region: the closest to you, for example *Central EU (Frankfurt)*
   - Free plan
3. Wait until the project starts (1–2 minutes).

## 2. Table and access rules

1. In the project, on the left: **SQL Editor** → **New query**.
2. Open [`supabase/schema.sql`](../supabase/schema.sql) from the repository, copy all of it, paste it and click **Run**.
3. You should see *Success. No rows returned*. To check: **Table Editor** → the `kv` table with a lock icon (RLS is on);
   **Storage** → the `images` bucket marked *Private*.

## 3. Sign in with Google

### 3.1. Address for Google

In Supabase: **Authentication** → **Sign In / Providers** (or **Providers**) → **Google**.
Copy the **Callback URL** from there, it looks like `https://xxxx.supabase.co/auth/v1/callback`. Keep the tab open.

### 3.2. App in Google Cloud

1. Open https://console.cloud.google.com and create a project `Klava` (project picker at the top → **New project**).
2. **APIs & Services** → **OAuth consent screen** (in the new dashboard, **Google Auth Platform**):
   - App name: `Klava`, support email: yours;
   - Audience / User type: **External**;
   - leave the publishing status as **Testing** and add your Gmail under **Test users**.
     This way only you can sign in with Google, which is exactly what we need.
3. **Credentials** (or **Clients**) → **Create credentials** → **OAuth client ID**:
   - Application type: **Web application**, name: `Klava`;
   - **Authorized JavaScript origins**: `https://olegjak.github.io` and `http://localhost:8765`;
   - **Authorized redirect URIs**: the Callback URL from step 3.1.
4. Click **Create**: the **Client ID** and **Client secret** appear.

### 3.3. Enable Google in Supabase

Go back to the tab from step 3.1: turn on **Enable Sign in with Google**, paste the Client ID and Client secret, then **Save**.

### 3.4. Where to return after sign-in

**Authentication** → **URL Configuration**:

- **Site URL**: `https://olegjak.github.io/klava/`
- **Redirect URLs** → add two addresses:
  - `https://olegjak.github.io/klava/**`
  - `http://localhost:8765/**` (for checking on your computer before publishing)

## 4. URL and key for the site

**Project Settings** (gear icon) → **API** (or **Data API** / **API Keys**):

- **Project URL**: `https://xxxx.supabase.co`;
- **anon public** key (in new projects, **Publishable key**, starting with `sb_publishable_`).

Send both values to the chat with the coding agent, so they can be added to the site.

## 5. Close sign-ups after the first sign-in

Right now only your Gmail can sign in (the Google app is in Testing mode). To make sure nobody can create an account
another way, sign-ups for new users are turned off, but **only after you have signed in once**
on the site (that is task #13), otherwise you will not be able to create your own account:

**Authentication** → **Sign In / Providers** → turn off **Allow new users to sign up** → **Save**.

## If the project "fell asleep"

A free Supabase project is paused after 7 days without activity. The site then shows that the server is unavailable.
Go to https://supabase.com/dashboard, open the project and click **Restore** / **Resume**: everything works again in a couple of minutes.
