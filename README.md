# 25B Study Tool

Study app for Networking Essentials and Network Fundamentals: quizzes, timed exam practice, flashcards, notes with Cisco IOS command lists, stats, sync between devices and class study groups.

Unofficial study aid, not affiliated with or endorsed by Cisco or the U.S. Army.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app (one self-contained page). |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is. |
| `database.rules.json` | Firebase Realtime Database rules for sync and study groups. |
| `manifest.webmanifest`, `sw.js`, `icon-*.png`, `apple-touch-icon.png` | Let people install the site as an app on their phone or computer, and open it with no signal. |

## Put it on GitHub Pages

1. On GitHub, create a new **public** repository (for example `25b-study-tool`).
2. Upload every file in this zip to the top level of the repository (**Add file > Upload files**, then **Commit changes**).
3. Go to **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/(root)**, then **Save**.
4. Wait a minute or two. The site appears at `https://YOUR-USERNAME.github.io/25b-study-tool/`.

To update the app later, upload the new `index.html` over the old one. Installed copies pick up the update the next time they open with a connection. Pages republishes on its own within a few minutes.

## Firebase (sync and study groups)

The app already points at your database (`b-database-75274`), so there is nothing to change in the code. In the Firebase console, check:

1. **Realtime Database > Rules**: paste in the contents of `database.rules.json` and **Publish**.
2. **Authentication > Sign-in method**: **Anonymous** is enabled.
3. If you ever restricted the Web API key in Google Cloud (Credentials > API key > Website restrictions), add `https://YOUR-USERNAME.github.io/*`. If you never restricted it, skip this.

Then open the site, go to **Sync**, and create or sign in to a Sync Profile to test it.

## Protecting the database

The rules in `database.rules.json` already enforce these limits on the server, so they apply even to someone who bypasses the app:

- Profiles and group stats can each be written at most once every 8 seconds.
- Each device can create at most one new Sync Profile and one new group every 10 minutes.
- Nobody can download the full user list; the cleanup only asks for a few idle accounts at a time.
- Group data can only be read by someone who knows the group name and password (the group ID is derived from both), and everything stored is encrypted with the users' own passwords.

Recommended extra steps in the consoles:

1. **Restrict the API key** (Google Cloud console > APIs & Services > Credentials > the "Browser key"):
   - Application restrictions: **Websites**, add `https://YOUR-USERNAME.github.io/*`.
   - API restrictions: **Restrict key** to *Identity Toolkit API* and *Token Service API*.
   - Note: after this, the copy running inside Claude can no longer sign in to sync. The GitHub site keeps working.
2. **Limit anonymous sign-ups** (Firebase console > Authentication > Settings): keep the sign-up quota per IP reasonable. A whole school on one network can share a single IP, so do not set it very low (100 per hour is a safe floor).
3. **Budget alert** (Google Cloud console > Billing > Budgets), if you move to the Blaze plan.

The API key itself is not a password. Every Firebase web app ships it in the page; the rules above are what protect the data.

## Admin dashboard

The app has an admin dashboard (Sync tab > Admin dashboard) that shows problem reports, automatic error reports and daily usage. Only Sync Profiles listed under `admins` in the database can open it; the rules enforce this.

To make yourself the admin:

1. Publish the latest `database.rules.json`.
2. In the app, sign in to your Sync Profile. The Sync tab shows your **Profile ID** under your name; that is the admin ID.
3. In the Firebase console, open Realtime Database > Data. Add a child named `admins`, and under it a child whose name is your admin ID and whose value is `true`.
4. Reload the app. An **Admin dashboard** link appears at the bottom of the Sync tab (only for admins). Any device signed in to that Sync Profile has admin access. Delete the entry to remove access.

From a problem report, the admin can **hide the question while under review**. Hidden questions drop out of everyone's quizzes, exams, stats and group numbers until the admin shows them again (Hidden questions section of the dashboard).

What gets collected:

- **Problem reports** - sent when a user taps "Report a problem". They include the question, the kind of problem, the user's comment and (if they leave the box ticked) their username.
- **Error reports** - a few per session when the app hits a JavaScript error, with the error message and where it happened.
- **Usage** - one small entry per device per day: how many questions were answered in each class and minutes studied. No names, no answers. When the admin opens the dashboard, each finished day is rolled up into one small summary, and the per-device entries are deleted after 35 days. The dashboard shows Today, 7 days, 30 days, 6 months, 12 months and All time from those summaries.

## Good to know

- Progress is saved per website. The GitHub Pages copy does not see progress from the Claude artifact copy, and vice versa. Sign in to the same Sync Profile on both to merge it.
- Essentials and Fundamentals groups are separate. Invite links made on the GitHub site open the GitHub site.

## Install it as an app

- **iPhone/iPad (Safari):** open the site, tap **Share**, then **Add to Home Screen**.
- **Android (Chrome):** open the site, tap the **⋮** menu, then **Install app** (or **Add to Home screen**).
- **Computer (Chrome/Edge):** click the install icon at the right end of the address bar.

It opens full screen with its own icon. Questions, notes and exam practice work offline; sync and groups need a connection.
