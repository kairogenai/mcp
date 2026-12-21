# KAIROGEN MCP — 53 4K Image & Video Models + 43 Marketing Recipes

Official hosted Model Context Protocol (MCP) connector for [KAIROGEN](https://kairogen.ai). Connect directly in **your own Claude, ChatGPT, Cursor, Claude Code, Windsurf, or Antigravity account** (*no seu Claude ou ChatGPT — use a sua conta*) to generate native **4K** product photography, commercial videos, KAIROCLONE motion transfer, Topaz 4K upscaling, and 43 executable marketing workflows under one unified credit balance.

- **Authentication:** OAuth 2.0 (zero API keys to copy or rotate; third-party assistant subscriptions are not bundled — use your own account).
- **Executable Recipes Catalog (268 slash commands):**
  - [Português (PT-BR)](docs/PUBLIC-RECIPES.md) · [Catálogo interativo em kairogen.ai/receitas](https://kairogen.ai/receitas)
  - [English](docs/PUBLIC-RECIPES.en.md) · [Interactive catalog at kairogen.ai/en/mcp/recipes](https://kairogen.ai/en/mcp/recipes)
  - [Español (LATAM)](docs/PUBLIC-RECIPES.es.md) · [Catálogo interactivo en kairogen.ai/es/recetas](https://kairogen.ai/es/recetas)
- **Live 53-Model Directory & Cost Calculator:**
  - [53 Modelos IA (PT-BR)](https://kairogen.ai/modelos) · [53 AI Models (EN)](https://kairogen.ai/en/models) · [53 Modelos IA (ES)](https://kairogen.ai/es/modelos)
  - [Calculadora de Custo em Reais](https://kairogen.ai/ferramentas/calculadora-custo-video-ia) · [AI Video & 4K Cost Calculator](https://kairogen.ai/en/tools/ai-video-cost-calculator)

---

## Which Streamable HTTP Endpoint Should I Use?

KAIROGEN serves two isolated OAuth 2.0 Streamable HTTP profiles on `mcp.kairogen.ai`:

| Profile | Streamable HTTP URL | Supported Clients | Capabilities |
| :--- | :--- | :--- | :--- |
| **Standard MCP** | `https://mcp.kairogen.ai/mcp` | **Claude.ai, Claude Desktop, Claude Code, Cursor, Windsurf, Antigravity** | All 64 tools, 11 interactive widgets, `superpowers` marketing recipes |
| **OpenAI / ChatGPT** | `https://mcp.kairogen.ai/openai/mcp` | **ChatGPT Apps & ChatGPT Custom Connectors** | Dedicated ChatGPT profile (58 tools, 10 widgets, `get_marketing_recipe`) |

---

## Connect in 30 Seconds

### 1. Claude.ai (Custom Connector — use your own Claude account)
1. Open **Settings → Connectors → Add custom connector**
2. Paste URL: `https://mcp.kairogen.ai/mcp`
3. Click **Connect** and authorize with your KAIROGEN account.

### 2. ChatGPT (Custom Connector — use your own ChatGPT account)
1. Open **Settings → Connectors → New custom connector**
2. Paste URL: `https://mcp.kairogen.ai/openai/mcp`
3. Authorize with your KAIROGEN account when prompted.

### 3. Claude Code CLI
```bash
claude mcp add --transport http kairogen https://mcp.kairogen.ai/mcp
```

### 4. Cursor / Windsurf / Antigravity (`mcp.json`)
```json
{
  "mcpServers": {
    "kairogen": {
      "url": "https://mcp.kairogen.ai/mcp"
    }
  }
}
```

---

## Core MCP Tools

| Tool | Description |
| :--- | :--- |
| `superpowers` / `get_marketing_recipe` | Browse and execute 43 commercial 4K & video marketing recipes (`/10-anuncios`, `/packshot`, `/ugc-realista`, `/galeria-marketplace`, etc.) |
| `list_models` | List all 53 public image and video models (Nano Banana 3, GPT-Image 2.6 Sunburst & Flare, Seedance 2.6, Google Veo 3.1, Kling 4.5, Wan 3.0, Flux 2) |
| `estimate_cost` | Quote exact credit consumption before generating |
| `get_credits` | Check remaining credit balance on your KAIROGEN account |
| `generate_image` | Render native 4K commercial product photos, ads, and carousels |
| `generate_video` | Render 9:16 and 16:9 commercial videos (text-to-video & 4K keyframe image-to-video with native audio) |
| `upscale_image` | Upscale images to crisp 4K with Topaz Photo AI |
| `kairo_clone_library` / `kairo_clone_create` | Browse official KAIROCLONE motion templates and transfer motion onto your character or product presenter |
| `edit_studio_*` | In-chat layer separation, studio relighting, background replacement, brush inpainting, and SVG vectorization |

---

## Primary Research & Benchmarks

- [4K Packaging Label & Diacritic OCR Fidelity Benchmark (19 Controlled Runs)](https://kairogen.ai/en/research/4k-label-fidelity-benchmark) ([PT-BR](https://kairogen.ai/pesquisas/fidelidade-de-rotulos-4k) · [ES](https://kairogen.ai/es/investigaciones/fidelidad-etiquetas-4k))
- [53-Model AI Video & 4K Photo Unit Economics Study](https://kairogen.ai/en/research/ai-video-production-cost-study) ([PT-BR](https://kairogen.ai/pesquisas/custo-video-ia-brasil) · [ES](https://kairogen.ai/es/investigaciones/estudio-costos-video-ia))

## License

MIT — see [LICENSE](LICENSE).
