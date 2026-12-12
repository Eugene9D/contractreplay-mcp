# contractreplay-mcp - MCP & OpenAPI 3.x Breaking-Change Detector + Partner Sign-Off Receipts

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-com.agentcartfix%2Fmcp--breaking--change--replay-4875ff)](https://registry.modelcontextprotocol.io/v0.1/servers?search=mcp-breaking-change-replay)
[![Live Platform](https://img.shields.io/badge/Live_Platform-replay.agentcartfix.com-20c997)](https://replay.agentcartfix.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Zero-dependency MCP stdio bridge to **ContractReplay** ([https://replay.agentcartfix.com](https://replay.agentcartfix.com)): catch **silent MCP `tools/list` schema regressions** (`MCP_TOOL_REMOVED`, `MCP_REQUIRED_PARAM_ADDED`, `MCP_ENUM_NARROWED`, `MCP_READONLY_DOWNGRADED`) and **OpenAPI `3.x` breaking changes** before downstream AI agents or external partner integrations break in production.

Every breaking diff can mint a **Zero-Credential Partner Replay & Sign-Off Packet** (`/m/{migration_id}`) where external partner teams verify compatibility offline and return Ed25519-signed readiness receipts.

- **Interactive Browser Differ (GitHub Pages):** [https://eugene9d.github.io/contractreplay-mcp/](https://eugene9d.github.io/contractreplay-mcp/)
- **GitHub Action for CI Pull Requests:** [Eugene9D/mcp-openapi-breaking-change-action](https://github.com/Eugene9D/mcp-openapi-breaking-change-action)

## Quick Install

```bash
claude mcp add contractreplay -- npx -y github:Eugene9D/contractreplay-mcp
```

Or connect directly via Streamable HTTP: `https://replay.agentcartfix.com/mcp`.


## Glama MCP Connector & Online Inspector

[![ContractReplay MCP connector](https://glama.ai/mcp/connectors/com.agentcartfix/mcp-breaking-change-replay/badges/score.svg)](https://glama.ai/mcp/connectors/com.agentcartfix/mcp-breaking-change-replay)

Inspect and test **ContractReplay** live in your browser on [Glama](https://glama.ai/mcp/connectors/com.agentcartfix/mcp-breaking-change-replay) or the [Glama MCP Inspector](https://glama.ai/mcp/inspector).

## License

MIT - Operated by Play Rockets LLC (`support@agentcartfix.com`).


## What's New in v1.2.0
- **Input Constraint-Tightening Detection:** Flags numeric (`maximum` decreased, `minimum` increased), string (`minLength` increased, `maxLength` decreased), array bounds, and regex `pattern` tightening across both MCP `tools/list` schemas and OpenAPI 3.0/3.1 specs with concrete boundary replay failure cases (`exit 1`).
- **Advisory Unevaluated Coverage Guard:** Emits `ADVISORY_NO_REPLAY_COVERAGE` instead of overclaiming `SAFE_NON_BREAKING` when zero replay assertions exercise a modified path.
- **Atomic Idempotency-Key Deduplication & Webhook Fulfillment:** Guaranteed single-credit debit on retried `POST /v1/migrations` requests plus standalone refund policy (`https://replay.agentcartfix.com/refunds`).
