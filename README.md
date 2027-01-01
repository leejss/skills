<p align="center">
  <img src="assets/needle-and-maze.png" width="320" alt="A needle and scarlet thread tracing a path through a circular maze">
</p>

# Agent Skills

[![skills.sh](https://skills.sh/b/leejss/skills)](https://skills.sh/leejss/skills)

Reusable agent workflows for focused thinking, code understanding, durable knowledge, conversation records, and verified end-to-end exploration.

## Available skills

| Skill | Purpose |
| --- | --- |
| `chatwiki` | Use `$chatwiki` in Codex to turn a chat into a wiki with research sources and command results. |
| `client-architecture` | Separate View, Domain, and Data responsibilities in web and native client code. |
| `code-lore` | Extract project-agnostic, source-backed knowledge from selected code. |
| `code-primer` | Build and save prerequisite learning paths for understanding selected code. |
| `codeform` | Write and review Python, TypeScript, Swift, Go, and Rust code with consistent naming, formatting, and language idioms. |
| `gatekeeper` | Decide which work to delegate and assess the results before integration. |
| `recap` | Turn a conversation into a focused learning, project, handoff, or archive document. |
| `runtime` | Use `$runtime build` and `$runtime update` to maintain personal guides for development, verification, deployment, and log lookup. |
| `think-it-through` | Clarify a vague request through focused, opinionated dialogue. |
| `tracer-bullet` | Trace or build the smallest verified end-to-end path that resolves a key uncertainty. |

## Install

List the skills available in this repository:

```bash
npx skills add leejss/skills --list
```

Install one skill globally for Codex:

```bash
npx skills add leejss/skills --skill recap --agent codex --global
```

Install every skill globally for Codex:

```bash
npx skills add leejss/skills --skill '*' --agent codex --global
```

Replace `recap` with another skill name from the table to install a different skill.

Gatekeeper requires explicit invocation with `$gatekeeper` in Codex or `/gatekeeper` in Claude Code.

## Update

Update installed skills to their latest versions:

```bash
npx skills update --global
```

## Documentation

See [Effective Skill Design](docs/effective-skill-design.md) for the design principles used in this repository.
