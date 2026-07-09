# AGENTS.md

Legacy Objective-C iOS project (iOS 7/8 era) demonstrating WebView behavior: `WKWebView` with `UIWebView` fallback, plus an ObjC <-> JS bridge (`WebViewJavascriptBridge*`). The repository doubles as a skill set for Apple WebView legacy workflows.

## Build

Sources compile on current Xcode, but linking fails at the project's original deployment target (7.1) because `libarclite` was removed in Xcode 14.3+. Build with a command-line override — do not commit a deployment-target change just to make a build pass:

```bash
xcodebuild -project ios-WK-UI-Webview.xcodeproj \
  -scheme ios-WK-UI-Webview \
  -destination 'generic/platform=iOS Simulator' \
  IPHONEOS_DEPLOYMENT_TARGET=12.0 build
```

Verified July 2026 against the iOS 26.5 simulator SDK. If the build cannot run in your environment, say so explicitly instead of claiming success.

## Structure

- `ios-WK-UI-Webview/ViewControllers/` — WK/UI controllers, fallback controller, `WIWebViewProvider`
- `ios-WK-UI-Webview/WebViewJavascriptBridge*` — bridge protocol pair; `WebViewJavascriptBridge.js.txt` is the JS side of the contract
- `ios-WK-UI-Webview/Constants.h` — centralized constants
- `.github/skills/` — skill set (mirrored for Claude Code in `.claude/skills/`)

## Conventions

- Preserve Objective-C conventions already present in the project
- Do not force SwiftUI migration unless explicitly requested
- Keep bridge protocol constants and JS file contract stable (`wvjbscheme://__WVJB_QUEUE_MESSAGE__`)
- Keep `Constants.h` values centralized; avoid scattering literals
- Favor minimal changes and regression-safe updates in this legacy codebase

## Skills

Skills live in `.github/skills/` and are discovered by Claude Code through symlinks in `.claude/skills/`.

| Skill | Use when |
|---|---|
| `webview-legacy-reference` | Historical context, best practices, migration strategy |
| `legacy-webview-analysis` | Mapping runtime flow and risk before any code change |
| `legacy-webview-implementation` | Applying a scoped Objective-C change (read -> gate -> implement -> validate) |
| `update-apple-webview-landscape` | Refreshing Apple/WebKit landscape facts in the references |
| `concise-output` | Compressing response prose without losing technical content |

Analysis before implementation: for behavior changes, run `legacy-webview-analysis` first and use its safe patch checklist as the gate into `legacy-webview-implementation`.

## Available Agents

### 1. WebView Legacy Analyst
Command: /webview-legacy-analyst

Use when:
- Mapping flow between `WKWebViewViewController` and `UIWebViewViewController`
- Auditing navigation delegates, KVO observers, and load lifecycle behavior
- Investigating regressions in Facebook/share or redirect behavior

### 2. JS Bridge Maintainer
Command: /js-bridge-maintainer

Use when:
- Changing ObjC <-> JS communication through `WebViewJavascriptBridge*`
- Registering/calling handlers and validating callback contracts
- Debugging protocol queue handling (`wvjbscheme://__WVJB_QUEUE_MESSAGE__`)

### 3. iOS WebView Modernizer
Command: /ios-webview-modernizer

Use when:
- Reducing deprecated API usage safely
- Improving reliability without rewriting the project architecture
- Adding focused tests around bridge/fallback/navigation behavior

## Selection Guide

Need help with...?
- Understanding old flow and side effects -> WebView Legacy Analyst
- Fixing bridge messages or JS handshake -> JS Bridge Maintainer
- Incremental modernization with low risk -> iOS WebView Modernizer
