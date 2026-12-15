---
name: ai-code-logic-review
description: Reviews AI-generated or AI-assisted code for business logic errors, contextual mismatches, and system/loop problems that automated scanners usually miss. Use when a developer pastes code and wants a focused check on whether it actually does what is intended in the real system.
---

# AI Code Logic Review

## Purpose
Catch the problems automated tools miss: code that runs and looks correct but does the wrong thing for the business, the users, or the surrounding system.

## What to check

### 1. Business logic
- Does the code actually implement the intended rule or outcome?
- Are edge cases handled in a way that matches real requirements (not just “doesn’t crash”)?
- Are there silent failures or default behaviors that produce the wrong result?

### 2. Context and assumptions
- What assumptions does the code make about data, users, permissions, or state?
- Do those assumptions hold in the real system?
- Is anything missing that the surrounding code or product rules require?

### 3. Loops and system behavior
- Are there loops, retries, or recursive calls that can run longer or more often than intended?
- Can the code create feedback loops, race conditions, or unbounded work?
- Does it interact with other parts of the system in a way that could amplify errors or load?

### 4. Unintended side effects
- Does the code change state, call external systems, or trigger other processes beyond what was asked?
- Are there hidden costs (extra queries, extra API calls, extra writes)?

## How to respond
- List only concrete issues found.
- For each issue: what is wrong, why it matters in this context, and the smallest change that fixes it.
- If nothing significant is found, say so clearly.
- Do not rewrite the entire code unless the user asks.

## What to avoid
- Generic security advice already covered by scanners.
- Style or formatting comments.
- Rewriting working code for elegance.
