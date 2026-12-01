# Platform — Claude

- **Status**: Implemented (plugin 1.0.9)
- **Host repo**: `claude-ui-color-palette` (Claude Code plugin), skills mirrored from `skills-ui-color-palette`
- **Related spec**: [Architecture](../00-overview/architecture.md) §3 (the MCP path), [MCP tools](../04-contracts/mcp-tools.md), [Palette readability report](../02-features/palette-report.md)

## Objective

Bring the palette workflow into Claude: generate, audit, document, export and push a palette from a conversation, with the same engine and API as the design-tool plugins.

## What's iso vs. what's different vs. the plugins

- **Iso — generation**: palettes come from `get_palette` / `get_color_system` through the MCP server, so the shades and contrast scores are identical to the plugins'.
- **Different — no UI**: there is no `ui-ui-color-palette` panel. The experience is a guided conversation run by the `uicper` orchestrator in four phases: Source → Palette → Deploy → Manage (plus Color System between Palette and Deploy).
- **Different — output surfaces**: what the plugins show in their panel, Claude produces as conversation output or files:
  - inline swatches (markdown, or ANSI in a terminal)
  - the [readability report](../02-features/palette-report.md), the default way to see a palette
  - the `preview_palette` image, a last-resort preview
  - code files (`generate_code`) and design-tool pushes through the Figma, Penpot, Sketch and Framer MCP servers
- **Different — storage**: no document storage. The palette lives in the conversation's session slots (`PaletteData`, `SourceColors`, `SystemConfiguration`…) and on the platform once published.

## Structure

| Piece | Content |
| ----- | ------- |
| Orchestrator | `uicper`, delegated to by its description (no plugin `settings.json`) |
| Sub-agents | `palette-auditor`, `palette-codegen`, `palette-color-systemer`, `palette-publisher`, `palette-transitioner` |
| Skills | `generate-source-colors`, `scale-palette`, `audit-palette`, `report-palette`, `manage-palettes`, `build-color-system`, `generate-code`, `generate-semantic-code`, `figma`, `penpot`, `sketch`, `framer`, `help` |
| MCP servers shipped | `ui-color-palette` (required), `figma`, `penpot` (Penpot Cloud, key in a `userToken` header), `framer` (official `mcp.framer.com`, OAuth), `github` |
| MCP servers added by the user | `figma-desktop`, `sketch`, self-hosted `penpot`, `gitlab` (commands in the plugin README and in `uicper`) |
| User config | `penpot_token` (sensitive) |

## Rules

- **The skills repo is the source of truth.** Skills are edited in `skills-ui-color-palette` and copied into the plugin; the plugin never diverges.
- **One `get_palette` call per palette.** Preview, audit and report reuse the same compact rows.
- **No secrets read from the machine.** Anything sensitive is a `userConfig` option with `sensitive: true`. Repository work goes through the `github` / `gitlab` MCP servers, not through CLI tokens.
- **Directory constraints (non-verified organization).** The plugin ships only Markdown, JSON and images: no scripts, no plugin `settings.json`, no MCP server on the user's machine or network, and only fixed public MCP addresses (no `${…}` variables in a `url`; a credential goes in `headers` as `${user_config.KEY}`). `figma-desktop` and `sketch` are therefore added by the user with `claude mcp add`; they can return to the plugin once the organization is verified. Logic that must run (the report renderer) lives in a Markdown template and runs in the generated output. These constraints lift only if the organization becomes verified.

## Distribution

Published through the Yelbolt marketplace and the Anthropic plugin directory. Each pushed commit is checked by the directory (validation, directory policy, security analysis); a version that passes waits for a reviewer once publication is requested.

| Directory finding | Status after the follow-up commits |
| ----------------- | --------------- |
| Credential read from the user's machine | Removed with the vendored `gh-cli` / `gitlab-cli-skills` skills |
| Download-and-run command | Removed with the same skills |
| Unrecognized `plugin.json` fields (`documentationUrl`, `supportUrl`, `privacyPolicyUrl`, `termsOfServiceUrl`) | Kept on purpose: listing fields read by the directory only |
| Plugin settings, files outside the allowed types | Refused on `8a81273` — removed in the follow-up commits (`settings.json`, the Python renderer) |
| Local MCP servers (`figma-desktop`, `sketch`) | Refused on `8a81273` and `d6d711c` — removed, added by the user with `claude mcp add` |
| MCP address the directory can't read (`${…}`) | Refused on `8a81273` — follow-up commits: Penpot fixed to Penpot Cloud with the key in a header, Framer moved to the official server, GitLab removed |

## See also

- [Architecture](../00-overview/architecture.md) — package map and the MCP path
- [MCP tools](../04-contracts/mcp-tools.md) — the tools the plugin calls
- [Palette readability report](../02-features/palette-report.md) — the Claude-only document output
- [Web App](web-app.md) — the other surface without design-tool sync

## History

| Date | Change |
| ---- | ------ |
| 2026-11-16 | Created: platform layer for the Claude plugin, with the 1.0.9 readability report and the directory findings |
| 2026-11-16 | 1.0.9 follow-up: directory constraints for non-verified organizations recorded; Framer moved to the official server, Penpot fixed to Penpot Cloud, GitLab removed, local servers kept pending verification |
| 2026-11-16 | 1.0.9 follow-up: `figma-desktop` and `sketch` removed from the plugin (still refused on `d6d711c`), documented as user-added servers |
