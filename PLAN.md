# GPA Tracker — Plan (revised)

## 1. Goal

One web page where teachers and students track grades and GPA, and when a student is failing a subject it finds free videos and textbooks to help.

**Decisions so far**
- **Project:** a school extracurricular (club) project.
- **Hosting: GitHub Pages.** A free static site at `https://<club-name>.github.io/gpa-tracker/`. The repository is **public on purpose**, so the club supervisor can review every edit. **There is no server of our own** in either version: the page talks directly to YouTube, Open Library and, in version 2, Firebase.
- **Ownership:** the club's GitHub organisation, Google Cloud project and Firebase project are **owned by the staff sponsor (an adult)**, with students added as members. Nothing should belong to one student's personal account, or it disappears when they leave.
- **Deploy from day one:** the site goes live at step 1 and every passing step is committed and pushed. School network blocks and key problems show up on day 1, not at the end.
- **Videos (hybrid):** each subject loads videos from a hand-picked YouTube playlist (1 quota unit). A "Search YouTube for more" button does a real search (100 units), limited per student per day, always with **SafeSearch set to strict**.
- **Textbooks:** Open Library search filtered to books that can be read online, plus one hand-picked free textbook link per subject (for example OpenStax) in the settings.
- **Roles (version 1):** a Student/Teacher toggle. Teacher mode needs a teacher ID and passcode (option A), with passcodes stored only as SHA-256 hashes (option B).
- **Saving (version 1):** grades are kept in the browser with localStorage, under one key with a version number.
- **Version 2 (option C):** Firebase for real accounts, grades saved online and access rules enforced by Firebase. Still no server for us to build or run.
- **Failing** means a subject score below 60% (an F). This number lives in one place in the settings.
- **Demo data only:** all building, testing and demos use **made-up students**. Real grades go in only after the sponsor approves, and only in version 2 after the security rules pass their tests.

## 2. Features

**Must-have (max 3)**
1. **Grade tracking:** add, edit and delete subjects with a % score and credits, see the GPA on a 4.0 scale (2 decimal places), and get a red "FAILING" flag (colour **and** text) on any subject under 60%. Saved in the browser.
2. **Role toggle:** *Student* mode shows one student's subjects, **view-only**. *Teacher* mode (the only mode that can add, change or delete grades and students) (teacher ID + passcode) shows a class table with each student's name, GPA and number of failing subjects.
3. **Help panel (hybrid search):** clicking a failing subject shows Open Library textbooks, playlist videos and a limited "Search YouTube for more" button, with plain search links as a fallback when anything fails.

**Nice-to-have (later)**
- Free course links (Khan Academy, MIT OpenCourseWare, Coursera) as plain search links.
- Letter grades shown next to the %.
- A "what-if" box: *what score do I need to pass?*
- Export or print the class table.
- Export / import all data as a file (a backup, since clearing site data wipes version 1).
- A warning colour for borderline subjects (60–69%).

**Version 2: Firebase (option C), planned as Phase 2**
- Everyone signs in with their own account. Roles come from a `roles` collection that only the console can change.
- Grades are saved online, so a teacher sees the whole class from any computer.
- Playlist results are cached online for the whole class to save quota.
- The search count is stored online so clearing the browser doesn't reset it. **This limit is still "soft"** (see section 6): truly enforcing it needs a server function, which needs Firebase's paid plan.

## 3. Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: page layout, CSS in a `<style>` tag, and JavaScript in a `<script>` tag. |
| `PLAN.md` | This plan. |
| `README.md` | Two lines: what the project is, and the live site link (for the supervisor). |

*Phase 2 adds no app files. Firebase is loaded from Google's online copy with a script tag. Security rules are written in the Firebase console, but **paste a copy into `PLAN.md`** after every change so the supervisor can review them too.*

**Settings at the top of the script** (one labelled block):
- the YouTube API key
- the failing threshold (60)
- the grade scale (90/80/70/60 → 4/3/2/1), in case the school uses a different one
- the real-search limit per student per day (default 2)
- how many days to keep saved video results (default 7)
- the teacher list: each teacher's ID and passcode **hash** (never the real passcode)
- the subject list: for each subject, its playlist ID, Open Library search words and one free textbook link, e.g. Math → Khan Academy algebra playlist, "algebra", OpenStax Algebra
- *(Phase 2)* the Firebase config block copied from the Firebase console

