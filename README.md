# x402-gateway MCP

A remote MCP server exposed over the [streamable-HTTP transport](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports).

- Endpoint: `https://x402-gateway.grokrepay.workers.dev/mcp`
- Payment: x402 v2 on Base USDC (eip155:8453). Each `tools/call` returns `402 Payment Required` until a valid `PAYMENT-SIGNATURE` header is supplied.
- Tools:
  - `verify-citation` — fetch a page and check if it supports a quoted claim ($0.01)
  - `extract-json` — extract structured JSON from a URL or text against a schema ($0.01)
  - `crypto-signal-audit` — on-chain/public-data sanity audit of a token/contract claim ($0.02)

Discovery:
- `/.well-known/x402`
- `/openapi.json`
- `/llms.txt`
