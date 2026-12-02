# Agrowise AI Marketplace

The public plugin marketplace for **Agrowise**: Claude Code and Codex plugins
that connect your AI assistant to Agrowise's curated, cited agricultural
research.

## Structure

- `.claude-plugin/marketplace.json` — the marketplace manifest consumed by Claude Code's plugin marketplace system.
- `plugins/` — individual plugin sources. Each plugin lives in its own subdirectory with its own `.claude-plugin/plugin.json` (or Codex equivalent).

## Adding this marketplace to Claude Code

```
/plugin marketplace add agrowise-ai/agrowise-ai-marketplace
```

Then browse and install plugins with `/plugin install <plugin-name>@agrowise-ai-marketplace`.

## Adding a new plugin

Everything here is public. Only add plugins meant for Agrowise customers;
internal company plugins do not belong here.

1. Create a new directory under `plugins/<plugin-name>/`.
2. Add the plugin's manifest and skill/agent/command files.
3. Register the plugin in `.claude-plugin/marketplace.json`.
4. Open a PR.

## Status

No plugins published yet.