**Data shape (decide this now, not in step 6)**
```js
data = {
  version: 1,
  students: [
    { id: "s1", name: "Test Student A",
      subjects: [ { name: "Math", score: 55, credits: 3 } ] }
  ]
}
```
Version 1 starts with one student in this list from day one, so adding more students later doesn't mean rewriting the saving code.

## 4. Build steps

Each step should take under 10 minutes. Don't start the next step until the test passes. When it passes: **commit and push** with a message like "Step 4: GPA and failing flag", and tick it off here.

**Safety rule for every step:** anything typed by a user or returned by YouTube or Open Library is put on the page with `textContent`, **never `innerHTML`**. Otherwise a subject named `<img src=x onerror=...>` runs code on the teacher's screen. Add this helper in step 2 and use it everywhere text goes on the page:
```js
function el(tag, text) {
  const e = document.createElement(tag);
  e.textContent = text;
  return e;
}
```

### Version 1

1. **Set up and go live.** Create the club's public repository (`gpa-tracker`) under the club organisation. Clone it with GitHub Desktop or VS Code. Add `index.html` with just a heading and a `README.md`. Turn on **Settings → Pages** (branch `main`, root folder). Install VS Code's **Live Server** extension.
   *How to test:* the heading shows at `http://localhost` via Live Server, and at the `github.io` address **on a school computer**.

2. **Page skeleton.** Add a Student/Teacher toggle button and three empty areas: grades, class table and help panel.
   *How to test:* all three areas show, and clicking the toggle switches its label between Student and Teacher.

3. **Add subjects.** Create the `data` object from section 3 with one test student. Make a form with subject name, % score and credits, plus an Add button. Convert score and credits to numbers. Reject an empty name, a score outside 0–100, or credits of 0 or less, with a message. Show the subjects as a list.
   Do all the checks in one function (empty text means OK):
   ```js
   function checkSubject(name, score, credits) {
     if (!name.trim()) return "Enter a subject name";
     if (isNaN(score) || score < 0 || score > 100) return "Score must be 0–100";
     if (isNaN(credits) || credits <= 0) return "Credits must be more than 0";
     return "";
   }
   ```
   *How to test:* add "Math, 55, 3" and "English, 88, 4". Both appear. An empty form, a score of 150 and 0 credits each add nothing and show a message.

4. **GPA and failing flag.** Turn each % into points (90+ = 4, 80+ = 3, 70+ = 2, 60+ = 1, below 60 = 0), then GPA = sum of (points × credits) ÷ total credits, shown with 2 decimals. With no subjects, show "—" instead of dividing by zero. Mark any subject under 60% red **and** with the word "FAILING". Keep the maths in one function, with a check that runs every time the page loads:
   ```js
   function calcGPA(subjects) {
     if (subjects.length === 0) return null;   // show "—", not NaN
     let points = 0, credits = 0;
     for (const s of subjects) {
       const p = s.score >= 90 ? 4 : s.score >= 80 ? 3 : s.score >= 70 ? 2 : s.score >= 60 ? 1 : 0;
       points += p * s.credits;
       credits += s.credits;
     }
     return points / credits;
   }
   console.assert(calcGPA([{score:55,credits:3},{score:88,credits:4}]).toFixed(2) === "1.71", "GPA test failed");
   ```
   (Once it works, move the 90/80/70/60 numbers and the 60 threshold into the settings block.)
   *How to test:* the console shows no "GPA test failed". with the two subjects from step 3 the GPA reads **1.71** (0×3 + 3×4 = 12, then 12 ÷ 7 = 1.714). Add "Science, 92, 3" and it reads **2.40** (24 ÷ 10). Math is red and says FAILING. Delete everything and it shows "—", not "NaN".

5. **Edit and delete subjects.** Add a Delete button on each subject that runs `student.subjects.splice(index, 1); render();` (add `save();` there in step 6). For editing, make the score a number box that saves when it changes (no full edit form needed), checked with `checkSubject`.
   *How to test:* delete English and the GPA updates. Change Math to 65 and it is no longer red.

6. **Save in the browser.** Save `data` to localStorage (key `gpaTracker.v1`, converted with `JSON.stringify`) whenever something changes, and load it with `JSON.parse` when the page opens. If loading fails, start fresh instead of showing a blank page.
   *How to test:* add a subject and refresh: it's still there. In DevTools → Application → Local Storage, change the saved text to `garbage` and refresh: the page still loads (empty).

