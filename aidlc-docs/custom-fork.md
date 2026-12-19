# Custom PoB2 — requirements and decisions

- Base: official stable releases, initially v0.26.0.
- Feature: retain required/blocked Trade Query Options and minimum values per row while Trade remains open, from upstream PR #2754.
- Acceptance: run the existing regression cases from the contribution, preserve unrelated functionality, keep independent slot filters and cancelled changes.
- Updates: daily check of GitHub latest stable release, merge its exact tag into custom-stable; on conflict or test failure stop and retain previous release.
- Package: separate portable development build with upstream in-app automatic updates disabled by the upstream development-mode mechanism. New tested releases distributed through this fork.
- Validation: PR patch applied cleanly to v0.26.0. CI will run the repository's full headless suite before publishing. Windows UI verification remains pending.
- Scope: use the existing PR; permanent saved searches and missing new-league modifiers are future requirements to define separately.
