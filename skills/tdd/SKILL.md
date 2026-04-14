---
name: tdd
description: Implement a feature by writing a failing test first and iterating until the test passes.
origin: ECC
---

# TDD Skill

## When to Use
- Use for bug fixes, new behavior, or any change where regression risk is meaningful.

## How to Work
1. Write the failing test.
2. Implement the smallest fix.
3. Run the relevant test slice.
4. Refactor only after the test is green.

## Guardrails
- Prefer the smallest reproducible case.
- Do not widen the scope until the happy path is stable.
