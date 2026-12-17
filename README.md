# Smartlink Translation MCP (`smartlink-translation`) — 北京智通翻译有限公司

Hosted remote **Model Context Protocol (MCP)** server and **OpenAPI 3.1** helper API operated by **Beijing Smartlink Translation Co., Ltd. (北京智通翻译有限公司, [zhityun.com](https://zhityun.com/en))**.

> **Public & No Auth Required**: Remote clients need **no local installation, no account, and no API key**. Just connect directly to `https://api.zhityun.com/api/mcp`.

All four tools use deterministic rules with zero LLM markup. Declaration text is processed in memory only, and order lookup requires the matching order number and email.

- **Remote MCP Endpoint (Streamable HTTP)**: `https://api.zhityun.com/api/mcp`
- **OpenAPI 3.1 Spec**: `https://api.zhityun.com/api/v1/agent/openapi.json`
- **Documentation & Interactive Sandbox**: [https://zhityun.com/developers](https://zhityun.com/developers) ([English](https://zhityun.com/en/developers))

---

## Tools

| Tool | Description |
| :--- | :--- |
| `get_translation_requirements` | Look up translation requirements for USCIS, UKVI, IRCC, Australian Home Affairs, Immigration New Zealand (INZ), Singapore ICA, Ireland ISD, and US NVC, with official source links and verification dates. |
| `estimate_translation_quote` | Estimate a **USD or CNY** reference price range for Chinese or Japanese immigration documents (hukou, birth/marriage certificates, diplomas, bank statements, WeChat/WhatsApp chat screenshots, rush & paper copies) and return a `checkout_intent_url` that opens on `zhityun.com/en/quote` or `zhityun.com/quote` with the synced list. |
| `check_translation_declaration` | Deterministic, in-memory check of a translator's certification text (accuracy/competence statements, name, date, signature, contact details, leftover CJK characters, placeholders, Chinese ID checksums). |
| `get_order_status` | Retrieve a redacted progress summary using an order number and the matching account email. Sign in on the website to view order details or download files. |

---

## Quick Setup

### Claude Desktop / Cursor / Cherry Studio (Remote Streamable HTTP)

```json
{
  "mcpServers": {
    "smartlink-translation": {
      "url": "https://api.zhityun.com/api/mcp"
    }
  }
}
```

### Clients Supporting Local `stdio` Only (via `mcp-remote`)

```json
{
  "mcpServers": {
    "smartlink-translation": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.zhityun.com/api/mcp"]
    }
  }
}
```

### OpenAPI 3.1 clients (for example, Dify or GPT Actions)

Use the following URL if the client supports OpenAPI URL import:

```text
https://api.zhityun.com/api/v1/agent/openapi.json
```

---

## Privacy & Disclaimers

- **Estimates are reference ranges**, not binding quotes. Final pricing is determined after uploading original files on `zhityun.com`, and payment always occurs on the website checkout page.
- **Requirement summaries are reference information**, not legal advice; the receiving authority's latest official guidance prevails.
- **Zero text retention**: declaration check text is processed in memory only and is never stored or logged. Quote intent links retain only document types, quantities, and the reference range for 48 hours with no personal information.
