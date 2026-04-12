---
description: "Use when: working on legacy iOS WebView flows, fallback strategy, and JS bridge maintenance."
applyTo: "**/*"
---

# Mobile Product Instructions

- Use root `README.md` and existing Objective-C code as source of truth for project scope
- Preserve compatibility between `WKWebView` path and `UIWebView` fallback path when changing navigation logic
- Keep JS bridge behavior stable (`WebViewJavascriptBridgeBase`, `WebViewJavascriptBridge.js.txt`, `WKWebViewJavascriptBridge`)
- Prefer minimal edits that reduce regression risk in this 11-year-old codebase
- Keep constants and URL patterns centralized in `Constants.h`

## Do Not

- Do not introduce SwiftUI-first patterns in this legacy Objective-C project unless requested
- Do not rewrite bridge protocol semantics without explicit migration scope
- Do not change delegate/KVO lifecycle casually (high crash risk)
