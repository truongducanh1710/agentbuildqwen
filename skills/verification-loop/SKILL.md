---
name: verification-loop
description: Define a check-while-you-build loop for high-risk changes.
origin: ECC
---

# Verification Loop Skill

## When to Use
- Use for risky refactors, multi-step changes, or anything that can fail late.

## How to Work
1. Choose checkpoint tests before coding.
2. Verify each phase before moving on.
3. Stop on the first confirmed failure.
