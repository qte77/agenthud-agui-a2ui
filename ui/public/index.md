# agenthud

AG-UI event replay + A2UI component rendering in a static Vite/React app: different user
intents compose different UI layouts from one standard A2UI catalog. This file is the markdown
twin of the page at <https://qte77.github.io/agenthud-agui-a2ui/>.

## What the page does

- **Demo**: replays pre-baked AG-UI events down a branching decision tree. Each path renders a
  different mix of components from the same A2UI catalog, with the live event stream beside the
  surface. No key needed.
- **Catalog**: shows all 18 A2UI components.
- **Live (BYOK)**: a real LLM in the browser, with your own OpenAI-compatible key, emits the same
  AG-UI events through a zod-validated `render_ui` tool. The key is held in memory only.

The agent only references components from a fixed catalog, so no agent-written code runs in the
browser.

## Links

- Source: <https://github.com/qte77/agenthud-agui-a2ui>
- Protocols (AG-UI, A2UI): <https://github.com/qte77/agenthud-agui-a2ui/blob/main/docs/protocols.md>
- Edge worker (BYOK relay, A2A card, MCP, A2A): <https://github.com/qte77/agenthud-agui-a2ui/blob/main/worker/README.md>
- License: Apache-2.0
