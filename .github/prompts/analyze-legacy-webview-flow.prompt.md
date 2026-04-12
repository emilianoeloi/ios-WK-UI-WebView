---
mode: agent
description: "Analyze this legacy iOS project flow and return an implementation-safe behavior map based on README and Objective-C code."
model: GPT-5 (copilot)
---

Analyze the current behavior of this legacy iOS WebView project.

Input:
- Scope path: ${input:scopePath:Path to file or folder to analyze}
- Focus topic: ${input:focusTopic:bridge|fallback|navigation|kvo|all}

Required output sections:
1. Objective inferred from README and current files
2. Runtime flow (entry points, delegates, lifecycle)
3. Bridge contract map (handlers, queue, protocol)
4. Risk points and regression hotspots
5. Safe implementation checklist for next patch

Constraints:
- No speculative rewrite proposals
- No generic architecture templates
- Ground every point in concrete files/symbols
