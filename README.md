# Nova OAuth Metadata

Public OAuth client metadata documents for local Nova MCP testing.

Current document:

- `zocks-nova-local-client.json`

The metadata contains no secrets. It points Zocks OAuth to a local Nova callback:

```text
http://localhost:9011/api/auth/mcp/zocks/callback
```
