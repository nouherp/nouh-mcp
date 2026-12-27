# Nouh MCP

Connect your AI assistant to [Nouh](https://nouh.ai), the ERP for companies in Saudi Arabia, in Arabic and English. Ask about sales, stock, receivables and accounting, and propose drafts (customer, supplier, quotation, sales invoice, purchase order, expense), or ask to confirm an invoice, record a payment received, accept or convert a quotation, and approve an expense or purchase order. **You decide, area by area, what the assistant may do**, up to what your own Nouh role allows: read only, write with your approval, save drafts directly, or act directly. A new connection only reads until you choose more.

- Server: `https://api.nouh.ai/mcp` (MCP over HTTP, OAuth 2.1). Requires a Nouh account with MCP enabled for your company.
- Access: read data with **your own permissions**; writing follows the level you chose for that area. You can change it or revoke the connection any time from Nouh → Settings → Connected apps.
- Privacy: https://nouh.ai/en/privacy · Support: https://nouh.ai/en/contact

## Install

### Claude (app and web) — Cowork, Chat
Customize → Plugins → Add marketplace → `nouherp/nouh-mcp` → install **nouh** → Connect.

### Claude Code
```bash
claude plugin marketplace add nouherp/nouh-mcp
claude plugin install nouh@nouh-mcp
```
Then run `/mcp`, choose `nouh`, and authenticate.

### Cursor and Grok Build
Both apps read the same plugin (`.cursor-plugin/plugin.json`, `mcp.json`, `skills/`).

Server only: add this to `~/.cursor/mcp.json`, then connect and sign in to Nouh.
```json
{ "mcpServers": { "nouh": { "url": "https://api.nouh.ai/mcp" } } }
```

Full plugin (skills + server): clone this repository into `~/.cursor/plugins/local/nouh`, then run **Developer: Reload Window**.
```bash
git clone https://github.com/nouherp/nouh-mcp ~/.cursor/plugins/local/nouh
```

### Grok (web and apps)
Open grok.com/connectors → New Connector → Custom → `https://api.nouh.ai/mcp` → sign in to Nouh. On a Business or Enterprise team, an admin adds the connector first.

### VS Code
`vscode:mcp/install?%7B%22name%22%3A%22nouh%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.nouh.ai%2Fmcp%22%7D`

### ChatGPT / Codex
Plugins → Add custom MCP server → `https://api.nouh.ai/mcp` (availability depends on your plan).
Local plugin: copy this repo's `plugin.json`, `mcp.json`, `skills/`, `assets/` into `~/.codex/plugins/nouh/` and list it in `~/.agents/plugins/marketplace.json` (see `.agents/plugins/marketplace.json` for the entry; set `source.path` to the folder).

### Gemini CLI
```bash
gemini extensions install https://github.com/nouherp/nouh-mcp
```

## Skills

| Skill | What it does |
|---|---|
| `morning-brief` | Yesterday and today sales, overdue, low stock |
| `collections-followup` | Who owes you and how late |
| `stock-check` | Low-stock items and what to reorder |
| `month-close` | Pre-close review vs last month |
| `prepare-quotation` | Quotation draft for approval |
| `record-expense` | Expense draft for approval |
| `prepare-sales-invoice` | Draft sales invoice (never posted or paid) |
| `request-approval` | Confirm an invoice, record a payment, approve documents, stock, treasury or leave requests, or email an invoice, after your approval in Nouh |
| `add-contact` | Customer or supplier draft for approval |

## Try it

1. “How much did we sell this month, compared with last month?”
2. “Which customers are late in paying, and by how much?”
3. “Prepare a draft sales invoice for customer Mohammed: 3 of product X.”
4. “Send a request to confirm that invoice.” Then approve or reject it in Nouh, unless you let the assistant act directly in sales.

## What it can and cannot do

- **Reads** sales, customers, stock, purchases, accounting, reports, employees and store data, limited to what your own Nouh role allows.
- **Writes** at the level you chose for each area. “Writes with my approval”: every write is a request a person reviews inside Nouh, and it expires after 72 hours if nobody approves it. “Saves drafts directly”: drafts and new records are saved at once, everything else waits. “Acts directly”: actions run at once with your role; what needs an approver in your company still waits for one.
- **Bank and card money.** Recording a payment or approving a treasury operation posts an accounting entry in Nouh; no bank transfer is made. A refund to a customer’s card always waits for a person’s approval in Nouh, at every level.
- **Email:** an invoice goes only to the address already saved on that customer. The assistant cannot choose the address.
- **Change it any time** in Nouh → Settings → Connected apps. It applies from the next request, without reconnecting.

## Data

The plugin contains text instructions (skills) and one remote server address. It runs no code on your computer and talks only to `api.nouh.ai`. Your assistant sends the tool request to Nouh, and Nouh returns the records needed to answer, which can include customer and employee data. Nouh does not ask for your conversation. Nouh keeps the connection log and approval requests with your company records. Details: https://nouh.ai/en/privacy

## Troubleshooting

| Problem | What to do |
|---|---|
| Sign-in is refused | MCP must be enabled for your company, in Nouh → Settings → Connected apps. Your account must not be limited to a single branch. |
| A tool is missing | Check your Nouh role and the level of that area in Connected apps. If you just changed it, reopen your assistant so it reads the list again. |
| “Too many pending requests” | Approve or reject the waiting requests in Nouh. The limit is 25 pending and 200 a day per connection. |
| Writes stopped working | After 10 rejected requests in a row the connection returns to read only. Save its permissions again in Connected apps. |
| Remove access | Nouh → Settings → Connected apps → revoke. |

Help or a security report: https://nouh.ai/en/contact

## Status

Verified with a real connection: Claude Code. The other apps above follow the same standard, but treat them as experimental until they are listed here.

Each Nouh plugin lives in its own repository under https://github.com/nouherp. This one is the MCP connector.

Licensed under MIT.
