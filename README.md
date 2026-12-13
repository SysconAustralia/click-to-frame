<p align="center"><a href="https://sysconaustralia.com.au"><img src="images/syscon-logo.png" alt="Syscon Australia" width="140"></a></p>

# Click-to-Frame

**Put any picture inside a painting, screen or window in a photo, or cut objects out. Runs on-device.**

[![Click-to-Frame MCP connector](https://glama.ai/mcp/connectors/au.com.sysconaustralia/click-to-frame/badges/score.svg)](https://glama.ai/mcp/connectors/au.com.sysconaustralia/click-to-frame)

Click-to-Frame is our own photo tool, made by [Syscon Australia](https://sysconaustralia.com.au). Use it in your browser at **[tools.sysconaustralia.com.au](https://tools.sysconaustralia.com.au)**, or connect it to your AI assistant with the remote MCP server below and it opens right inside the chat.

![Click-to-Frame with a portrait placed inside a museum painting](images/3-filled.png)

## What it does

- **Frame:** tap a painting, a TV screen, a window or a sign, and drop your own picture inside it. People standing in front stay in front, and you can drag the corners to match the angle.
- **Cut-out:** tap any object and save it as a transparent PNG.
- **Private:** the AI that finds the frame runs in your own browser. Your photos are never uploaded.

| 1. Pick a photo and tap | 2. The frame is found | 3. Drop a picture in |
|---|---|---|
| ![Picking the painting](images/1-pick.png) | ![The painting picked as a frame](images/2-frame.png) | ![A portrait placed in the frame](images/3-filled.png) |

## Connect it to your AI assistant

Connector address (remote MCP server, Streamable HTTP, no sign-in):

```
https://tools.sysconaustralia.com.au/mcp
```

Then ask: **"Open Click-to-Frame"**.

| App | How to add it |
|---|---|
| **Claude** (claude.ai, desktop) | Settings → Connectors → Add custom connector → paste the address |
| **Claude Code** | `claude mcp add --transport http click-to-frame https://tools.sysconaustralia.com.au/mcp` |
| **ChatGPT** | chatgpt.com/plugins → **+** → Add custom MCP server → paste the address (availability depends on your plan and workspace) |
| **Grok** | grok.com/connectors → New Connector → Custom → paste the address |
| **Cursor, VS Code and other `mcp.json` clients** | `{ "mcpServers": { "click-to-frame": { "url": "https://tools.sysconaustralia.com.au/mcp" } } }` |

In apps that support MCP Apps (such as Claude), the tool appears inside the chat. Elsewhere you get a link that opens it in a new tab.

### Tools

| Tool | What it does |
|---|---|
| `open_click_to_frame` | Opens the interactive Click-to-Frame tool. Optional `task`: a short note of what you want to do, shown in the tool. Read-only; it returns no image, because the editing happens on your device. |

## Listings

- Official MCP Registry: `au.com.sysconaustralia/click-to-frame`
- Glama: [glama.ai/mcp/connectors/au.com.sysconaustralia/click-to-frame](https://glama.ai/mcp/connectors/au.com.sysconaustralia/click-to-frame)

## Privacy, terms and help

- [Privacy policy](https://tools.sysconaustralia.com.au/privacy): your photos never leave your device; the connector does not store what you type.
- [Terms of use](https://tools.sysconaustralia.com.au/terms)
- [Help and support](https://tools.sysconaustralia.com.au/support): analytics@sysconaustralia.com.au

## Also by Syscon Australia

[Click-to-Cut](https://www.canva.com/apps/AAHAAKIqhp4/click-to-cut) is our own Canva app: tap a person or object in a photo inside Canva and lift it out as its own layer.

---

Screenshot photos from Pexels: museum photo by beyzaa, portrait by alameen.ng.

The app's source code is not published here; this page describes the hosted tool and connector.
