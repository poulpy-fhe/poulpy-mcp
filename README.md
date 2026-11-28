# Poulpy for AI assistants

Connect Claude, ChatGPT, Codex or any MCP client to [Poulpy](https://www.poulpy.dev), the open-source Rust library for fully homomorphic encryption (FHE). The assistant gets Poulpy's documentation, its maintained example programs and its measured CPU/GPU benchmarks, pinned to the same source revision as the [guides](https://www.poulpy.dev/docs/).

| Client | Install |
| --- | --- |
| Claude Code | `/plugin install poulpy --marketplace poulpy-fhe/poulpy-mcp` |
| Codex | `codex plugin marketplace add poulpy-fhe/poulpy-mcp`, then install Poulpy from the plugin browser |
| Claude (web, desktop) | Settings → Connectors → Add custom connector → `https://www.poulpy.dev/mcp` |
| Other MCP clients | Remote server, Streamable HTTP: `https://www.poulpy.dev/mcp` |

The plugin adds a skill to the connector: it guides the assistant through choosing between CKKS and binary FHE, starting from a maintained example, and, where it can run commands, building the program and checking the decrypted result against the same computation in the clear.

## Contents

| Path | What it is |
| --- | --- |
| [`plugins/poulpy/`](plugins/poulpy/) | The plugin: the connector reference, the `poulpy-fhe` skill and the listing metadata for Claude (`.claude-plugin/plugin.json`, `.mcp.json`) and for ChatGPT and Codex (`plugin.json`, `mcp.json`) |
| [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) | Claude Code marketplace |
| [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json) | Codex marketplace |
| [`server.json`](server.json) | The connector's entry in the [MCP Registry](https://registry.modelcontextprotocol.io/), published by [a workflow](.github/workflows/publish-mcp-registry.yml) on each `v*` tag |

The connector itself is deployed with poulpy.dev. Its four read-only tools are documented at [poulpy.dev/docs/mcp](https://www.poulpy.dev/docs/mcp/).

## Data

The connector receives only each tool call's arguments and stores nothing. See the [privacy policy](https://www.poulpy.dev/privacy/) and [terms of use](https://www.poulpy.dev/terms/).

## License

[Apache-2.0](LICENSE)
