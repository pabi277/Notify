<!-- SPDX-License-Identifier: MIT -->

# Research — Notify (working title, not confirmed)

> **Status: draft from the plan chat.** Direction chosen on 2026-12-22: option 1,
> AI notifications, for the owner only. Open: the owner's notes from the
> comparison app, then the exit gate.
> Everything below was checked on **2026-12-22** unless another date is given.
> Play pages were read for India (`gl=IN`, English). Search order is not a store
> rank and is not used as one.
> Playbook: AppFlow v1.8 @ `87d1ba2259e7f554efb2045817e03a3f06f3522f`.

## The idea

A small app that only sends notifications. It reads screen time in the
background, sends a short report to an AI twice a day (adjustable), and turns the
answer into notifications the owner can customise. No app blocking. No screen for
viewing screen time.

## Niche verdict line

`Demand: people use screen-time reminder apps, but new ones stay small (5+ to
10K+ downloads). That is not decisive here, because the app is for one person;
staleness: rivals are active, most were updated in the last three months;
complaints: wrong totals, apps that stop working in the background, paywalls, too
much access to data; owner advantage: he is the daily user and already has a
tested screen-time reader. Decision: build it for the owner only, and keep it only
if the 14-day test passes.`

## Options compared

The owner brought the idea, so these are four ways to build it, not four
unrelated apps. He chose option 1 on 2026-12-22.

