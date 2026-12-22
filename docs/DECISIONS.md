<!-- SPDX-License-Identifier: MIT -->

# Decisions — Notify (working title, not confirmed)

> The anti-re-ask register. Every question is answered here ONCE. Later chats
> read this file before asking anything. Re-asking a recorded answer is a
> defect. Changing an owner answer is a GATE.
>
> **Status: draft from the plan chat, 2026-12-22.** The direction is chosen. The
> plan is not approved yet (exit gate, batch B). No code, commit, branch or
> repository was created in the plan chat.
> Playbook: AppFlow v1.8 @ `87d1ba2259e7f554efb2045817e03a3f06f3522f`.

## Owner decisions

### Question batch A — answered 2026-12-22

- 2026-12-22 — Which direction? — **Option 1: AI notifications, as the owner
  described.** (Options 2, 3 and 4 were not chosen; reasons in
  `docs/RESEARCH.md`.)
- 2026-12-22 — Who is it for, and should it earn money? — **Only the owner.
  Never on Google Play.** He installs the APK himself. No ads, no payments, no
  store listing.
- 2026-12-22 — Which languages? — **English only**, for the app and the
  notifications.
- 2026-12-22 — When do notifications come in version 1? — **Only at the owner's
  set times.** Start at 13:00 and 21:00, both editable. The "on the phone too
  long" check is not in version 1.
- 2026-12-22 — Time budget? — **No deadline.** Phase by phase, at the owner's
  speed.

### From the owner's own description

From his voice-translated message of 2026-12-22. The original words are kept at
the end of this file so the decoding can be re-checked.

- 2026-12-22 — What is the app? — A small app that **only sends notifications**,
  to help the owner avoid distraction.
- 2026-12-22 — Can the owner customise the notifications? — **Yes.**
- 2026-12-22 — Where do the messages come from? — The app reads screen time in
  the background, sends a report to an **AI API**, and turns the answer into
  notifications.
