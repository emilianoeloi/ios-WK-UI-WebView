# Apple WebView Legacy Skills

Practical skill repository for Apple WebView legacy and migration workflows.

This project packages battle-tested WebView guidance into reusable AI skills for teams maintaining or modernizing Objective-C iOS codebases.

## Who This Is For

- Teams maintaining legacy iOS apps with embedded web flows
- Engineers migrating from UIWebView-era behavior to WKWebView-safe patterns
- Developers using GitHub Copilot, Codex, Claude Code, or Gemini with project-level skills
- Reviewers who need explicit bridge, delegate, and compatibility checklists

## Why This Repository Exists

Legacy WebView knowledge is often tribal and fragile.

This repository turns that knowledge into reusable skill artifacts:

- clear instructions
- scoped references
- migration playbooks
- agent-ready workflow rules

## How To Use This Skill Set

1. Start with the reference skill for context and decision boundaries.
2. Run analysis skill before making behavior changes.
3. Apply implementation skill for minimal-risk patches.
4. Refresh policy/platform assumptions with the update skill.

Recommended first prompt:

"Use webview-legacy-reference and legacy-webview-analysis to map risk before any code edits."

## Install as a Plugin (Claude Code)

This repository is also a plugin marketplace. To use the skills in any project, without cloning:

```text
/plugin marketplace add emilianoeloi/ios-WK-UI-WebView
/plugin install webview-legacy-skills@apple-webview-legacy
```

Plugin skills are namespaced, e.g. `/webview-legacy-skills:legacy-webview-analysis`. The plugin's `skills/` directory holds symlinks into `.github/skills/`, which stays the single source of truth — at install time Claude Code dereferences them and copies the real content into its plugin cache.

Releases are versioned in `plugins/webview-legacy-skills/.claude-plugin/plugin.json`; bump `version` there for users to receive updates via `/plugin update`.

## What Is Included

### Core Skills

- `.github/skills/webview-legacy-reference/SKILL.md`
- `.github/skills/legacy-webview-analysis/SKILL.md`
- `.github/skills/legacy-webview-implementation/SKILL.md`
- `.github/skills/update-apple-webview-landscape/SKILL.md`
- `.github/skills/concise-output/SKILL.md`

### WebView Reference Files

- `.github/skills/webview-legacy-reference/references/uiwebview.md`
- `.github/skills/webview-legacy-reference/references/wkwebview.md`
- `.github/skills/webview-legacy-reference/references/webview-javascript-bridge.md`
- `.github/skills/webview-legacy-reference/references/migration-playbook.md`

### Apple/WebKit Update Tracking

- `.github/skills/update-apple-webview-landscape/references/apple-alternative-browser-engines-eu.md`
- `.github/skills/update-apple-webview-landscape/references/wkwebview-modern-capabilities.md`
- `.github/skills/update-apple-webview-landscape/references/webkit-release-monitor.md`

## Skill Structure

```text
.github/
	skills/
		webview-legacy-reference/
			SKILL.md
			references/
				uiwebview.md
				wkwebview.md
				webview-javascript-bridge.md
				migration-playbook.md
		legacy-webview-analysis/
			SKILL.md
		legacy-webview-implementation/
			SKILL.md
		update-apple-webview-landscape/
			SKILL.md
			references/
				apple-alternative-browser-engines-eu.md
				wkwebview-modern-capabilities.md
				webkit-release-monitor.md
.claude/
	skills/            # symlinks to ../../.github/skills/* — Claude Code (also read by Cursor and Copilot)
.agents/
	skills/            # symlinks to ../../.github/skills/* — Antigravity (also read by Copilot and Cursor)
.codex/
	skills/            # symlinks to ../../.github/skills/* — OpenAI Codex
```

