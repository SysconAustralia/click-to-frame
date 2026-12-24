# Installing Click-to-Frame (for AI agents)

Click-to-Frame is a hosted (remote) MCP server. Nothing to download, no API key, no sign-up.

Add this to the client's MCP settings:

```json
{
  "mcpServers": {
    "click-to-frame": {
      "type": "streamable-http",
      "url": "https://tools.sysconaustralia.com.au/mcp"
    }
  }
}
```

- Claude: Settings → Connectors → Add custom connector → URL `https://tools.sysconaustralia.com.au/mcp` (or find "Click-to-Frame" in the connector directory).
- Gemini CLI: `gemini extensions install https://github.com/SysconAustralia/click-to-frame`
- Clients without HTTP transport: `npx mcp-remote https://tools.sysconaustralia.com.au/mcp`

<!-- tool-names:start -->
Tools: make_learning_cards, make_card, put_logo_on_mockups, add_text_to_photo, remove_background, open_click_to_frame, open_photo_strips, open_honeycomb_grid, request_feature.
<!-- tool-names:end -->

Each tool returns a link that opens the cards or the tool already set up. Every option can also be set by web address: https://tools.sysconaustralia.com.au/llms.txt
