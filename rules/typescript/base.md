# TypeScript Rules

## Must Always
- Prefer explicit types for public interfaces.
- Keep async flows error-aware with clear rejection handling.
- Validate external input before using it in business logic.

## Must Never
- Hide `any` behind unrelated helper names.
- Leave unhandled promise paths in user-facing code.
- Introduce `console.log` debugging in committed code.
