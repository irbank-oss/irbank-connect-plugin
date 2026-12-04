# IRBANK Connect

Read-only data on Japanese listed companies through the hosted IRBANK MCP server.

## Requirements

An IRBANK account and an internet connection are required. IRBANK offers free and paid usage plans. Usage limits depend on your account. This package does not contain an API key, client secret or fixed OAuth client ID.

## Install and connect

Install this folder using `agy plugin install ./antigravity-plugin`. Enable IRBANK Connect, open the browser-based IRBANK sign-in prompt, and review the requested permissions. The client discovers OAuth settings and registers using Dynamic Client Registration (DCR).

The only MCP endpoint is `https://api.irbank.net/mcp/market`.

## Examples

- Get Toyota (7203) revenue, operating profit and net income for the latest three annual periods, including dates, currency and units.
- Get Sony Group (6758) revenue and operating profit for the latest annual period, including dates and units.

This service supplies factual company and market data. It does not execute trades or provide investment advice.

## Support and policies

Product information: https://corp.irbank.net/en/business/connect/
Contact: rikuto.sashida@corp.irbank.net

## Validation status

This is a local submission candidate. Antigravity sign-in, tool calls and restart/reconnection must be verified before publication. The final public organization/repository URL will be added after it is established under the accepted IRBANK publication policy. No publication or review approval is claimed.
