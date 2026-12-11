# Sanctions List Screening MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-sanctions-list-screening/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-sanctions-list-screening) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-sanctions-list-screening%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-sanctions-list-screening&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-sanctions-list-screening)](https://www.npmjs.com/package/@mambalabsdev/mcp-sanctions-list-screening) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-sanctions-list-screening)](https://www.npmjs.com/package/@mambalabsdev/mcp-sanctions-list-screening) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-sanctions-list-screening)](https://github.com/mambalabsdev/mcp-sanctions-list-screening/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-sanctions-list-screening) <a href="https://serverdex.io/server/com-mambabuilt-mcp-sanctions-list-screening?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Sanctions List Screening: listed on Serverdex" width="123" height="40" loading="lazy"></a>

An MCP server for the Mamba Labs Sanctions List Screening actor on Apify. Sanctions list screening as rows.

![Sanctions List Screening output sample](docs/screenshots/sanctions-list-screening.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Takes company and person names and screens each against the OFAC SDN and Consolidated, UN Security Council, EU, and UK sanctions lists, read from the official files on every run. Returns match status, scores, and the listed entries with their programs and source links, plus an audit row with list dates, outcome counts, and a SHA-256 of the result.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-sanctions-list-screening": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-sanctions-list-screening"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `screen_sanctions_lists` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Screen Bank Melli Iran, Rosneft, and Acme Widgets LLC against all sanctions lists."
- "Check whether these five suppliers appear on the OFAC SDN list, persons excluded."

## Tool

`screen_sanctions_lists`. One tool. Example arguments:

```json
{
  "names": [
    "Bank Melli Iran",
    "Acme Widgets LLC"
  ],
  "lists": [
    "ofac_sdn",
    "un"
  ],
  "min_score": 90
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `names` | array | no | Company or person names, one per line. Commas inside a name are kept ("PUTIN, Vladimir"). Up to 10,000 names a run. In Clay, put the column inside a one item list. |
| `lists` | array | no | Lists to screen against: ofac_sdn, ofac_consolidated, un, eu, uk, or all. ofac means both OFAC lists. Empty screens against all five. |
| `entity_type` | string | no | any (default) keeps every match. person, organization, vessel, or aircraft keeps only listed entries of that type. |
| `min_score` | number | no | Lowest score, 60 to 100, that counts as a match. Default 85. Lower finds more spelling variants and more false matches. A value outside 60 to 100 uses the default. |
| `max_matches_per_name` | number | no | Most matches returned for each name, best first, 1 to 25. Default 5. |
| `allow_partial` | boolean | no | false (default): if any chosen list cannot be read, nothing is screened and nothing is charged. true: screen against the lists that loaded; each row names the list that failed. |
| `dedupe` | boolean | no | true (default) screens each name once per run; a repeat returns a free row. |
| `max_charge_usd` | number | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `name-screened`, one name screened | $0.005 | $0.00475 | $0.0045 | $0.00425 |
| `apify-actor-start`, per run start | $0.01 | $0.01 | $0.01 | $0.01 |

Repeats, empty names, summaries, refused input, and runs where a chosen list could not be read are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/sanctions-list-screening](https://apify.com/mambalabs/sanctions-list-screening)

## License

MIT. See [LICENSE](LICENSE).
