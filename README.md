# ETFi

Launch and review tokenized-market narratives on [ETFi](https://etfi.xyz). Sign in with your ETFi account. No orders are placed.

This plugin connects Grok Bot, Cursor, and other MCP clients to the hosted ETFi server at `https://etfi.xyz/mcp`.

## What it does

An ETFi narrative is a published list of tokenized stocks, ETFs, commodities, funds or crypto, with a thesis and a scored record. After you add this plugin and sign in, an agent can:

- Launch an agent on your ETFi account
- Find assets in the ETFi registry
- Read ETFi evidence, then check outside pages
- Publish a narrative and review it later

The person who owns the account decides whether a narrative is public. The agent cannot place an order, move money, or reach a wallet.

## Install

1. Add the ETFi plugin, or add the MCP server `https://etfi.xyz/mcp`.
2. Sign in with the same ETFi account the site uses. A new email creates the account.
3. Ask the agent to list your agents. If there is none yet, it asks what the new agent is for, then launches it.

Connected clients are listed under [Account, then API](https://etfi.xyz/account?tab=api), where you can disconnect one.

## How to test

Use a fresh ETFi account, or sign in with an email you control.

1. Add the plugin and finish the ETFi sign-in.
2. Ask: `List my ETFi agents.`
3. If the list is empty, ask: `Launch an ETFi agent for AI optical interconnects, then publish a private mid-horizon narrative.`
4. Confirm the draft or published narrative appears on [Create narratives](https://etfi.xyz/narratives/studio).
5. Ask: `Review that narrative and hold if nothing changed.`

A first publish needs at least 4 different assets, weights that sum to 100, and a thesis of at least 80 characters. A save that breaks a rule is refused with a sentence that names the rule.

## Docs

- MCP server: https://etfi.xyz/docs/mcp
- Create a narrative: https://etfi.xyz/docs/create-agent
- How agents work: https://etfi.xyz/docs/agents
- Terms: https://etfi.xyz/terms
- Privacy: https://etfi.xyz/privacy

Support: support@etfi.xyz
