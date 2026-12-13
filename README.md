# AdCopilot agent skill

An agent skill that connects your AI agent to [AdCopilot](https://adcopilot.cloud)'s
Google connector, the hosted MCP server for Google Ads, Google Analytics 4,
Search Console and Tag Manager, and tells it how to work on your accounts
safely.

- **The connector:** `https://mcp.adcopilot.cloud/mcp`, over Streamable HTTP.
- **Sign-in:** OAuth with your own Google account, in your browser. There is no
  API key and nothing secret to paste.
- **Safety:** the skill has your agent propose each change first and make it
  after you say yes, and build new campaigns paused. AdCopilot itself never
  removes a campaign, ad or keyword in one step (where removing one is
  offered, the first request only shows what would go), cannot delete an ad
  group or an asset, and never publishes a Tag Manager version. Proposing
  first is an instruction to your agent, not a lock: for a hard stop, set
  your client to ask before AdCopilot's write tools.

## Install

With the [skills](https://skills.sh) CLI (Claude Code, Codex, Cursor, Gemini CLI,
OpenClaw and many more agents):

```bash
npx skills add AtromxIntelligence/adcopilot-agent-skill --skill adcopilot-google-ads
```

For [OpenClaw](https://docs.openclaw.ai) only, add `-a openclaw`.

Then add the connector to your agent and sign in. The skill gives the line for
each client, and every client's steps are at https://adcopilot.cloud/connect.

## Before you start

You need an AdCopilot workspace:
[sign up with your Google account](https://app.adcopilot.cloud/signup?utm_source=agent-skill&utm_medium=listing).
There is a Free plan, which covers Google only, and paid plans priced by ad
platform, and your first workspace gets a free trial of every ad platform:
see [pricing](https://adcopilot.cloud/pricing).

AdCopilot's other connectors (Microsoft Advertising with Microsoft Clarity,
LinkedIn Ads, X Ads, Amazon Ads, TikTok Ads, Shopify, WooCommerce and
HubSpot) each have their own address and sign-in. This skill covers the Google
connector; see [platforms](https://adcopilot.cloud/platforms) for what is
connected today.

## What is in this repository

| Path | What it is |
| --- | --- |
| `skills/adcopilot-google-ads/SKILL.md` | The skill |

## Links

- Docs: https://adcopilot.cloud/docs/
- Security: https://adcopilot.cloud/security
- Privacy: https://adcopilot.cloud/privacy
- Terms: https://adcopilot.cloud/terms
- Support: support@adcopilot.cloud

AdCopilot is made by Atromx Intelligence. It is not affiliated with or endorsed
by Google or by any other platform named here. Google Ads is a trademark of
Google LLC; other names are trademarks of their owners.

## License

[MIT No Attribution](LICENSE).
