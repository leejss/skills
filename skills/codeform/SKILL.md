---
name: codeform
description: Write, refactor, or review Python, TypeScript, Swift, Go, and Rust code for clear names, consistent formatting, readable APIs, and idiomatic error handling. Use for naming decisions, formatting changes, and style reviews.
---

# codeform

Look for a nearby implementation, a caller, and a test. Follow the project's vocabulary and formatter. Preserve behavior during style changes. In a review, explain which call, failure, or change would be easier to understand.

## Common rules

### Naming

Read the name at the call site, including its package or receiver. Use the project's word for each concept. Name values for what they represent and actions for what the caller wants to do.

Make a condition read like a statement. Use a plural for a collection and a singular for one item. Include the unit when the type leaves it unclear. Keep abbreviations local unless the project uses them widely.

Use the same verb for the same action. Name tests after the behavior they protect. Preserve public names and serialized keys during internal cleanup.

### Formatting

Check the nearest formatter settings and nearby files. Let the configured tool decide indentation, line width, quotes, and punctuation. Keep edits in scope. In a review, run formatters in check mode.

Keep related lines together. Leave a blank line when the work changes purpose. Break long calls at argument boundaries and line up similar cases so the differences are easy to scan.

### Implementation

Keep shared arguments in the same order across related calls. Let a convenience function choose defaults and pass the work to one implementation. Keep the main steps visible in order. Extract a helper when its name captures a decision or a step worth understanding on its own.

Decide which values mean “missing” before applying a default. Preserve a deliberate zero, empty value, or false flag when the API accepts it. Convert equivalent inputs once, before the main work.

Handle cases that can finish early. Keep the usual path easy to follow. Translate a failure where you can explain it in the caller's terms. Preserve details the caller needs to recover.

Keep a one-call override local. When deriving settings from shared defaults, check which nested values a change could affect.

Document surprising defaults and failure cases at the public entry point. Put the reason for a required order or an unusual choice beside the code that depends on it.

Test the behavior through the caller's entry point. For an override, check what changed now and what the next call will see. Reuse the same cases across entry points that promise the same behavior.

## Language guides

Read only the guides for the code you write or review. Choose [Python](references/python.md), [TypeScript](references/typescript.md), [Swift](references/swift.md), [Go](references/go.md), or [Rust](references/rust.md). Follow local conventions when they differ.
