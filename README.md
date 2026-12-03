# DCC-MCP Tripo3D

<p align="center">
  <img src="docs/assets/dcc-ai-tripo3d.svg" alt="DCC-MCP · TRIPO3D" width="600">
</p>

## Agent workflow

AI agents should use installed package skills through the shared gateway. IDE
users may continue to use the MCP endpoint.

### Install or update the CLI

`dccmcp` is the preferred control path for shell-capable agents. Some older Core
installations provide only `dcc-mcp-cli`; if `dccmcp` is missing, ask the user
before installing the standalone CLI from its official repository:

On Linux/macOS, download and inspect the installer:

```bash
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
```

After completing the inspection and obtaining the user's permission to install:

```bash
sh ./install-cli.sh
```

On Windows PowerShell, download and inspect the installer:

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
```

After completing the inspection and obtaining the user's permission to install,
run the reviewed local installer under the current execution policy:

```powershell
& .\install-cli.ps1
```

Verify the resolved `dccmcp` executable and `dccmcp --version` in a new terminal.
The standalone installer also supplies `dcc-mcp-cli` for compatibility; some
distribution methods install only `dccmcp`.

Keep an official build current through the release manifest:

```bash
dccmcp update check
```

Check, download, and stage an available update in one step:

```bash
dccmcp update
```

`update` downloads and stages the latest CLI for the executable running it. In CLI v0.23.3, a later
eligible command may apply the staged update at startup; `--version`, `--help`,
`update inspect`, `update discover`, and `doctor` do not apply it. `--no-update-maintenance` also
skips automatic application. This does not update a running `dcc-mcp-server`;
update that server in its own environment.

Use `--require-gateway` for task calls so Gateway audit/stats records them.
This fails closed instead of falling back to direct MCP. Choose one stable
`<task-id>` and pass it to every tool call with `--agent-session-id`. This sets
`_meta.agent_context.session_id`; reuse the same ID in `stats --session-id`
after the task.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
dccmcp describe <tool-slug>
dccmcp call <tool-slug> --require-gateway --agent-session-id "<task-id>" --json '{"key":"value"}'
```

If the package skill is not active, call
`dccmcp load-skill <skill-name> --dcc-type <host>`. After the task,
query `dccmcp stats --range "<task-window>" --session-id "<task-id>"` and pass only
bounded evidence to the `review_skill_improvement` prompt from
`dcc-mcp-skills-creator`.
Choose a supported `--range` covering the full task start-to-review window;
see `dccmcp stats --help`.


![Workflow showcase](docs/images/dcc-ai-tripo3d-showcase.webp)

Tripo 3D generation tools for DCC-MCP.

The scripts call the Tripo OpenAPI directly with Python stdlib. Set
`TRIPO_API_KEY` in the runtime environment before submitting jobs.

## Install

Use the official marketplace catalog (enabled by default). Inspect the entry
to check its pinned source revision before installation:

```bash
dccmcp marketplace inspect dcc-ai-tripo3d
dccmcp marketplace install dcc-ai-tripo3d
```

## Tools

- `create_tripo3d_task`
- `get_tripo3d_task`
- `download_tripo3d_task`

Downloads can overwrite existing same-name files in `output_dir`; use a new or
empty directory. The download schema currently marks the tool non-destructive
despite this behavior.
