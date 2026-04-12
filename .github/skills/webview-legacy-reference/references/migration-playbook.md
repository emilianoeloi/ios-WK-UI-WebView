# UIWebView -> WKWebView Migration Playbook (Legacy-Safe)

## Goal

Support incremental migration in old Objective-C codebases with low regression risk.

## Recommended Strategy

1. map current behavior before coding
2. preserve external contract first (URLs, handlers, callbacks)
3. migrate one flow at a time
4. validate navigation and bridge behavior after each step

## Checklist

- identify delegate callback dependencies
- identify KVO dependencies and lifecycle handling
- centralize URL patterns/constants
- compare pre/post behavior logs
- keep fallback strategy until confidence is proven

## Anti-Patterns

- rewriting bridge semantics during migration
- migrating all controllers at once
- mixing architecture rewrite with API migration

## Repository Alignment

This repository is a reference base for safe migration reasoning, not a forced rewrite template.
