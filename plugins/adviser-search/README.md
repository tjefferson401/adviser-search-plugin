# Adviser Search (Claude Code plugin)

Connects Claude to the [Stillhouse Data](https://search.stillhousedata.com) MCP
server — a free, searchable mirror of public SEC data:

- Registered investment advisers (Form ADV)
- Private fundraising filings (Form D, Reg A, crowdfunding / Form C)
- Adviser brochures (Form ADV Part 2, full-text)
- People and their roles across filings

It's a thin wrapper around a hosted, read-only MCP server. No API key required;
the endpoint is rate-limited per IP.

## Install

```
/plugin marketplace add stillhousedata/adviser-search-plugin
/plugin install adviser-search@stillhouse-data
```

(Replace `stillhousedata/adviser-search-plugin` with the GitHub repo you publish
this to.)

## Tools

`search_advisers`, `list_new_advisers`, `get_adviser`, `get_adviser_websites`,
`search_brochures`, `get_brochure_versions`, `get_brochure`, `fundraising_feed`,
`feed_industries`, `get_person`, `search_all`, `get_related`, `data_coverage`.

## Endpoint

`https://search.stillhousedata.com/mcp` (streamable-HTTP, POST). Discovery
manifest at `https://search.stillhousedata.com/.well-known/mcp.json`.
