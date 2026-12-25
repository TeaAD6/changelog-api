# Teaship

**The release notes API.** Store, search and publish release notes from your code, CI or AI tools.

- **REST API**: projects, draft entries, publish, full-text search, a feed per project.
- **MCP server** (Streamable HTTP): AI assistants can create, publish and search
  release notes. Tools: `list_projects`, `create_project`, `search_changelogs`,
  `create_changelog`, `publish_changelog`, `get_feed`.
- **GitHub Actions example**: publish your GitHub release notes on every release
  ([examples/github-actions.yml](examples/github-actions.yml)).
- **OpenAPI 3.1 spec** for generated clients: https://changelog-api.adelateasestak.workers.dev/openapi.json

This repository holds the public documentation and examples. The service itself is hosted.

## Try it in a minute

1. Get a free key: https://changelog-api.adelateasestak.workers.dev/#start
2. Create a project and a release note:

```bash
export API_KEY=clk_your_key

curl -X POST https://changelog-api.adelateasestak.workers.dev/v1/projects \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"name":"My app"}'

curl -X POST https://changelog-api.adelateasestak.workers.dev/v1/changelogs \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"project_id":"PROJECT_ID","version":"1.4.0","title":"Faster sync","content":"- Sync is 3x faster"}'
```

Full documentation: https://changelog-api.adelateasestak.workers.dev/docs

## MCP

Endpoint: `https://changelog-api.adelateasestak.workers.dev/mcp` (Starter and Pro plans). Example for clients that accept remote servers with headers:

```json
{
  "mcpServers": {
    "changelog": {
      "url": "https://changelog-api.adelateasestak.workers.dev/mcp",
      "headers": { "Authorization": "Bearer clk_your_key" }
    }
  }
}
```

Claude Code:

```bash
claude mcp add --transport http changelog https://changelog-api.adelateasestak.workers.dev/mcp --header "Authorization: Bearer clk_your_key"
```

More clients (Claude Desktop via `mcp-remote`) in the [docs](https://changelog-api.adelateasestak.workers.dev/docs#mcp).

## Pricing

| Plan    | Price     | Requests / month | Over the limit     | MCP |
|---------|-----------|------------------|--------------------|-----|
| Free    | $0        | 500              | blocked            | no  |
| Starter | $9/month  | 5,000            | $2 per 1,000 extra | yes |
| Pro     | $29/month | 15,000           | $2 per 1,000 extra | yes |

Only successful responses count. Billing by Stripe, cancel any time.

## Feedback

Questions, bugs and feature requests: open an issue in this repository.
