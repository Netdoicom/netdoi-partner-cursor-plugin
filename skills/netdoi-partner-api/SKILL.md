---
name: netdoi-partner-api
description: >-
  Integrate NETDOI Partner Open API (white-label wholesale eSIM). Use when the
  user asks about NETDOI Partner API, HMAC auth, Sandbox keys, package/list,
  esim/order, webhooks, or building a B2B eSIM integration.
---

# NETDOI Partner API

## When to use

- Building or debugging NETDOI Partner API integrations
- HMAC-SHA256 signing (`ND-AccessCode`, `ND-Timestamp`, `ND-RequestID`, `ND-Signature`)
- Sandbox testing before LIVE

## MCP tools (after OAuth connect)

1. `get_partner_docs` — full llms.txt context
2. `get_openapi_spec` — OpenAPI JSON
3. `list_endpoints` — all POST paths
4. `sign_partner_request` — debug HMAC headers
5. `partner_api_call` — call Sandbox API (balance, packages, orders)

## Rules

- Base URL: `https://netdoi.com/api/v1/open` (POST + JSON only)
- `signString = timestamp + requestId + accessCode + rawJsonBody`
- Money integers ×10,000 USD (`18000` = $1.80)
- Start with **SANDBOX**; never put LIVE `secretKey` in frontend
- Do not invent undocumented endpoints

## Human docs

- https://netdoi.com/partner/docs
- https://netdoi.com/partner/llms.txt
