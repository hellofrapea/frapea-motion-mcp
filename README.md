# Frapea Motion MCP server

Animated motion graphics made from code: the agent writes the animation, your browser renders it live, and you export a video. Free.

Remote MCP server: `https://motion.frapea.com/mcp` (Streamable HTTP). No account or API key needed.

## What your agent can do

- Animated titles, lower thirds and logo reveals
- Explainer scenes, charts and kinetic typography
- The agent writes the animation as code, your browser renders it live
- Export the result as a video

## Install

**Claude Code**

```
claude mcp add --transport http frapea-motion https://motion.frapea.com/mcp
```

**Cursor**: install the plugin from this repo, or add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "frapea-motion": {
      "url": "https://motion.frapea.com/mcp"
    }
  }
}
```

**VS Code**: `code --add-mcp '{"name":"frapea-motion","type":"http","url":"https://motion.frapea.com/mcp"}'`

**Cline**: Settings → MCP Servers → Remote Servers → add `https://motion.frapea.com/mcp`.

**Codex CLI**: `codex mcp add frapea-motion --url https://motion.frapea.com/mcp`

**Claude.ai**: available in the Connectors Directory.

**Gemini CLI / Antigravity**: https://github.com/hellofrapea/frapea-motion-gemini-extension

## Use

1. Open https://motion.frapea.com in your browser.
2. Ask your agent, for example the prompts below.
3. The agent connects to your open Motion tab (it gives you a link or code if needed).

## Try

- Make a 5-second animated title that says 'Morning Coffee', 16:9
- Create a lower third: name 'Alex Rivera', role 'Product designer', brand color #FF5A1F
- Make a 15-second explainer scene with three steps: Upload, Edit, Export

More: https://motion.frapea.com/connect