| Option | Target user and painful job | Evidence | Competition | New work | Main risk | Result |
|---|---|---|---|---|---|---|
| **1. AI notifications, as described** | Someone who scrolls without noticing and ignores the same old reminder | [Search: "AI screen time coach"](https://play.google.com/store/search?q=AI%20screen%20time%20coach&c=apps&hl=en&gl=IN) | PravaApp 50+ is the nearest. LOCKR 10K+, Savio 1K+ and Memento Mode 10+ block or interrupt apps | AI call, notifications, settings. Screen-time reader is reused | Needs an AI key and internet; a usage summary leaves the phone | **Chosen** |
| **2. Same notifications, no AI** | Same person, but nothing may leave the phone | [Search: "screen time reminder notification"](https://play.google.com/store/search?q=screen%20time%20reminder%20notification&c=apps&hl=en&gl=IN) | Screen Time Reminder 10K+, AppClock 100+, TimeNudge 10+, Doom Me 10+ | Option 1 minus the AI | Already done by others; fixed messages may get boring | Rejected |
| **3. Add AI to Day Ledger** | The owner only | No store search: Day Ledger is a private-use app | None that matters | Least: only the AI part | Keeps the charts and blocking the owner does not want; ends its "no internet" promise | Rejected |
| **4. AI inside the phone** | Same as 1, with full privacy | [Search: "AI screen time coach"](https://play.google.com/store/search?q=AI%20screen%20time%20coach&c=apps&hl=en&gl=IN); [PhoneMind's website](https://phonemindapp.site/) says its AI runs on the phone | PhoneMind, 218 downloads ([chrome-stats](https://chrome-stats.com/d/co.ltdev.phonemind)) | Most: model download and speed work | Google's built-in phone AI runs only on [listed phones](https://developers.google.com/ml-kit/genai) and may refuse to run in the background; the other way is a ~0.6 GB model download | Rejected |

### The chosen option in detail

- Owner's real advantage: daily user and tester; the screen-time reader exists
  and was measured on his phone; his PagePulse repo already has a working build
  pipeline.
- Version 1: guided setup, editable notification times, tone, own instruction,
  on/off, a "send one now" button, and a list of past messages. English only.
  If the AI cannot be reached, a built-in message with the real numbers is sent.
- Privacy risk: medium. App names and minutes go to an AI company twice a day.
  The app shows exactly what is sent before the first send.
- Money: none. Never on Google Play, no ads, no payments (owner, 2026-12-22).

### Why the others were not chosen

- **2, no AI:** the owner asked for AI-written messages. Its built-in messages
  live on as option 1's backup, so nothing is lost.
- **3, inside Day Ledger:** Day Ledger is documented as offline with no internet
  permission, and it has the charts and blocking he does not want here.
- **4, AI inside the phone:** Google says its built-in phone AI is for apps open
  on screen, and background calls
  [may be blocked](https://developers.google.com/ml-kit/genai#background-usage).
  This app works in the background.

## Closest Play apps to the chosen idea

Checked 2026-12-22, India. These three are for studying behaviour, not looks.

| App | Why it is close | What it does | Review signals seen | Use for this plan |
|---|---|---|---|---|
| [TimeNudge](https://play.google.com/store/apps/details?id=com.klglobal.timenudge&hl=en&gl=IN) | Screen time in, gentle notification out, no blocking | Notifies when a session runs long, or at 80 % or 100 % of a daily goal or app limit; "keep going" or "stop here"; each kind can be [switched off](https://timenudge.klglobaltech.in/); shows why a nudge was sent; says nudges [can be a few minutes late](https://timenudge.klglobaltech.in/support.html) | 7 reviews, all five stars, all from 6–14 October: praise for the nudges and simplicity. Too few and too close together to prove much | **Recommended to try.** Every feature free, no account, no internet permission |
| [Screen Time Reminder](https://play.google.com/store/apps/details?id=sk.lukask.screentimereminder&hl=en&gl=IN) | The most used pure reminder found | Repeats a reminder after a set time on the phone; also limits and blocking | Rated 3.1. [Visible reviews](https://chrome-stats.com/d/sk.lukask.screentimereminder/reviews) praise that it nudges without forcing and collects no data; one user will uninstall because of its permanent notification | Backup if TimeNudge does not install |
| [PravaApp](https://play.google.com/store/apps/details?id=com.redpill.client.android&hl=en&gl=IN) | The only one found with AI coaching, nudges and no forced blocking | An "Attention Coach" with [five personalities](https://prava.app/) comments on your day; "Smart Nudge" when attention drifts; blocking only if you turn it on | [One review](https://chrome-stats.com/d/com.redpill.client.android/reviews), five stars | Read about only. It needs an account and Accessibility access, and its [data safety page](https://play.google.com/store/apps/datasafety?id=com.redpill.client.android&hl=en&gl=IN) lists app activity as collected and shared |

**Correction to the first draft.** It said no listing combined AI messages about
screen time with no blocking. A later web search turned up PravaApp, which comes
close. It works in real time, needs an account and uploads activity. What the
owner asked for is still different: his own times, his own words, his own AI key,
no account.

**Behaviours worth copying as ideas** (own words and own design only): say the
number first, then one suggestion · let each notification be switched off alone ·
explain why it was sent · never lock anything · let the user pick the voice.

**Behaviours to avoid:** a permanent notification · a reminder that repeats every
minute · an account.

**Limits:** no app was installed by the agent. Descriptions are the developers' own
claims. The owner's screenshots and notes are the next evidence.

## Play listings opened (India, 2026-12-22)

Ratings come from the India search pages. "—" means no rating was seen there.
YourHour's update date is from AppBrain.

| App | Downloads | Rating | Updated | What the listing says |
|---|---|---|---|---|
| [LOCKR](https://play.google.com/store/apps/details?id=com.lockr.mobile&hl=en&gl=IN) | 10K+ | 4.8 | 2026-12-08 | AI coach decides if you may open a blocked app; subscription |
| [Savio](https://play.google.com/store/apps/details?id=com.expandtimes.controlplus&hl=en&gl=IN) | 1K+ | — | 2026-12-16 | AI coach with daily reflections; blocks Reels and apps; Accessibility and VPN |
| [Memento Mode](https://play.google.com/store/apps/details?id=com.mementomode.memento_mode&hl=en&gl=IN) | 10+ | — | 2026-12-20 | AI coach steps in when you open an app; Accessibility; shares app activity |
| [Roast My Phone](https://play.google.com/store/apps/details?id=com.fancyrobot.roasted&hl=en&gl=IN) | 50+ | — | 2026-06-18 | Turns usage into jokes to share; no blocking; notifications not mentioned |
| [Roastio](https://play.google.com/store/apps/details?id=com.roastio.app&hl=en&gl=IN) | 50+ | — | 2026-12-19 | AI judge for habits, not for screen time |
| [Screen Time Reminder](https://play.google.com/store/apps/details?id=sk.lukask.screentimereminder&hl=en&gl=IN) | 10K+ | 3.1 | 2026-11-23 | Reminder after a set time; also limits and blocking; no data collected |
| [TimeNudge](https://play.google.com/store/apps/details?id=com.klglobal.timenudge&hl=en&gl=IN) | 10+ | — | 2026-10-12 | "Nudges, not blocks"; charts; no internet; free; Indian developer |
| [Doom Me](https://play.google.com/store/apps/details?id=com.doomme&hl=en&gl=IN) | 10+ | — | 2026-09-30 | 54 voices, sent as notifications; no AI; one-time unlock. Says it works without internet, but chrome-stats lists an internet permission |
| [AppClock](https://play.google.com/store/apps/details?id=com.arigatouapps.app_usage_notifier&hl=en&gl=IN) | 100+ | — | 2026-09-25 | Notification every 1–60 minutes or at a limit; permanent notification |
| [Screen Time (M. Fisch)](https://play.google.com/store/apps/details?id=de.markusfisch.android.screentime&hl=en&gl=IN) | 50K+ | — | 2026-11-10 | Total in a permanent notification; open source |
| [Intenty](https://play.google.com/store/apps/details?id=com.actureunlock&hl=en&gl=IN) | 50K+ | 4.4 | 2026-01-10 | Asks a question at every unlock; custom prompts; all local |
| [Nudge: Stop Doomscrolling](https://play.google.com/store/apps/details?id=com.polyhistor.nudge&hl=en&gl=IN) | 500+ | — | 2026-10-08 | Makes scrolling harder; Accessibility |
| [ScrollSmack](https://play.google.com/store/apps/details?id=com.scrollsmack.app&hl=en&gl=IN) | 10+ | — | 2026-10-09 | Full-screen roast; no internet |
| [ProdZen](https://play.google.com/store/apps/details?id=com.viz.prodzen&hl=en&gl=IN) | 100+ | 4.8 | 2026-10-05 | Pause before opening an app; Accessibility |
| [Regain (Unikwork)](https://play.google.com/store/apps/details?id=com.ai.screentime.control.regainapp&hl=en&gl=IN) | 10K+ | 4.6 | 2026-11-25 | Blocker; no AI described |
| [Screen Time Monitor](https://play.google.com/store/apps/details?id=com.appusage.monitor&hl=en&gl=IN) | 50K+ | — | 2026-08-05 | Tracker with daily usage notifications; Indian developer |
| [Screen Time Machine](https://play.google.com/store/apps/details?id=com.screentimemachine.app&hl=en&gl=IN) | 100+ | — | 2026-10-02 | Blocker opened by brain games |
| [YourHour](https://play.google.com/store/apps/details?id=com.mindefy.phoneaddiction.mobilepe&hl=en&gl=IN) | 1M+ | 4.4 | 2026-12-15 | Tracker and blocker; ads |
| [StayFree](https://play.google.com/store/apps/details?id=com.burockgames.timeclocker&hl=en&gl=IN) | 10M+ | 4.6 | 2026-12-19 | Tracker and blocker; free, no ads |
| [Digital Wellbeing](https://play.google.com/store/apps/details?id=com.google.android.apps.wellbeing&hl=en&gl=IN) | 10B+ | — | 2026-12-10 | Built into Android |
| [PravaApp](https://play.google.com/store/apps/details?id=com.redpill.client.android&hl=en&gl=IN) | 50+ | — | 2026-11-16 | AI coach with nudges; blocking is optional; account, Accessibility |
| [AI Phone Usage Coach](https://play.google.com/store/apps/details?id=com.uikey.aiphoneusagecoach&hl=en&gl=IN) | 5+ | — | 2025-12-12 | Insights from what you type in yourself, "no background monitoring"; ads, subscription |
| [Wellbeing AI](https://play.google.com/store/apps/details?id=com.saqlain.wellbeing&hl=en&gl=IN) | 10+ | — | 2026-06-06 | AI wellbeing score; optional tracking and reminders |
| [Screen AI](https://play.google.com/store/apps/details?id=com.screenai.helloworld&hl=en&gl=IN) | 1K+ | — | 2026-01-13 | Habit and screen-time streaks; Accessibility; no AI messages described |
| [PHONE-COACH](https://play.google.com/store/apps/details?id=com.mycompany.phonecoach&hl=en&gl=IN) | 100+ | — | 2025-04-28 | Tracker with challenges and app lock |

Two more could not be opened on Play. PhoneMind's page failed to load, and App
Usage AI is marked
[removed](https://chrome-stats.com/d/com.smart.aiappusage.alert.reminder).

**Observed:** of these 25 listings, only PravaApp describes AI coaching that
reaches you as nudges, without forced blocking. Wellbeing AI has an AI score and
optional reminders, but does not say the AI writes them. **Inference:** the mix is
uncommon, not unique.

**Size check:** AppBrain estimates about 14,000 installs in total and 710 in the
last 30 days for [Screen Time Reminder](https://www.appbrain.com/app/screen-time-reminder/sk.lukask.screentimereminder),
on Play since October 2025. That is the closest thing to a realistic yardstick.

**Something to watch:** Google is testing "Weekly Insights" in Digital Wellbeing, a
weekly notification with a recap and a link to Gemini. It was found in a test
version and [has no release date](https://www.androidauthority.com/google-digital-wellbeing-weekly-insights-apk-teardown-3732858/)
(2026-11-09). If it arrives, it may do part of this job for free.

## Negative reviews actually read

**Limit:** the brief asked for ten one-star reviews per app. Public pages do not
allow it. Play shows about three reviews, chrome-stats shows the ten newest and
charges for the rest, and most close rivals have fewer than ten reviews in total.
18 one-star reviews were read. Reviewer names are left out on purpose.

| App | One-star reviews read | What they say |
|---|---|---|
| [YourHour](https://chrome-stats.com/d/com.mindefy.phoneaddiction.mobilepe/reviews) | 5 ([3 on AppBrain](https://www.appbrain.com/app/yourhour-screen-time-control/com.mindefy.phoneaddiction.mobilepe)) | "stop monitoring"; counts calls with the screen dark as screen time; notification no longer updates; paid features unreliable; no strict lock |
| [Intenty](https://chrome-stats.com/d/com.actureunlock/reviews) | 3 | On OnePlus phones it works only while open: "the moment you close, this stops working" |
| [ActionDash](https://chrome-stats.com/d/com.actiondash.playstore/reviews) | 3 | "not accurate at all"; adds hours for no reason; asks for too much access |
| [LOCKR](https://chrome-stats.com/d/com.lockr.mobile/reviews) | 2 | Paywall before you can try it; the AI coach accepts any excuse |
| [Regain](https://chrome-stats.com/d/com.ai.screentime.control.regainapp/reviews) | 2 | Charged ₹999 after a "free trial"; one is only an insult |
| [Digital Wellbeing](https://chrome-stats.com/d/com.google.android.apps.wellbeing/reviews) | 2 | "spy ware"; did not ask for it |
| [PHONE-COACH](https://chrome-stats.com/d/com.mycompany.phonecoach/reviews) | 1 | Does not trust the developer with phone data |
| Savio, Memento Mode, Screen Time Reminder | 0 visible | A 3-star review of Screen Time Reminder dislikes its [permanent notification](https://chrome-stats.com/d/sk.lukask.screentimereminder/reviews) |
| TimeNudge, PravaApp | 0 | Only five-star reviews exist |
| Doom Me, AI Phone Usage Coach | 0 | No reviews exist yet |

### What this means for the app

1. **It must keep working when closed.** This is the top complaint.
2. **Numbers must match the phone's own.** Screen-off time must never count.
3. **Say exactly what leaves the phone,** and ask for few permissions.
4. **No permanent notification.**
5. **No free trial that turns into a charge.**

## Platform facts that shape the app

- **Oldest Android version: 9 (API 28).** The reused reader counts only while the
  screen is on, and Android reports
  [screen on, screen off and unlock](https://developer.android.com/reference/android/app/usage/UsageEvents.Event)
  only from version 9. On an older phone the total would be zero.
- **Android can put rarely opened apps to sleep.** A "rare" app gets one alarm an
  hour and no background internet; a "restricted" app gets
  [one alarm a day and no internet](https://developer.android.com/topic/performance/power/power-details).
  From Android 13 an app can become restricted after
  [8 days without use](https://developer.android.com/topic/performance/appstandby).
  A notification-only app is exactly this case. Three things protect it:
  1. Battery set to "Unrestricted". This also keeps its internet on, except in
     Data Saver mode.
  2. The exact-alarm permission `USE_EXACT_ALARM` (next point). In Android's own
     code, an app that holds it
     [stays in the "working set" group or better](https://github.com/aosp-mirror/platform_frameworks_base/blob/fecf84c2b43eb90c29d69e9289cf4f5efbe2c3d8/apex/jobscheduler/service/java/com/android/server/usage/AppStandbyController.java#L1511-L1514),
     so it never becomes "rare". Phone makers can change this.
  3. Opening one of its notifications, which counts as use.
- **Exact times cost nothing here.** From Android 13, `USE_EXACT_ALARM` is
  [granted at install and cannot be switched off](https://developer.android.com/develop/background-work/services/alarms).
  Google Play allows it only for alarm and calendar apps. This app is never on
  Play, so it may use it. If that ever changes, this permission must go. Without
  it, an ordinary alarm arrives within one hour on Android 12+, unless battery
  saving delays it.
- **Deep sleep (Doze)** cuts the internet only while the phone lies still,
  unplugged, with the screen off
  ([Android docs](https://developer.android.com/training/monitoring-device-state/doze-standby)).
  "Unrestricted" lifts this for the app.
- **Phone makers add their own limits** (community site, not official). Samsung can
  stop an app that was not used for 3 days unless it is under
  ["Never sleeping apps"](https://dontkillmyapp.com/samsung). vivo also needs
  [Autostart](https://dontkillmyapp.com/vivo) switched on.
- **Apps installed from an APK file need one more step.** From Android 15, Usage
  access is refused at first. The way through is: try to switch it on, get
  refused, then App info → ⋮ → "Allow restricted settings"
  ([Google](https://support.google.com/android/answer/12623953?hl=en),
  [Android Authority](https://www.androidauthority.com/android-15-restricted-settings-sideloading-3481098/)).
  The menu item [appears only after a refusal](https://www.prosamik.com/blogs/fix-android-restricted-setting-accessibility-sideloaded-app).
- **App names without a sensitive permission.** A `<queries>` entry for launchable
  apps is enough; [`QUERY_ALL_PACKAGES`](https://developer.android.com/training/package-visibility/declaring)
  is not needed.
- **History is short.** Android keeps detailed usage only
  ["a few days"](https://developer.android.com/reference/android/app/usage/UsageStatsManager),
  about seven according to [Reclaim](https://github.com/Musaddiq625/reclaim). So the
  app must save daily totals itself, starting with the days before install. The
  test needs them. Unconfirmed: TimeNudge's
  [support page](https://timenudge.klglobaltech.in/support.html) says time from
  before access was allowed cannot be read. The first phase that reads usage must
  check this on the owner's phone.
- **After a restart,** usage data cannot be read until the first unlock (Android
  11+). Time between a shutdown and the next start must not be counted.
- **Installing outside Play:** Google extends
  [developer verification](https://developer.android.com/developer-verification)
  worldwide in 2027. A free
  [limited distribution account](https://developer.android.com/developer-verification/guides/limited-distribution)
  covers personal apps on up to 50 devices, with no government ID. Nothing to do
  now; checked again in the last phase.

## Hosted service review — the AI

Need: the owner asked for an AI API. Use is about 2 requests a day.

| Service | Free plan | What happens to the text | Conditions | View |
|---|---|---|---|---|
| **Groq** | [No card](https://console.groq.com/docs/billing-faqs). [10 requests a minute, 100 a day, 200,000 tokens a day](https://console.groq.com/docs/rate-limits) | [Not kept by default](https://console.groq.com/docs/your-data); may be logged up to 30 days for faults or abuse, and this can be switched off. [Not allowed for training](https://console.groq.com/docs/legal/services-agreement) without permission | 18 or older. For developers, "not for consumer use" | **Start here** |
| **Google Gemini** | [Some models free](https://ai.google.dev/gemini-api/docs/pricing); daily limits shown only inside the account | On the free plan Google may use it to improve products, and [people may read it](https://ai.google.dev/gemini-api/terms). Google says not to send personal information | 18 or older, and not for apps likely to be used by under-18s. Not for consumer use | Only on a paid plan |
| **OpenRouter** | [50 requests a day](https://openrouter.ai/docs/faq) on free models | Depends on the company behind each model; some may train on it | Terms not checked in full | Backup |

Groq [cut its free limits](https://klymentiev.com/blog/groq-pricing) on
2026-12-14, so free plans can change. No key goes in the code: anyone could take
it out of the APK.

**How the app talks to it** (for phase 3):

- All three accept the same request format, so switching is a settings change:
  [Groq](https://console.groq.com/docs/openai) `https://api.groq.com/openai/v1`,
  [Gemini](https://ai.google.dev/gemini-api/docs/openai)
  `https://generativelanguage.googleapis.com/v1beta/openai/`,
  [OpenRouter](https://openrouter.ai/docs/quickstart) `https://openrouter.ai/api/v1`.
- First model: `openai/gpt-oss-20b` on Groq. It is on the free plan, with
  [8,000 tokens a minute](https://console.groq.com/docs/rate-limits). It "thinks"
  before answering, so
  [`reasoning_effort: low`](https://console.groq.com/docs/reasoning) keeps it quick.
- Groq can [guarantee the shape of the answer](https://console.groq.com/docs/structured-outputs)
  on this model, so the app gets a title and a text every time, or a clear error.
- OpenRouter: leave out the optional `HTTP-Referer` header. It creates a public
  page for the app.

## Owner's comparator evidence (private screenshots reviewed 2026-12-22)

The owner supplied 30 TimeNudge/Samsung screenshots in the Drive `Notify` folder. They were reviewed as temporary private context; no image or crop is in Git. His written likes/dislikes were **not** supplied, so none are attributed to him.

Clean-room observations from the screens: TimeNudge presents screen time and a goal as concise cards; gives a short notification with a comparison and a warm, non-commanding line; keeps a nudge history with a “Why this nudge?” explanation; allows independent switches for nudge types, frequency, quiet hours, and notification settings; explains permissions and what data is/isn't read; offers an optional notification-access feature with its own privacy explanation. The screenshots also show extensive analytics, app lists, focus mode, budgets, categories, challenges, scores, trends, history, and cleanup suggestions. These are comparator features, **not** proposed features here. Do not reproduce its teal visual identity, text, icons, layout, score, or feature breadth. For this small app, study only clear reason/explanation, honest privacy copy, independent notification controls, and calm non-shaming tone. The app itself will not request Notification access.

**Provider/model recheck for implementation:** Groq's supported-model page checked 2026-12-22 lists `openai/gpt-oss-20b` with published token prices, while the free-tier limits reviewed earlier in this research may not establish that this model is free for this owner today. Treat Groq/model as a reversible starting point, not a promise of free availability; verify the current account terms and pricing before wiring it, and do not incur paid use without a fresh owner gate. [Groq supported models](https://console.groq.com/docs/models) · [model deprecations](https://console.groq.com/docs/deprecations).

The screenshots' EXIF build string is `Android BP4A.251205.006.A356EXXSADZG2`; the firmware suffix maps to Samsung model SM-A356E (Galaxy A35 5G), and Samsung's device-support page identifies that build as Android 16: [Samsung firmware / update history](https://doc.samsungmobile.com/SM-A356E/029619240319/eng.html), checked 2026-12-22. The build prefix is consistent with Android 16. The screenshots visibly use One UI. Exact One UI version not established by the screenshots, so not asserted. Phone model and OS are identified from the image metadata/build and public firmware mapping, not a written owner statement.

For setup copy, Samsung documents `Settings → Battery → Background usage limits → Never auto sleeping apps → + → select app → Add`; names can vary by software build: [Samsung battery help](https://www.samsung.com/us/support/answer/ANS10002534/), checked 2026-12-22. Samsung advises Unrestricted per-app battery use only where needed; present it as an optional reliability aid, not a mandatory permission. Sideloaded-app restricted settings on Android 15+ can require an explicit trust step; retain the existing Usage access setup guidance and explain only if the phone actually blocks it. The comparator screenshots show its own setup, but do not prove the owner's preferences.


Licence and activity checked 2026-12-22. DEPEND = use as a library, ADAPT = copy
and change, STUDY = learn from it and copy nothing, BUILD = write it ourselves.

| Capability | Candidate | Licence | Activity | Verdict | Why |
|---|---|---|---|---|---|
| App skeleton | AppFlow `templates/native-android/`, with the build fixes already made in [PagePulse](https://github.com/pabi277/PagePulse) | MIT (owner's) | 2026-12-21 | **ADAPT** | Same tool versions; PagePulse builds are green, 3.1 minutes at the median |
| Code structure | Screen → ViewModel → repository, one module, no dependency-injection library | — | — | **BUILD** | PagePulse works this way; five small screens do not need Hilt or Koin |
| UI base (one) | [Jetchat](https://github.com/android/compose-samples/tree/main/Jetchat) from compose-samples | Apache-2.0 | 2026-12-03 (latest commit in Jetchat); repository pushed 2026-12-21 | **ADAPT** | Smallest sample with Material 3, text input, keyboard handling and edge-to-edge screens. Its chat, profile and emoji parts are not used |
| UI reference site | PagePulse `design/reference/` (Vite, React, Tailwind, Konsta UI, Lucide) | MIT (owner's) | 2026-12-21 | **ADAPT** | Reference stack A already set up |
| Screen-time reader | [Day Ledger](https://github.com/pabi277/Personal-ueses-app): `ScreenTimeAggregator.kt`, `SystemPackageRules.kt` and their 22 tests | MIT (owner's) | 2026-10-23 | **ADAPT** | Measured 2 h 47 m against Digital Wellbeing's 2 h 54 m (−4.0 %) on the owner's phone, 2026-10-23. Its `pickups` counts app openings, not unlocks, so unlocks are counted separately |
| Reading events, permission check, home and dialer lookup | Day Ledger: parts of `UsageRepository.kt` | MIT (owner's) | 2026-10-23 | **ADAPT** | Only these parts; the rest is tied to its database |
| Reminder code | Day Ledger: `NotificationRepository.kt`, `ScheduledNotificationReceiver.kt` | MIT (owner's) | 2026-10-23 | **STUDY**, then BUILD | Two faults, see below; it has no tests |
| Same idea for fitness | [daily-coach](https://github.com/conor2803/daily-coach) | None | 2026-10-30 | **STUDY** | Two AI check-ins a day turned into notifications. No licence, so nothing may be copied |
| Alarms and notifications | Android's own `AlarmManager` and `NotificationManager` | — | — | **BUILD** | About one class each; no library needed |
| Background work | AndroidX WorkManager 2.12.0 | Apache-2.0 | Used in PagePulse | **DEPEND** | Android's advice for work started by an alarm |
| Settings, history and log | [AndroidX DataStore](https://developer.android.com/jetpack/androidx/releases/datastore) 1.3.0 | Apache-2.0 | 2026-12-16 | **DEPEND** | Small lists; no database needed |
| Safe storage of the AI key | [AndroidX security-crypto](https://developer.android.com/jetpack/androidx/releases/security#security-crypto) | Apache-2.0 | 2025-07-30 | **REJECT**, then BUILD | Google deprecated all of it in favour of the Android Keystore. A small helper on the Keystore replaces it |
| AI request | [OkHttp](https://github.com/lysine-dev/okhttp) 5.5.1 | Apache-2.0 | 2026-12-21 | **DEPEND** | Comes with a fake server for tests without a phone |
| JSON | [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization) 1.13.0 | Apache-2.0 | 2026-12-21 | **DEPEND** | Already used in PagePulse |
| Screen pictures in tests | [Roborazzi](https://github.com/takahirom/roborazzi) 1.82.0 with [Robolectric](https://github.com/robolectric/robolectric) 4.18.1 | Apache-2.0, MIT | 2026-12-22, 2026-12-21 | **DEPEND** | Already working in PagePulse |
| Build pipeline | PagePulse `ci-build.yml` and `scripts/security-scan.sh` | MIT (owner's) | 2026-12-21 | **ADAPT** | Leave out two steps: the screenshot commit (it contains a personal email address) and the rolling GitHub release |
| One signing key | Day Ledger `ci-build.yml` signing steps | MIT (owner's) | 2026-10-23 | **ADAPT** | PagePulse does not sign its test APKs with a fixed key, and each APK must install over the last one |
| AI message design | [Reclaim](https://github.com/Musaddiq625/reclaim) | MIT | 2026-12-02 | **STUDY** | "Every stat is computed in Dart, never by the model"; Flutter, so no code fits |
| Screen on/off timing | [ScreenTime](https://github.com/markusfisch/ScreenTime) | Unlicense | 2026-10-30 | **STUDY** | Second opinion on edge cases |
| Google's old Android AI library | [deprecated-generative-ai-android](https://github.com/google-gemini/deprecated-generative-ai-android) | Apache-2.0 | Archived | **REJECT** | Archived by Google |
| Wellbeing apps | [Mindful](https://github.com/akaMrNagar/Mindful), [Zenith](https://github.com/1372Slash/Zenith) | GPL-2.0, GPL-3.0 | 2025-08, 2026-12 | **REJECT** for code | GPL code cannot go into an MIT app; behaviour may be studied |
| Ads and billing | None | — | — | **REJECT** | Never on Play, no money (owner, 2026-12-22) |

**The two Day Ledger faults** (found by reading the code; not run on a phone):

1. `ScheduledNotificationReceiver.kt:20` sends the template as it is. The default
   21:00 summary would show the literal text `{total}`, `{waste}` and `{earned}`.
2. `ScheduledNotificationReceiver.kt:20-22` sets the next alarm only after a
   notification was shown. If quiet hours, the daily limit or the off switch stops
   one, the next is not set until the app is opened or the phone restarts.

## Chosen direction

**Option 1, AI notifications as the owner described** (his answer, 2026-12-22).
For him only, never on Google Play, English only, notifications only at his set
times, no deadline.

## Rejected, and why

- **Options 2, 3 and 4:** see "Why the others were not chosen".
- **Google Play version:** the owner said never. The Play rules, the tester plan
  and the Play kill test from the first draft no longer apply.
- **Permanent notification with a live timer:** a reviewer says he will uninstall
  a rival for it (2026-06-15), and it goes against "not being distracted".
- **An AI key built into the app:** it can be taken out of the APK and used by
  strangers at the owner's cost.
- **Google's built-in phone AI:** background calls may be blocked, and this app
  only works in the background.
- **Gemini's free plan for this data:** Google itself says not to send personal
  information on it.
- **Quiet hours:** not needed, because every notification has a time the owner
  chose.
- **Language choice:** the owner wants English only.

## Kill test (written before any result)

14 days on the owner's phone, two notifications a day:

- **K1 Right numbers:** on 3 days, the app's total is within 10 % of Digital
  Wellbeing.
- **K2 Arrives:** at least 25 of 28 notifications arrive within 60 minutes of
  their set time, without opening the app.
- **K3 Helps:** average daily screen time is at least 10 % lower than in the 7
  days before install. If the phone gives the app no history from before install,
  the app first measures 7 days with notifications off, and those are the
  comparison.
- **K4 Not annoying:** on day 14 the notifications are still switched on and the
  owner wants to keep them.

If K1 or K2 fails: one repair round, then repeat the 14 days. If K3 or K4 fails
after one change of wording or times: stop. These numbers may change before
results exist, never after.

The app has no screen for viewing screen time, so the result comes from a "Copy
test report" button in the message log.

## Sources checked

All on 2026-12-22. Listing, review, terms and policy links are in the sections
above. Play searches (India, English):

- [screen time reminder notification](https://play.google.com/store/search?q=screen%20time%20reminder%20notification&c=apps&hl=en&gl=IN)
- [AI screen time coach](https://play.google.com/store/search?q=AI%20screen%20time%20coach&c=apps&hl=en&gl=IN)
- [phone usage AI notification nudge](https://play.google.com/store/search?q=phone%20usage%20AI%20notification%20nudge&c=apps&hl=en&gl=IN)
- [roast my screen time AI](https://play.google.com/store/search?q=roast%20my%20screen%20time%20AI&c=apps&hl=en&gl=IN)
- [custom notification reminder stay focused](https://play.google.com/store/search?q=custom%20notification%20reminder%20stay%20focused&c=apps&hl=en&gl=IN)
- [phone usage report notification daily](https://play.google.com/store/search?q=phone%20usage%20report%20notification%20daily&c=apps&hl=en&gl=IN)
- [AI screen time notification](https://play.google.com/store/search?q=AI%20screen%20time%20notification&c=apps&hl=en&gl=IN)
- [daily screen time report notification](https://play.google.com/store/search?q=daily%20screen%20time%20report%20notification&c=apps&hl=en&gl=IN)
- [AI phone usage coach](https://play.google.com/store/search?q=AI%20phone%20usage%20coach&c=apps&hl=en&gl=IN)
- [screen time reminder notification no blocking](https://play.google.com/store/search?q=screen%20time%20reminder%20notification%20no%20blocking&c=apps&hl=en&gl=IN)
- [AI daily screen time summary notification](https://play.google.com/store/search?q=AI%20daily%20screen%20time%20summary%20notification&c=apps&hl=en&gl=IN)
- [AI digital wellbeing coach app usage insights](https://play.google.com/store/search?q=AI%20digital%20wellbeing%20coach%20app%20usage%20insights&c=apps&hl=en&gl=IN)
- [AI nudges screen time without blocking](https://play.google.com/store/search?q=AI%20nudges%20screen%20time%20without%20blocking&c=apps&hl=en&gl=IN)

Not checked: whether any rival's AI works as its listing says. No app was
installed.
