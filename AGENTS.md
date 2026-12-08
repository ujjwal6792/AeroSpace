# AGENTS.md

Fork of [nikitabobko/AeroSpace](https://github.com/nikitabobko/AeroSpace). Upstream docs: `dev-docs/development.md`, `dev-docs/architecture.md`.

## Fork releases

- Sync with upstream: `gh repo sync ujjwal6792/AeroSpace` (or `git fetch upstream && git merge upstream/main`).
- Release: `gh workflow run release -R ujjwal6792/AeroSpace` (`.github/workflows/release.yml`). It builds on GitHub Actions, publishes a GitHub release and pushes `Casks/aerospace.rb` to [ujjwal6792/homebrew-tap](https://github.com/ujjwal6792/homebrew-tap).
- Install/update: `brew install --cask ujjwal6792/tap/aerospace`, `brew upgrade --cask ujjwal6792/tap/aerospace`.
- Signing: self-signed `aerospace-codesign-certificate` (secrets `CODESIGN_P12_BASE64`, `CODESIGN_P12_PASSWORD`; local copy in `~/.local/share/aerospace-codesign`). Keep the same certificate, or macOS Accessibility permission has to be granted again.

## Storage hygiene

Build outputs are scratch. Before heavy builds run `disk-guard check`; on non-zero exit run `disk-guard project-clean . --apply`.
Regenerable: `.build`, `.debug`, `.release`, `.deps`, `xcode/.xcode-build`.