7. **Multiple students.** Add a student picker with Add student, Rename and Delete. *(Changed after step 17: Student mode is view-only; only a signed-in teacher can add, change or delete grades and students.)*
   *How to test:* create Test Student A and B, give only A a failing subject, refresh: both still exist with the right subjects.

8. **Teacher class table.** In Teacher mode, show a table with name, GPA and failing count for every student.
   *How to test:* the table lists A with "1 failing" and B with "0 failing", with the same GPAs as Student mode.

9. **Teacher ID + passcode.** Switching to Teacher mode shows a sign-in box checked against the teacher list. On success the header shows "Signed in as <ID>" with Sign out. Keep the signed-in state in a normal variable (not localStorage), so a refresh signs out.
   *How to test:* a wrong passcode keeps you in Student mode with a message. A correct one shows the table and your ID. Refresh: back in Student mode.

10. **Hash the passcodes.** Store a SHA-256 hash of each passcode, made with the browser's `crypto.subtle` (no library). At sign-in, **wait for** the hash of what was typed, then compare. Add a "Make a passcode hash" box.
    *How to test:* make a hash for a test passcode of 10+ characters and paste it into the list. That passcode works, a wrong one fails, and searching the page source for the test passcode finds nothing.
    *Cuttable:* steps 9–10 are deleted in Phase 2. If time is short and Phase 2 is coming soon, do step 9 only.

11. **Textbooks (Open Library, no key).** Clicking a red subject opens the help panel. Show "Loading…", then the top 5 titles from `https://openlibrary.org/search.json?q=<search words>&has_fulltext=true&limit=5&fields=key,title,author_name`, each linking to `https://openlibrary.org<key>` in a new tab. Also show the subject's free textbook link from the settings.
    *How to test:* click red Math: "Loading…" flashes, then 5 titles and the textbook link appear. Each opens in a new tab.

12. **Get the YouTube API key (by hand, with the sponsor).** In Google Cloud Console: create a project, enable "YouTube Data API v3", create an API key, restrict it to that API and to the websites `http://localhost:5500/*`, `http://127.0.0.1:5500/*` (Live Server's address; Google doesn't accept `*` for the port) and `https://captainwidd.github.io/*`. Under the API's **Quotas** page, lower "Queries per day" to a cap you're happy with, so a copied key can't drain everything. Paste the key into the settings.
    *How to test:* from the page opened with Live Server, run a one-line request in the browser Console (F12) using `SETTINGS.youtubeApiKey`: it returns video titles, not an error. The same request pasted into the address bar should be **blocked** (no website sent with it), which proves the restriction works.

13. **Pick 3 playlists (research, not code; timebox 15 minutes).** For 3 subjects only, choose a playlist and copy its ID (the part after `list=`). Add more subjects later.
    *How to test:* each ID opens the right playlist at `https://www.youtube.com/playlist?list=<ID>`.

14. **Playlist videos (1 unit each).** In the help panel, load up to 5 videos from `playlistItems` (`part=snippet&maxResults=5`) and show title, thumbnail and a link. If the subject has no playlist, say so and point to the search button.
    *How to test:* click red Math: 5 videos from your playlist. Add "Latin, 40, 2": the panel says no playlist is set.

15. **Limited real search (100 units each).** A "Search YouTube for more" button that calls `search` with `q=<subject> lesson`, `type=video`, `safeSearch=strict`, `maxResults=5`. Count searches per student per day in localStorage, show "2 of 2 searches left", and disable the button at 0. Save the date with the count, so a new day resets it.
    *How to test:* the counter goes 2 → 1 → 0 and the button turns off. Delete the saved count in DevTools (don't change the school computer's clock): it's back to 2.

16. **Save results.** Save playlist and search results per subject in localStorage, with the date saved. Reuse them for the number of days in the settings (default 7; YouTube's rules don't allow keeping results longer than 30 days without refreshing).
    *How to test:* click Math twice. The second time is instant and the Network tab shows no new YouTube request.

