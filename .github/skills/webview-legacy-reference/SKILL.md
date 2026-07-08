---
name: webview-legacy-reference
description: "Use when: documenting, teaching, or deciding WebView strategy with historical context, practical guidance, and migration paths between UIWebView and WKWebView."
---

# WebView Legacy Reference

## Purpose

Turn this repository into a practical knowledge base for Apple WebView legacy topics with positive framing:

- historical evolution
- practical usage patterns
- migration decision support
- safe maintenance guidance

## When To Use

Use this skill when requests involve:

1. historical context of UIWebView and WKWebView
2. best practices for navigation, delegation, and bridge contracts
3. migration strategy in legacy Objective-C codebases
4. repository-level guidance for maintainers and learners

## Required Output

1. Explain context with historical timeline and current relevance
2. Link recommendation to concrete references in `references/`
3. Distinguish learning/demo advice from production-critical advice
4. Provide safe next steps for this repository architecture

## Rules

- Use positive language for the term legacy: stable, battle-tested, and educational value
- Do not treat legacy as obsolete without context
- Always highlight compatibility and risk management
- Keep bridge protocol semantics explicit when cited
- Ground historical and behavioral claims in the files under `references/`; if a claim is not covered there, mark it `not in references` and cite an official Apple/WebKit source instead of asserting it from memory

## Reference Index

- references/uiwebview.md
- references/wkwebview.md
- references/webview-javascript-bridge.md
- references/migration-playbook.md
