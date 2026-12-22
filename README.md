<!-- SPDX-License-Identifier: MIT -->

# Notify (working title; not confirmed)

Plan-only draft for a private Android app that sends customizable screen-time notifications to its owner at times he chooses. The owner placed the plan on hold at the exit gate; implementation is not authorized.

## Proposed scope

- English-only, owner-only sideloaded APK; no Google Play listing.
- Reads usage locally and sends a bounded summary to an AI API twice daily (editable times) to write notification wording.
- Built-in factual notification when the AI/network is unavailable.
- No screen-time dashboard, app blocking, account, ads, billing, analytics or backend.

## Plan files

- `docs/RESEARCH.md` — dated competitor/platform/provider research, clean-room notes and reuse map.
- `docs/DECISIONS.md` — dated owner answers, proposed waivers and reversible agent choices.
- `docs/UI-REFERENCE.md` — unapproved screens and token placeholders; Phase 0 builds the reference site after plan approval.
- `docs/ROADMAP.md` — proposed six-phase roadmap.
- `rule.md` and `prompt.md` — future self-contained operating manual and handoff.

## Current status

This workspace contains planning documents only. The plan and product repository are not approved; no app code or downloadable build exists. Do not treat this as a download or public release. Exit gate (2026-12-22): Hold. MIT was selected but this repository was not explicitly confirmed as product repo; a custom name/package ID was requested but not provided.

## Privacy and comparator evidence

Private TimeNudge screenshots were supplied for clean-room research. Their 30 working copies are in the gitignored `design/private-play-reference/` directory and must be removed after all UI phases and final UI approval. No screenshot is tracked. The project will use only original app-specific UI and implementation.

## License and provenance

No product license has been selected; the exit gate asks the owner to choose MIT or GPL-3.0 if this repo is confirmed. AppFlow v1.8 (`87d1ba2259e7f554efb2045817e03a3f06f3522f`) is the planning playbook reference. The provenance line for an actual bootstrap belongs in the future Phase 0 commit and must not be represented as already completed.
