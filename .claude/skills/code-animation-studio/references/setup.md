# Setup

Install only what the film needs. Run each check after its install and stop on the first failure.

## Prerequisites

| Need | Version | Used by |
|---|---|---|
| Node | 20+ | Lemo-Opuscar |
| ffmpeg | 7+ | Lemo-Opuscar, earshot (ogg/mp3/m4a/webm and reading video), final mux |
| Python | 3.11+ (or `uv`) | Lemo-Opuscar, earshot (3.10+), Blender MCP |
| `uv` | current | Blender MCP (`uvx`) |
| Blender | 3.0+ | Blender Skills |

```bash
node -v && ffmpeg -version | head -1 && python3 --version && (uv --version || true)
```

Ubuntu 24.04 ships ffmpeg 6.1, which is too old for Lemo-Opuscar. Use a static build there.

## 1. Lemo-Opuscar

```bash
claude plugin marketplace add lemomo-ai/lemo-opuscar
claude plugin install lemo-opuscar@lemolab
```

Restart Claude Code. On first use it downloads its guides, tools and style prompts to `~/lemo-opuscar`, shared by every film. The agent installs the remaining dependencies itself.

- Update: `claude plugin marketplace update lemolab && claude plugin update lemo-opuscar@lemolab`, then restart
- Uninstall: `claude plugin uninstall lemo-opuscar@lemolab`, then delete `~/lemo-opuscar`. `~/lemo-my-styles/` is kept.
- Working from a clone instead: `git clone https://github.com/lemomo-ai/lemo-opuscar.git && cd lemo-opuscar && claude`

Set `/effort high` before making a film. It is built for Claude models; other models may not reproduce the styles.

## 2. earshot

The name `earshot` on PyPI belongs to a different project. Always install from the git URL.

```bash
# Makes sounds, no models, about 350 MB
pip install "earshot @ git+https://github.com/Leonxlnx/earshot"

# Adds listening and the MCP server
pip install "earshot[listen,mcp] @ git+https://github.com/Leonxlnx/earshot"
earshot doctor --fetch      # downloads the listening models: about 1.1 GB, 2.2 GB on disk

# Agent skills
npx skills add Leonxlnx/earshot
```

Optional, for repeated listening without reloading models on every call (each CLI listening call takes 20 to 40 seconds to load them):

```bash
claude mcp add earshot --scope user -e EARSHOT_THREADS=3 -- earshot mcp
```

Check with `earshot doctor`. The first run compiles numba and is slow once.

## 3. Blender Skills

This layer needs the Blender app running on the same machine as the agent.

```bash
git clone https://github.com/arjun988/blender-skills.git
cp -r blender-skills/.claude/skills /path/to/your/project/.claude/skills/
```

Copying the skills does not copy the MCP config. Add the server separately.

macOS and Linux (the repo ships a Windows-only config, so use this form):

```bash
claude mcp add blender -e BLENDER_HOST=localhost -e BLENDER_PORT=9876 -e DISABLE_TELEMETRY=true -- uvx --python 3.11 blender-mcp
```

Windows:

```bash
claude mcp add blender cmd /c uvx --python 3.11 blender-mcp
```

Then in Blender:

1. Download `addon.py` from `https://github.com/ahujasid/blender-mcp/raw/main/addon.py`
2. Edit > Preferences > Add-ons > Install..., choose the file, enable "Interface: Blender MCP"
3. In the 3D View press N, open the BlenderMCP tab, click "Connect to Claude"
4. Restart the agent and ask: "Get the current Blender scene info."

Troubleshooting:

- Connection refused: the addon is not started, or Connect was not clicked
- First call times out: retry once, this is normal
- Port conflict: only one MCP client may be connected (Claude Code or Claude Desktop, not both)
- `spawn uvx ENOENT` on Windows: use the full path to `uvx.exe`
- Python version errors: keep `--python 3.11`
- Stale server: `uv cache clean blender-mcp && uvx --refresh blender-mcp`

The repo's README says its Claude Code marketplace listing is still under review, so install from GitHub as above.
