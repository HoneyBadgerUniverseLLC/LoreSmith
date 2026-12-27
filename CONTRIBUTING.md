# Contributing to Loresmith

## Contribution target

Open an issue first to agree on a contribution branch. If an existing development or maintenance branch is appropriate, branch from it and target it in your pull request; otherwise the maintainer will confirm the base. Do not assume the default branch is the right target. Do not target a stable release branch without maintainer agreement. The stable `main` branch requires pull requests for everyone, including the maintainer; force pushes and deletion are blocked. Existing CI and review requirements apply. Releases and golden versions remain maintainer decisions. For common guidance, see the [shared contribution policy](https://github.com/HoneyBadgerUniverseLLC/.github/blob/main/CONTRIBUTING.md).

This is an independently maintained Honey Badger project. Small, evidence-backed fixes are welcome; no support or review timetable is promised.

- Start with the README and existing documentation; use the canonical repository at https://github.com/HoneyBadgerUniverseLLC/LoreSmith.
- Fork and branch from the maintainer-confirmed contribution branch. Describe the problem, reproduction, expected result and affected platform.
- Keep the canonical JSON adventure schema and portable saves compatible; test changes in the engine and affected Studio, Player, Console or Workbench surfaces.
- Include a regression test where practical; report commands actually run, their results and any skipped checks. Update documentation with behavior changes; do not claim untested support.
- Avoid secrets, personal records and third-party material without redistribution rights. Respect existing license and provenance notices.
- Open a focused pull request. Formal releases remain a separate maintainer decision.

If maintenance pauses, the documented build and test path and repository history are the starting points for an independent fork, subject to applicable licenses.
