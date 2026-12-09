# BUILD REPORT — fengcalc

Clean-room rebuild of `com.fengshuicalculator/fengshui-calculator` v0.1.0
(remote-only MCP server at `https://fengshuicalculator.com/v1/mcp`), regenerated
2026-12-08 as a forwarding client for Publish Wave 36 (the
original build tree was deleted by the 2026-11-27 storage
cleanup; this tree was regenerated from the surviving spec
and parity fixture). Package: `@reneturcios/fengcalc`
0.1.0, registry name `io.github.CloudCorpRecords/fengcalc`.

## Surface built

Full surface: **10 of 10 captured tools built**, no omissions.

| Tool | Required fields as served |
|------|---------------------------|
| `calendar` | — |
| `ganzhi` | — |
| `solar_terms` | — |
| `kua_number` | gender |
| `flying_star_chart` | sitting |
| `yun_period` | — |
| `rulesets` | — |
| `form_analysis` | plan |
| `terrain_white_tiger` | skyline_360, sitting_azimuth_deg |
| `replay` | request |

Each served tool carries exactly the keys
`description, inputSchema, name`, exactly as captured. The tool literals
were generated programmatically from
`harness/fixtures/fengshuicalculator-tools.json` by
`publish/wave36-work/gen_wave36.py` (parse + re-serialise,
template substitution into `src/forward.ts`) — never
retyped — and a post-generation check (the
registration-integrity test suite, plus the parity
harness) confirmed the served literals deep-equal the
fixture's 10 tool objects, in order. Tools are
registered via the MCP SDK low-level Server API
(`ListToolsRequestSchema` / `CallToolRequestSchema`
handlers), not McpServer+zod.

## Fixture conflicts

**None.** The spec and the fixture agree on the tools'
names, descriptions, required fields and property shapes.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://fengshuicalculator.com/v1/mcp`.
- Env override `FENGCALC_MCP_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote:
  no auth header is ever sent, under any environment.
  Tests assert that no `Authorization` header (and no
  `X-API-Key` header) is sent with an empty environment,
  with a key-style variable present, and with
  `AUTHORIZATION` / `API_KEY` variables present.
- Error rendering `fengcalc error:` text for upstream
  failures — labelled reconstruction.
- Upstream results pass through verbatim, including
  `isError` and extra fields. tools/call is forwarded as
  streamable-HTTP JSON-RPC: initialize (protocolVersion
  `2025-03-26`) → notifications/initialized → tools/call,
  honouring `Mcp-Session-Id` when issued; plain-JSON and
  SSE replies are both parsed. The forwarding core takes
  an injectable fetch; tests stub the upstream — no live
  network calls in tests.

## Deviations

None.

<!-- VERIFICATION: completed by fill_report.py after prep + gates -->
