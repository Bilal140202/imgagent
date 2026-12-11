# Changelog

All notable changes to `imgagent`. This project follows semantic versioning.

## [0.1.3] — 2026-12-11

Documentation and repository hygiene. No behaviour changes.

- The 0.1.2 release had been built from a working copy that was never committed: the
  repository still said 0.1.1 and two wording changes existed only in the published sdist.
  That state is now committed, so the repository matches what PyPI serves.
- README: install check (`imgagent --version`, `imgagent status`) and a troubleshooting
  table covering the failure modes people actually hit.
- Removed the "Project status" audit note from the README. It described a November review,
  not the project.

## [0.1.2] — 2026-10-12

- Wording in `instructions.py`, `manifest.py` and `docs/INTEGRATION.md` made generic:
  consumers are "any renderer or pipeline" rather than one named downstream project.

## [0.1.1] — 2026-10-12

- Packaging fixes after the first upload.

## [0.1.0] — 2026-10-12

- First release: search, normalize, rank, dedupe, download, validate, manifest.
