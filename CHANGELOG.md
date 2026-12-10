# Changelog

## 0.2.2 — 2026-12-10

- Retry a Europe PMC request once after a network timeout, with up to 10 seconds
  for the second attempt.
- Return plain-text Web of Science publication titles in search and fetch results.

## 0.2.1 — 2026-12-10

- Honor the configured provider operation timeout when waiting for an HTTP
  response from Clarivate, Europe PMC or OpenAlex.

## 0.2.0 — 2026-11-18

- Add authenticated Streamable HTTP, OAuth resource discovery and a process health
  endpoint for self-hosted deployments.
- Add an explicit literature profile for Europe PMC and OpenAlex without a
  Web of Science key. Keep stdio and the seven-tool full profile as defaults.
- Test real stdio and loopback HTTP with synthetic upstream responses.
- Publish safe error codes and retry guidance in MCP error metadata. Report
  provider timings and cache usage in stderr logs.
- Reuse bounded, validated article data for repeated section reads and stop
  Europe PMC pagination when the next cursor is absent or cannot advance.

## 0.1.0 — 2026-11-18

The first packaged release combines Web of Science Core Collection search with
literature resolution from Europe PMC and OpenAlex.

- Package seven read-only MCP tools for WoS, Europe PMC and OpenAlex. The
  application factory owns client startup, cleanup and provider configuration.
- Publish input and output schemas. Detailed records add common bibliography
  while preserving legacy fields, unknown citation counts and text limits.
- Honor upstream cooldowns, validate responses before caching, and isolate
  provider caches and request limits. Cache hits can complete while another
  request waits on a provider.
- Verify Python 3.12 and 3.14, type checks and installed stdio. The wheel and
  source distribution are checked outside the repository.
- License the program under Apache-2.0. Add a synthetic offline demo and
  document provider entitlements, data rights and operational limits.

### Migrate from a source checkout

Managed hosts can keep loading `server.py:mcp` after installing the runtime
requirements. To use the installed module or console command, run
`uv sync --locked --no-dev` or follow the
[pip installation steps](docs/releasing.md#development-and-deployment). Use
`python -m wos_mcp_bridge` or `wos-mcp-bridge` for stdio. Python integrations
that imported the old root modules should import from `wos_mcp_bridge` instead.
The [contract guide](docs/contracts.md) describes the MCP response fields.