17. **Fallbacks.** If anything fails (bad key, no internet, quota used up), show a friendly message and plain YouTube and Khan Academy search links instead of a blank panel. Books and videos fail separately: one failing doesn't hide the other.
    *How to test:* change one letter of the key and click a subject that isn't saved yet: the message and fallback links show, and the books still load. Turn off Wi-Fi: both show fallbacks, nothing freezes on "Loading…".

**Quota check:** a student who opens 20 playlists (20 units) and uses 2 real searches (200 units) uses 220 units. That's about **45 students a day** on full use, or around **500** on playlists only. Lower the search limit to 1 if you need more.

**Version 1 time:** 17 steps at 5–10 minutes, plus console work and playlist research: **about 2–2.5 hours**. If you're short of time, **steps 1–6 are a complete, useful GPA tracker**; stop there and you still have something live to show.

### Putting it online

Already done in step 1, and updated by every push. Then:
1. Add club members under the organisation's **People** (or the repository's **Collaborators**).
2. **Supervisor review:** send the supervisor the repository link. They see every change under **Commits** and can click **Watch** for email updates. Clear messages ("Step 4: GPA and failing flag") make the history a progress log.
3. A mistake can be undone from the file's **History** in GitHub, or with "Revert" in GitHub Desktop.

*How to test:* open the `github.io` address on a phone. Grades, teacher sign-in, books and videos all work. In version 1 each device keeps its own grades.

### Phase 2: Firebase (option C)

Start only after version 1 works. **Rules come before data**: no grades are written until the rules exist and pass their tests.

18. **Create the Firebase project (sponsor owns it).** In the Firebase console: create a project, add a *web app*, copy its config into the settings. Create Firestore in **production mode** (everything locked), **not** test mode. Load Firebase with `<script type="module">` and attach all button clicks inside the script (no `onclick="..."` in the HTML).
    *How to test:* with Live Server, the console prints "Firebase ready" and shows no Firebase errors. All version 1 buttons still work.

19. **Write the security rules first.** Data lives in four places: `roles/{uid}` (role only, set in the console), `grades/{uid}` (a student's name and subjects, **written by teachers only**), `searchCounts/{uid}` (a student's daily search count) and `videoCache/{subject}`. Paste these rules and publish:
    ```
    rules_version = '2';
    service cloud.firestore {
      match /databases/{db}/documents {
        function signedIn() { return request.auth != null; }
        function isTeacher() {
          return signedIn() &&
            get(/databases/$(db)/documents/roles/$(request.auth.uid)).data.role == "teacher";
        }
        match /roles/{uid} {
          allow read: if signedIn() && request.auth.uid == uid;
          allow write: if false;          // console only
        }
        match /grades/{uid} {
          allow read: if signedIn() && (request.auth.uid == uid || isTeacher());
          allow write: if isTeacher();    // students can view, never change, their grades
        }
        match /searchCounts/{uid} {
          allow read, write: if signedIn() && request.auth.uid == uid;
        }
        match /videoCache/{subject} {
          allow read: if signedIn();
          allow write: if isTeacher();
        }
      }
    }
    ```
    Copy them into this file too.
    *How to test:* in the **Rules Playground**: a student reading another student's `grades`: *denied*. A student **writing their own** `grades`: *denied*. A student writing their own `roles` record: *denied*. A teacher reading and writing any `grades`: *allowed*. A student writing `videoCache`: *denied*.
    *Why roles are separate:* nobody can write `roles` from the page at all, so a student can't make themselves a teacher, even if they sign themselves up. That's much harder to get wrong than one record holding both grades and role.

20. **Sign-in for everyone.** Turn on Authentication → *Email/Password*. Under Authentication → Settings → **Authorized domains**, add `<club-name>.github.io`. Add one sign-in form and Sign out.
    *How to test:* create a test account in the console, sign in, see "Signed in as <email>". Sign out and the grades area hides.

21. **Roles from Firebase.** After sign-in, read `roles/<your uid>`. No record, or `"student"`, means Student mode; `"teacher"` shows the Teacher view. Remove the toggle. Teachers are set **by hand in the console only**.
    *How to test:* a test student sees only their grades with no Teacher option. A test teacher (role set in the console) sees the Teacher view.

22. **Grades saved online.** A signed-in teacher picks a student and saves their name and subjects to `grades/<student uid>` instead of localStorage. A signed-in student loads their own record, view-only. Show "Loading…" while waiting.
    *How to test:* as the teacher, add a subject for a test student. Sign in as that student in a private window: it's there, with no form, score boxes or Delete buttons.

