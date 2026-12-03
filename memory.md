# Anti Distractor Linux contributor memory

## 2026-12-03 — Linux foundation

- Build on ScreenGuard by Aditya Krishnan, upstream commit `eaa55e9`. Flutter/Dart lets us extend its existing focus sessions, usage tracking, and Linux desktop integration. Its original GPLv3 license and credits carry over.
- Keep all features free. Linux is the first release target and Android follows later.
- Initialized GitHub's main branch with the project README and GPLv3 license. Add source and subsequent changes in reviewable commits on a pull request.
- Upstream supports X11 and GNOME Wayland. Other compositors need a supported backend and device testing before we promise compatibility.
- Import source and build inputs without upstream release packages or publishing workflows. This avoids carrying obsolete binaries and distribution automation into the new repository.

## First branding changes

- Audited inherited usage tracking, limits, focus sessions, and compositor support. See [the Linux feature audit](docs/linux-feature-audit.md) for the release gaps.
- Applied the Anti Distractor name to the Flutter app, dashboard header, GTK window title, and desktop launcher so the first visible surfaces use the new project name. Desktop entry validation passed. Native build and click-through testing are pending.
- The source import is incremental. This commit introduces the rebranded files first. The branch requires the rest of the build inputs before it can run.
