# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog and this project follows semantic intent for change description.

## [Unreleased]

### Added
- OpenAI Codex and Google Antigravity skill discovery via `.codex/skills/` and `.agents/skills/` symlinks to `.github/skills/` (Cursor reads these directories too)
- Plugin marketplace: repo is installable via `/plugin marketplace add emilianoeloi/ios-WK-UI-WebView` (plugin `webview-legacy-skills@apple-webview-legacy`, v1.0.0)
- Claude Code skill discovery via `.claude/skills/` symlinks to `.github/skills/` (single source of truth preserved)
- Verified canonical build command in `AGENTS.md` (deployment-target override required by Xcode 14.3+ after libarclite removal)
- Verifiability rules and anti-examples in analysis and implementation skills (`not found` escape route, no speculation without citation)
- "Maintaining These Skills" guidance in README (error-to-rule loop, baseline testing, description as trigger contract)
- Open source community health files (contributing, code of conduct, security, support)
- GitHub issue templates and pull request template
- Repository baseline docs and collaboration structure

### Changed
- `AGENTS.md` expanded from agent registry to full project facts file (build, structure, conventions, skill index)
- `legacy-webview-implementation` skill restructured into phases with a gate (read -> gate -> implement -> validate)
- `update-apple-webview-landscape` skill now requires "as of <month year>" stamps and a `not confirmed` escape route
- Root README rewritten to reflect real project scope and architecture
