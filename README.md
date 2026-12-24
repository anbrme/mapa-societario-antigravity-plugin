# Mapa Societario — Antigravity Plugin

Read-only Model Context Protocol (MCP) plugin for **Mapa Societario** (`https://mapasocietario.es`), providing access to Spanish company registry facts derived from official **BORME** (*Boletín Oficial del Registro Mercantil*) publications since 2009. Independent and unofficial.

## What's Included

- **Remote MCP Server** (`https://mcp.mapasocietario.es/mcp`, Streamable HTTP)
- **Interactive MCP App Views** (`ui://mapa/*.html`) for company dossiers, officer portfolios, corporate networks, filing timelines, and connection paths
- **Spanish Registry Skill** (`skills/mapa-societario/SKILL.md`) guiding accurate BORME interpretation, quota-conscious lookups, and Story Editor workflows

### Tools

| Tool | Description |
| --- | --- |
| `search_companies` | Fuzzy, typo-tolerant search across Spanish companies by current or former name. |
| `get_company` | Registry profile of one company: status, incorporation, share capital, sole shareholder, current and former officers, and interactive dossier view. |
| `search_officers` | Find a person or corporate officer and list every company where they hold or held seats, with interactive portfolio view. |
| `get_company_network` | Direct corporate links via shared board/management officers and sole-shareholder ownership, with interactive graph view. |
| `get_company_timeline` | Paginated, dated BORME filing timeline (latest first) with act details and official `boe.es` PDF links, with interactive table view. |
| `find_connection` | Trace shortest paths (up to 8 hops) between two companies or people through director and board seats, with optional status, date-window, and *apoderado* filters. |
| `prepare_story` | Open a pre-filled company story in the Mapa Societario Story Editor on `mapasocietario.es` with BORME companies, a question, and cited documents. |

Also exposes the `company_story` MCP prompt for end-to-end story preparation.

## Installation

With the Antigravity CLI, run:

```bash
agy plugin install https://github.com/anbrme/mapa-societario-antigravity-plugin
```

Then sign in:

- **Antigravity App:** restart the app, open **Plugins > Installed > Mapa Societario**, and sign in to the `borme` server.
- **Antigravity CLI:** open `/plugin`, expand `mapa-societario` under **Installed**, and choose **Sign in**.

Your browser opens the Mapa Societario sign-in page, where you can also create a free account. Start a new conversation and ask, for example, "Who currently runs Repsol?"

To remove the plugin, run `agy plugin uninstall mapa-societario`.

## Authentication & Quotas

- **Sign-in:** OAuth 2.1 with PKCE in your browser, at `clerk.mapasocietario.es`. The client ID in `mcp_config.json` is public; there is no client secret.
- **Account:** Works with a free Mapa Societario account (verified email required) or Pro.
- **Daily allowances** (shared with `mapasocietario.es`):
  - **Company lookups:** 15 distinct companies/day (free), 100/day (Pro)
  - **Connection searches (`find_connection`):** 10/day (free), 30/day (Pro)

## Data Scope & Disclaimer

- Data is derived from digital BORME publications starting **1 January 2009**, is **unofficial**, and is provided as-is.
- For official or legal verification, consult the authoritative BORME at [boe.es](https://www.boe.es).
- BORME publishes no personal identifier, so people are matched by name and namesakes are possible.
- Capital, address and tax number (NIF) may come from the public web when BORME has none; those values are marked as external.
- BORME records **sole-shareholder (*socio único*)** declarations only, not full shareholder registers or cap tables.
- Cross-company time-range queries (e.g., all registry transfers in a date window) are not supported.

## Support

- Publisher: Nurnberg Consulting SL
- Privacy: [mapasocietario.es/privacy](https://mapasocietario.es/privacy) · Terms: [mapasocietario.es/terms](https://mapasocietario.es/terms)
- Website: [mapasocietario.es](https://mapasocietario.es)
- Contact: `mapasocietario@ncdata.eu`
