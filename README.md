# NETDOI Partner API for Cursor

Connect Cursor to the **NETDOI Partner Open API** (white-label wholesale eSIM) with one-click OAuth.

## Install

### Cursor Marketplace

1. Open [Cursor Marketplace](https://cursor.com/marketplace) and search **NETDOI Partner API**
2. Or submit/publish from [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish)
3. Install the plugin from **Customize → Plugins**
4. Enable MCP **netdoi-partner** in **Customize → Tools & MCP**
5. On first connect, sign in with your **Partner Portal** account and approve Sandbox access

### Local development

```bash
git clone https://github.com/Netdoicom/netdoi-partner-cursor-plugin.git
mkdir -p ~/.cursor/plugins/local
cp -r cursor-plugin ~/.cursor/plugins/local/netdoi-partner
```

Reload Cursor: `Developer: Reload Window`

## OAuth flow

1. Cursor opens `https://netdoi.com/partner/mcp/authorize`
2. Log in with Partner email/password
3. Approve Sandbox API access
4. MCP tools use your Sandbox credentials server-side (secret never stored in Cursor config)

## MCP tools

| Tool | Description |
|------|-------------|
| `get_partner_docs` | Load llms.txt |
| `get_openapi_spec` | OpenAPI JSON |
| `list_endpoints` | API path list |
| `sign_partner_request` | HMAC header helper |
| `partner_api_call` | Call Sandbox API |

## Publish checklist

- [ ] Public GitHub repo with this `cursor-plugin/` folder at root
- [ ] Open-source license (MIT)
- [ ] Submit at https://cursor.com/marketplace/publish
- [ ] Production MCP at `https://netdoi.com/api/mcp` with OAuth

## Support

- Docs: https://netdoi.com/partner/docs
- Email: support@netdoi.com

## License

MIT — see [LICENSE](./LICENSE)
