# Contract — MCP server (`mcp-ui-color-palette`)

- **Status**: Implemented
- **Last updated**: 2026-12-18
- **Source**: `mcp-ui-color-palette/README.md` + inventory of tools actually exposed to the `claude-ui-color-palette` plugin

Cloudflare Worker (`McpAgent` + Durable Objects, Cloudflare Agents SDK). Streamable HTTP transport at `/mcp`. Thin proxy to `api-ui-color-palette` — automatically prefixes calls with `/v1`.

## Palette generation

| Tool | Equivalent API endpoint | Auth |
| --- | --- | --- |
| `get_palette` | `POST /v1/get-palette` | No |
| `get_color_system` | `POST /v1/get-color-system` | No |
| `create_color_harmony` | `POST /v1/create-color-harmony` | No |
| `extract_dominant_colors` | `POST /v1/extract-dominant-colors` | No |
| `generate_code` | `POST /v1/generate-code` | No |

`generate_colors_from_prompt` was removed in MCP 1.2.6 (2026-12-18): it forwarded the prompt to Mistral AI, a third-party model that the Claude directory only allows after manual review. In Claude, the `generate-source-colors` skill has the model propose the source colors itself. The `POST /v1/generate-colors-from-prompts` endpoint is unchanged.

### `generate_code` — input

`base`, `themes`, `format?`, `colorSpace?`, `system?`. An exact mirror of the `POST /v1/generate-code` contract (see `api-endpoints.md`) — does **not** take a `paletteData` input. `system` (`{ schema, bindings }`, same shape as `get_color_system`'s input) is optional: when provided, a semantic tokens file is generated alongside the primitives file, with semantic tokens referencing the primitive shades (see [Color System](../01-domain-model/color-system.md) §4).

## Published palettes

| Tool | Auth | Equivalent API endpoint |
| --- | --- | --- |
| `list_published_palettes` | No | `GET /v1/list-published-palettes` |
| `list_my_published_palettes` | Yes | `GET /v1/list-my-published-palettes` |
| `publish_palette` | Yes | `POST /v1/publish-palette` |
| `get_published_palette` | No | `GET /v1/get-published-palette/:id` |
| `share_published_palette` | Yes | `POST /v1/share-published-palette/:id` |
| `unshare_published_palette` | Yes | `POST /v1/unshare-published-palette/:id` |
| `update_published_palette` | Yes | `POST /v1/update-published-palette/:id` |
| `unpublish_palette` | Yes | `DELETE /v1/unpublish-palette/:id` |

Auth: OAuth 2.1, discovered via `/.well-known/oauth-protected-resource` (RFC 9728) and `/.well-known/oauth-authorization-server`, Bearer token automatically injected by the MCP client. Since MCP 1.2.5, calling a `Yes` tool without a token returns HTTP `401` with `WWW-Authenticate: Bearer resource_metadata="…"`, which prompts the client to sign the user in; every other request works anonymously.

## Removed: `preview_palette`

`preview_palette` was removed in MCP 1.2.7 (2026-12-18). It returned a markdown image whose URL carried the palette data (`/v1/preview?data=…`), so the chat client sent that data to an external server when rendering it, a pattern the Claude directory only allows after manual review. In Claude, previews are the [readability report](../02-features/palette-report.md), inline swatches, or a swatch board drawn in the connected design tool. The `GET /v1/preview` endpoint is unchanged.

## Client configuration

VS Code/Copilot and Claude Desktop connect over HTTP to `https://mcp-uicp.<subdomain>.workers.dev/mcp` (see the README for config snippets). The `claude-ui-color-palette` plugin connects the same way, through its own skills/agents wrapper.

## See also

- [REST API](api-endpoints.md) — the underlying routes each tool proxies
- [Color System](../01-domain-model/color-system.md) — `get_color_system` in detail
- [Architecture](../00-overview/architecture.md) §3 — how the MCP path compares to the design-tool-host path
