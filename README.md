# Hayward plugin

Checks machine learning model files for code that runs on load, before an agent loads them.

## What it ships

- An MCP server, started with `uvx --from "hayward[mcp]==1.19.0" hayward mcp`. It exposes one read-only tool, `scan_path`.
- Two skills: `scan-model-files` and `check-hub-verdict`.

`scan_path` takes a `path`, plus `fail_on` (default `high`) and `check_weight_values` (default false). It returns the findings and a verdict: `blocked`, `incomplete` or `clean`. The tool never loads the model and makes no network calls. The first `uvx` start downloads Hayward from PyPI.

## Requirements

- `uvx` (from [uv](https://docs.astral.sh/uv/)) on the machine that runs the server. The first start downloads `hayward[mcp]` 1.19.0 from PyPI.
- Python 3, pulled in by `uvx` or your own install.

### If `uvx` is not found

On macOS, Cursor launched from the Dock can get a short `PATH` that leaves out `~/.local/bin`, where `uv` installs `uvx`. The server then fails to start, even though `uvx` works in a terminal. Pick one fix:

- Link `uvx` into a folder the GUI already searches, for example `ln -s ~/.local/bin/uvx /usr/local/bin/uvx`.
- Start Cursor from a terminal where `uvx` is on `PATH`.
- In your own Cursor MCP settings, add a `hayward` server whose `command` is the full path without `~` (Cursor starts MCP servers without a shell), for example `/Users/you/.local/bin/uvx`, with the same `args` as below.

Do not edit this plugin's `mcp.json`. A plugin update replaces it.

### No `uvx`

Install with `pip install "hayward[mcp,sign]==1.19.0"`. Then add a `hayward` server in your own Cursor MCP settings with `"command": "hayward", "args": ["mcp"]` (or the full path from `which hayward` if Cursor launched from the Dock cannot find it). The `[sign]` extra is for `hayward verify` in `check-hub-verdict`.

## Install

In Cursor, open **Customize** and install Hayward from the Marketplace once it is listed.

To try it from a checkout, copy this repository to `~/.cursor/plugins/local/hayward` and reload the window.

## Usage

- Ask the agent to scan a model file or folder before loading it. The `scan-model-files` skill calls `scan_path`.
- For a Hugging Face repo, the `check-hub-verdict` skill looks up the signed verdict on [verify.hedgerow.dev](https://verify.hedgerow.dev), then scans the repo at the exact commit the verdict names.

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

The server is a stdio process. `scan_path` only sees files on the machine that runs it.

- **Cursor IDE:** runs on your own machine, so it sees your local files.
- **Cursor Cloud Agents:** runs on the agent's cloud VM, so it sees files there.
- **Grok Bot:** runs on the bot's cloud computer, so it sees files there, not on your laptop.

For Hub models, use the `check-hub-verdict` skill, which uses the network.

## Disclaimer

A clean verdict is analysis evidence, not a safety certificate.

## Licence

MIT. See [LICENSE](LICENSE). Hayward itself is at [hedgerow-dev/hayward](https://github.com/hedgerow-dev/hayward).
