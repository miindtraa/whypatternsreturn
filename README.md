# The Pattern Map — NQH™ Live Interactive Exercise

A single-file interactive web app used in the **first five minutes** of the Miindtraa NQH™ seeker masterclass, *Why Do I Keep Repeating the Same Pattern?*

Participants open it on their own phone while the session is being introduced. They complete one sentence, choose the life area that is loudest today, map one real loop from the last thirty days, notice where their body responds, rate their state, move through a ninety-second guided reset, and rate it again. The app then returns a personalised Pattern Map naming the domain their own answers point to, the loop signature they are running, what their body added, how their number moved, and which of the four NQH Silver doors matches.

No price appears anywhere in the app. The doors are named and described, not sold. That happens live, from the stage, at minute 90.

---

## Putting it on GitHub Pages

1. Create a new public repository.
2. Upload `index.html` to the root. That one file is the entire app.
3. Go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**, pick `main` and the `/ (root)` folder, then Save.
5. Wait about a minute. Your link will be `https://<your-username>.github.io/<repo-name>/`

Share that link in the Zoom chat, in the WhatsApp group, or as a QR code on your opening slide.

A custom domain works too: add a `CNAME` file containing (for example) `map.miindtraa.com`, then point a CNAME DNS record at `<your-username>.github.io`.

---

## What is inside

`index.html` is fully self-contained. Every image (the NQH logo, both founder portraits, the duo photo, the IPHM accreditation badge, the three book covers) is embedded as base64. There are no build steps, no frameworks, no external scripts, and no CDN dependencies. The only outside request is the Google Fonts stylesheet, and the app falls back to system serif and sans if that fails, so it still works on venue wifi or fully offline.

Nothing is stored, sent or collected. There is no localStorage, no analytics, no backend and no form submission. The first name a participant types stays in browser memory for the length of the session and disappears on refresh. You can say that on stage and it is accurate.

---

## The eight steps

| Step | Screen | What the participant does |
|---|---|---|
| 1 | The Sentence | Completes "I don't understand why I still ______", typed or from ten prompts |
| 2 | The Four Areas | Picks the area that is loudest today from Money, Relationships, Health, Future |
| 3 | The Loop | Maps trigger → emotion → story → response → outcome from the last 30 days |
| 4 | The Body Signal | Three breaths, then taps where the body responds on an interactive body map |
| 5 | The Number | Rates inner intensity 0–10 |
| 6 | The Reset | Ninety-second guided NQH foundation experience with a breathing pacer |
| 7 | The Number Again | Rates it a second time |
| 8 | The Pattern Map | Receives the full personalised read |

Steps 4 and 6 can both be skipped by the participant if they are late joining or not in a position to close their eyes.

---

## How the result is calculated

Four domains are scored from weighted signals: the sentence (chip choice, or keyword matching on typed text), the area they selected, the trigger, the story their mind told them, what they did next, and where their body answered. The area they chose carries the most weight. Scores are compressed before display so the bars read as a real distribution rather than a fake 95%-versus-2% split.

The response they pick also sets a loop signature: avoidance, over-effort, overgiving, control, postponement, withdrawal or overthinking. That signature is named on the result and carries its own paragraph, which is why two people who both land on Money still read different maps.

All four doors are reachable and all four are shown as equally available. The matched one carries the highlight.

---

## Editing it later

The source is assembled from parts in the parent folder and built with `build.sh`, but you do not need any of that. `index.html` is plain readable HTML, CSS and JavaScript in one file. The parts worth knowing:

- The copy blocks live in the `RES`, `STORY`, `DOORS`, `SIG` and `BODY` objects near the top of the `<script>`.
- The chip options live in `SEN_CHIPS`, `AREAS` and `LOOP`.
- The guided reset script and its timings live in the `RESET` array. Each entry is `{cue, sub, d, orb}` where `d` is seconds.
- Brand colours are CSS custom properties in `:root` at the top of the file.
- Every outbound link is a plain `<a href>`. Search for `miindtraa` to find them all.

---

## Compliance notes built in

The app never claims a sensation diagnoses anything, never presents the free experience as proof of permanent healing, never displays a fake attendee counter or fake live chat, and never promises to treat or cure a condition. Health Harmony is framed throughout as a self-care and wellbeing pathway. A medical disclaimer sits above the footer on the result screen. The debrief copy for a number that stays flat or goes up is written to be honest rather than reassuring.

---

**Miindtraa School of Healing & Training**
Neurochakra Quantum Healing™ · IPHM Accredited
Dr. Amaey A. Parekh & Pankaj S. Nikam

---

## Folders in this repository (December 2026)

| Path | What it is |
|---|---|
| `/` | The older seeker Pattern Map exercise described above |
| `/masterclass/` | D2 landing page: NQH™ Action Masterclass, ₹96, live with Dr. Amaey. The ₹96 buttons go to the Miindtraa Academy checkout and keep the ad's UTM tags. Meta pixel events: PageView, D2_ViewPage, D2_CheckoutClick, D2_VideoPlay |
| `/masterclass/media/` | Practitioner clips (compressed copies from the All testimonials NQH Drive folder, consent on file) |
| `/app/` | NQH™ Practice app used live in the masterclass. Starter Pass code unlocks the paid tiles |

The next live run is 17 January 2027. To move the masterclass to a new date:

1. `masterclass/index.html`: edit the `RUN` block at the bottom, then search the file for the old date and update the few static mentions.
2. `masterclass/addons/index.html`: update the class date and the audio date.
3. `app/index.html`: update `runStart`, `tribeFirst` and the dates in `ics()`.
