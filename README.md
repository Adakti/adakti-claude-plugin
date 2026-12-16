# Adakti for Claude

Ask Claude about your own trading. This plugin connects Claude Code to your [Adakti](https://adakti.com) journal, the trading journal built for prop firm traders.

Access is **read-only**: Claude can read your journal, but it cannot place an order or change anything.

## What you can ask

- "Review my trading week."
- "How much can I still lose today before I hit my daily loss limit?"
- "Which mistake cost me the most this month?"
- "Does my opening range setup make money?"
- "Am I profitable after evaluation fees and resets?"
- "Which high impact news is coming this week?"

More examples in the [prompt library](https://adakti.com/integrations/ai-assistants/prompts).

## Install

You need an [Adakti account](https://adakti.com) whose plan includes the AI connector (see [pricing](https://adakti.com/pricing)). In Claude Code:

```
/plugin marketplace add Adakti/adakti-claude-plugin
/plugin install adakti@adakti
```

Then run `/mcp`, choose `adakti` and sign in. Click **Allow** in the Adakti window that opens.

## Claude on the web, ChatGPT, Cursor

You do not need this plugin. Add this address as a custom connector:

```
https://adakti.com/api/mcp
```

The [connection guide](https://adakti.com/integrations/ai-assistants) covers each app.

## What Claude can read

Accounts, trades, tags, playbooks, performance, prop firm progress, payouts and costs, journal entries, the screenshots you attached, and the economic calendar.

## Privacy

- You sign in with your own Adakti account. This repository contains no key and no data.
- Your email address and broker credentials are never sent to the AI.
- You can disconnect the AI at any time in Adakti, under Settings, AI connectors.
- What Claude reads is processed by Anthropic under its own privacy policy.

See the [Adakti privacy policy](https://adakti.com/legal/confidentialite).

## Disclaimer

Adakti is an analytics tool, not investment advice. Trading futures and forex carries a substantial risk of loss.
