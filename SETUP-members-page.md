# BondStretch Members Page — Setup Guide

This gives you a password-free "members" page: subscribers sign in with their Google
account, and only emails you've approved can see the program. No hosting bill, no
custom backend — it runs on Firebase's free tier. Videos themselves stay on **Vimeo**.

The page is now a full guided program, not just a video list:

- Sessions are grouped into sections (**Start Here, Morning Stretch, Evening Stretch,
  Full Body Stretching, Bonus Sessions**) — a section only shows up once it has a video
  in it, so you can launch with just one and add the rest later.
- Each session can show equipment needed, your coach's notes, a duration, and a level tag.
- Subscribers can tick off sessions as "completed" and see their progress.
- A **goal assessment** form (name, goals, experience, frequency, injuries, end goal)
  — when someone submits it, you also get a WhatsApp message with a summary, since
  Firestore itself can't ping you.
- A **check-in schedule** card shows what's included on their plan (1/3/6-month), driven
  by a `plan` field you set when you approve them.
- A **Safety & Terms of Use** note in the footer.

How it works: Google handles the sign-in. Firestore (Google's database) holds the
program data, and its security rules — not the page's JavaScript — are what actually
keep everyone else out.

Budget about 25 minutes for the one-time setup. After that, adding a subscriber or a
new video is a short edit in the Firebase console — no redeploying the page.

---

## 1. Create the Firebase project

1. Go to <https://console.firebase.google.com> and sign in with the Google account you
   want to own this (yours or Iryna's — whoever should manage subscriber access).
2. **Add project** → name it something like `bondstretch-members` → you can skip Google
   Analytics (not needed) → **Create project**.

   Use a **new, separate project** for this — don't reuse an existing Firebase project
   you have for something else.

## 2. Turn on Google sign-in

1. In the left sidebar: **Build → Authentication** → **Get started**.
2. Under **Sign-in method**, click **Google** → toggle **Enable** → pick a support email
   → **Save**.

## 3. Create the database

1. Left sidebar: **Build → Firestore Database** → **Create database**.
2. Choose **Start in production mode** (important — this keeps data locked down by
   default) → pick a region close to your users → **Enable**.
3. Once it's created, open the **Rules** tab, delete what's there, and paste this in:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {

       // A signed-in user can check ONLY their own entry on the allow-list.
       match /allowedEmails/{email} {
         allow read: if request.auth != null
                      && request.auth.token.email.lower() == email;
         allow write: if false;
       }

       // Video info is only readable if the caller's email is on the allow-list.
       match /videos/{videoId} {
         allow read: if request.auth != null
                      && exists(/databases/$(database)/documents/allowedEmails/$(request.auth.token.email.lower()));
         allow write: if false;
       }

       // Each subscriber can read/write ONLY their own completion checklist.
       match /completions/{email} {
         allow read, write: if request.auth != null
                      && request.auth.token.email.lower() == email
                      && exists(/databases/$(database)/documents/allowedEmails/$(request.auth.token.email.lower()));
       }

       // Each subscriber can submit/update ONLY their own goal assessment.
       match /intakes/{email} {
         allow read, create, update: if request.auth != null
                      && request.auth.token.email.lower() == email
                      && exists(/databases/$(database)/documents/allowedEmails/$(request.auth.token.email.lower()));
         allow delete: if false;
       }
     }
   }
   ```

4. Click **Publish**.

   `allowedEmails` and `videos` stay `write: if false` — nobody can edit those from the
   website, only you from inside the Firebase console. `completions` and `intakes` allow
   a signed-in, approved subscriber to write *only their own* document — that's what
   lets "mark as completed" and the goal-assessment form save, without opening up
   anyone else's data.

## 4. Add your first subscriber

1. Still in Firestore, go to the **Data** tab → **Start collection**.
2. Collection ID: `allowedEmails` → **Next**.
3. **Document ID**: type the subscriber's Gmail address in **lowercase**, exactly as
   they'll sign in with (e.g. `jane.doe@gmail.com`) — this is what matters, not the
   fields below it.
4. Add these fields:
   - `addedAt` (timestamp) — today
   - `plan` (string) — `1-month`, `3-month`, or `6-month`, matching what they bought.
     This drives the check-in schedule card they see — leave it out and the page will
     just say "Iryna will confirm your check-in schedule."
5. **Save**.

Repeat step 3–4 (using **Add document** inside the same collection) for every paying
subscriber. This is the whole "approval" process — no code, no redeploy.

## 5. Set up each video on Vimeo, then add it here

1. On Vimeo, open the video you uploaded → **Settings → Privacy**.
2. Under "Who can watch", choose either:
   - **Unlisted** — anyone with the link/embed can view it. Simplest; fine since the
     members page is already the only place the link appears.
   - **Private, hide from Vimeo** (or "only people I choose") — more locked down, but
     then under "Where can this be embedded?" you must add this page's domain (e.g.
     `yourusername.github.io`) to the allowed list, or the video will refuse to play
     when embedded here.
3. Still on Vimeo, click **Share → Embed** and look at the iframe code it gives you.
   You need two things from the `src="https://player.vimeo.com/video/XXXXXXXXX?h=YYYYYYYYYY"`
   part:
   - the number after `/video/` → this is `vimeoId`
   - the value after `h=` (only present for Private videos — Unlisted videos usually
     don't have one) → this is `vimeoHash`
4. Back in Firebase: Firestore **Data** tab → **Start collection** (or just **Add
   document** if `videos` already exists) → Collection ID: `videos`.
5. Add a document (auto-ID is fine) with these fields:

   | Field | Type | Required? | Notes |
   |---|---|---|---|
   | `title` | string | yes | e.g. `Full Body Stretch — Hips & Inner Thighs` |
   | `section` | string | yes | one of: `start-here`, `morning`, `evening`, `full-body`, `bonus` |
   | `order` | number | yes | `1`, `2`, `3`… controls order **within its section** |
   | `vimeoId` | string | yes | the number you copied |
   | `vimeoHash` | string | only for Private videos | leave the field out entirely for Unlisted |
   | `description` | string | no | "About this session" text |
   | `equipment` | array of strings | no | e.g. `["Exercise mat", "Two stretching blocks"]` |
   | `coachNotes` | string | no | shown as an italic note, e.g. "Avoid forcing your hips into a position your body is not ready for." |
   | `duration` | string | no | e.g. `12 min` — once you know the real runtime |
   | `level` | string | no | defaults to "All levels" if left out |

Repeat for each additional video. A section (e.g. "Morning Stretch") only appears on the
page once it has at least one video in it — so you can add the suggested 15-video
structure below over time without ever showing an empty section:

- **Start Here** — Welcome & About Your Coach · How to Use the Program · Before You Begin
- **Morning Stretch** — Energizing Morning Stretch · Gentle Morning Stretch
- **Evening Stretch** — Relaxing Evening Stretch · Deep Evening Stretch
- **Full Body Stretching** — 5 sessions (strength & cardio, standing mobility, hips &
  inner thighs, hamstrings & spine, floor stretch & mobility)
- **Bonus Sessions** — Express Full Body Stretch (~20 min) · Post-Workout Recovery
  (~10 min) · Strength & Mobility (~20 min)

## 6. Connect the page to your project

1. In Firebase: click the gear icon → **Project settings** → scroll to **Your apps** →
   click the **</>** (web) icon → give it any nickname → **Register app** (you can skip
   "Firebase Hosting" here — leave it unchecked).
2. Copy the `firebaseConfig` object it shows you and paste it into `members.html`,
   replacing the `REPLACE_ME` placeholders:

   ```js
   const firebaseConfig = {
     apiKey: "...",
     authDomain: "...",
     projectId: "...",
     storageBucket: "...",
     messagingSenderId: "...",
     appId: "..."
   };
   ```

   This key is meant to be public — it's not a secret. The Firestore rules from step 3
   are what actually protect the data.

3. The WhatsApp number is already set to `+1 646 546 4980` everywhere on the page
   (approving subscribers, asking about a session, the goal-assessment summary). If it
   ever changes, it's the `WHATSAPP_NUMBER` constant near the top of the `<script>` in
   `members.html`.

## 7. Authorize the domain where you'll host it

1. Firebase console → **Authentication → Settings → Authorized domains** → **Add domain**.
2. Add the domain `members.html` will live on (e.g. `yourusername.github.io` for GitHub
   Pages, or your custom domain once you have one). Without this step, the Google
   sign-in popup will fail with an error.
3. If any Vimeo video is set to **Private** (step 5), add this same domain to Vimeo's
   "Where can this be embedded?" allow-list too — it's a separate setting from Firebase's.

## 8. Deploy

Just upload `members.html` next to the main BondStretch site — same GitHub Pages repo,
same folder or a `members/` subfolder. It doesn't need its own hosting; it's a normal
static file that happens to talk to Firebase (and embed Vimeo's player).

Keep the link itself private — send it directly to subscribers rather than putting it in
the site's main navigation. (`noindex` is already set so it won't show up in Google
search, but that's a courtesy, not a security measure — the real protection is the sign-in
+ allow-list + Firestore rules.)

---

### Day-to-day use

- **New subscriber paid you** → Firestore → `allowedEmails` → Add document → their
  lowercase Gmail as the Document ID → `addedAt` + `plan` fields → save. They can sign
  in within seconds.
- **New video to release** → upload to Vimeo (Unlisted, or Private + domain allow-list) →
  Firestore → `videos` → Add document with `title`, `section`, `order`, `vimeoId` (and
  `vimeoHash` if Private) — plus `description`/`equipment`/`coachNotes`/`duration` when
  you have them.
- **Someone's subscription ended** → Firestore → `allowedEmails` → open their document →
  delete it. Their access is revoked immediately, no code changes.
- **See who's submitted a goal assessment** → Firestore → `intakes` collection — one
  document per subscriber email, with their name, goals, experience, frequency,
  injuries/limitations and end goal. You'll also get a WhatsApp message the moment they
  submit it, so you don't have to check Firestore directly to stay on top of it.
- **See someone's progress** → Firestore → `completions` collection → their email →
  the document is a map of `videoId: true/false` for whichever sessions they've ticked
  off. (Cross-reference the video's auto-ID against the `videos` collection if you need
  to know which session that is.)

### If something doesn't work

- **"Sign-in didn't go through"** → almost always the domain isn't in Firebase's
  Authorized domains yet (step 7).
- **Signed in but stuck on "we don't see an active plan yet"** even after adding them →
  check the email in `allowedEmails` is lowercase and has no typos or trailing spaces —
  it must match their Google account's email exactly.
- **Video area stays black / shows a Vimeo error** → almost always the Vimeo privacy
  setting: either the video is Private and this domain isn't on Vimeo's own embed
  allow-list, or `vimeoHash` is missing/wrong for a Private video.
- **A section or video doesn't show at all even though the account is approved** →
  check the Firestore rules were actually published (step 3), and that the video
  document has `vimeoId` and `section` spelled exactly like that (section values are
  case-sensitive: `start-here`, `morning`, `evening`, `full-body`, `bonus`).
- **"Mark as completed" or the goal assessment doesn't save** → almost always the
  Firestore rules weren't updated to the version in step 3 (the earlier version blocked
  all writes, including a subscriber's own `completions`/`intakes` documents).
