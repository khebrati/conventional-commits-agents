# Conventional Commits Agent Skill

An [Agent Skill](https://agentskills.io) that teaches AI coding agents the [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) specification.

## Files

| File | Purpose |
|---|---|
| `skills/conventional-commits/SKILL.md` | Full agent skill for AI tools (opencode, Claude Code, VS Code, etc.) |
| `AGENTS.md` | Simplified version — drop into any project root to teach the AI |
| `index.json` | Discovery manifest for opencode's `skills.urls` |

## Usage

### opencode

Add to your `opencode.json`:

```json
{
  "skills": {
    "paths": ["./path/to/conventional-commits-skill"]
  }
}
```

Or if hosted at a URL:

```json
{
  "skills": {
    "urls": ["https://<your-domain>/.well-known/skills/"]
  }
}
```

### Claude Code / VS Code / other Agent Skills clients

Clone or download this repo and place it in the skills directory for your tool:

```
~/.claude/skills/conventional-commits/
└── SKILL.md
```

### Any AI agent (project instructions)

Place `AGENTS.md` in your project root. Agents that support `AGENTS.md` or `CLAUDE.md` will read it and follow Conventional Commits when writing commit messages.

## References

- [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) — the specification
- [Agent Skills](https://agentskills.io) — the open format for extending AI agents
- [Agent Skills Specification](https://agentskills.io/specification) — format reference

## License

[CC-BY-3.0](LICENSE)
