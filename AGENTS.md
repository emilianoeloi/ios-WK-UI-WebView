---
name: iOS WebView Legacy Agents Registry
description: Agent registry for maintaining and evolving the Objective-C WKWebView/UIWebView sample with JS bridge.
---

# Project Agents

This repository is a legacy Objective-C iOS project focused on WebView behavior, fallback strategy, and JavaScript bridge integration.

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

## Notes

- Preserve Objective-C conventions already present in the project
- Do not force SwiftUI migration unless explicitly requested
- Keep bridge protocol constants and JS file contract stable
- Favor minimal changes and regression-safe updates in this legacy codebase
