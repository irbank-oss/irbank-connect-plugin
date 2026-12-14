# Connect IRBANK Connect to Cline

IRBANK Connect is a hosted, read-only MCP server. This repository contains integration metadata and documentation, not the hosted server implementation. No local server build or API key is required.

## Requirements

- Cline CLI with remote Streamable HTTP and OAuth support. The setup below uses Cline CLI 3.0.76.
- An IRBANK account with a verified email and required account details completed at https://app.irbank.net/mcp-api. Free and paid plans have account-specific usage limits.
- A browser for signing in to IRBANK.

## Cline CLI setup

Run:

```sh
cline mcp add irbank-connect https://api.irbank.net/mcp/market --transport streamable-http --yes
cline mcp
```

In the MCP menu, choose **Authorize OAuth**, then **irbank-connect**. Complete IRBANK sign-in in your browser and review the requested `mcp` and `offline_access` permissions. Authorize them only if you agree. Keep the CLI running while completing the browser flow so its local callback listener remains available. If the flow times out, start **Authorize OAuth** again; do not reuse an old callback URL.

Cline discovers the OAuth configuration, registers its client dynamically, and uses PKCE S256. Do not add fixed client credentials, personal access tokens, or copied browser tokens to this repository or your MCP configuration.

Choose **List servers** to inspect the configured server. If you use an isolated Cline configuration, pass the same `--config` and `--data-dir` options to every command.

## Functional check

With a model provider configured in Cline, ask:

> Use IRBANK Connect to retrieve Toyota (7203) company information and annual revenue, operating profit, and net income. Include reporting dates, currency, and units. Use the IRBANK tools and do not infer missing data.

Inspect the actual MCP tool calls and returned data. A saved configuration or completed OAuth flow alone does not establish that the functional check passed. The service does not execute trades or provide personalized investment advice.

## Validation status

Tested on 2026-12-04 with Cline CLI 3.0.76 and its bundled `@cline/core` 0.2.2:

- The CLI added the remote server using the command above and completed browser OAuth. Its server list reported `oauth authorized`.
- A separate process using Cline's own MCP client factory and the same saved configuration connected without another sign-in and listed 22 tools.
- That Cline core client successfully called `get_organization` for Toyota (`E02144`) and `get_financials` for its latest three annual periods. Responses identified Toyota and included financial periods, values, and unit metadata.

The functional calls were made directly through the bundled Cline core MCP client. An LLM-driven Cline chat and the Cline VS Code extension were not tested. Reusing saved authorization in another process does not establish refresh behavior after token expiry. The first browser flow timed out while awaiting sign-in; restarting authorization completed successfully.

On 2026-12-14, the bundled Cline core client reconnected using the saved configuration without an interactive sign-in. It listed 29 tools, all marked read-only. Two profile calls returned the expected companies: `get_organization` with `edinet_code=E02144` returned Toyota and `get_us_company` with `ticker=AAPL` returned Apple Inc. This check did not exercise all 29 tools or inspect the token exchange.

## Reference

- MCP endpoint: https://api.irbank.net/mcp/market
- Product and plans: https://corp.irbank.net/en/business/connect/
- Connection guide: https://irbank.net/article/irbank/howto-connect/
- Tool reference: https://irbank.net/article/irbank/connect-tools/
- Privacy policy: https://corp.irbank.net/privacypolicy/
- Support: https://corp.irbank.net/contact/
