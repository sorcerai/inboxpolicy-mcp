# InboxPolicy MCP Server

A hosted, remote [MCP](https://modelcontextprotocol.io) server for **send-decision email verification** — built for agents that need to decide whether to send to an address *before* they hit send.

- **Product:** https://inboxpolicy.com
- **Docs:** https://inboxpolicy.com/docs
- **Compare:** https://inboxpolicy.com/compare
- **Authenticated MCP:** `https://mcp.inboxpolicy.com` (API key or supported OAuth; all seven tools)
- **Keyless MCP:** `https://mcp.inboxpolicy.com/x402` (x402-capable client; `decide_send` and `verify_email` only)
- **Registry:** listed on the official MCP registry as `com.inboxpolicy/send-decision`

This repo is the **public manifest** for the InboxPolicy MCP server ([`server.json`](./server.json)). The server itself is hosted — you don't run anything locally, you connect to the remote endpoint below. The product source is closed.

## What it is

Most email verifiers hand you a raw status (`valid`, `catch-all`, `unknown`, `full_inbox`, …) and leave the judgment call to you. For an autonomous agent that's the wrong shape: the agent still has to encode a policy for what each status *means* for its send decision, and get it wrong in both directions — burning sender reputation on risky addresses, or dropping deliverable ones.

InboxPolicy inverts that. `decide_send` returns an action — **`send`**, **`send_with_caution`**, **`review`**, **`retry_later`**, or **`avoid`** — with reasoning, a confidence score, and the underlying SMTP evidence it used to get there. Think of it as a **send / review / avoid** decision with finer gradations. The policy is the product; the raw status is still there if you want it, but the decision is the thing the agent actually consumes.

- **Send-decision first.** Actionable verdict, not a status you have to interpret.
- **Evidence attached.** MX, SMTP handshake, catch-all detection, disposable/role-account flags — so the verdict is auditable.
- **Eligible cached lookups can be free.** See [billing rules](https://inboxpolicy.com/docs#billing) for the cache and batch conditions.
- **MCP-native.** Designed to be called by agents, not bolted onto a REST client.

## Tools

The authenticated endpoint exposes all seven tools below. Keyless MCP only exposes the first two.

| Tool | What it does |
|------|--------------|
| `decide_send` | Verify a single address and return a send-decision — `send` / `send_with_caution` / `review` / `retry_later` / `avoid` — with reasoning, confidence, and SMTP evidence. The primary tool. |
| `verify_email` | Verify a single address and return the full result: status, deliverability flags, catch-all/disposable/role signals, MX records, confidence, and SMTP evidence. |
| `create_verify_batch` | Submit up to 50,000 addresses for asynchronous batch verification, with an optional webhook. Returns a batch id. |
| `get_batch_status` | Check progress and summary stats for a batch by id. |
| `get_batch_items` | Retrieve paginated per-address results (decisions + evidence) from a batch. |
| `estimate_credits` | Estimate the credit cost of a verification or batch before running it. |
| `get_usage` | Report account credit balance, monthly spend, and request activity. |

## Connect

### API key or supported OAuth sign-in

Connect to `https://mcp.inboxpolicy.com` over Streamable HTTP. Use supported OAuth sign-in with no `x-api-key` header, or configure your API key as shown:

```json
{
  "mcpServers": {
    "inboxpolicy": {
      "type": "streamable-http",
      "url": "https://mcp.inboxpolicy.com",
      "headers": {
        "x-api-key": "ip_live_your_key_here"
      }
    }
  }
}
```

Get an API key at https://inboxpolicy.com.

### Keyless: pay per call with x402

Point an [x402](https://x402.org)-capable MCP client at `https://mcp.inboxpolicy.com/x402` over Streamable HTTP. Do not just remove the API-key header from the authenticated URL. This endpoint offers only `decide_send` and `verify_email` for single addresses. See the [MCP guide](https://inboxpolicy.com/guides/mcp-email-verification-for-agents#connect) for payment metadata and receipts.

**Keyless batches use REST, not MCP.** Follow the [REST batch docs](https://inboxpolicy.com/docs#batches). Keyless REST batches are prepaid per submitted address, including duplicates and unresolved rows.

## Pricing

- **Keyless x402:** See [current x402 terms](https://inboxpolicy.com/docs#x402).
- **Authenticated access:** See [prepaid plans](https://inboxpolicy.com/pricing). Eligible cache hits on a single lookup can be free under the [billing rules](https://inboxpolicy.com/docs#billing); that does not make rows in a prepaid x402 batch free.

## Links

- Website: https://inboxpolicy.com
- Docs: https://inboxpolicy.com/docs
- Compare: https://inboxpolicy.com/compare

## License

[MIT](./LICENSE) — this manifest repo. The hosted server and product source are not included.
