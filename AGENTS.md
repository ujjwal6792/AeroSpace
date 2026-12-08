# AGENTS.md

Fork of [nikitabobko/AeroSpace](https://github.com/nikitabobko/AeroSpace). Upstream docs: `dev-docs/development.md`, `dev-docs/architecture.md`.

## Fork releases

- Branches:
  - `stable` (released to the tap): last upstream release tag plus backported fixes. Currently `v0.21.3-Beta` plus:
    - upstream `75b4af97`, `8b7447e5` (focus command crash), `0dd8d95d`, `10027372`, `056676ab` (Finder Quick Look as popup), `167a0cf7`, `39e51904` (cask `postflight_steps`)
    - upstream PRs #2220 (`layout floating` in on-window-detected), #2213, #2232, #2299
    - `layout sticky` for floating windows (port of rejected upstream PR #2083, extended with tests; upstream tracks the feature in #2). `layout floating`/`layout tiling` clear it; it can't keep a window above the active app (macOS limitation)
    - Commits carry `(cherry picked from …)`, `Backported-from:` and `Backport-note:` trailers; list them with `git log v0.21.3-Beta..stable`.
  - Releases on `stable` run `./test.sh` first. `stable` is the GitHub default branch; its README starts with a fork section, keep it current when `stable` changes.
  - `main`: upstream `main` plus the release workflow. Upstream main carries in-progress refactors and crashed in daily use (`workspaceMonitorInfo` orDie, Dec 2026), so it isn't released by default.
- Sync `main` with upstream: `gh repo sync ujjwal6792/AeroSpace` (or `git fetch upstream && git merge upstream/main`). Rebase `stable` onto a new upstream release tag when one ships.
- Release: `gh workflow run release -R ujjwal6792/AeroSpace --ref stable` (`.github/workflows/release.yml`; it differs per branch). Pass `-f runner=macos-15-intel` when arm64 runners never pick up the job. It builds on GitHub Actions, publishes a GitHub release and pushes `Casks/aerospace.rb` to [ujjwal6792/homebrew-tap](https://github.com/ujjwal6792/homebrew-tap).
- Install/update: `brew install --cask ujjwal6792/tap/aerospace`, `brew upgrade --cask ujjwal6792/tap/aerospace`.
- Signing: self-signed `aerospace-codesign-certificate` (secrets `CODESIGN_P12_BASE64`, `CODESIGN_P12_PASSWORD`; local copy in `~/.local/share/aerospace-codesign`). Keep the same certificate, or macOS Accessibility permission has to be granted again.

## Storage hygiene

Build outputs are scratch. Before heavy builds run `disk-guard check`; on non-zero exit run `disk-guard project-clean . --apply`.
Regenerable: `.build`, `.debug`, `.release`, `.deps`, `xcode/.xcode-build`.
