# KCRDC.com

Static site. No frameworks, no dependencies. Cloudflare builds it from this repo.

## One-time setup
1. GitHub: create a new repo called `kcrdc-site`, upload everything in this folder (drag and drop works).
2. Cloudflare dashboard > Workers & Pages > Create > Pages > Connect to Git > pick `kcrdc-site`.
3. Build command: `node build.js`  |  Build output directory: `dist`  |  Environment variable: `NODE_VERSION` = `22`
4. Save and deploy. You get a free `*.pages.dev` address to test on. Do NOT attach kcrdc.com until you've checked it.
5. GitHub > Actions tab > "Sync calendar" > Run workflow once. This pulls your Google Calendar into the site.

## What updates itself
- **Shows:** the workflow checks your public Google Calendar every hour. If anything changed, it saves it and Cloudflare republishes. You only ever edit Google Calendar.
- **Past shows:** disappear on their own.
- **Interviews:** once `youtube.playlistId` is set in `site.json`, every video you add to your public Outlaws & Overshares YouTube playlist shows up on the site (title, date, thumbnail, description, player). Optional: add a file in `content/interviews/` with the same YouTube link to add the artist name, a pull quote, or links. Your file wins.

## What you edit
- **All links, merch wording, the legal line:** `site.json`. Change a link once, it changes everywhere. Empty values (like `facebook`, `backporch`, `donate`) stay hidden until you fill them in.
- **New interview:** copy `content/interviews/_TEMPLATE.md.txt`, rename it `artist-name.md`, fill in the top, paste the YouTube link. The page, thumbnail and player build themselves. `draft: yes` hides it.
- **Photos:** drop files in `public/` and reference them in the interview file with `image: /yourphoto.jpg`.
- **Old URLs to redirect:** `public/_redirects`.

## Calendar tips
- Put the official ticket link in the event description. The first link there becomes "Details & tickets".
- Cancel by deleting the event or setting it to canceled in Google Calendar.
- Repeating events are NOT expanded yet. Enter shows as single events (or tell me and I'll add support).

## If something breaks
Sync failures keep the last good data and GitHub emails you. Build failures leave the old site live.
