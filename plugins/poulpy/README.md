# Poulpy: Encrypted Computing

Build applications that compute on encrypted data with [Poulpy](https://www.poulpy.dev), the open-source Rust library for fully homomorphic encryption (FHE). The plugin connects Claude, ChatGPT or Codex to Poulpy's documentation, maintained example programs and measured benchmarks. Its skill guides the assistant through choosing between CKKS and binary FHE, starting from a working example, and checking the decrypted result against the same computation in the clear.

## Install

- Claude Code: `/plugin install poulpy --marketplace poulpy-fhe/poulpy-mcp`
- Codex: `codex plugin marketplace add poulpy-fhe/poulpy-mcp`, then install Poulpy from the plugin browser
- Any MCP client: add the remote server `https://www.poulpy.dev/mcp`

## Use it

Ask about the computation you want to run encrypted, for example:

- How do I turn encrypted model scores into probabilities with Poulpy?
- Should I use CKKS or binary FHE to compare encrypted integers?
- How long does CKKS bootstrapping take on a GPU?

In Claude Code or Codex, the assistant can also clone Poulpy at the pinned source revision, build the example it started from and run your adapted program on your machine. Building requires Git, rustup and your platform's build tools.

## What it contains

- **Connector** `poulpy`, at `https://www.poulpy.dev/mcp`, with four read-only tools: `search_poulpy_docs`, `read_poulpy_doc`, `get_poulpy_example` and `get_poulpy_benchmarks`
- **Skill** `poulpy-fhe`: when to use each tool, how to adapt and verify an example, and how to report parameters, security and performance

## Data

The connector receives only each tool call's arguments: a search query, a documentation path, an example name or a benchmark id. It returns public documentation from www.poulpy.dev and example source from the Poulpy repository on GitHub. It stores nothing, needs no account, and never receives your conversation, files, plaintexts or keys. Commands the assistant runs to build examples execute on your machine and download Poulpy and its Rust dependencies from GitHub and crates.io. See the [privacy policy](https://www.poulpy.dev/privacy/).

## License

Apache-2.0
