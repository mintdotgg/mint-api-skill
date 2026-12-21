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

Documentation: [3D model API](https://mint.gg/3d-model-api) · [API quickstart](https://docs.mint.gg/developers/quickstart) · [OpenAPI spec](https://api.mint.gg/openapi.json) · [Batch 3D API pipeline guide](https://docs.mint.gg/guides/batch-3d-generation-api-pipeline) · [3D Model Generation MCP Server](https://mint.gg/3d-mcp-server) · [Mint MCP setup guides](https://docs.mint.gg/integrations/mcp) (`https://mcp.mint.gg/mcp` & `/mcp/3d` via OAuth 2.1) · [No-subscription Credit Packs from $5](https://mint.gg/packs) · [Pricing & Credits](https://docs.mint.gg/guides/pricing-credits-and-packs) · [Text to 3D API](https://mint.gg/text-to-3d-api) · [Image to 3D API](https://mint.gg/image-to-3d-api) · [AI 3D Model Generator](https://mint.gg/ai-3d-model-generator) · [Image to 3D](https://mint.gg/free-image-to-3d) · [Text to 3D](https://mint.gg/free-text-to-3d) (AI generation requires a Mint account + paid Credits; Low builds use up to 2,000 Credits; Credit Packs from $5) · [AI 3D Prompt Library (1,800 Prompts)](https://mint.gg/prompts) · [Text-to-3D Prompt Guide](https://mint.gg/guides/3d-model-prompt-guide)

## 2026 3D Model API comparison

Public documentation specs checked December 20, 2026 (no third-party pricing quoted here; check each provider's current billing page for credit rates).

| API | Export formats | Async & webhooks | Free CC0 library vs paid generation |
| --- | --- | --- | --- |
| [Mint REST API](https://mint.gg/3d-model-api) (`api.mint.gg`) | `GLB` primary; `POST /v1/models/{modelId}:convert` outputs `GLB`, `OBJ`, `STL`, `USDZ`, `FBX` | Async operations with `Idempotency-Key` and `GET /v1/operations/{operationId}` polling (no webhooks in `v0.2.0-alpha`) | Paid Credits for custom AI generation (Mint account; Low builds up to 2,000 Credits; Credit Packs from $5, no subscription) + separate **9,251 free CC0 3D models** catalog (no account) |
| Sloyd API (`api.sloyd.ai`) | `GLB`, `FBX`, `OBJ`, `OBJ-ZIP`, `USD`/`USDA`/`USDC`/`USDZ`, `BLEND`, `PLY`, `STL`, `3MF` | Async jobs returning a job ID to poll until completion (no webhooks listed on `sloyd.ai/api`) | Paid credit-based API access (HTTP `402` when balance is short) + separate 738 free CC BY 4.0 models on `sloyd.ai` (attribution required) |
| Meshy API (`docs.meshy.ai`) | `GLB`, `OBJ`, `FBX`, `STL`, `USDZ`, `3MF` (default text-to-3D set omits `3mf` unless requested) | Async tasks with polling and `v2` webhook callbacks | Paid credit-based generation via API (no free CC0 model library bundled in API) |
| Tripo API (`platform.tripo3d.ai`) | `GLB`, `FBX`, `OBJ`, `USDZ`, `STL`, `3MF` (via generation and format conversion endpoints) | Async tasks with polling and webhook callbacks (`task.completed` / `task.failed`) | Paid credit-based generation via API (no free CC0 model library bundled in API) |
| Sketchfab Download API (`sketchfab.com/developers/download-api`) | `glTF` (`.zip`), `GLB`, `USDZ` (source formats not served via API) | Synchronous REST lookup returning short-lived signed download URLs (OAuth 2.0; no generation jobs or webhooks) | Retrieval-only API (no AI generation); over 1 million free Creative Commons models (mix of CC0 and CC BY — attribution required where specified) |

For a full walkthrough of Mint's REST endpoints, OpenAPI schema, and Python/Node examples, see the [3D model API](https://mint.gg/3d-model-api) page.

Free local browser tools & CC0 catalog (no account): [Online 3D Viewer](https://mint.gg/3d-viewer) · [GLB Editor](https://mint.gg/glb-editor) · [glTF Validator](https://mint.gg/gltf-validator) · [Polygon Reducer](https://mint.gg/polygon-reducer) · [FBX Viewer](https://mint.gg/fbx-viewer) · [GLB to FBX](https://mint.gg/glb-to-fbx) · [glTF to FBX](https://mint.gg/gltf-to-fbx) · [OBJ to GLB](https://mint.gg/obj-to-glb) · [GLB to STL](https://mint.gg/glb-to-stl) · [STL Repair](https://mint.gg/stl-repair) · [Game-Ready Assets Checklist](https://mint.gg/game-ready-assets) · [9,251 Free CC0 3D Models](https://mint.gg/free-3d-models) ([STL hub](https://mint.gg/free-3d-models/format/stl) — 8,529 Mint originals + 722 external CC0 GLB imports; GLB on every model page; direct FBX, OBJ+MTL, STL & USDZ on eligible Mint originals) · Compare tools & AI 3D model generators: [Best 3D Tools by Task](https://mint.gg/best-3d-tools) · [mint.gg/best-ai-3d-model-generators](https://mint.gg/best-ai-3d-model-generators)
