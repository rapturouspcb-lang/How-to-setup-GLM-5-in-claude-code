# How to Setup GLM 5 in Claude Code

This guide explains how to configure GLM 5 (Zhipu AI's model) to work with Claude Code using MCP (Model Context Protocol).

## Prerequisites

- Claude Code CLI installed
- A Zhipu AI API key (get one at [https://open.bigmodel.cn](https://open.bigmodel.cn))

## Step 1: Get Your API Key

1. Go to [Zhipu AI Open Platform](https://open.bigmodel.cn)
2. Sign up or log in
3. Navigate to API Keys section
4. Create a new API key and copy it

## Step 2: Install the GLM MCP Server

Install the MCP server for GLM models:

```bash
npm install -g @anthropic-ai/mcp-server-glm
```

Or if using Python:

```bash
pip install mcp-server-glm
```

## Step 3: Configure Claude Code

Create or edit the MCP configuration file for Claude Code:

### Location of config file:
- **Linux/macOS**: `~/.config/claude-code/mcp.json`
- **Windows**: `%APPDATA%\claude-code\mcp.json`

### Configuration content:

```json
{
  "mcpServers": {
    "glm": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-glm"],
      "env": {
        "ZHIPU_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

Alternatively, you can set the API key as an environment variable:

```bash
export ZHIPU_API_KEY="your-api-key-here"
```

## Step 4: Restart Claude Code

After updating the configuration, restart Claude Code to load the MCP server:

```bash
claude-code
```

## Step 5: Verify the Setup

Once Claude Code is running, you should see GLM tools available. You can test by asking Claude Code to use GLM for a task.

## Available GLM Models

- **GLM-4** - General purpose model
- **GLM-4V** - Vision model (supports image analysis)
- **GLM-5** - Latest generation model

## Troubleshooting

### MCP Server Not Loading
- Check that the configuration file is valid JSON
- Verify the API key is correct
- Ensure the MCP server package is installed

### API Key Issues
- Make sure your API key has sufficient credits
- Check that the key has the right permissions

### Connection Errors
- Verify your internet connection
- Check if Zhipu AI services are operational

## Additional Resources

- [Zhipu AI Documentation](https://open.bigmodel.cn/dev/api)
- [Claude Code Documentation](https://docs.anthropic.com/claude-code)
- [MCP Protocol Specification](https://modelcontextprotocol.io)

## License

MIT License