23. **Teacher class table from Firestore.** Build the table from every `grades` record.
    *How to test:* as the teacher, add grades for two test students. Sign in as the teacher in another browser: both appear with correct GPAs and failing counts. A student name like `<b>hi</b>` shows as plain text, not bold.

24. **Shared playlist cache.** When a teacher opens a subject's help panel, save the playlist results to `videoCache/<subject>` with the date. Students read from there first and fall back to a live request (saved only in their own browser) when it's missing or older than the setting.
    *How to test:* the teacher opens Math. A student then opens Math: it loads and the Network tab shows no YouTube request.

25. **Search count online (soft limit).** Store each student's daily search count in `searchCounts/<uid>` (students can't write `grades`) so clearing the browser doesn't reset it.
    *How to test:* use up a student's searches, clear browser data, sign in again: still 0 left.
    *Honest limit:* the key is in the page, so a determined student can still call YouTube directly. The daily quota cap from step 12 is the real protection.

26. **Remove version 1 sign-in.** Delete the passcode list, the hash box and localStorage grade saving.
    *How to test:* searching the page source for "passcode" and "localStorage" finds nothing outside comments (localStorage may stay for the video cache only). Sign-in, grades and the class table still work.

**Phase 2 time:** 9 steps, but Firebase is new: expect **2–3 hours** including learning. Whole project: **about 4–5.5 hours**, over several club sessions.

## 5. Risks: where you're most likely to get stuck

**Top three**
- **The first YouTube request (steps 12–14).** Most likely to break: the API isn't enabled, the key restriction is missing or wrong, the page is opened as `file:///` instead of Live Server, the `github.io` address isn't in the allowed list, or a video ID was copied instead of a playlist ID. Read the error message in the Network tab: it usually names the exact cause.
- **Security rules (step 19).** The step that matters most and fails silently: wrong rules don't show an error, they just let the wrong people in. Never skip the Playground tests, and never use test mode.
- **Throwing away v1 work.** Every v1 step after 6 is partly replaced in Phase 2. That's fine if v1 is shown and used, but if Phase 2 starts soon, cut step 10.

**Time and scope**
- Version 1 is about 2–2.5 hours, Phase 2 another 2–3. If time runs short, stop after step 6 (a working, live GPA tracker), then step 8 (teacher table), then step 11 (books).
- **Picking playlists is research, not coding.** Start with 3 subjects.

**Keys and hosting**
- **The YouTube key is public** in the page and in the repository history. Restrict it to the YouTube API and the two websites, and cap the daily quota. Google may email the sponsor that a key is public: that's expected for a restricted browser key.
- **The quota is shared.** 10,000 units a day for the one key, for everyone. Don't create extra projects or keys to get more: that breaks YouTube's rules.
- **School network blocks.** Checked on day 1 by step 1's test.
- **Public repository.** Never upload real names, grades or real passwords. If something private gets committed, deleting the file isn't enough (it stays in history): change that key or passcode straight away.

**Code**
- **`innerHTML` with user text or API text** lets a "subject name" run code on someone else's screen. Always use `textContent`.
- **Asynchronous code (`fetch`, hashing, Firebase).** Results arrive later. Show "Loading…", wait for the answer, then fill the panel. If every passcode fails in step 10, you're comparing before the hash is ready.
- **localStorage stores text only.** Use `JSON.stringify` and `JSON.parse`, or you'll get `[object Object]`.
- **Form values are text.** "55" + "3" is "553". Convert with `Number(...)`.
- **Hashing needs a secure page:** `http://localhost` or `https://`, not `file:///`.
- **Firebase modules can't be called from `onclick="..."`.** Attach clicks in the script.

**Version 1 limits (accepted)**
- Anyone at the computer can pick any student's name and see or edit their grades, and get extra searches by switching names. Fine for made-up demo data; it's why real grades wait for Phase 2.
- A determined student can edit the page or localStorage to skip the teacher check. Passcodes stop casual clicking only.
- Short passcodes can be guessed from the hash. Use 10+ characters made just for this page.
- Clearing site data wipes everything. Version 1 has no backup unless the export nice-to-have is built.

