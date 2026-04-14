---
name: code-review
description: Review recent code changes for correctness, security, and maintainability.
origin: ECC
---

# Code Review Skill

## When to Use
- Use after code changes, before merge, or when you need a second-pass quality check.

## How to Work
1. Inspect the diff.
2. Read surrounding code and call sites.
3. Check for bugs, security issues, and missing tests.
4. Separate confirmed issues from style-only comments.

## Output
- Findings by severity
- File references
- Suggested fix for each issue
