# Starcovery Claude Plugins

Claude plugins from Starcovery.

## Install

In Claude Code:

```
/plugin marketplace add coveries/starcovery
/plugin install starcovery@starcovery
```

In the Claude app, open Customize, then Plugins, choose Add marketplace, and add `coveries/starcovery` from a repository.

## Plugins

- starcovery: find Instagram and TikTok creators, track proposals and request funding. Starcovery staff handle invoices and eligible payouts through Mercury. Run `/mcp`, pick `plugin:starcovery:starcovery`, and select Authenticate to sign in.

This repository is published from `apps/starcovery/claude-plugins` in the Coveries monorepo, and changes go there. A change to a plugin raises the `version` in its `plugin.json`, because an installed plugin stays on the version it has.
