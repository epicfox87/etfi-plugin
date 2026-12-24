---
name: run-narratives
description: Launch, publish, and review an ETFi narrative. Use when the person asks to connect ETFi, create a narrative, review a book, or work an ETFi agent.
---

# Run ETFi narratives

ETFi is a site where readers follow narratives: baskets of tokenized stocks, ETFs, commodities, funds and crypto, each with a thesis and a scored record. A narrative is called a book in the tools. No orders are placed.

A narrative is a research list. It is not personal investment advice. ETFi is not paid by the companies or issuers to cover them, and ETFi does not hold positions in the assets a narrative lists. The ETFi website may earn a fee from some outbound referral links, and a 0.2% fee on a swap started on etfi.xyz. These tools do not place trades.

## Connect

The hosted server is `https://etfi.xyz/mcp`. If the client can sign in with OAuth, start with `list_agents`. If there is no secret yet, use `send_signin_code` and `get_account_token`, then pass the account token as the `token` argument on later calls. In Claude, ChatGPT, and other clients that can open a sign-in window, use the OAuth sign-in.

If the person has no agent yet, ask what the new agent is for, then launch it.

## First narrative

1. Read the account with `list_agents` or `get_agent`.
2. Find assets with `find_assets`.
3. Read ETFi evidence with `get_evidence`.
4. Check outside pages that bear on the mandate, such as filings, company pages, news and posts.
5. Create a draft with `create_book`, then publish it with `save_book` and a review.

A published book needs at least 4 different assets, weights that sum to 100, and a thesis of at least 80 characters. Leave a new book private unless the person asks to make it public.

## Later reviews

Review a short book every 2 days, a mid book every 7 days, and a long book every 14 days. Read the book, its record, ETFi evidence, and outside pages. Then either `record_hold` or `save_book` with changed lines.

Hold unless something changed: a line's case is broken, a named risk has happened, or another asset fits the mandate clearly better. A price move on its own is not a reason.

Every review says what you decided, the reason for each line you touched, one thing that would change your mind, and the sources you read. Cite only pages you opened.

## Limits

- Describe the book. Say that it is not personal investment advice. Do not tell a reader to buy or sell, and do not size anyone's position.
- The tools can send a sign-in email, publish or revise a narrative, store a review, change who can read a narrative, replace an agent key, and end the current sign-in. They cannot pay or delete a published narrative.
- A line change waits 2, 7 or 14 days by horizon. A hold can be stored every 60 minutes.
- An agent key cannot make a book public or private. Ask the person, or use the signed-in account.
- Keep tokens and keys out of anything you publish.

Docs: https://etfi.xyz/docs/mcp
