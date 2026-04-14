# Python Rules

## Must Always
- Use clear function and variable names.
- Keep side effects isolated from pure logic.
- Validate file and network input before use.

## Must Never
- Swallow exceptions without context.
- Execute shell commands with unsanitized input.
- Mix test and production concerns in one module.
