<!-- SPDX-License-Identifier: MIT -->

# Notify — continuation prompt (working title, plan not approved)

Model request: I want a thinking (reasoning) model for this chat.
NOTICE (model): If this chat shows no thinking/reasoning model option, the request above was placed in the prompt instead. Prompt requests are best-effort, not guaranteed. If output seems shallow, stop, start a fresh chat with the thinking option enabled, and re-paste — never continue a weak chat and treat its output as final.

> This is the self-contained plan-stage state, not permission to build. AppFlow v1.8 is provenance only; future work follows this repo's `rule.md` and `docs/`.

## Identity

- Working name/package ID: owner requested custom, but did not supply either. MIT was selected but the current repo was not explicitly confirmed as product repo; git author selected: `204871773+pabi277@users.noreply.github.com`.
- Owner-only private Android APK, English, no deadline. See dated owner answers in `docs/DECISIONS.md`.
- Provenance intended for Phase 0: AppFlow @ `87d1ba2259e7f554efb2045817e03a3f06f3522f`.

## State

- Plan stage 1: research and files drafted; owner chose **Hold** at exit gate on 2026-12-22.
- Owner selected AI notifications for himself; no app blocking or screen-time viewer; editable scheduled notifications; two daily reports; only at chosen times.
- TimeNudge screenshots received and reviewed, 30 images; private working copies in the gitignored `design/private-play-reference/` directory. Clean-room observations in `docs/UI-REFERENCE.md` and `docs/RESEARCH.md`. No competitor screenshot is in Git.
- Device evidence: Samsung Galaxy A35 5G (SM-A356E), Android 16. Exact One UI version unconfirmed. Owner's own written likes/dislikes were not included; don't infer them.
- Exit gate batch B answered 2026-12-22: **Hold**. No implementation or bootstrap authorized. MIT selected, but current repo not explicitly confirmed; custom name/package ID selected without values; GitHub noreply author identity selected. These gaps remain if the owner resumes. Do not repeat a full question batch or code without explicit renewed authorization.
- No bootstrap, app code, commits, repo creation or publishing. Hold is recorded; do not proceed unless the owner explicitly resumes and resolves the open repo/name/package gates. Do not re-ask batch A.

## Proposed next work after approval

Read `docs/ROADMAP.md`, `docs/DECISIONS.md`, `docs/RESEARCH.md`, `docs/UI-REFERENCE.md` and `rule.md`. Follow phase 0 only after explicit exit-gate approval. Phase 0 includes the hello/bootstrap and owner-approved reference-site/token freeze; no app UI beyond hello before that approval. Each phase must end with green CI, Visual Pass threshold, downloadable `app-progress-apk`, phase record, updated roadmap and prompt, next-chat prompt printed in chat, and a stop at merge gate.

## Never re-ask / safety

- Batch A answers and original voice-translated idea are recorded in `docs/DECISIONS.md`.
- Never paste secrets, account IDs, tester contacts or real ad IDs.
- Never commit competitor screenshots; do not copy competitor code, text, icons, assets or distinctive layout.
- Current Groq model availability/pricing needs rechecking before implementation; no paid service without explicit authorization.
- No Play or public distribution in current scope; proposed waivers do not take effect before owner approval.
