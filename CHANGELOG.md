# Changelog

## 0.1.0 (2026-12-08)

- First release: a forwarding client for the hosted com.fengshuicalculator/fengshui-calculator MCP server (v0.1.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `calendar`, `ganzhi`, `solar_terms`, `kua_number`, `flying_star_chart`, `yun_period`, `rulesets`, `form_analysis`, `terrain_white_tiger`, `replay` — the full captured surface, 10 of 10 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `fengcalc error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
