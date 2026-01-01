# Claude Code Plugins

Custom plugins for [Claude Code](https://claude.com/code).

## Installation

### Add Marketplace

```bash
/plugin marketplace add shidetake/claude-code-plugins
```

### Install Individual Plugins

After adding the marketplace, you can install plugins:

```bash
/plugin install plugin-name@shidetake-plugins
```

Or use plugins directly without marketplace:

```bash
# Temporary (one session)
claude --plugin-dir /path/to/claude-code-plugins/plugins/plugin-name

# Permanent (add to ~/.claude/settings.json)
{
  "plugins": [
    "/path/to/claude-code-plugins/plugins/plugin-name"
  ]
}
```

## Creating a Plugin

### Basic Structure

```
plugins/your-plugin-name/
├── .claude-plugin/
│   └── plugin.json          # Required: Plugin manifest
├── commands/                # Optional: Slash commands
│   └── command-name.md
├── skills/                  # Optional: Auto-invoked skills
│   └── skill-name/
│       └── SKILL.md
└── README.md               # Plugin documentation
```

### plugin.json Example

```json
{
  "name": "your-plugin-name",
  "description": "Plugin description",
  "version": "1.0.0",
  "author": { "name": "Your Name" },
  "license": "MIT"
}
```

### Command Example (commands/example.md)

```markdown
---
description: What this command does
---

# Command Instructions

Instructions for Claude on how to execute this command.
Use $ARGUMENTS to access user input.
```

### Skill Example (skills/example-skill/SKILL.md)

```markdown
---
name: example-skill
description: Brief description of when Claude should use this skill automatically
---

# Skill Instructions

Detailed instructions for Claude on how to perform this skill.
Skills are automatically invoked by Claude when the task matches the description.
```

## Resources

- [Claude Code Documentation](https://code.claude.com/docs)
- [Plugin Development Guide](https://code.claude.com/docs/en/plugins)
- [Plugin Marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)

## License

MIT - See [LICENSE](LICENSE) file for details.