Skills follow the [Agent Skills](https://agentskills.io) open standard, so the same `SKILL.md` files work across Copilot, Codex, Claude Code, Cursor, Antigravity, and other compatible tools. `.github/skills/` is the single source of truth; the `.claude/`, `.agents/`, and `.codex/` skill directories only hold symlinks.

## Compatibility With AI Coding Tools

### GitHub Copilot

- repo instructions: `.github/copilot-instructions.md`
- path-scoped rules: `.github/instructions/*.instructions.md`
- agent registry: `AGENTS.md`

### OpenAI Codex

- skills are auto-discovered from `.codex/skills/`, which mirrors `.github/skills/` via symlinks
- reads `AGENTS.md` for project facts (build command, conventions, skill index)

### Claude Code

- skills are auto-discovered from `.claude/skills/`, which mirrors `.github/skills/` via symlinks — each skill is also invocable directly (e.g. `/legacy-webview-analysis`)
- reads `AGENTS.md` for project facts (build command, conventions, skill index)
- supports path-scoped rules and persistent memory workflows

### Google Antigravity

- skills are auto-discovered from `.agents/skills/`, which mirrors `.github/skills/` via symlinks
- semantic triggering matches requests against each skill's frontmatter `description`

### Cursor

- reads `.claude/skills/`, `.codex/skills/`, and `.agents/skills/` in addition to `.cursor/skills/`, so the mirrors above make the skills available with no extra setup

### Gemini CLI

- compatible with `GEMINI.md` context hierarchy
- supports reusable command flows in `.gemini/commands/`

## Apple WebView Notes (Important Scope)

Apple introduced entitlement-based support for alternative browser engines in the EU.

This is a policy path with constraints, not a universal replacement of WKWebView across all regions/apps.

Reference:

- https://developer.apple.com/support/alternative-browser-engines/

## Repository Tech Context

- Objective-C + UIKit
- WKWebView + UIWebView fallback legacy patterns
- ObjC-JS bridge contract (`wvjbscheme`, `__WVJB_QUEUE_MESSAGE__`)
- Real project structure under `ios-WK-UI-Webview/`

## Maintaining These Skills

Skills are maintained like code: versioned, reviewed in PRs, and grounded in observed behavior.

- **Every agent error becomes a permanent rule.** When an agent misbehaves while using a skill, fix the skill, not just the session — today's mistake is tomorrow's anti-example in that skill's `Anti-example` section.
- **Descriptions are trigger contracts.** The frontmatter `description` is the only text an agent sees before deciding to load a skill. Keep it focused on *when to use*, with concrete triggers.
- **Keep bodies lean.** Heavy detail belongs in each skill's `references/` folder, loaded on demand, not in `SKILL.md`.
- **Test with a baseline.** After a meaningful change, run a realistic prompt in a fresh session with the skill available and again with it disabled, and compare. A skill that triggers is not necessarily a skill that works.
- **Refresh landscape facts** with `update-apple-webview-landscape`, stamping claims with "as of <month year>".

## Contributing

Contributions are welcome.

- Read `CONTRIBUTING.md`
- Keep changes small and verifiable
- Preserve bridge and navigation compatibility unless migration scope is explicit
- Add or update reference files when introducing new behavior guidance

## Open Source Governance

- Code of conduct: `CODE_OF_CONDUCT.md`
- Security: `SECURITY.md`
- Support: `SUPPORT.md`
- Changelog: `CHANGELOG.md`
- PR template: `.github/pull_request_template.md`

## Official References

- Apple WKWebView docs: https://developer.apple.com/documentation/webkit/wkwebview
- Apple alternative engines policy: https://developer.apple.com/support/alternative-browser-engines/
- WebKit updates: https://webkit.org/blog/
- GitHub Copilot custom instructions: https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions
- OpenAI Codex skills: https://developers.openai.com/codex/skills
- Claude Code memory/instructions: https://code.claude.com/docs/en/memory
- Gemini CLI context files: https://www.geminicli.com/docs/cli/gemini-md

## License

MIT. See `LICENSE`.
