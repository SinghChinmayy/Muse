# Muse

macOS background app that makes the Magic Mouse surface work like a trackpad:
one finger moves the cursor, two fingers scroll, one-finger scrolling is blocked.

- Swift package. `Sources/MuseCore`: pure, unit-tested logic (`TouchFrame`, `TouchSession`,
  `ScrollGate`, `CursorTracker`, `CursorPlacement`, `DeviceRegistry`, `LaunchOptions`, `Settings`,
  `SettingsModel`, `LoginAgent`, `Status`). `Sources/Muse`: the app.
  `main.swift` is the engine (private `MultitouchSupport` framework + a `CGEventTap` on scroll
  events), `MenuBar.swift` the menu bar, `SettingsWindow.swift` the SwiftUI Settings window.
- Tests: `make test` (Swift Testing, `Tests/MuseCoreTests`); `make coverage` must stay at 100%
  for MuseCore. Build new logic test-first in
  MuseCore; keep AppKit glue in `Sources/Muse` thin.
- Build and install with the `Makefile` (`make install`). Bundle ID, defaults domain and
  LaunchAgent label are all `io.github.singhchinmayy.Muse`.
- Every rebuild changes the ad-hoc signature, so Accessibility must be granted again.
  Prefer tunables in `defaults` over code changes for feel tweaks.
- Keep the settings table in `README.md` in sync with `Settings.keys` in
  `Sources/MuseCore/Settings.swift` (plus `showMenuBarIcon` in `MenuBar.swift`).
- `Resources/launchagent.plist` is one template used twice: `make install` fills it with sed,
  and the Launch at Login toggle fills it from the copy inside the app bundle.
- `site/` is the static landing page for muse.chinmaysingh.me (Cloudflare Pages project `muse`,
  deployed with `make site-deploy`). Keep its claims in sync with `README.md`.

## Skills

Skills come from the home repo, never from this repo:
`/Users/chinmay/.t3/projects/home/skills/` (rules in `/Users/chinmay/.t3/projects/home/.agents/rules/skills.md`).

- Every home skill is already linked globally into `~/.claude/skills` and `~/.agents/skills`.
- Project-only skills are listed in `skills.txt` (one name per line) and linked with
  `/Users/chinmay/.t3/projects/home/scripts/link-skills.sh <this-repo>`. The links are git-ignored.
- Never copy, create or edit a skill here. Change it in home and commit there.
