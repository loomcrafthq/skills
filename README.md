# Loomcraft Skills

Agent Skills for [loomcraft](https://github.com/loomcrafthq/loomcraft) — the preset manager for AI coding agents.

Following the [Agent Skills](https://agentskills.io) open standard.

## Skills

| Skill | Description |
|-------|-------------|
| [ticket-craft](skills/ticket-craft/) | Create, enrich, organize, and track production-quality tickets. Platform-agnostic (Linear, Jira, GitHub Issues, Notion, Asana). |
| [testing-patterns](skills/testing-patterns/) | Universal testing principles: TDD workflow, role-based test matrices, seed data factories. Stack-agnostic. |

## Install

```bash
npx skills add loomcrafthq/skills
```

Or add individual skills:

```bash
npx skills add loomcrafthq/skills/ticket-craft
npx skills add loomcrafthq/skills/testing-patterns
```

## License

MIT