- 2026-12-22 — How often is the report sent? — **Twice a day, adjustable** ("as
  per requirement").
- 2026-12-22 — Is there a screen for viewing screen time? — **No.**
- 2026-12-22 — Does it block apps? — **No.**
- 2026-12-22 — How big? — **Small** ("not much to create").
- 2026-12-22 — What may the plan chat create? — Plan files only. No repository,
  branch, commit or app code before the exit gate.
- 2026-12-22 — Competitor screenshots? — Private and temporary. Never in GitHub.
  Only clean-room notes are kept.

## Law waivers (owner-approved exceptions to this repo's `rule.md`)

- 2026-12-22 — **Time budget: no deadline** (owner's answer, batch A).
- *Proposed, takes effect only if the owner approves the plan at the exit gate:*
  the playbook's website phase, Play checklist, tester plan, ads and billing are
  skipped, because the app is never published.

## Agent decisions (reversible — object if wrong)

- 2026-12-22 — **Playbook version:** `87d1ba2…` — the launcher's `<SHA>` arrived
  blank, so the registered v1.8 commit was used.
- 2026-12-22 — **Options compared:** four ways to build the owner's own idea,
  not unrelated apps, because the owner brought the idea.
- 2026-12-22 — **AI service:** Groq/OpenAI-compatible format is the research
  starting point, switchable in settings. Free access and model availability are
  not promised; recheck terms/pricing before implementation. Any paid use needs
  explicit owner approval. Evidence and caveats are in `docs/RESEARCH.md`.
- 2026-12-22 — **AI key:** the owner creates it and pastes it only into the app
  on the phone. It is never put in chat, in the code or in this repository.
- 2026-12-22 — **The app does the maths, the AI only writes words.** The app
  fills in every number, so the AI cannot invent one.
- 2026-12-22 — **When the AI cannot be reached,** the app still sends a built-in
  message with the real numbers.
- 2026-12-22 — **What is sent to the AI:** total minutes, times the phone was
  picked up, the top five app names with minutes, the longest stretch, the change
  from the usual day, and the owner's own instruction. Nothing else.
- 2026-12-22 — **Default report times:** 13:00 and 21:00, both editable.
- 2026-12-22 — **No permanent notification** in the status bar.
- 2026-12-22 — **Day Ledger reuse:** adapt its screen-time reader and tests. Do
  not copy its reminder code (two faults, see `docs/RESEARCH.md`).

Added after the owner chose option 1. Reasons and sources are in
`docs/RESEARCH.md`:

- 2026-12-22 — **App for the owner to try:** TimeNudge, from its Play listing.
  Backup: Screen Time Reminder. PravaApp was only read about, because it needs an
  account and Accessibility access.
- 2026-12-22 — **Oldest Android version: 9 (API 28).** Older versions do not
  report screen on and off, so the total would be wrong.
- 2026-12-22 — **Exact notification times.** Android 13+: `USE_EXACT_ALARM`.
  Android 12: `SCHEDULE_EXACT_ALARM`, limited to version 32. Allowed because the
  app is never on Play. If that changes, this must change too.
- 2026-12-22 — **Order of work at each time:** set the next alarm first, then read
  usage, ask the AI, use the built-in message if that fails, and send. Alarms are
  set again after a restart, an app update and a clock or time-zone change.
- 2026-12-22 — **Setup guide in the app:** Usage access (with "Allow restricted
  settings" on Android 15+), notifications, battery "Unrestricted", and the phone
  maker's own switch where one exists.
- 2026-12-22 — **Phone pick-ups** are counted from unlocks, not from app openings.
- 2026-12-22 — **Two buttons:** "show what is sent" and "send one now".
- 2026-12-22 — **Storage:** AndroidX DataStore, no database. Daily totals are saved
  from the first day. The AI key is encrypted with the Android Keystore and kept
  out of logs and backups. AndroidX security-crypto is not used, because Google
  deprecated it.
- 2026-12-22 — **Code structure:** screen → ViewModel → repository, one module, no
  dependency-injection library. UI base: Jetchat from compose-samples.
- 2026-12-22 — **UI reference stack:** A, the playbook default (Vite, Tailwind,
  Konsta UI Material, Lucide). Taken over from PagePulse; reversible before
  Phase 0 design approval. No visual direction or tokens are frozen yet.
- 2026-12-22 — **Comparator screenshots:** clean-room study only. Study reason
  transparency, individual notification controls and calm copy; reject borrowing
  TimeNudge's palette, text, icons, layout or broad analytics. Our app requests
  no Notification access. Owner preferences are not inferred from screenshots.
- 2026-12-22 — **Samsung setup guidance:** optional “Never auto sleeping apps”
  path may be offered for reliability, with version-varying labels; do not call
  it mandatory or promise exact menus. Device evidence is Galaxy A35/Android 16.
- 2026-12-22 — **Plan size:** six proposed phases including bootstrap/reference
  and final readiness, based on small owner-only scope and no deadline; merge
  sub-half-day work rather than create sliver phases.
- 2026-12-22 — **One signing key from the first installable build,** so every new
  APK installs over the last one and settings are kept.
- 2026-12-22 — **No quiet hours and no language setting** in version 1. The owner
  chooses every time himself and wants English only.
- 2026-12-22 — **Personal email addresses stay out of this repository,** because it
  is public. The time-watchdog rule here says "the owner's connected Gmail". The
  address itself appears only in chat.

## Third-party licences (everything shipped)

- Nothing ships yet. Candidates and licences are in the reuse map in
  `docs/RESEARCH.md`.

### Question batch B — answered 2026-12-22

- 2026-12-22 — Plan decision — **Hold**. No implementation or bootstrap is
  authorized.
- 2026-12-22 — Product repository/license — selected **MIT** for this
  repository, but did not explicitly confirm this connected repository as the
  product repo; clarification required before use.
- 2026-12-22 — Git author identity — **204871773+pabi277@users.noreply.github.com**.
- 2026-12-22 — Working name/package ID — owner selected custom, but supplied no
  name or package ID. Unanswered; do not infer or re-ask unless the owner resumes
  and is ready to resolve the gate.

## Open

**Comparator handoff update — 2026-12-22:** the owner supplied 30 screenshots
from TimeNudge and Samsung settings via Drive. They were reviewed as private,
temporary design context; working copies are kept under the gitignored
`design/private-play-reference/`. Device evidence identifies a Samsung Galaxy
A35 5G (SM-A356E), Android 16 build `BP4A.251205.006.A356EXXSADZG2`; model/build
mapping is supported by Samsung's firmware history. Exact One UI version is not
established. The screenshots do not include the owner's written likes/dislikes,
so no personal preference is inferred. Remaining handoff item: one or two lines
on what he liked and what annoyed him, if he chooses to provide them. This is
not another question batch; the exit gate remains the only open batch.

Question batch A and B have been asked. Batch B selected Hold; the repository
confirmation and custom name/package ID remain unresolved. Do not bootstrap or
code. If the owner later resumes, clarify the repo confirmation and request the
missing custom name/package ID once; do not treat the MIT selection alone as
repo confirmation.

## The owner's original words (2026-12-22, voice-translated)

> I want a app that will send me only notification I can customise my
> notification and also it will watch my skin die and I will say to Ai API and it
> will send the report to a part day twice as per requirement then it will give
> some notification it is only for not being distracted and not much to create it
> will be just for no to watch any screen time or block any app just for
> notification

Decoded: "skin die" = screen time. "part day twice" = twice per day. "I will say
to Ai API" is unclear: it can mean the app reports to the AI, or the owner gives
the AI an instruction or key. The plan covers all three. The decoding was shown to
the owner with batch A on 2026-12-22. He picked "AI notifications, as I described"
and corrected nothing.
