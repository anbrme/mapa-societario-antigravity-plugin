---
name: mapa-societario
description: >-
  Research Spanish companies, corporate officers, BORME filing timelines,
  ownership/board networks, and board-seat connections using the Mapa Societario
  MCP server, and prepare company stories in the Mapa Societario Story Editor.
---

# Mapa Societario (Spanish BORME Registry)

Use the `borme` MCP tools to inspect Spanish companies and corporate
officers derived from official BORME (*Boletín Oficial del Registro Mercantil*)
publications since 1 January 2009.

## Choosing the Right Tool

| Goal | Tool |
| --- | --- |
| Find a company when the exact name is uncertain | `search_companies` |
| Inspect one company's status, capital, sole shareholder, and officers | `get_company` |
| Find all companies where a person or firm holds/held seats | `search_officers` |
| See direct shared-officer and sole-shareholder links of one company | `get_company_network` |
| Read a company's chronological BORME filings and `boe.es` PDFs | `get_company_timeline` |
| Find how two companies or people are linked through board seats | `find_connection` |
| Open a pre-filled dossier/presentation in the Story Editor | `prepare_story` |

## Quota Discipline (Strict Single-Entity Scoping)

Every lookup counts toward the user's daily allowance (shared with
`mapasocietario.es`).

- **Answer directly from the single result and stop.** After calling
  `get_company`, `get_company_network`, `get_company_timeline`,
  `search_officers`, or `find_connection`, do **not** automatically follow up
  with `get_company` or `search_officers` on connected companies, subsidiaries,
  or directors unless the user explicitly asks to inspect them.
- Interactive MCP App cards let the user inspect any node, officer, or older
  filing page on demand.

## Interpreting BORME Data Accurately

- **Digital record cutoff (2009):** `first_filing_year` and `first_filing_date`
  reflect the first BORME publication since **1 January 2009**, not necessarily
  the founding date. Only `incorporation_date` (when non-null) is the registered
  incorporation (*Constitución*).
- **Ownership scope:** BORME records only **sole-shareholder (*socio único*)**
  declarations, never full shareholder registers or cap tables.
- **Company status:**
  - `sheet_closed` (*cierre registral*, often provisional under art. 119 LIS for
    tax reasons) means the company cannot file new acts—it is **not** dissolved.
  - Distinguish `dissolution_stage` values (`extinct`, `dissolved`,
    `named_in_liquidation`, `reactivated`).
- **Registry vs. web-enriched fields:** BORME does not publish NIFs, and capital
  or address may be absent for pre-2009 entities. Fields flagged
  `*_external: true` come from web sources, not the official registry—label them
  clearly.
- **Officer seat status:** Both `ceased` (inscribed cessation) and `superseded`
  (no cessation inscribed, but a successor was appointed) are closed seats.
- **Renamed corporate officers:** When an officer is a firm that later renamed,
  preserve the distinction between the published name and its current name
  (`current_name` / `via_current_name`).
- **Connection searches (`find_connection`):**
  - Default scope follows **director and board seats only** (up to 8 hops),
    excluding attorneys-in-fact (*apoderados*) and insolvency administrators.
  - BORME separates compound/middle-name variants (e.g., `Alfonso` vs.
    `Alfonso María`) and publishes no national ID for individuals.
  - Always report the exact name(s) and filters (`status`, `from_date`,
    `to_date`, `apoderados`) used, highlight `mass_director` or
    `probable_shared_name` warnings if present, and ask if the user wants
    *apoderados*, a different date/status window, or compound name variants
    checked.
- **Unsupported queries:** Cross-company time-range queries (e.g., "all registry
  transfers in Q1 2026") are not supported.

## Company Story Workflow (`prepare_story`)

When the user asks for a company story or executive dossier/presentation:

1. Resolve the company with `search_companies`, then inspect `get_company`,
   `get_company_timeline`, and `get_company_network` as needed.
2. Include only relevant user-provided documents from the conversation in
   `sources` (do not pull from other connected services unless asked).
3. Pass each company with its `group_key` (avoiding extra lookup quota), the
   user's `question`, and `lang` (`'es'` or `'en'`).
4. Return the short Markdown link from the response's `link` field—never paste
   the raw `url` (which can reach ~32 KB)—and report which documents were
   included, truncated, or left out, plus any companies not found. Do not write
   the full story in chat when the user asked for the Story Editor.

## Citations & Disclaimer

- Include the `empresa_url` (`mapasocietario.es`) link and official `boe.es`
  BORME PDF links whenever returned.
- Remind users when relevant that data is unofficial and provided as-is; the
  official BORME at `boe.es` is the authoritative source.
