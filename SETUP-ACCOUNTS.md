# Turning on Rewire accounts (Supabase)

Accounts are built into Rewire 9 but stay switched off until the app knows where its database is.
This takes about 10 minutes and is free. You only do it once.

## 1. Create the database

1. Go to **supabase.com** and sign up (signing in with GitHub is easiest).
2. Click **New project**.
   - **Name:** `rewire`
   - **Database password:** click *Generate a password* and save it in your password manager. (Rewire never uses it, but you'd need it to manage the database later.)
   - **Region:** the one closest to most players, e.g. *East US*.
   - Plan: **Free**.
3. Wait a minute or two while the project starts.

## 2. Add Rewire's tables and rules

1. In the left sidebar, open **SQL Editor** and click **New query**.
2. Open `supabase/schema.sql` from the Rewire files, copy **all** of it, and paste it into the editor.
3. Click **Run**. You should see "Success. No rows returned."
   - Running it again later is safe; it keeps existing accounts.

## 3. Copy two values into Rewire

1. In the left sidebar, open **Project Settings**, then **Data API** (or **API**).
   - Copy the **Project URL**. It looks like `https://abcdefghijk.supabase.co`.
2. Open **API Keys** on the same settings menu.
   - Copy the **publishable** key (starts with `sb_publishable_`). If you only see older keys, copy the one labeled **anon / public**.
   - **Never** copy the *secret* or *service_role* key into the app. That one is a master key.
3. In `source/rewire.html`, find these two lines (search for `SUPABASE_URL`):

   ```js
   const SUPABASE_URL = '';
   const SUPABASE_ANON_KEY = '';
   ```

   and paste the values between the quotes:

   ```js
   const SUPABASE_URL = 'https://abcdefghijk.supabase.co';
   const SUPABASE_ANON_KEY = 'sb_publishable_...';
   ```

   The publishable/anon key is designed to be public. The database only lets it call Rewire's five account functions, and every one of them needs a player's own code.

4. Rebuild the site (`node source/build-site.js`) and upload the changed files to GitHub as usual (`index.html`, `sw.js`, `privacy.html`).

Or just send me the two values and I'll put them in for you.

## 4. Check it works

1. Open the GitHub site and go to **Settings → Account → Create account**.
2. Answer the five questions and create the account. Save the code it shows you.
3. In Supabase, open **Table Editor → rewire_accounts**. You should see one row with a long scrambled `key_hash`, your answers in `profile`, and no code, name or email anywhere.
4. Open the site on your phone, choose **I have a code**, and type the code. Your progress should appear.
5. Delete that test account from Settings when you're done.

Accounts work on the GitHub site and in the future iPhone app. The Claude preview link can't reach outside services, so there it says accounts aren't available. That's expected.

## Good to know

- **Free plan pauses after a week of no activity.** If nobody uses Rewire for 7 days, Supabase pauses the project and accounts stop syncing (progress is still saved on each device). Click *Restore project* in the dashboard to wake it. Once real players are using it daily this won't happen; before the App Store launch we can decide whether the $25/month plan is worth it.
- **Looking at the data:** Table Editor shows every account. Each row is anonymous: a hash, the five answers, progress, and two timestamps.
- **Answer codes used in the database** (so you can read `profile`):
  - `age`: 13-17, 18-24, 25-34, 35-44, 45-54, 55-64, 65+
  - `role`: hs, college, grad, health, educator, professional, retired, other, na (prefer not to say)
  - `path`: premed, medstudent, physician, none, na
  - `goals` (one or two): mcat, coursework, vocab, boards, shifts, clinicalneuro *(medical path)*; sharp, focus, memory, brain, school, fun *(everyone else)*
  - `heard`: appstore, friend, school, social, healthpro, event, other, na
- **Research:** these answers are not research data. Using them in a study needs IRB approval and separate in-app consent first (this is promised in the Privacy Policy).
