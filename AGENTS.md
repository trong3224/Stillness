# Working on Stillness

Stillness is an offline-first mobile art experience. Time spent in an active creative session gradually shapes a reproducible artwork.

## Start here

- [README](README.md) is the repository entry point.
- [Product](docs/PRODUCT.md) owns the user experience, confirmed rules and MVP boundaries.
- [Roadmap](docs/ROADMAP.md) describes the scope and review gates for Phases 00–08.
- [Architecture](docs/ARCHITECTURE.md) and [Design](docs/DESIGN.md) record proposals and validation questions.
- [Decisions](docs/DECISIONS.md) records the status, reasoning and consequences of decisions.
- [Status](docs/STATUS.md) identifies the current phase, outstanding work and next gate.
- Read the current phase brief and handoff linked from Status before changing files.

## Working agreement

1. Work only within the phase the human authorized. Review findings can reopen work in that phase. Closing a phase and starting its successor require explicit human approval. Never infer authorization from a finished checklist.
2. Check the working tree before editing. Preserve user work. Do not create a remote repository, commit, push or deploy without explicit approval.
3. Preserve the confirmed product rules. Surface a conflict or proposed change for review. Record approved decisions and leave unresolved questions open.
4. Keep the core experience local and usable offline. Exclude authentication, backend services, remote databases, external AI, analytics and tracking. Justify each dependency against an actual need.
5. Keep generation, session state, persistence and presentation separate. Prefer the simplest design that can meet the approved criteria.
6. Verify the current phase against its brief. For executable work, use appropriate unit, integration or device checks and identify the environment. For documentation, inspect content, links, inventory and Git state. Record actual results, failures and checks still due. Never invent completed work, approvals or test results.
7. Maintain repository documentation in English. Update affected documents, the decision log and Status as facts change. End each phase with a handoff covering changes, evidence, limits, open questions and the next approval gate. Stop for review.