**Phase 2 (Firebase)**
- **Test mode** lets anyone on the internet read and write. Use production mode from step 18.
- **Students making themselves teachers** is prevented by the console-only `roles` collection. The step 19 Playground test proves it.
- **The Firebase config is visible.** Normal: security comes from the rules, not from hiding the config.
- **The search limit can't be truly enforced** without a server function (Cloud Functions), which needs the paid Blaze plan and a payment card. Accept the soft limit plus the quota cap.
- **Student accounts.** Decide who creates them: the teacher in the console (safer) or self sign-up (fine with these rules, since new users have no role and count as students). Under-13s and school accounts may need school permission.
- **Free limits.** The free Spark plan allows about 50,000 reads and 20,000 writes a day, plenty for a class. Don't add a payment card.
- **Student privacy.** Real grades online are student records. Get the staff sponsor (and school if needed) to approve first, and add a short privacy notice to the page. In the US: FERPA, plus COPPA for under-13s.

## 6. Fixing the role toggle / login problem

**The core problem:** with no server, everything in version 1 (passcode check, grades, code) sits in the user's own browser, where they can read and change it. And localStorage is per computer, so a teacher can't see grades typed on another machine. Both need an online service the student doesn't control. Firebase and Supabase provide that without us running a server.

**Option A: Teacher ID + passcode in the page — CHOSEN for version 1 (step 9).**
- *Good:* about 10 minutes, no setup, shows which teacher is signed in.
- *Bad:* stops casual clicking, not someone who's trying. Only works on one shared computer.
- *Rule:* a passcode made just for this page, never a real school or email password.

**Option B: Hash the passcodes — CHOSEN for version 1 (step 10, cuttable).**
- *Good:* passcodes can't be read from the public source or repository history. About 10 minutes.
- *Bad:* the check can still be skipped by editing the page, and short passcodes can be guessed. Doesn't fix shared data.

**Option C: Firebase Authentication + Firestore — CHOSEN for version 2 (steps 18–26).**
- Everyone signs in with email (Google / school accounts can be added later).
- Roles live in a `roles` collection that only the console can change. **Security rules**, checked on Google's side, decide who reads what: a student only their own grades, a teacher the whole class.
- Grades live online, so a teacher sees the class from any computer.
- *Limits:* the YouTube search limit becomes harder to reset but is still not fully enforced (that needs a paid-plan server function). About 2–3 hours of learning and setup, and a privacy notice is needed.

**Option D: Supabase.** Similar to Firebase but built on SQL. Good if someone in the club knows SQL; otherwise Firebase has more beginner tutorials.

**Option E: The school's existing system.** Google or Microsoft school accounts, through Firebase's sign-in options. Ask IT first: some schools block outside apps from using student accounts.

**Decision:**
- **Version 1:** options A and B (B can be cut if Phase 2 is close). Quick, works on one computer, demo data only.
- **Version 2:** option C, which replaces A and B in step 26. Option E can be added on top of C later.

**Student data reminder:** grades are personal information. Check school rules before any real data goes online (FERPA, plus COPPA for under-13s in the US).

## 7. Teacher sign-in: how it will work (version 1)

**Signing in**
1. Click the **Student/Teacher** toggle.
2. Enter your teacher ID and passcode.
3. If they match, the header shows **"Signed in as <your ID>"** and the class table appears.
4. Click **Sign out** when you're done. Refreshing the page also signs you out.

A wrong ID or passcode keeps the page in Student mode with a message.

**Adding or changing a teacher**
1. Type the new passcode into the **"Make a passcode hash"** box.
2. Copy the hash it shows.
3. Add a line to the teacher list with the ID and hash (or replace the old hash), then commit and push.

The real passcode is never written in the file. A forgotten passcode can't be recovered: make a new one.

**Passcode safety**
- The page source and repository only show hashes.
- Use **at least 10 characters**, made **just for this page**.
- A determined student could still edit the page to skip the check. Treat it as a curtain, not a lock.
- It only works on the **same computer** where the grades were typed.

**After Phase 2 (Firebase)**
Removed in step 26. Instead:
- Everyone signs in with their own account; passwords are handled by Firebase, never stored in the page.
- To add a teacher: in the Firebase console, create a `roles/<their uid>` record with `role: "teacher"`. Nobody can do this from the page.
- A forgotten password is reset through Firebase's "reset password" email.
