<!-- SPDX-License-Identifier: MIT -->

# Notify — operating rules (working title; identity not approved)

> Self-contained manual for the future product repo, derived from AppFlow v1.8 @ `87d1ba2259e7f554efb2045817e03a3f06f3522f`. The current workspace is still plan-only. This manual becomes operative only if the owner approves the plan and confirms the product repo at exit gate. `docs/DECISIONS.md` is the anti-re-ask register; `prompt.md` is the living handoff.

## 1. Identity and scope

- Working name: Notify (not approved); package ID: not set; license: not chosen; git author: not designated.
- Audience: owner only, private sideloaded APK, never Play (owner's answer 2026-12-22).
- Time budget: no deadline; work phase-by-phase at the owner's pace (2026-12-22).
- Product: small English-only app that reads device usage locally and sends customizable notifications at two owner-set times (start 13:00 and 21:00, editable). AI API writes message wording from bounded metrics; built-in factual fallback works without network. No screen-time dashboard/viewer, no app blocking, no account, no ads, no billing, no analytics, no backend.
- Do not code, bootstrap, commit or create a repository in the plan chat. Wait for batch (B) approval and repo/identity/name answers.

## 2. Branching, commits and gates

- In any future coding session, work only on the assigned Arena session branch. Never create/switch branches, rename the current branch, push `main`, force-push or `git reset --hard`.
- Before committing inspect status/diff and verify `git var GIT_AUTHOR_IDENT`; use only the owner-designated identity. Do not set an identity until the exit gate answer.
- PR, merge, release, publish, deploy, Play submission, money, legal/store-account actions and changes to recorded owner answers require explicit owner authorization. Green CI is evidence, not permission.
- One phase per chat; never start another phase before the prior one is recorded complete or explicitly held.

## 3. Ask less; gate always

- GATE: product repo and license; name/package; git author; any PR/merge/push-main/release/publish/deploy; money; legal/account actions; waiving a playbook law; changing a recorded decision. Ask only in the single exit/phase gate batch, up to four questions; do not act without explicit approval.
- DECIDE-ONCE answers live in `docs/DECISIONS.md` with dates and are never re-asked. Do not infer missing preferences from screenshots.
- Research facts and cite sources. Reversible engineering choices are agent decisions in DECISIONS.md. If a fact is uncertain, name the uncertainty.

## 4. Work cycle and quality

- Time watchdog (AppFlow law 15): note session start. At 45 minutes, if the once-per-chat email has not already been sent, send one via the owner's connected Gmail with subject `[AppFlow] chat over 45 min — <topic>` and concise done/in-flight/next/resume details; then continue. Never put the personal address into this public repository.
- Read status, history, roadmap, decisions and current phase record before acting. Evidence before hypothesis. Reuse scan first; record DEPEND/ADAPT/STUDY/BUILD/REJECT and licenses.
- One phase = 2–4 coherent parts. Complete only the roadmap row. Each phase ends with green CI including unit/Robolectric/screenshot tests/lint, downloadable `app-progress-apk`, and a Visual Pass for UI (six dimensions each ≥7, total ≥48/60); record phase evidence and APK-visible changes, update roadmap and prompt, print the fully filled next-chat prompt in chat, then stop at the merge gate. Device pass is once before final private installation, not a per-phase CI dependency.
- No UI code beyond hello until Phase 0's disposable 390×844 reference is owner-approved and tokens freeze. Build reference-first; compare app screenshots against that site. No unapproved palette/layout changes.

## 5. Product invariants and privacy

- Android minimum API 28; Usage access is explained and optional battery guidance is not framed as a required permission. No Notification access. Request only the platform permissions required for usage measurement and notifications.
- Metrics are computed locally, truthful and bounded. Never let AI invent numbers or execute model output. Use timeouts, input/output caps, strict parse/validation, and factual fallback. Do not make efficacy or medical claims.
- AI key is owner-provided only inside the app, protected with Android Keystore; never put a key, personal account ID, real secret, or sensitive usage data in chat, Git, logs, screenshots or backups. Recheck provider terms and price before implementation; paid use is a money GATE.
- No public distribution or Play submission unless owner changes that in a new explicit GATE. Any proposed waiver of website/Play checklist/tester plan/ads/billing remains inactive until plan approval.
- Competitor screenshots are private and temporary, never GitHub (including private repos). Current copies are outside the repository at `design/private-play-reference/`; only clean-room behavior notes stay in `docs/`. Keep them until every UI phase is complete and final UI approval, then delete local working copies, not Drive originals. Never copy competitor code, text, icons/assets or distinctive composition.
- Before copying private evidence into the repo, add `design/private-play-reference/`, `design/private-mockups/` and `SECURITY-AUDIT.md` to `.gitignore`, verify each with `git check-ignore`, and never force-add them.
- Complete an applicable, read-only-first pre-launch security audit before the final private install. Keep `SECURITY-AUDIT.md` ignored/local, fixes owner-approved, re-test; no Critical/High open. Delete the private report after remediation; phase record only safe counts/status. Never test third-party systems or request credentials.

## 6. Definition of done

The exact roadmap row is satisfied; CI green and artifact available; no-device tests/lint pass; UI Visual Pass thresholds met where applicable; phase record, decisions, roadmap and prompt current; next-chat prompt printed; owner receives short factual report; stop at merge gate. No release/distribution action without explicit command.
