# Mostrador (`quienlotiene.app`) — Public MCP Server & OpenAPI 3.1

[![MCP Status on Glama](https://glama.ai/mcp/connectors/app.quienlotiene/mostrador-quienlotieneapp/badges/card.svg)](https://glama.ai/mcp/connectors/app.quienlotiene/mostrador-quienlotieneapp)

Public, read-only **Model Context Protocol (MCP)** server and **OpenAPI 3.1** specification for **[Mostrador (`https://quienlotiene.app`)](https://quienlotiene.app)** — real-time catalogs, prices, availability, and store profiles of local hardware stores, building supply yards, and auto-parts merchants in Argentina.

- **Website:** https://quienlotiene.app
- **MCP Endpoint (Streamable HTTP):** `https://quienlotiene.app/api/public/mcp`
- **MCP Discovery Manifest:** https://quienlotiene.app/.well-known/mcp.json
- **Glama Verified Listing (Healthy · Grade A):** https://glama.ai/mcp/connectors/app.quienlotiene/mostrador-quienlotieneapp
- **OpenAPI 3.1 (ChatGPT Actions):** https://quienlotiene.app/api/public/openapi.json
- **AI / GEO Guides:** https://quienlotiene.app/llms.txt · https://quienlotiene.app/llms-full.txt

---

## Available MCP Tools (Read-Only, No Auth Required)

| Tool | Description |
| :--- | :--- |
| `listar_comercios` | Lists all participating public stores with slug, vertical, city, and public storefront URLs. |
| `info_comercio` | Returns a store's verified profile: address, opening hours, live `open_now` status, pickup/shipping zones, WhatsApp/phone contact, and top categories. |
| `buscar_productos` | Searches visible products in a store's catalog by name or SKU (e.g. `cemento`, `taladro`, `k28`), returning current pricing (or quote notice) and product URLs. |
| `detalle_producto` | Fetches full product details by store `slug` and exact `sku`: normalized name, brand, category, specifications, availability, and canonical URL. |

> **Anti-hallucination guarantee:** Only fields actually present in each merchant's catalog are returned. Prices and stock are never fabricated.

---

## Quick Connect

### Claude Desktop / Cursor / MCP Clients (Streamable HTTP)

```json
{
  "mcpServers": {
    "quienlotiene-mostrador": {
      "url": "https://quienlotiene.app/api/public/mcp"
    }
  }
}
```

### ChatGPT Custom GPT Actions (OpenAPI 3.1)

Import the OpenAPI 3.1 specification directly from:

```
https://quienlotiene.app/api/public/openapi.json
```

All operations are read-only and marked with `x-openai-isConsequential: false`.

### Direct `curl` Test

```bash
curl -s -X POST https://quienlotiene.app/api/public/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"listar_comercios","arguments":{}}}'
```

---

## License

MIT © César Schiavoni — [quienlotiene.app](https://quienlotiene.app)
