# 25B Study Tool

Study app for Networking Essentials and Network Fundamentals: quizzes, timed exam practice, flashcards, notes with Cisco IOS command lists, stats, sync between devices and class study groups.

Unofficial study aid, not affiliated with or endorsed by Cisco or the U.S. Army.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app (one self-contained page). |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is. |
| `database.rules.json` | Firebase Realtime Database rules for sync and study groups. |

## Put it on GitHub Pages

1. On GitHub, create a new **public** repository (for example `25b-study-tool`).
2. Upload `index.html`, `.nojekyll`, `database.rules.json` and this `README.md` to the top level of the repository (**Add file > Upload files**, then **Commit changes**).
3. Go to **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/(root)**, then **Save**.
4. Wait a minute or two. The site appears at `https://YOUR-USERNAME.github.io/25b-study-tool/`.

To update the app later, upload the new `index.html` over the old one. Pages republishes on its own within a few minutes.

## Firebase (sync and study groups)

The app already points at your database (`b-database-75274`), so there is nothing to change in the code. In the Firebase console, check:

1. **Realtime Database > Rules**: paste in the contents of `database.rules.json` and **Publish**.
2. **Authentication > Sign-in method**: **Anonymous** is enabled.
3. If you ever restricted the Web API key in Google Cloud (Credentials > API key > Website restrictions), add `https://YOUR-USERNAME.github.io/*`. If you never restricted it, skip this.

Then open the site, go to **Sync**, and create or sign in to a Sync Profile to test it.

## Good to know

- Progress is saved per website. The GitHub Pages copy does not see progress from the Claude artifact copy, and vice versa. Sign in to the same Sync Profile on both to merge it.
- Essentials and Fundamentals groups are separate. Invite links made on the GitHub site open the GitHub site.
