# Rasoi360 releases

Public download host for the Rasoi360 apps (Serve, Counter, Kitchen, Console, Platform Admin).
**Do not commit code or secrets here: everything in this repo is public.**

- **Installers** are attached to [GitHub Releases](../../releases), one per app release, tagged `<app>-<version>-b<build>`.
- **`manifest.json`** lists the latest build of each app per platform. GitHub Pages serves it at
  `https://raveninfotech.github.io/rasoi360-releases/manifest.json`, and the apps and the landing page read it there.

Both are written only by the release workflow in the app repo (`.github/workflows/release.yml`), never by hand.
The one exception is an emergency halt; use the workflow's *Run workflow* → halt for that too.

Design and steps: `docs/releases-and-updates.md` and `docs/deploy-checklist.md` in the app repo.
