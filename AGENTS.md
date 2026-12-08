# AGENTS.md

Fork of [nikitabobko/AeroSpace](https://github.com/nikitabobko/AeroSpace). Upstream docs: `dev-docs/development.md`, `dev-docs/architecture.md`.

## Fork releases

- Branches:
  - `stable` (released to the tap): last upstream release tag plus backported fixes. Currently `v0.21.3-Beta` + upstream `75b4af97`, `8b7447e5` (focus command crash).
  - `main`: upstream `main` plus the release workflow. Upstream main carries in-progress refactors and crashed in daily use (`workspaceMonitorInfo` orDie, Dec 2026), so it isn't released by default.
- Sync `main` with upstream: `gh repo sync ujjwal6792/AeroSpace` (or `git fetch upstream && git merge upstream/main`). Rebase `stable` onto a new upstream release tag when one ships.
- Release: `gh workflow run release -R ujjwal6792/AeroSpace --ref stable` (`.github/workflows/release.yml`; it differs per branch). It builds on GitHub Actions, publishes a GitHub release and pushes `Casks/aerospace.rb` to [ujjwal6792/homebrew-tap](https://github.com/ujjwal6792/homebrew-tap).
- Install/update: `brew install --cask ujjwal6792/tap/aerospace`, `brew upgrade --cask ujjwal6792/tap/aerospace`.
- Signing: self-signed `aerospace-codesign-certificate` (secrets `CODESIGN_P12_BASE64`, `CODESIGN_P12_PASSWORD`; local copy in `~/.local/share/aerospace-codesign`). Keep the same certificate, or macOS Accessibility permission has to be granted again.

## Storage hygiene

Build outputs are scratch. Before heavy builds run `disk-guard check`; on non-zero exit run `disk-guard project-clean . --apply`.
Regenerable: `.build`, `.debug`, `.release`, `.deps`, `xcode/.xcode-build`.
