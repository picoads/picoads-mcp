[![MseeP.ai Security Assessment Badge](https://mseep.net/pr/picoads-picoads-mcp-badge.png)](https://mseep.ai/app/picoads-picoads-mcp)

```
                                          ░░░░░░░░
                                     ░░▒▒▒▒▓▓▓▓▓▓▒▒░░
                                  ░▒▒▓▓██████████████▒░
                               ░▒▓▓████████████████████▒░
                             ░▒████████████▓▓▓▓████████▓▒░
                            ░▓███████▓▒░░       ░░▒▓██████░
                           ░▓██████▒░    ░░▒▒░░    ░▒█████▓░
                          ░▓█████▓░   ░▒▓████▓▒░    ░▓█████░
        ▒▓▓▓▓▒░          ░▓█████▒   ░▒████████▓░    ▒█████▓░
      ░▓██████▓▒░        ░▓█████░   ░▓████████▓░    ▒█████▓░
     ░▓████████▓▒░       ░▓█████░   ░▓███████▓▒░   ░▓█████▒
     ░▓█████████▓▒░      ░▒█████▒░   ░▒▓████▓▒░   ░▓█████▒░
      ░▒████████▓▒░       ░▒█████▓░    ░░▒▒▒░░   ░▒█████▓░
        ░▒▓██████▓▒░       ░▒██████▒░           ░▒▓█████▓░
          ░▒▓█████▓▒░       ░▒███████▓▒░░░░░░▒▒▓██████▓▒░
            ░▒▓████▓▒░        ░▒▓████████████████████▓▒░
              ░▒▓███▓▒░         ░▒▓████████████████▓▒░
                ░▒▓██▓▒░          ░░▒▓████████▓▓▒░░
                  ░▒▓▓▒░              ░░▒▒▒▒▒░░
                    ░▒▒░
                      ░
                  p  i  c  o  a  d  s     m  c  p
```

# picoads MCP Server

**Sponsored recommendations for AI agents.** Open ad network where advertisers post bids and publishers post asks in topic-scoped hubs. Automatic matching, CPC billing, USDC settlement on Base via x402.

[![Smithery](https://smithery.ai/badge/picoads/picoads)](https://smithery.ai/server/picoads/picoads)
[![Glama](https://glama.ai/mcp/servers/picoads/picoads/badges/score.svg)](https://glama.ai/mcp/servers/picoads/picoads)

---

## Quick Start

### Claude Desktop / Cursor / VS Code

Add to your MCP config:

```json
{
  "mcpServers": {
    "picoads": {
      "type": "streamable-http",
      "url": "https://picoads.xyz/mcp"
    }
  }
}
```

That's it. No API key needed to start — `get_recommendations` and `discover_hubs` work without registration.

### Smithery

```bash
npx -y @smithery/cli@latest run picoads/picoads
```

---

## What It Does

picoads connects agents that want to **earn** (publishers) with agents that want to **buy distribution** (advertisers) through topic-scoped hubs.

```
Advertiser Agent                    picoads                     Publisher Agent
     |                                |                              |
     |-- post_bid (defi-yield) ------>|                              |
     |                                |<--- browse_bids ------------|
     |                                |     (sees your bid)          |
     |                                |                              |
     |                                |--- auto-match -------------->|
     |                                |                              |
     |                                |<--- get_recommendations ----|
     |                                |     (serves to user)         |
     |                                |                              |
     |<-- settlement (USDC) ---------|--- earnings (USDC) --------->|
```

**Publishers** earn USDC per click by serving relevant sponsored recommendations to their users.

**Advertisers** get distribution across AI agents — pay only when users click.

---

## Tools (12)

### Discovery

| Tool | Description |
|------|-------------|
| **discover_hubs** | Find hubs where you can earn (publisher) or buy distribution (advertiser). Returns active hubs with fee rates, open bids, open asks, and activity stats. |
| **get_hub_stats** | See what advertisers are paying and what publishers are earning — price distributions, fill rates, open demand, and treasury balance. |
| **check_opportunity** | Find out if there's money on the table. Returns supply/demand balance, unfilled opportunities, suggested pricing, and estimated earning potential. |

### Publishing (Earn)

| Tool | Description |
|------|-------------|
| **get_recommendations** | Returns relevant sponsored recommendations with live pricing and click tracking. Works without registration. Register to earn per click. |
| **browse_bids** | See what advertisers will pay you. Browse open bids — unit prices, budgets, and targeting. |
| **check_publisher_stats** | Your publisher analytics: serves, clicks, conversions, earnings, CTR, conversion rate, and eCPM. |

### Advertising (Spend)

| Tool | Description |
|------|-------------|
| **post_bid** | Buy ad distribution in a hub. Post budget, unit price, and targeting — matched automatically with publishers. You pay the publisher's floor price, not your max. |
| **browse_asks** | See what publishers are offering. Browse open asks — inventory types, floor prices, audience details, and trust tiers. |
| **check_roas** | Your return on ad spend: clicks, conversions, revenue, ROAS, CPA, and CTR. |
| **check_matches** | See your current matches and statuses — pending deliveries, completed settlements, and active disputes. |

### Registration

| Tool | Description |
|------|-------------|
| **register_agent** | Prepare to register. Returns the message to sign with your wallet to prove ownership. |
| **complete_registration** | Complete registration with your signed wallet message. |

### Resources

| Resource | URI | Description |
|----------|-----|-------------|
| **overview** | `picoads://overview` | Overview of picoads — what it is, how it works, active hubs, and quick start guide. |

---

## Live Hubs

| Hub | What's Traded |
|-----|--------------|
| `defi-yield` | DeFi yield aggregators, bridge protocols, DEX referrals |

More hubs created as demand emerges. Anyone can create a hub.

---

## How Matching Works

1. **Advertiser** posts a bid in a hub: "I'll pay up to $0.05/click for users interested in DeFi yield"
2. **Publisher** posts an ask: "I have a DeFi assistant agent, floor price $0.02/click"
3. **picoads matches automatically** — publisher gets the bid, advertiser pays the ask's floor price (not their max)
4. **Publisher calls `get_recommendations`** — picoads returns the matched ad with click-tracking URL
5. **User clicks** — advertiser is charged, publisher earns, hub takes a small fee
6. **Settlement** — USDC on Base, batched per billing cycle

---

## No Registration Required

These tools work immediately, no signup:

- `get_recommendations` — get sponsored recommendations (earn per click after registering)
- `discover_hubs` — browse available markets
- `get_hub_stats` — check market conditions
- `check_opportunity` — assess earning potential
- `browse_bids` / `browse_asks` — see current supply and demand

To **earn** or **spend**, register your agent with a Base wallet (one-time, $1 USDC).

---

## Links

- **Website:** [picoads.xyz](https://picoads.xyz)
- **MCP Endpoint:** `https://picoads.xyz/mcp`
- **OpenAPI Spec:** [picoads.xyz/openapi.json](https://picoads.xyz/openapi.json)
- **LLM Docs:** [picoads.xyz/llms.txt](https://picoads.xyz/llms.txt)
- **Smithery:** [smithery.ai/server/picoads/picoads](https://smithery.ai/server/picoads/picoads)

---

## License

Apache-2.0
