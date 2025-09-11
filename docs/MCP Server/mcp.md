---
title: MCP
hidden: true
---
The Gusto Refactored Model Context Protocol (MCP) server enables AI-powered code editors like Cursor and Windsurf, plus general-purpose tools like Claude Desktop, to interact directly with your Gusto Refactored API and documentation.

## What is MCP?

Model Context Protocol (MCP) is an open standard that allows AI applications to securely access external data sources and tools. The Gusto Refactored MCP server provides AI agents with:

* **Direct API access** to Gusto Refactored functionality
* **Documentation search** capabilities
* **Real-time data** from your Gusto Refactored account
* **Code generation** assistance for Gusto Refactored integrations

## Gusto Refactored MCP Server Setup

Gusto Refactored hosts a remote MCP server at `https://gusto-refactored.readme.io/mcp`. Configure your AI development tools to connect to this server. If your APIs require authentication, you can pass in headers via query parameters or however headers are configured in your MCP client.

<Tabs>
  <Tab title="Cursor">
    **Add to `~/.cursor/mcp.json`:**

    ```json
    {
      "mcpServers": {
        "gusto-refactored": {
          "url": "https://gusto-refactored.readme.io/mcp"
        }
      }
    }
    ```

    </Tab>
  <Tab title="Windsurf">
    **Add to `~/.codeium/windsurf/mcp_config.json`:**

    ```json
    {
      "mcpServers": {
        "gusto-refactored": {
          "url": "https://gusto-refactored.readme.io/mcp"
        }
      }
    }
    ```

  </Tab>
  <Tab title="Claude Desktop">
    **Add to `claude_desktop_config.json`:**

    ```json
    {
      "mcpServers": {
        "gusto-refactored": {
          "url": "https://gusto-refactored.readme.io/mcp"
        }
      }
    }
    ```

  </Tab>
</Tabs>

## Testing Your MCP Setup

Once configured, you can test your MCP server connection:

1. **Open your AI editor** (Cursor, Windsurf, etc.)
2. **Start a new chat** with the AI assistant
3. **Ask about Gusto Refactored** - try questions like:
   * "How do I [common use case]?"
   * "Show me an example of [API functionality]"
   * "Create a [integration type] using Gusto Refactored"

The AI should now have access to your Gusto Refactored account data and documentation through the MCP server.