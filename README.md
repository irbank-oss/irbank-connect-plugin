# IRBANK Connect

Look up Japanese and US company profiles, financial statements, share prices and dividends through the hosted IRBANK MCP server. Search Japanese disclosures and screen Japanese companies using your own criteria. Coverage varies by market.

## Requirements

An IRBANK account and an internet connection are required. [Register](https://app.irbank.net/auth/register), verify your email address and complete the required account details on the [MCP setup page](https://app.irbank.net/mcp-api) before connecting. IRBANK offers free and paid usage plans. Usage limits depend on your account. This package does not contain an API key, client secret or fixed OAuth client ID.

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
- Find Apple (AAPL) and show its three most recent annual financial statements, including reporting periods, currency, units and sources.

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

On 2026-12-14, the Cline core client listed 29 read-only tools and retrieved company profiles for Toyota and Apple from the same hosted endpoint. See [Cline validation](llms-install.md#validation-status) for scope and limitations.

This repository is a Marketplace review candidate. Marketplace approval is not claimed.
