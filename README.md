# Skowron Compliance

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mattskowron-dev-skowron-compliance-aaa6b997/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mattskowron-dev-skowron-compliance-aaa6b997)

Compliance checks for agents before they onboard, pay, or transact.

OFAC sanctions screening. LEI / legal entity verification. EU VAT / VIES. EU AI Act applicability. Company regulatory preflight.

Pay per check in USDC on Base. No account. No subscription. Informational screening, not legal advice.

## Install

```bash
npx skills add mattskowron-dev/skowron-compliance
```

Or add the MCP server:

```bash
claude mcp add --transport http skowron-compliance https://skowron-compliance-gateway.mattskowronis.workers.dev/mcp
```

The skill teaches the agent **when** to call each tool. The live gateway performs the check.

## Tools

| Tool | REST | Price |
| --- | --- | --- |
| `screen_ofac` | `POST /v1/ofac` | $0.02 |
| `verify_legal_entity` | `POST /v1/lei` | $0.02 |
| `validate_eu_vat` | `POST /v1/vat` | $0.01 |
| `check_ai_act_applicability` | `POST /v1/ai-act` | $0.25 |
| `company_compliance_preflight` | `POST /v1/preflight` | $1.25 |

Production: https://skowron-compliance-gateway.mattskowronis.workers.dev
