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

Documentation: [API quickstart](https://docs.mint.gg/developers/quickstart) · [OpenAPI spec](https://api.mint.gg/openapi.json) · [Batch 3D API pipeline guide](https://docs.mint.gg/guides/batch-3d-generation-api-pipeline) · [Mint MCP setup guides](https://docs.mint.gg/integrations/mcp) (`https://mcp.mint.gg/mcp` & `/mcp/3d`) · [No-subscription Credit Packs from $5](https://mint.gg/packs) · [Pricing & Credits](https://docs.mint.gg/guides/pricing-credits-and-packs) · [Text to 3D API](https://mint.gg/text-to-3d-api) · [Image to 3D API](https://mint.gg/image-to-3d-api) · [Online 3D Modeler](https://mint.gg/online-3d-modeler) · [AI 3D Prompt Library (1,800 Prompts)](https://mint.gg/prompts) · [Text-to-3D Prompt Guide](https://mint.gg/guides/3d-model-prompt-guide)

Compare AI 3D model generators (Tripo, Meshy, Rodin, Hunyuan3D, TRELLIS, Sloyd and Mint Modeler): [mint.gg/best-ai-3d-model-generators](https://mint.gg/best-ai-3d-model-generators)
