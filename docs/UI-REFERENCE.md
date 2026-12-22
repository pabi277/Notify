<!-- SPDX-License-Identifier: MIT -->

# UI reference — Notify (working title; not approved)

> Design specification only. The disposable app-specific reference site is a Phase 0 deliverable; this plan chat does not build it. No app UI beyond the hello screen until its screens are approved in chat and tokens are frozen. Competitor material is temporary/private; only these clean-room notes remain in Git.

## Reference

- Stack: **Option A — Vite + Tailwind + Konsta UI (Material theme) + Lucide**. AppFlow v1.8 default; carried forward from PagePulse. Reversible on objection before the Phase 0 design approval; the design direction itself is an owner gate.
- Location: `design/reference/` (disposable; never in APK).
- Preview: Phase 0 live preview on phone-shaped 390×844 CSS viewport; not built in this plan chat.
- Visual direction: agent decision pending the owner's explicit design approval. Recommended draft: quiet, legible, uncluttered, restrained neutral surfaces with one calm accent; system light/dark support; warm, non-shaming notification language. No competitor palette or distinctive composition copied.
- Owner-provided design direction: none beyond “notifications only” and editable notification. No captured good-CSS sites or owner-generated mockups received.

## Play Store comparables — behavior research only

| App / India Play listing + search phrase | Checked (UTC) | Visible evidence & limitations | Owner used it? |
|---|---|---|---|
| [TimeNudge](https://play.google.com/store/apps/details?id=com.klglobal.timenudge&hl=en&gl=IN), “screen time reminder notification” | 2026-12-22 | Owner provided 30 screenshots via Drive. No public rank claim. Screens show goal nudges, type toggles, reason/history, privacy explanation; screenshots alone do not establish his preferences. | Yes; private screenshots supplied. Personal likes/dislikes not supplied. |
| [Screen Time Reminder](https://play.google.com/store/apps/details?id=sk.lukask.screentimereminder&hl=en&gl=IN), same search | 2026-12-22 | Backup comparator from listing/review research in `docs/RESEARCH.md`; not personally tried in evidence received. | No evidence |
| [PravaApp](https://play.google.com/store/apps/details?id=com.redpill.client.android&hl=en&gl=IN), “AI screen time coach” | 2026-12-22 | Listing/research only; AI coach and nudges, account/Accessibility noted in `docs/RESEARCH.md`. | No; read about only |

- Temporary evidence: 30 owner screenshots arrived from Drive. Kept in the gitignored workspace directory `design/private-play-reference/`, with local mode 700; no screenshot, crop, filename, or personal image metadata is tracked. The owner originals were not changed. Keep workspace copies until all app UI phases are complete and approved, then remove the local copies; do not delete Drive originals. Git defensive excludes also cover `design/private-play-reference/` and `google_drive/`.
- Clean-room notes, reviewed 2026-12-22: observed comparator behaviors include clear reason for a nudge, nudge history, individually switchable nudge types, calm copy, and a plain-language privacy/permission explanation. TimeNudge also has a much broader analytics suite, app lists, charts, focus mode, budgets, category editing, challenges and cleanup suggestions; these are explicitly **out of scope**. Do not reuse its copy, teal/green identity, icons, assets, or distinctive screen composition. Our app requests no Notification access. See `docs/RESEARCH.md` for the detailed dated observation.
- Phone evidence from screenshot EXIF/build: Samsung SM-A356E (Galaxy A35 5G), Android 16 build `BP4A.251205.006.A356EXXSADZG2`; model/OS inferred from metadata plus Samsung firmware listing, not a written model statement. Exact One UI version is not asserted. Samsung documents the optional “Never auto sleeping apps” path; names vary. See research sources.

## Approval

- **Not approved.** This file is a plan-stage brief, not a frozen UI. During Phase 0 show all app-specific screens/states in chat; owner corrections and explicit approval are required before freezing tokens or coding app UI.
- Changes after approval: none.
- Comparator clean-up date: to be recorded after the last UI phase and final UI approval.

## Screens (one row per screen AND state)

App is intentionally a small setup/control surface plus notifications; it has no screen-time dashboard, chart, app blocker, or account screen. Exact labels/layout remain subject to Phase 0 approval.

| Screen / state | Reference page | Target composable(s) | Status |
|---|---|---|---|
| Hello / first launch — content | Phase 0 reference | `WelcomeScreen` | 📋 |
| Setup — Usage access granted / not granted / open system settings / return | Phase 0 reference | `SetupScreen` | 📋 |
| Setup — notifications permitted / denied / API-specific permission state | Phase 0 reference | `SetupScreen` | 📋 |
| Setup — battery advice and Samsung optional path; skipped/complete | Phase 0 reference | `SetupScreen` | 📋 |
| Home — report schedule enabled, two configured times | Phase 0 reference | `HomeScreen` | 📋 |
| Home — one or both times disabled; no schedule configured | Phase 0 reference | `HomeScreen` | 📋 |
| Notification editor — title/body/tone/category on-off and time; save/cancel | Phase 0 reference | `NotificationEditorScreen` | 📋 |
| AI settings — provider, model, key present/absent, reveal/hide, instruction | Phase 0 reference | `AiSettingsScreen` | 📋 |
| “What will be sent?” — preview with actual local metrics; empty/partial history | Phase 0 reference | `ReportPreviewScreen` | 📋 |
| “Send one now” — confirmation/running/success/offline/rate-limited/error | Phase 0 reference | `SendNowScreen` / dialog | 📋 |
| Message log — empty/content; copy test report; delete/clear confirmation | Phase 0 reference | `MessageLogScreen` | 📋 |
| Usage permission lost / no history / reboot-before-unlock / unavailable | Phase 0 reference | `HomeScreen` status panel | 📋 |
| Network/AI failure — built-in message with real measured numbers | Notification + reference page | notification | 📋 |
| Dark theme | all screens | system Material theme | 📋 |
| Large font / 200% / narrow viewport | all screens | responsive Compose layouts | 📋 |
| Loading, empty, error/offline for each applicable screen | each page/state | screen-specific | 📋 |
| Notification — scheduled AI message / fallback / notification permission denied | notification preview | `NotificationHelper` | 📋 |

## Tokens (placeholders; freeze only after owner approval)

- Colours (hex): seed/primary `[Phase 0 proposal]` · surface `[ ]` · background `[ ]` · error `[ ]` · text primary/secondary `[ ]` · dark scheme `[derive/check]`.
- Type scale → Material 3 roles: Roboto/system font; sizes and weights `[Phase 0 to propose]`; respect Android font scaling.
- Spacing: 4/8dp scale · screen padding `[ ]` · gaps `[ ]` · row height `[ ]`.
- Shape/elevation: radii `[ ]` · elevation levels `[ ]`.
- Icons: Material Icons Core in app (if accepted in Phase 0); Lucide only in web reference. Font: Roboto/system.
- Motion personality: calm, functional, non-attention-grabbing; purposeful touch/state feedback, brief entry/exit, system reduced-animation behavior. Exact durations/easing frozen at Phase 0.

## Component inventory (= the app's Compose checklist; confirm after reference)

- [ ] Top app bar / back navigation / system insets.
- [ ] Primary and secondary buttons; setup rows and status badges.
- [ ] Time picker and editable time chips; on/off switches; tone selector.
- [ ] Text fields, masked API key control, instruction field, validation.
- [ ] Permission explainer cards and external-settings actions.
- [ ] Preview cards, fallback/error banners, message-history rows.
- [ ] Confirmation dialogs, snackbar, loading indicator, empty/error states.
- [ ] Accessible touch targets ≥48dp, TalkBack descriptions and order.

## Empty web→Compose mapping (complete for the approved design before UI work)

| Screen | Reference page/state | Target composable(s) | Token roles | Status |
|---|---|---|---|---|
| Every row in Screens table | Phase 0 reference | as above | frozen in Phase 0 | 📋 |

## Deliberate native adaptations

- Browser prototype → native Material 3 controls, Android time picker, system settings intents, notification shade, system bars/back gesture.
- Preserve ≥48dp touch targets, TalkBack labels, large-font reflow, and reduced-animation behavior even if the web reference differs.
- Keep AI key hidden by default; no key or report contents in logs, screenshots, backup, or analytics.
- No screen-time visualization is introduced as a convenience; metrics are only in a preview/test report and notifications, per the owner's scope.

## Screenshot comparison

- None yet. Each UI phase must compare its app screenshots with the approved app-specific reference and record differences in its phase record. Competitor images are not the implementation benchmark.
