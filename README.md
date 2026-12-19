# CIFER Vault for Cursor

Connect Cursor to encrypted [CIFER Vault](https://ai-vault.cifer.network/) file rooms over Streamable HTTP MCP with OAuth 2.1 + PKCE (`S256`).

Keep client briefs, specs, compliance PDFs, and contracts out of git repositories while letting Cursor read or organize only the rooms you approve.

## One-click MCP install (desktop)

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=cifer-vault&config=eyJ1cmwiOiJodHRwczovL2FwcC52YXVsdC5jaWZlci5uZXR3b3JrL21jcCJ9)

Or add manually in `~/.cursor/mcp.json` (or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "cifer-vault": {
      "type": "http",
      "url": "https://app.vault.cifer.network/mcp"
    }
  }
}
```

## Security & permissions

- **Scoped access:** You approve specific rooms and duration in your browser at `app.vault.cifer.network`.
- **Read-only by default:** Connections start read-only for 8 hours (up to 30 days). Adding and managing files require separate opt-in approvals.
- **Audit logged:** Reads, download links, uploads, and edits are recorded in each room's access log under your name.
- **Revocable anytime:** Disconnect under **Connect an AI** in Vault.

## Links

- Setup guide: https://ai-vault.cifer.network/integrations/#cursor
- Official MCP Registry: `network.cifer/cifer-vault` (`v1.3.0`)
- Privacy policy: https://ai-vault.cifer.network/privacy/
- Terms of service: https://app.vault.cifer.network/terms
- Support: https://ai-vault.cifer.network/contact/

Operated by Noachain.
