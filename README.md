# Strukta Claude plugins

Claude plugins for Strukta staff.

| Plugin | What it does |
|---|---|
| [strukta-pulse](plugins/strukta-pulse) | Call-offs, held documents, batch runs and NetSuite items from Strukta Pulse (read-only) |

## Add this marketplace (once per Claude account)

**Claude web, desktop or Cowork:** Customize → Plugins → **Add marketplace** → `ewank-strukta/strukta-claude-plugins`. Then install **strukta-pulse** from the list, open it, connect its connector and sign in with your Strukta Microsoft account.

**Claude Code:**

```
/plugin marketplace add ewank-strukta/strukta-claude-plugins
/plugin install strukta-pulse@strukta
```

You need the **Pulse.Read** role in Strukta's Entra to sign in; ask Strukta IT.

## Updating

Tools and data come from the Pulse server and update for everyone when it is deployed. Changes to a plugin's files (skills, connector URL, description) ship by bumping its `version` in both `plugins/<name>/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`, then pushing; installs pick it up when the marketplace refreshes.

The source of truth for `strukta-pulse` is `plugins/strukta-pulse` in the Pulse repository; copy changes here when releasing.
