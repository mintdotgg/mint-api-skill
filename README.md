# Mint API Skill

## Bring 3D creation into your app.

![A sunlit workspace with a retro computer generated with Mint](assets/platform-mint-landing.webp)

Give coding agents the service-specific Mint API workflow for generation,
review, polling, retries, assets, derivatives, file delivery, rate limits, and Credits.

## Install

```bash
# Codex
npx skills add mintdotgg/mint-api-skill -a codex -g -y

# Claude Code
npx skills add mintdotgg/mint-api-skill -a claude-code -g -y

# Cursor
npx skills add mintdotgg/mint-api-skill -a cursor -g -y

# Other compatible agents
npx skills add mintdotgg/mint-api-skill -g -y
```

Set `MINT_API_KEY` in the agent's environment, then ask:

```text
Use the mint-api skill to add Mint model generation to this application.
Use the default auto workflow, poll with bounded backoff, and retrieve the model files.
```

## Free CC0 3D library without an API key

If your script or coding agent only needs ready-made CC0 GLB assets (no API key, no Mint account, zero Credits):

- **Search JSON API:** `GET https://mint.gg/free-3d-models/search.json?q=pine+tree&limit=3` ([OpenAPI 3.1](https://mint.gg/free-3d-models/openapi.json) · [full catalog JSON](https://mint.gg/free-3d-models/catalog.json))
- **Free 3D Library MCP** (`https://mcp.mint.gg/mcp/library`, Streamable HTTP, `search_free_3d_models` + `show_free_3d_model`):

```bash
claude mcp add --transport http mint-library https://mcp.mint.gg/mcp/library
codex mcp add mint-library --url https://mcp.mint.gg/mcp/library
```

- **3D Print Maker MCP** (`https://mcp.mint.gg/mcp/print`, Streamable HTTP, `make_3d_print` + `list_3d_prints` — 200+ parametric STL/3MF parts, no account)
- **Install in Claude** (choose **Continue**, then **Connect** if shown): [Mint Free 3D Models](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint%20Free%203D%20Models&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp%2Flibrary) (no account) · [Mint 3D Print Maker](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint%203D%20Print%20Maker&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp%2Fprint) (no account) · [Full Mint MCP](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp)
- **Install in Cursor:** [Mint Free 3D Models](https://cursor.com/link/mcp/install?name=mint-library&config=eyJ1cmwiOiJodHRwczovL21jcC5taW50LmdnL21jcC9saWJyYXJ5In0%3D) (no account) · [Mint 3D Print Maker](https://cursor.com/link/mcp/install?name=mint-print&config=eyJ1cmwiOiJodHRwczovL21jcC5taW50LmdnL21jcC9wcmludCJ9) (no account) · [Full Mint MCP](https://cursor.com/link/mcp/install?name=mint&config=eyJ1cmwiOiJodHRwczovL21jcC5taW50LmdnL21jcCJ9)

Try asking: `"Use Mint's search_free_3d_models tool to find a CC0 pine tree under 1,000 triangles and return its GLB download URL and page URL."` ([Setup guide](https://mcp.mint.gg/?utm_source=github&utm_medium=readme&utm_campaign=mint_api_skill#free-library))

Documentation: [3D model API](https://mint.gg/3d-model-api) · [API quickstart](https://docs.mint.gg/developers/quickstart) · [OpenAPI spec](https://api.mint.gg/openapi.json) · [Batch 3D API pipeline guide](https://docs.mint.gg/guides/batch-3d-generation-api-pipeline) · [3D Model Generation MCP Server](https://mint.gg/3d-mcp-server) · [Mint MCP setup guides](https://docs.mint.gg/integrations/mcp) (`https://mcp.mint.gg/mcp` & `/mcp/3d` via OAuth 2.1) · [One-time Credit Packs from $5](https://mint.gg/packs) (5,000 Credits, never expire, no subscription) · [Compare plans](https://mint.gg/pricing) (Explorer plans $20/mo or less, 24,000 Credits/mo) · [CC0 3D Model Packs & Asset Vaults ($19–$49, no subscription)](https://mint.gg/bundles) · [Custom 3D Modeling Service](https://mint.gg/3d-modeling-service) ($79 one custom model with preview before payment · $490 ten-pack · $990 25-pack · $990/mo Studio) · [Pricing & Credits Docs](https://docs.mint.gg/guides/pricing-credits-and-packs) · [Text to 3D API](https://mint.gg/text-to-3d-api) · [Image to 3D API](https://mint.gg/image-to-3d-api) · [AI 3D Model Generator](https://mint.gg/ai-3d-model-generator) · [Image to 3D](https://mint.gg/image-to-3d) · [Text to 3D](https://mint.gg/text-to-3d) (AI generation requires a Mint account + paid Credits; Low builds use up to 2,000 Credits; Credit Packs from $5) · [AI 3D Prompt Library (1,800 Prompts)](https://mint.gg/prompts) · [Text-to-3D Prompt Guide](https://mint.gg/guides/3d-model-prompt-guide)

## 2026 3D Model API comparison

Public documentation specs checked December 20, 2026 (no third-party pricing quoted here; check each provider's current billing page for credit rates).

| API | Export formats | Async & webhooks | Free CC0 library vs paid generation |
| --- | --- | --- | --- |
| [Mint REST API](https://mint.gg/3d-model-api) (`api.mint.gg`) | `GLB` primary; `POST /v1/models/{modelId}:convert` outputs `GLB`, `OBJ`, `STL`, `USDZ`, `FBX` | Async operations with `Idempotency-Key` and `GET /v1/operations/{operationId}` polling (no webhooks in `v0.2.0-alpha`) | Paid Credits for custom AI generation (Mint account; Low builds up to 2,000 Credits; Credit Packs from $5, no subscription) + separate **9,659 free CC0 3D models** catalog (no account) |
| Sloyd API (`api.sloyd.ai`) | `GLB`, `FBX`, `OBJ`, `OBJ-ZIP`, `USD`/`USDA`/`USDC`/`USDZ`, `BLEND`, `PLY`, `STL`, `3MF` | Async jobs returning a job ID to poll until completion (no webhooks listed on `sloyd.ai/api`) | Paid credit-based API access (HTTP `402` when balance is short) + separate 738 free CC BY 4.0 models on `sloyd.ai` (attribution required) |
| Meshy API (`docs.meshy.ai`) | `GLB`, `OBJ`, `FBX`, `STL`, `USDZ`, `3MF` (default text-to-3D set omits `3mf` unless requested) | Async tasks with polling and `v2` webhook callbacks | Paid credit-based generation via API (no free CC0 model library bundled in API) |
| Tripo API (`platform.tripo3d.ai`) | `GLB`, `FBX`, `OBJ`, `USDZ`, `STL`, `3MF` (via generation and format conversion endpoints) | Async tasks with polling and webhook callbacks (`task.completed` / `task.failed`) | Paid credit-based generation via API (no free CC0 model library bundled in API) |
| Sketchfab Download API (`sketchfab.com/developers/download-api`) | `glTF` (`.zip`), `GLB`, `USDZ` (source formats not served via API) | Synchronous REST lookup returning short-lived signed download URLs (OAuth 2.0; no generation jobs or webhooks) | Retrieval-only API (no AI generation); over 1 million free Creative Commons models (mix of CC0 and CC BY — attribution required where specified) |

For a full walkthrough of Mint's REST endpoints, OpenAPI schema, and Python/Node examples, see the [3D model API](https://mint.gg/3d-model-api) page.

Free local browser tools & CC0 catalog (no account): [Online 3D Viewer](https://mint.gg/3d-viewer) · [GLB Editor](https://mint.gg/glb-editor) · [glTF Validator](https://mint.gg/gltf-validator) · [Polygon Reducer](https://mint.gg/polygon-reducer) · [FBX Viewer](https://mint.gg/fbx-viewer) · [GLB to FBX](https://mint.gg/glb-to-fbx) · [glTF to FBX](https://mint.gg/gltf-to-fbx) · [OBJ to GLB](https://mint.gg/obj-to-glb) · [GLB to STL](https://mint.gg/glb-to-stl) · [STL Repair](https://mint.gg/stl-repair) · [Game-Ready Assets Checklist](https://mint.gg/game-ready-assets) · [9,659 Free CC0 3D Models](https://mint.gg/free-3d-models) ([STL hub](https://mint.gg/free-3d-models/format/stl) — 8,938 Mint originals + 721 external CC0 GLB imports; GLB on every model page; direct FBX, OBJ+MTL, STL & USDZ on eligible Mint originals) · Compare tools & AI 3D model generators: [Best 3D Tools by Task](https://mint.gg/best-3d-tools) · [mint.gg/best-ai-3d-model-generators](https://mint.gg/best-ai-3d-model-generators)
