# InboxPolicy MCP Server

A hosted, remote [MCP](https://modelcontextprotocol.io) server for **send-decision email verification** — built for agents that need to decide whether to send to an address *before* they hit send.

- **Product:** https://inboxpolicy.com
- **Docs:** https://inboxpolicy.com/docs
- **Compare:** https://inboxpolicy.com/compare
- **Endpoint:** `https://mcp.inboxpolicy.com` (Streamable HTTP)
- **Registry:** listed on the official MCP registry as `com.inboxpolicy/send-decision`

This repo is the **public manifest** for the InboxPolicy MCP server ([`server.json`](./server.json)). The server itself is hosted — you don't run anything locally, you connect to the remote endpoint below. The product source is closed.

## What it is

Most email verifiers hand you a raw status (`valid`, `catch-all`, `unknown`, `full_inbox`, …) and leave the judgment call to you. For an autonomous agent that's the wrong shape: the agent still has to encode a policy for what each status *means* for its send decision, and get it wrong in both directions — burning sender reputation on risky addresses, or dropping deliverable ones.

InboxPolicy inverts that. `decide_send` returns one of three actions — **`send`**, **`review`**, **`avoid`** — with a confidence score and the underlying SMTP evidence it used to get there. The policy is the product; the raw status is still there if you want it, but the decision is the thing the agent actually consumes.

- **Send-decision first.** Actionable verdict, not a status you have to interpret.
- **Evidence attached.** MX, SMTP handshake, catch-all detection, disposable/role-account flags — so the verdict is auditable.
- **Free re-verification within 72h.** Re-checking an address you already verified in the last 72 hours doesn't cost a call.
- **MCP-native.** Designed to be called by agents, not bolted onto a REST client.

## Tools

| Tool | What it does |
|------|--------------|
| `decide_send` | Verify a single address and return a **send / review / avoid** decision with confidence and SMTP evidence. The primary tool. |
| `verify_email` | Verify a single address and return the raw verification result (status + evidence) without the send-decision layer. |
| `create_verify_batch` | Submit a list of addresses for asynchronous batch verification. Returns a batch id. |
| `get_batch_status` | Check progress/completion of a batch by id. |
| `get_batch_items` | Retrieve per-address results (decisions + evidence) for a completed or in-progress batch. |
| `estimate_credits` | Estimate the credit/cost of a verification or batch before running it. |
| `get_usage` | Report current account usage and remaining credits. |

## Connect

Point any MCP client at the remote endpoint. Example `mcpServers` config block:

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

The `x-api-key` header is **optional**. The server speaks [x402](https://x402.org) — an agent can pay per call in USDC over HTTP with no account and no key. Omit the header, and the server responds `402 Payment Required` with payment details; your x402-capable client settles it and the call proceeds.

- **$0.01 USDC per call**, no signup.
- **Free re-verification within 72h** applies to keyed usage.

Use a key for pooled credits and usage tracking; use x402 when you want an agent to transact autonomously without provisioning credentials first.

## Pricing

- **x402:** $0.01 USDC per call, keyless.
- **API key:** credit-based — see https://inboxpolicy.com for current plans.
- Re-verifying an address checked within the last **72 hours** is free.

## Links

- Website: https://inboxpolicy.com
- Docs: https://inboxpolicy.com/docs
- Compare: https://inboxpolicy.com/compare

## License

[MIT](./LICENSE) — this manifest repo. The hosted server and product source are not included.
