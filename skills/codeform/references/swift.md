# Swift

## Naming

Use `UpperCamelCase` for types and protocols. Use `lowerCamelCase` for members, local names, and enum cases. Keep initialisms consistent with nearby APIs, as in `URLRequest` and `asURLRequest()`. Name Boolean properties as assertions, such as `isFinished`.

Read the call aloud. Use labels to clarify roles, as in `message(for:)` and `validate(statusCode:)`. Omit a label when the verb already makes the argument clear.

## Formatting

Follow the project's Swift formatter for indentation and wrapped parameters. Keep each label beside its argument. Break long chains before the dot so each step starts on its own line.

Keep short closures inline. Expand a closure with several steps into an indented block. Group related methods or a protocol conformance in an extension when it helps readers find them.

## Implementation

Keep a protocol focused on the behavior its callers need. Put shared defaults in an extension. Declare an overridable operation in the protocol itself when calls through the protocol should use the conforming type's version.

Return `Self` when a factory or chain should preserve the concrete type. Use `mutating` when a value type needs to change itself.

Use an optional for ordinary absence. Use `throws` when the caller needs a reason. Reserve `try?` for places where all failures mean the same thing. Use `guard let` when the rest of the function requires the value.

In tests, check the concrete result or error case and the detail that distinguishes it, such as a status code.
