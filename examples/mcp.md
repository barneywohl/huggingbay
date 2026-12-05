# Connect Hugging Bay over MCP

Use `https://huggingbay.xyz/api/mcp` with Streamable HTTP. The public discovery tools need no credentials.

## Claude

Under Customize → Connectors, add a custom connector named **Hugging Bay**. Enter the URL above and select **No sign-in**. Enable the connector in a conversation. [Claude custom connector instructions](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

## ChatGPT

In ChatGPT on the web, open **Plugins**, select **+**, then **Add custom MCP server**. Enter **Hugging Bay** and the URL above, select **No authentication**, and create the plugin. In a conversation, type `@` to select it. Your workspace permissions determine who can add custom servers. [ChatGPT custom MCP instructions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

## Cursor

Add this entry to your workspace's `.cursor/mcp.json` or your global `~/.cursor/mcp.json`. Merge it with any servers already configured.

```json
{
  "mcpServers": {
    "hugging-bay": {
      "url": "https://huggingbay.xyz/api/mcp"
    }
  }
}
```

Once connected, try asking for a local text-generation model that fits 8 GB of RAM, including the exact filename, license, and published SHA-256.
