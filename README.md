# GameAssets.co MCP server: search and download 3D models

A hosted, read-only [Model Context Protocol](https://modelcontextprotocol.io/) server that lets AI coding agents
(Claude Code, Cursor, Codex, VS Code and any MCP client) search **120 game-ready 3D assets** on
[GameAssets.co](https://gameassets.co/) and download **free CC0 GLB files** into your project.

- Endpoint (Streamable HTTP): `https://gameassets.co/mcp`
- No account, no API key
- Official MCP Registry: [`co.gameassets/catalog`](https://registry.modelcontextprotocol.io/v0/servers?search=co.gameassets)
- Docs: <https://gameassets.co/agents/> · [llms.txt](https://gameassets.co/llms.txt) · [skill.md](https://gameassets.co/skill.md) · [OpenAPI](https://gameassets.co/api/v1/openapi.json)

This repository holds the documentation and the registry `server.json`; the server itself runs at the endpoint above.

## What is in the catalogue

- **Street Furniture**: 114 realistic North American street props at real-world scale (street lights, traffic
  signals and signs, benches, bins, roadworks barriers, back-alley clutter, gas station and parking lot equipment,
  building-site equipment, park and playground furniture). Every prop has two free CC0 web GLBs (LOD1 with 512 px
  textures, LOD2 with 256 px, Meshopt + WebP). Paid Pro files ($4 each, $79 for all 114) add LOD0, 2048 px PBR
  textures, FBX, OBJ and a Blender file.
- **Trailfolk**: 6 stylized rigged animal characters with UE5 Mannequin bone names, Idle / Walk / Run / Jump and
  three LODs, for Unreal Engine 5.9, Unity 6 and Blender. Paid only ($14.99 each, $59.99 for the six).

## Install

Claude Code:

```bash
claude mcp add --transport http gameassets https://gameassets.co/mcp
```

Codex CLI (`~/.codex/config.toml`):

```toml
[mcp_servers.gameassets]
url = "https://gameassets.co/mcp"
```

Cursor (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "gameassets": {
      "url": "https://gameassets.co/mcp"
    }
  }
}
```

VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "gameassets": {
      "type": "http",
      "url": "https://gameassets.co/mcp"
    }
  }
}
```

No MCP client? Paste this into any assistant that can read web pages:

> Read https://gameassets.co/skill.md and follow it to find game assets for my project. Ask what I am building first, then add suitable free CC0 models and tell me which paid ones would fit.

## Tools

| Tool | Arguments | What it returns |
|---|---|---|
| `search_assets` | `query?`, `collection?`, `kind?`, `group?`, `max_triangles?`, `free_only?`, `limit?` | Summaries with real sizes, triangle counts, free file URLs and prices |
| `get_asset` | `slug` | Everything about one asset: description, size, triangles per LOD, materials or rig, free files with SHA-256, paid files, price and buy link |
| `list_groups` | | Collections and categories with counts |
| `get_usage` | `slug`, `engine` | Loading code and notes for `threejs`, `r3f`, `babylon`, `godot`, `unity` or `blender` |
| `get_pack` | `slug?` | What each pack contains, its price and its buy link |

All tools are read-only. Paid files are never served through MCP; the server returns a buy link and the user decides.

## Example

```text
You: Add a fire hydrant and two benches to my three.js street scene.
Agent: search_assets({ query: "fire hydrant" }) -> hydrant, 0.57 x 0.47 x 0.85 m, free GLB 0.17 MB
       get_usage({ slug: "hydrant", engine: "threejs" }) -> GLTFLoader + MeshoptDecoder snippet
       downloads hydrant_lod1_web.glb to public/models/ and places it at y = 0
```

## Conventions

Metres, glTF +Y up, front faces +Z, pivot at the centre of the footprint on the ground. Free files use
`EXT_meshopt_compression`, `EXT_texture_webp` and `KHR_mesh_quantization`; in three.js call
`GLTFLoader.setMeshoptDecoder(MeshoptDecoder)`.

## Licence

- Free web GLBs: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), any use, no credit required.
- Paid files: royalty-free licence for unlimited commercial projects (<https://gameassets.co/license/>).
- This README: CC0 1.0.

Operated by ToolKit Digital, LLC. Contact: support@gameassets.co
