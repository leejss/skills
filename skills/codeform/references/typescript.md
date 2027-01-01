# TypeScript

## Naming

Use `camelCase` for functions, variables, and properties. Use `PascalCase` for classes, interfaces, and type aliases. Keep ordinary `const` bindings in camel case. Follow the project's convention for shared constants.

Use `is` or `has` for checks. Give related types a shared name and a distinct role, as in `SafeParseSuccess` and `SafeParseError`.

## Formatting

Mark type-only imports with `type`. Keep runtime imports in their required order. Follow the package's choices for tabs or spaces, quotes, semicolons, and trailing commas.

Split a long object type by property and a long union by variant. When a call takes a large options object, give each option its own line.

## Implementation

Accept unchecked input as `unknown`. Narrow it with a runtime check before reading its fields. Give a reused check a type predicate that promises only what the check proves.

Let the input determine the result type when possible. If a schema transforms data, infer the return type from its output. A caller-supplied type argument alone cannot validate a value.

When outcomes carry different fields, give each outcome a literal tag and its own shape. Let callers narrow the union by checking the tag.

Decide separately what an omitted key, `undefined`, and `null` mean. Spreading an options object can overwrite a default with `undefined`. Filter it out only if the API treats it as missing.

For a public generic or overload, check the inferred type alongside the runtime result. Include a call the compiler should reject when that distinction matters.
