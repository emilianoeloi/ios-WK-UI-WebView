# ios-WK-UI-WebView

Open-source reference repository for Apple WebView skills.

This repository is designed for teams and maintainers who need practical guidance to work with legacy and modern WebView behavior on Apple platforms.

## Who This Is For

- Engineers maintaining Objective-C apps with WebView flows
- Teams migrating UIWebView-era behavior to safer WKWebView patterns
- AI-assisted development workflows that require reusable WebView skills
- Developers who need historical context plus modern policy updates

## Project Goal

Turn hard-earned legacy WebView knowledge into reusable, structured skills.

Legacy is treated as a positive engineering asset here: stable behavior, historical context, and migration-aware decision making.

## What Is Inside

1. Real Objective-C codebase using WKWebView, UIWebView fallback, and ObjC-JS bridge patterns.
2. Skill packs for analysis, implementation, and long-term maintenance.
3. References that explain behavior, risk boundaries, and migration strategy.
4. Repository-level AI guidance for Copilot and other coding agents.

## Skills

### Main Skill

- .github/skills/webview-legacy-reference/SKILL.md

References:

- .github/skills/webview-legacy-reference/references/uiwebview.md
- .github/skills/webview-legacy-reference/references/wkwebview.md
- .github/skills/webview-legacy-reference/references/webview-javascript-bridge.md
- .github/skills/webview-legacy-reference/references/migration-playbook.md

### Operational Skills

- .github/skills/legacy-webview-analysis/SKILL.md
- .github/skills/legacy-webview-implementation/SKILL.md
- .github/skills/update-apple-webview-landscape/SKILL.md
- .github/skills/concise-output/SKILL.md

## How To Use The Skills

Recommended workflow:

1. Use `webview-legacy-reference` for historical and architectural context.
2. Use `legacy-webview-analysis` to map delegate/KVO/bridge risk before edits.
3. Use `legacy-webview-implementation` for minimal patches and safe validation.
4. Use `update-apple-webview-landscape` when Apple/WebKit policies or APIs change.

## What Is New In Apple WebView Landscape

### Alternative Browser Engines (official Apple policy)

Apple now provides a path for alternative browser engines on iOS/iPadOS, but this is not universal by default.

Important boundaries:

- scoped to apps distributed in the EU
- requires specific entitlements and approval process
- includes strict security/privacy and update obligations

Reference:

- https://developer.apple.com/support/alternative-browser-engines/

### WKWebView Keeps Evolving

WKWebView remains the standard embedded WebView API and continues to gain capabilities (navigation, JS execution surfaces, inspection, media controls, content capture, and other modern APIs).

References:

- https://developer.apple.com/documentation/webkit/wkwebview
- https://webkit.org/blog/

## Compatibility With AI Coding Tools

### GitHub Copilot

- repository instructions: .github/copilot-instructions.md
- path-scoped instructions: .github/instructions/*.instructions.md
- agent-level instructions: AGENTS.md

### OpenAI Codex

- compatible with AGENTS.md-based repository guidance
- compatible with skills/subagents workflows

### Claude Code

- can use CLAUDE.md for persistent context
- can import AGENTS.md to avoid duplicated instructions

### Google Gemini CLI

- can use GEMINI.md hierarchical context
- can use .gemini/commands for reusable workflows

## Skill Authoring Best Practices

1. Keep one clear objective per skill.
2. Write concrete, testable instructions.
3. Separate global guidance from path-scoped guidance.
4. Document contract invariants explicitly.
5. Prefer incremental and reversible changes.
6. Update skills from real repeated maintenance failures.

## Technical Base (Objective-C)

### Stack

- Objective-C
- UIKit
- WebKit (WKWebView)
- UIWebView (legacy)
- WebViewJavascriptBridge / WKWebViewJavascriptBridge

### Key Paths

- ios-WK-UI-Webview/: application source
- ios-WK-UI-Webview/ViewControllers/: WK flow, UI fallback, provider layer
- ios-WK-UI-Webview/WebViewJavascriptBridge*.{h,m}: bridge internals
- ios-WK-UI-Webview/WebViewJavascriptBridge.js.txt: JS bridge counterpart
- ios-WK-UI-Webview/Constants.h: centralized constants

### Contract Invariants

- bridge scheme: wvjbscheme
- queue host: __WVJB_QUEUE_MESSAGE__
- handler names and payload format should remain compatible whenever possible

## Run Locally

1. Open ios-WK-UI-Webview.xcodeproj in Xcode.
2. Select a compatible iOS simulator.
3. Build and run.
4. Validate navigation, delegate callbacks, and bridge behavior.

## Open Source Governance

- contributing: CONTRIBUTING.md
- code of conduct: CODE_OF_CONDUCT.md
- security: SECURITY.md
- support: SUPPORT.md
- changelog: CHANGELOG.md
- PR template: .github/pull_request_template.md

## Official References

### Apple and WebKit

- https://developer.apple.com/documentation/webkit/wkwebview
- https://developer.apple.com/support/alternative-browser-engines/
- https://webkit.org/blog/

### GitHub Copilot

- https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions

### OpenAI Codex

- https://developers.openai.com/codex
- https://developers.openai.com/codex/guides/agents-md
- https://developers.openai.com/codex/skills

### Claude Code

- https://code.claude.com/docs/en/overview
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/skills

### Google Gemini CLI

- https://www.geminicli.com/docs/cli/gemini-md
- https://www.geminicli.com/docs/cli/custom-commands
- https://www.geminicli.com/docs/cli/skills

## License

MIT. See LICENSE.
