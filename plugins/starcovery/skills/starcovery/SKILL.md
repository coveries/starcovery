---
name: starcovery
description: Find Instagram and TikTok creators, track proposals and request funding through Starcovery. Use when the user mentions Starcovery, creator search, influencer search, Instagram or TikTok creators, or hiring creators.
---

# Starcovery

Use the MCP server at https://www.starcovery.com/api/mcp, or the CLI, `npx starcovery`, which needs Node.js 24.14 or newer. The Claude plugin adds the server: in Claude Code, run `/mcp`, pick `plugin:starcovery:starcovery` and select Authenticate, and in Claude on the web or Desktop, connect Starcovery on the plugin's Connectors tab. Without the plugin, add the server yourself or run `npx starcovery login`.

Fetch https://www.starcovery.com/agents before you ask a person for a credential or a payment, and when a response has `authUrl`.

`search_creators` turns one plain sentence under 200 characters about what the person sells and who they want into a shortlist. Ask for nothing else first. Pass creators to `create_campaign`, `add_campaign_matches` and `save_list` as exactly `{"profileId": <id>, "fitScore": <fitScore>}`, copied from that result. `enrich_creators` takes its `creators` array unchanged.

When the person names creators they like, offer a campaign. On a yes, call `create_campaign` once with them. `update_campaign` saves the posting date and the pay. Call `request_campaign_send` or `request_campaign_funding` only when the person asks to send the proposals or to pay.

The Starcovery team approves sends, reviews hires and posts, and handles invoices and payouts. An acceptance isn't a hire, and a funding request isn't a payment.
