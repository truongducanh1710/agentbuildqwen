# Go Rules

## Must Always
- Keep functions small and focused.
- Return errors explicitly and handle them at the call site.
- Prefer simple, readable control flow over cleverness.

## Must Never
- Ignore errors from IO, parsing, or network calls.
- Introduce mutable shared state without a clear need.
- Use package-level globals for data that should be injected.
