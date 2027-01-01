# Rust

## Naming

Use `snake_case` for modules, functions, fields, and bindings. Use `UpperCamelCase` for types, traits, and enum variants. Use `SCREAMING_SNAKE_CASE` for constants and statics.

Use `is_*` for a check and `as_*` for a cheap view. For conversion methods, use `to_*` when the caller keeps the original and `into_*` when the method takes ownership.

## Formatting

Use `rustfmt` with the crate's edition and workspace settings. Put longer bounds in a `where` clause, one constrained type per line. Keep attributes beside the item they describe.

Break long method chains before the dot. Give each match arm its own line and use a block for an arm with several steps.

## Implementation

Borrow for inspection. Return a slice or a reference when the source can outlive the result. Use an owned result when reading from a temporary buffer that will be reused or dropped.

Accept the capability the operation needs, such as `Read` or `Write`. Let callers pass a borrowed reader or writer when they need it again.

Use `Option` for a missing value and `Result` for a failure the caller can act on. Propagate errors with `?`. Use `map_err` where a lower-level error needs a different form.

Document when a borrowed view is available or an operation can fail. If a slice and a stream should produce the same result, exercise both with the same input, including malformed data.
