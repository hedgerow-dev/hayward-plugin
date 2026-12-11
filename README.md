# Hayward plugin

Checks machine learning model files for code that runs on load, before an agent loads them.

## What it ships

- An MCP server, started with `uvx --from "hayward[mcp]==1.19.0" hayward mcp`. It exposes one read-only tool, `scan_path`.
- Two skills: `scan-model-files` and `check-hub-verdict`.

`scan_path` takes a `path`, plus `fail_on` (default `high`) and `check_weight_values` (default false). It returns the findings and a verdict: `blocked`, `incomplete` or `clean`. It never loads the model and makes no network calls.

## Requirements

- `uvx` (from [uv](https://docs.astral.sh/uv/)) on the machine that runs the server. The first start downloads `hayward[mcp]` 1.19.0 from PyPI.
- No `uvx`? Install with `pip install "hayward[mcp,sign]==1.19.0"`, then change `mcp.json` to `"command": "hayward", "args": ["mcp"]`. The `[sign]` extra is for `hayward verify` in `check-hub-verdict`.
- Python 3, pulled in by `uvx` or your own install.

## Install

In Cursor, open **Customize** and install Hayward from the Marketplace once it is listed.

To try it from a checkout, copy this repository to `~/.cursor/plugins/local/hayward` and reload the window.

## Usage

- Ask the agent to scan a model file or folder before loading it. The `scan-model-files` skill calls `scan_path`.
- For a Hugging Face repo, the `check-hub-verdict` skill looks up the signed verdict on [verify.hedgerow.dev](https://verify.hedgerow.dev), then scans the repo at the pinned revision.

## Configuration

`mcp.json` pins Hayward 1.19.0:

```json
{
  "mcpServers": {
    "hayward": {
      "command": "uvx",
      "args": ["--from", "hayward[mcp]==1.19.0", "hayward", "mcp"]
    }
  }
}
```

## Where it runs

In Grok Bot, a stdio server runs on the Bot's cloud computer, so `scan_path` sees files there, not on your laptop. For Hub models, use the `check-hub-verdict` skill.

## Licence

MIT. See [LICENSE](LICENSE). Hayward itself is at [hedgerow-dev/hayward](https://github.com/hedgerow-dev/hayward).

A clean verdict is analysis evidence, not a safety certificate.
