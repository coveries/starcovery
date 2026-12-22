---
name: campaign-status
description: Show where each Starcovery campaign stands and its next step
argument-hint: campaign name, optional
---

Call the Starcovery `list_campaigns` tool. If $ARGUMENTS names a campaign, call `get_campaign` for it and read its `currentSteps`. For each campaign, say in one line what is done and the next step from `nextStep`, including who takes it. If the tool asks for a sign-in, tell the person to sign in: in Claude Code, run `/mcp`, pick `plugin:starcovery:starcovery`, and sign in; in Claude on the web or Claude Desktop, connect Starcovery on the plugin's Connectors tab.
