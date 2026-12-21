# waybill.ge Cursor plugin

Cursor plugin package for the hosted waybill.ge MCP server.

MCP URL: `https://waybill.ge/mcp`

This is not a Cursor Marketplace listing. Do not file https://cursor.com/marketplace/publish until the owner asks after merge.

## What it installs

A remote Streamable HTTP MCP server named `waybill`. After install, Cursor prompts you to authorize with waybill.ge (OAuth). You need a waybill.ge account. The public registry (NAPR) company, lien and property lookups and the National Bank of Georgia's official exchange rates need nothing else; they look up companies and property, not people. Every other workflow needs its system connected in waybill.ge (RS.GE, Balance, QuickShipper, a 1C (OneSoft) publication, GeoNav, Bank of Georgia, TBC Bank or ProCredit Bank). QuickShipper, 1C, GeoNav and bank access is read-only, and Balance is read-only except for writing a sale's or purchase's comment: waybill.ge cannot make payments or transfers at the bank.

With RS.GE connected, ask Cursor to list issued or received special invoices
for petroleum products and show the goods, quantities and amounts on an invoice.
As the buyer, Cursor can confirm or reject (with a reason) a special invoice a
supplier sent, or confirm the supplier's cancellation, after you confirm it.
It can also confirm the received e-invoices you name, as their buyer, after
you see them and confirm.

When waybill.ge's tools change, the server asks connected clients to fetch the tool list again. If Cursor still shows outdated tools after an update, reconnect the `waybill` MCP server in Cursor's MCP settings.

## Local verify

1. Copy this directory to `~/.cursor/plugins/local/cursor-waybill` (do not symlink out of that folder; Cursor skips those links).
2. Run Developer: Reload Window.
3. Open Customize and confirm the `waybill` MCP server is present.

## Manual MCP JSON

```json
{
  "mcpServers": {
    "waybill": {
      "url": "https://waybill.ge/mcp"
    }
  }
}
```

One-click install (custom MCP connection, not Marketplace):

- Deeplink: `cursor://anysphere.cursor-deeplink/mcp/install?name=waybill&config=eyJ1cmwiOiJodHRwczovL3dheWJpbGwuZ2UvbWNwIn0=`
- Web helper: `https://cursor.com/en/install-mcp?name=waybill&config=eyJ1cmwiOiJodHRwczovL3dheWJpbGwuZ2UvbWNwIn0=`

Public install copy lives on https://waybill.ge/developers after that page ships.
