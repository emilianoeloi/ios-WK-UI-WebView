---
mode: agent
description: "Implement a focused fix or enhancement in Objective-C WebView/bridge code with low regression risk."
model: GPT-5 (copilot)
---

Implement a focused change in this legacy iOS WebView repository.

Input:
- Task description: ${input:task:Describe the bugfix or enhancement}
- Target files: ${input:targetFiles:Optional comma-separated files}
- Validation command: ${input:validation:Optional build/test command}

Delivery requirements:
1. Minimal Objective-C patch
2. Bridge/fallback behavior preserved or intentionally adjusted
3. Validation evidence (build/test or reasoning if not runnable)

Constraints:
- Preserve existing project style and APIs
- Avoid broad refactors unless explicitly requested
- Keep changes scoped and reversible
