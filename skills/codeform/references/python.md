# Python

## Naming

Use `snake_case` for modules, functions, methods, and variables. Use `PascalCase` for classes and exceptions, and `UPPER_SNAKE_CASE` for module constants. Prefix internal helpers with one underscore.

Use `is_` or `has_` for a yes-or-no check. Use a property for a value the caller reads and a method for an action. Start pytest test functions with `test_`.

## Formatting

Indent with four spaces. Separate standard library, third-party, and local imports with blank lines. Follow the project's import sorter for grouping names from one module.

Leave two blank lines between top-level definitions. Wrap long calls inside parentheses, with one argument per line and a trailing comma. Align the closing parenthesis with the start of the statement.

## Implementation

Name common parameters in the signature. Pass options through `**kwargs` when a wrapper delegates them to another function. Use `setdefault` when the wrapper supplies a default that callers can override.

Use `is None` when `None` means missing. When `None` is a valid choice, check key membership or use a private sentinel. Keep that sentinel inside the implementation.

Use `with` when the function owns a resource for one operation. Leave a caller's resource open unless the API transfers ownership.

When a flag changes the return type, consider `@overload` with `Literal` so callers get the precise type. Keep the runtime logic in one function.

Use a short docstring to explain what gets returned or raised. With pytest, parameterize cases that differ only in input and expected outcome.
