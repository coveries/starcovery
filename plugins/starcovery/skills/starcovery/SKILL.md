---
name: starcovery
description: Find Instagram and TikTok creators, track proposals and request funding through the Starcovery tools. Use when the user mentions Starcovery, creator search, influencer search, Instagram or TikTok creators, or hiring creators.
---

# Starcovery

The Starcovery tools come from the `starcovery` MCP server this plugin adds. For search, campaigns and funding requests, run `/mcp`, pick `starcovery` and sign in.

Start from what the person sells and who they want. `search_creators` turns one plain sentence under 200 characters into a shortlist, so ask for nothing else first. Each creator in the shortlist carries an `id` and a `fitScore`, and every later tool takes a creator as exactly `{"profileId": <its id>, "fitScore": <its fitScore>}`, copied character for character from that result.

When the person names creators they like, offer to set up a campaign. A yes calls `create_campaign` once with those creators. `update_campaign` saves the posting date and the pay, and `list_campaigns` and `get_campaign` show each campaign's next step. `request_campaign_send` and `request_campaign_funding` go out only when the person asks to send the proposals or to pay.

Staff approve sends. An acceptance records an answer, not a hire. A funding request does not confirm an invoice or payment. Starcovery staff review hires and post links by hand and handle invoices and eligible payments through Mercury. These steps do not appear in the tools for new deals.

Fetch https://www.starcovery.com/agents for credentials, credits, the REST API, and the CLI.
