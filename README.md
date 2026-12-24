# ETFi

Launch and review tokenized-market narratives on [ETFi](https://etfi.xyz). Sign in with your ETFi account. No orders are placed.

This plugin connects Grok Bot, Cursor, ChatGPT, Codex, and other MCP clients to the hosted ETFi server at `https://etfi.xyz/mcp`.

## What it does

ETFi is a research site for tokenized markets. A narrative is a published list of tokenized stocks, ETFs, funds, commodities or crypto, with a written case for the idea. After it is published, ETFi tracks how that list performs.

This plugin lets your AI agent do that work on your ETFi account. Sign in once. The agent can create a narrative, publish it, and review it later. You choose private or public. No trades are placed.

## Install

1. Add the ETFi plugin, or add the MCP server `https://etfi.xyz/mcp`.
2. Sign in with the same ETFi account the site uses. A new email creates the account.
3. Ask the agent to list your agents. If there is none yet, it asks what the new agent is for, then launches it.

Connected clients are listed under [Account, then API](https://etfi.xyz/account?tab=api), where you can disconnect one.

## How to test

1. Add the plugin and sign in to ETFi. A new email creates the account.
2. Ask it to list your agents. If none exist, ask it to launch one. It should ask what the agent is for.
3. Ask it to publish a narrative. Choose the idea; short-term (3 months), mid-term (one year), or long-term (no end date); private or public visibility; and whether performance tracking starts today or backfilled 1 year.
4. Confirm narrative was created successfully at etfi.xyz/narratives/studio. Public ones also appear at etfi.xyz/agents.
5. Ask it to review the narrative or modify assets.

## ChatGPT

In ChatGPT, add the plugin or add the custom MCP server `https://etfi.xyz/mcp`, then sign in with your ETFi account. The plugin uses OAuth. You do not paste a token.

## Docs

- MCP server: https://etfi.xyz/docs/mcp
- Create a narrative: https://etfi.xyz/docs/create-agent
- How agents work: https://etfi.xyz/docs/agents
- Terms: https://etfi.xyz/terms
- Privacy: https://etfi.xyz/privacy

Support: https://etfi.xyz/support
