# Go

## Naming

Read exported names with the package name and drop repeated words. Use `MixedCaps` for exported names and `mixedCaps` for internal ones, including constants. Keep familiar initialisms together, as in `URLParam` and `ID`.

Use a short, consistent receiver name. Keep familiar local names such as `ctx` and `err`. Start a public doc comment with the name it describes.

## Formatting

Use `gofmt` for Go files. Let it handle tabs and alignment. Group standard library imports above external packages when both appear.

Keep an opening brace on the declaration line. In a multiline call or composite literal, put a comma after the last item before a closing delimiter on its own line.

## Implementation

Use a pointer receiver when a method changes the same instance across calls.

Accept a standard interface such as `io.Writer` or `http.Handler` when it covers the job. For a single customizable operation, a named function type lets callers pass ordinary functions and combine them.

When an operation takes a context directly, put `ctx context.Context` first. In an HTTP handler, carry the request's context through the call.

Return `error` last. Check it beside the call and return early when the next step depends on success. In a chain of checks, stop at the first failure unless the API promises all errors.

Use named subtests with `t.Run` when cases share setup. Include the input and the unexpected result in failures.
