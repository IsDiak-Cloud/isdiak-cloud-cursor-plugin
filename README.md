# IsDiak Cloud plugin for Cursor

Manage your [IsDiak Cloud](https://www.isdiak.cloud) resources from Cursor in plain language: web apps (deploy, start, stop, metrics, alerts), databases and backups, DNS zones and records (including DNSSEC), domains, and professional mailboxes and aliases.

This plugin connects Cursor to the official IsDiak Cloud MCP server:

```
https://mcp.isdiak.cloud/mcp/isdiak/cloud/v1
```

## Install

Install the plugin from the Cursor Marketplace, or add the server yourself in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "isdiak-cloud": {
      "url": "https://mcp.isdiak.cloud/mcp/isdiak/cloud/v1"
    }
  }
}
```

## Sign in

The first time a tool is used, Cursor opens the IsDiak Cloud sign-in page (OAuth). There is no API key to copy. Every call runs with your own IsDiak Cloud permissions.

## What the assistant cannot do

- Paid actions (buying a domain, paying an invoice) are not exposed to assistants: they stay in the [IsDiak Cloud console](https://console.isdiak.cloud).
- Secrets such as domain transfer (EPP) codes are never returned to the assistant.

## Limits

Requests are rate limited per user. On HTTP 429, wait the number of seconds given by the `Retry-After` header before retrying.

## Documentation and support

- Documentation: https://www.isdiak.cloud/docs/en/api-publique/mcp
- Support: support@isdiak.cloud
- Privacy policy: https://www.isdiak.cloud/privacy

## License

MIT, see [LICENSE](LICENSE).
