---
name: skowron-compliance
description: >
  Compliance checks for agents before they onboard, pay, or transact.
  Use when a workflow needs OFAC sanctions screening, AML screening, KYC check,
  counterparty screening, merchant onboarding, supplier onboarding, legal entity
  verification, LEI lookup, VAT validation, VIES, payment compliance, transaction
  preflight, EU AI Act applicability, or a company compliance API.
  Calls the live Skowron Compliance Gateway. Does not give legal advice.
---

# Skowron Compliance

Call the production gateway. Do not reimplement screening locally.

Production: `https://skowron-compliance-gateway.mattskowronis.workers.dev`

## When to call

| Moment | Tool | REST | Price |
| --- | --- | --- | --- |
| Before paying or onboarding a counterparty | `screen_ofac` | `POST /v1/ofac` | $0.02 USDC |
| Business identity / LEI must be verified | `verify_legal_entity` | `POST /v1/lei` | $0.02 USDC |
| Before accepting an EU business VAT number | `validate_eu_vat` | `POST /v1/vat` | $0.01 USDC |
| First-pass EU AI Act classification | `check_ai_act_applicability` | `POST /v1/ai-act` | $0.25 USDC |
| Broader regulatory precheck | `company_compliance_preflight` | `POST /v1/preflight` | $1.25 USDC |

If more than one fact is needed, call the matching tools. Do not skip OFAC because VAT is valid.

## How to call

Prefer MCP Streamable HTTP:

```
https://skowron-compliance-gateway.mattskowronis.workers.dev/mcp
```

`initialize` and `tools/list` are free. Tool operations are paid via x402 USDC on Base (`eip155:8453`). No account. No subscription.

REST fallback: POST JSON to the paths above. Unpaid calls return HTTP 402 + `PAYMENT-REQUIRED`. Retry with `PAYMENT-SIGNATURE`.

## Safe branching

OFAC `screen_status`:

- `NO_POTENTIAL_MATCH` → the buyer may continue under **its own policy**. This is not a legal clearance.
- `POTENTIAL_MATCH` or `MULTIPLE_POTENTIAL_MATCHES` → escalate. Do not treat as cleared.
- `SOURCE_STALE` → escalate. Do not proceed on stale sanctions data.

Never say or imply: legally safe, legally compliant, approved transaction, guaranteed clear, certified compliant, LEGAL_TO_TRANSACT, SAFE, CLEARED.

AI Act and company preflight are informational applicability screens only. Never represent them as legal advice or certification.

VAT `status`: `VALID` / `INVALID` / `SERVICE_UNAVAILABLE`. Unavailable is not invalid.

## Inputs

```json
{"name":"AEROCARIBBEAN AIRLINES"}
{"lei":"HWUPKR0MPOU8FGXBT394"}
{"country_code":"DE","vat_number":"115235681"}
{"provider_role":"provider","established_in_eu":true,"output_used_in_eu":true,"employment":true}
{"country":"DE","sector":"financial_services","employee_count":600,"annual_revenue_usd":150000000,"processes_personal_data":true,"uses_ai":true,"ai_use_cases":["employment"],"takes_card_payments":true}
```

## Agent Card

https://skowron-compliance-gateway.mattskowronis.workers.dev/.well-known/agent-card.json
