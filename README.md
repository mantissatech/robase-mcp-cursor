# Robase SMS — Cursor plugin

Connects Cursor to Robase's hosted MCP server at `https://api.robase.dev/mcp`
(Streamable HTTP). Nothing runs locally; the plugin only carries the remote URL
and the header template.

## Setup

1. Create an **Agent** API key in [Dashboard → API keys](https://robase.dev/app/api-keys).
2. Install the plugin, then set `ROBASE_API_KEY` under Plugins → Configure.
   The value is never stored in this repository — `mcp.json` only holds the
   `${ROBASE_API_KEY}` placeholder.
3. Revoke the key in the dashboard to stop every tool call on the next request.

## Tools

| Tool | Effect |
| --- | --- |
| `get_pricing` | Read-only. Price list; `listed:true` marks the priced markets. |
| `send_otp` | Spends credits. Sends a one-time passcode. |
| `verify_otp` | Checks a code against an `otp_id`. |
| `get_otp` | Read-only. Status and delivery timeline; the code is never returned. |
| `send_sms` | Spends credits. Transactional SMS (receipts, alerts, order updates). |
| `get_sms` | Read-only. Status and delivery timeline. |
| `list_sender_ids` | Read-only. The approved sender IDs. `send_otp` and `send_sms` take one as `sender_id`. |
| `list_requests` | Read-only. API requests of the workspace, newest first. |
| `get_request` | Read-only. One request with masked headers and bodies. |
| `list_events` | Read-only. Webhook events Robase sent. |
| `get_event` | Read-only. One event with each delivery attempt. |
| `get_sandbox_inbox` | Read-only. Messages the sandbox accepted. Test keys only. |
| `list_email_domains` | Read-only. The sending domains and their status. |
| `list_email_templates` | Read-only. The email templates and their status. |
| `get_email_template` | Read-only. One template with its variables. |
| `send_otp_email` | Spends credits. Sends a one-time passcode to an email address. Shown only when codes by email are on. |
| `send_email` | Spends credits. Sends one email from a verified domain, with its own content or a published template. |
| `get_email` | Read-only. One email and its last event. |
| `cancel_email` | Stops a scheduled email and refunds its credits. |

A test key (`robe_test_`) works here: no phone gets a message and no real
credit is spent. Use one while you build.

`send_otp`, `send_otp_email`, `send_sms` and `send_email` are annotated `destructiveHint: true`;
keep tool approval on for them until you decide otherwise. There are no top-up or
account-management tools — on `insufficient_credits` a human tops up in the
dashboard.

The email tools need an API key with the `email:send` scope and a verified
sending domain. A human adds the domain in the dashboard.

Priced markets are NG, GH, KE, ZA, GB, BJ, CI and US. Call `get_pricing` rather
than assuming a destination is available.

Full guide: <https://docs.robase.dev/guides/ai-agents>.

## Links

- Marketing: https://robase.dev/mcp
- Docs: https://docs.robase.dev/guides/ai-agents
- Privacy: https://robase.dev/privacy
- Blog: https://robase.dev/blog/hosted-mcp-ai-agents-sms-otp

Claim lock: eight priced markets only; no delivery-rate percentages; no payment tools in MCP. Ads NGN 0.
