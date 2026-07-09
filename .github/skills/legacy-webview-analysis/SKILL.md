---
name: legacy-webview-analysis
description: "Use when: analyzing Objective-C WebView legacy flows, fallback behavior, and bridge contracts before implementing changes."
---

# Legacy WebView Analysis

## Purpose

Use this skill to understand and document the real runtime behavior of the project before changing code.

## Required Output

1. Objective and scope
- What the app demonstrates according to README and code
- Which flow is being analyzed (WK, UI fallback, bridge, sharing)

2. Runtime map
- Entry controller(s)
- Delegate chain
- Navigation/load lifecycle
- Observer interactions

3. Bridge contract map
- Handler registration points
- Handler call points
- Queue protocol and JS bridge file coupling

4. Risk points
- Crash risks (KVO/delegate lifecycle)
- Behavioral regressions (redirect/share/forward)
- Backward compatibility risks

5. Safe patch checklist
- Minimal file touch set
- Verification strategy
- Rollback considerations

## Rules

- Always cite concrete files/symbols
- No rewrite proposals by default
- No implementation in analysis-only tasks
