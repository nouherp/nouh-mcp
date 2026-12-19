# Nouh MCP · ربط نوح بالذكاء الاصطناعي

Connect your AI assistant to [Nouh](https://nouh.ai) (نوح), the Arabic ERP. Ask about sales, stock, receivables and accounting, and propose drafts (customer, supplier, quotation, sales invoice, purchase order, expense), or ask to confirm an invoice, record a payment received, accept or convert a quotation, and approve an expense or purchase order. By default **nothing is created until you approve it inside Nouh**. If you choose “saves drafts directly” for a connection, sales invoice drafts are saved at once; a draft is never posted and does not touch stock or accounting. Confirmations, payments and approvals **always** need your approval in Nouh. Already connected? Disconnect and connect again to get new tools.

اربط مساعدك الذكي بنظام نوح: اسأل عن المبيعات والمخزون والمديونيات والحسابات، واقترح مسودات، أو اطلب تأكيد فاتورة وتسجيل تحصيل واعتماد مصروف أو أمر شراء أو عرض سعر، وتعتمدها أنت داخل نوح. لا يُنشأ شيء قبل اعتمادك.

- Server: `https://api.nouh.ai/mcp` (MCP over HTTP, OAuth 2.1). Requires a Nouh account with MCP enabled for your company.
- Access: read data with **your own permissions**; every write is a proposal you approve in Nouh. You can revoke the connection any time from Nouh → Settings → Connected apps.
- Privacy: https://nouh.ai/ar/privacy · Support: https://nouh.ai/ar/contact

## Install

### Claude (app and web) — Cowork, Chat
Customize → Plugins → Add marketplace → `nouherp/nouh-mcp` → install **nouh** → Connect.

### Claude Code
```bash
claude plugin marketplace add nouherp/nouh-mcp
claude plugin install nouh@nouh-mcp
```
Then run `/mcp`, choose `nouh`, and authenticate.

### Cursor
One-click server only: `cursor://anysphere.cursor-deeplink/mcp/install?name=nouh&config=eyJ1cmwiOiJodHRwczovL2FwaS5ub3VoLmFpL21jcCJ9`

Full plugin (skills + server): copy `plugin.json`, `mcp.json`, `skills/` and `assets/` into `~/.cursor/plugins/local/nouh/`, then run **Developer: Reload Window**.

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
| `request-approval` | Confirm an invoice, record a payment, approve a quotation, expense or purchase order, after your approval in Nouh |
| `add-contact` | Customer or supplier draft for approval |

## Status

Each platform listed above is being verified with a real connection; until a platform is marked verified here, treat it as experimental.

Each Nouh plugin lives in its own repository under https://github.com/nouherp. This one is the MCP connector.

Licensed under MIT.
