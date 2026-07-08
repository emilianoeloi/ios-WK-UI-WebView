---
description: Copilot instructions for this legacy Objective-C iOS project focused on WKWebView/UIWebView behavior and JavaScript bridge integration.
---

# Copilot Instructions

## Project Intent

This repository is an iOS legacy playground (Objective-C, circa iOS 8/9 era) created to explore:
1. `WKWebView` configuration and lifecycle
2. `UIWebView` fallback behavior
3. ObjC <-> JS communication using `WebViewJavascriptBridge` and `WKWebViewJavascriptBridge`

Primary source of truth for scope is the root `README.md` and existing code under `ios-WK-UI-Webview/`.

## Workflow Rules

- Keep changes minimal and localized in legacy code.
- Prefer Objective-C patterns already used in the project.
- Do not introduce SwiftUI, Combine, or large architectural rewrites unless explicitly requested.
- Keep public bridge APIs and protocol constants backward compatible.
- Validate behavior through flow reasoning around load lifecycle and delegate callbacks.

## Guardrails For This Codebase

- Treat `WebViewJavascriptBridge.js.txt` and `WebViewJavascriptBridgeBase.*` as a protocol pair.
- Preserve `wvjbscheme` and queue host semantics unless migration is explicitly requested.
- Be careful with observer/delegate lifecycle (avoid leaks/crashes from KVO or delegate replacement).
- Maintain fallback pathways when editing WebView controllers.
- Keep `Constants.h` values centralized; avoid scattering literals.

## Quality Baseline

- Changes should compile in Objective-C context (no mixed-language assumptions).
- The canonical build command (with the deployment-target override modern Xcode requires) lives in `AGENTS.md`.
- Prefer focused unit tests when touching parsing, routing, or bridge message transformations.
- Add comments only where behavior is subtle (navigation edge cases, bridge queue logic).
- Keep naming stable and explicit for maintainability in an old codebase.

## Communication Efficiency

Default tone is concise.

Rules:
- Skip affirmations and filler
- Respond directly
- No long summaries unless requested
- Keep explanations practical and code-linked

For maximum token compression, load `skills/concise-output/SKILL.md`.

When the request is educational/historical or asks for best practices around Apple WebView, load `skills/webview-legacy-reference/SKILL.md`.
When the request asks for latest Apple/WebKit changes, policy updates, or browser engine scope changes, load `skills/update-apple-webview-landscape/SKILL.md`.
