---
name: security-scan
description: Inspect a change set for likely security issues and unsafe patterns.
origin: ECC
---

# Security Scan Skill

## When to Use
- Use for auth changes, data access, file handling, network calls, or any code that handles user input.

## How to Work
1. Identify the trust boundary.
2. Check validation, escaping, and authorization.
3. Look for secret leakage and unsafe logging.
4. Confirm the fix is narrow and testable.

## Output
- Critical risks first
- Concrete file references
- Recommended remediation
