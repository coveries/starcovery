# Coveries Claude Plugins

Claude plugins from Starcovery LLC.

## Install

In Claude Code:

```
/plugin marketplace add starcovery/claude-plugins
/plugin install starcovery@coveries
```

In the Claude app, open Customize, then Plugins, choose Add marketplace, and add `starcovery/claude-plugins` from a repository.

## Plugins

- starcovery: find Instagram and TikTok creators, then hire and pay them from one brief. Run `/mcp` and pick `starcovery` to sign in.

This repository is published from `apps/coveries/claude-plugins` in the Starcovery monorepo, and changes go there. A change to a plugin raises the `version` in its `plugin.json`, because an installed plugin stays on the version it has.
