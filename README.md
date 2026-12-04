# IRBANK Connect

Read-only data on Japanese listed companies through the hosted IRBANK MCP server.

## Requirements

An IRBANK account and an internet connection are required. IRBANK offers free and paid usage plans. Usage limits depend on your account. This package does not contain an API key, client secret or fixed OAuth client ID.

## Install and connect

Install with Antigravity CLI:

```sh
agy plugin install https://github.com/irbank-oss/irbank-connect-plugin
```

For a local checkout, run `agy plugin install .` from the repository root. Enable IRBANK Connect, open the browser-based IRBANK sign-in prompt, and review the requested permissions (`mcp` and `offline_access`). The client discovers OAuth settings and registers using Dynamic Client Registration (DCR).

The only MCP endpoint is `https://api.irbank.net/mcp/market`.

For Cline CLI setup and OAuth authorization, see [llms-install.md](llms-install.md). This repository contains integration metadata and documentation; it does not contain the hosted server implementation.

## Examples

- Get Toyota (7203) revenue, operating profit and net income for the latest three annual periods, including dates, currency and units.
- Get Sony Group (6758) revenue and operating profit for the latest annual period, including dates and units.

This service supplies factual company and market data. It does not execute trades or provide investment advice.

## Support and policies

Product information: https://corp.irbank.net/en/business/connect/
Contact: rikuto.sashida@corp.irbank.net

## Validation status

Tested on 2026-12-04 using Antigravity CLI 1.5.24:

- Strict plugin validation passed.
- Browser OAuth sign-in completed using DCR and PKCE, without bundled credentials.
- `screen_securities` and `get_financials` returned Toyota (7203) company and annual financial data.
- After exiting and restarting the CLI, sign-in persisted. The same tools returned Sony Group (6758) annual financial data without another OAuth sign-in.

Observed client behavior: one response was interrupted by a model-unavailable error after successful tool responses. In another prompt, the model initially overlooked the dynamically loaded MCP tools; asking it to consult the generated IRBANK MCP tool definitions resolved this, and the request completed. These were client/model observations, not OAuth failures. A restart test does not establish behavior after token expiry.

This repository is a Marketplace review candidate. Marketplace approval is not claimed.
