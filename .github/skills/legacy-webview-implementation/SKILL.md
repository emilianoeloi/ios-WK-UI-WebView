---
name: legacy-webview-implementation
description: "Use when: implementing Objective-C changes in WKWebView/UIWebView flow, JavaScript bridge, and navigation behavior with minimal risk."
---

# Legacy WebView Implementation

## Purpose

Implement production-safe fixes and enhancements in this legacy iOS WebView project.

## Implementation Checklist

1. Confirm target behavior from README and current code path
2. Patch minimally in Objective-C and preserve existing conventions
3. Keep WKWebView and fallback expectations aligned
4. Preserve bridge contract (handler names, protocol queue semantics)
5. Add focused tests when behavior can be isolated

## Quality Rules

- Keep architecture simple and focused on requested behavior
- Do not change unrelated files or flows
- Prefer centralized constants over duplicated literals
- Add comments only for non-obvious bridge/navigation edge cases

## Definition of Done

- Change is scoped and understandable
- Core navigation/bridge flow remains stable
- Validation completed (build/test or explicit limitation note)
- No accidental API or contract breakage
