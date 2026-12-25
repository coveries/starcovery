# Starcovery Claude Plugins

Claude plugins from Starcovery.

## Install

In Claude Code:

```
/plugin marketplace add coveries/starcovery
```

```
/plugin install starcovery@starcovery
```

In Claude on the web or Claude Desktop, open Plugins in the sidebar, or Customize, then Plugins. Choose Add, then Add marketplace, and enter `coveries/starcovery`. Then select Starcovery and Add.

## Plugins

- starcovery: find Instagram and TikTok creators, track proposals and request funding. The Starcovery team handles invoicing and eligible payouts. Run `/mcp`, pick `plugin:starcovery:starcovery`, and select Authenticate to sign in.

This repository is published from `apps/starcovery/claude-plugins` in the Coveries monorepo, and changes go there. A change to a plugin raises the `version` in its `plugin.json`, because an installed plugin stays on the version it has.
