# Vendored fixture: Learning Path Lab

Source: https://github.com/AloneRider-pixel/learning-path-lab-yottaflex at
`fa06ae0b6e70a4899f51940b7251e678063eb550` (the SHA pinned in
`tests/e2e/targets.lock.json`).

Only the `learninglab/` package is vendored - the runtime the browser tests
drive. Docs, tests, artifacts and the Mac launcher in the source repo are not
needed here.

Why it is copied rather than cloned: the E2E suite must not depend on a
network clone of another repository to run, and a pinned copy inside this repo
is reproducible even if the source repo changes or goes away. The lock file
still records the source SHA so the copy can be re-synced deliberately.

The lab is stdlib-only and generates its own deterministic seed data at
startup (`python -m learninglab generate --scale starter`), so nothing else
needs vendoring.
