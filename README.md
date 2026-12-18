<p align="center"><img src="images/click-to-frame-icon.png" alt="Click-to-Frame" width="120"> &nbsp; <a href="https://sysconaustralia.com.au"><img src="images/syscon-logo.png" alt="Syscon Australia" width="120"></a></p>

# Click-to-Frame

**Free photo tools your AI assistant can drive: your logo or brand name on mock-ups, words on photos, pictures inside a painting or screen, cut-outs, effect strips and honeycomb grids. Runs on-device.**

[![Click-to-Frame MCP connector](https://glama.ai/mcp/connectors/au.com.sysconaustralia/click-to-frame/badges/score.svg)](https://glama.ai/mcp/connectors/au.com.sysconaustralia/click-to-frame)

Click-to-Frame is our own photo tool, made by [Syscon Australia](https://sysconaustralia.com.au). Use it in your browser at **[tools.sysconaustralia.com.au](https://tools.sysconaustralia.com.au)**, or connect it to your AI assistant with the remote MCP server below and it hands you a link that opens the tool already set up.

![Click-to-Frame with a portrait placed inside a museum painting](images/3-filled.png)

## What it does

- **Click-to-Brand (your logo on everything):** add a logo once, or just type a brand name, and it appears on a billboard, phone, laptop, bus stop, tote bag, T-shirt, mug (wrapped round its curve), notebook, wall clock and posters, ready to save one by one or as a ZIP.
- **Add words:** words on any photo in one of 8 open-licence fonts or your own font file, in any colour; an outline is added by itself when the words would be hard to read.
- **Strips and Grid:** a photo cut into strips, each in its own look (black and white, halftone, glitch, heatmap…), or seen through a honeycomb of hexagons.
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

Then ask in plain words, for example:

- "Put my logo on a billboard and a tote bag."
- "I don't have a logo yet. Show 'Sunny Bakery' in a friendly red script on a T-shirt and a shop poster."
- "Write GRAND OPENING in bold yellow across the top of my photo."
- "Cut the sneakers out of this photo." · "Make my photo into 4 glitch and black-and-white strips."

Each tool gives you a link that opens it in your browser **already set up** from what you asked: you only add your own photo or logo, and save.

| App | How to add it |
|---|---|
| **Claude** (claude.ai, desktop) | Settings → Connectors → Add custom connector → paste the address |
| **Claude Code** | `claude mcp add --transport http click-to-frame https://tools.sysconaustralia.com.au/mcp` |
| **ChatGPT** | chatgpt.com/plugins → **+** → Add custom MCP server → paste the address (availability depends on your plan and workspace) |
| **Grok** | grok.com/connectors → New Connector → Custom → paste the address |
| **Cursor, VS Code and other `mcp.json` clients** | `{ "mcpServers": { "click-to-frame": { "url": "https://tools.sysconaustralia.com.au/mcp" } } }` |

The tool opens in a new browser tab, so it works the same in every app. A browser agent such as Claude in Chrome can open the link and do the steps for you.

### Tools

| Tool | What it does |
|---|---|
| `put_logo_on_mockups` | Click-to-Brand. `scenes` (billboard, phone, laptop, bus-shelter, tote, tshirt, mug, notebook, clock, poster-wall, frame-wall); or `brand_name` with `font`, `colour`, `style` (plain, stack, sticker), `accent` and `shirt_colour` when there is no logo file. |
| `add_text_to_photo` | Words on a photo: `text`, `font` (anton, bebas, montserrat, playfair, marker, pacifico, lobster, caveat), `colour`, `position`, `size`, optional starter `photo`. |
| `open_click_to_frame` | `mode` frame (a picture inside a painting, screen, window or sign) or cutout (a transparent PNG); optional starter `photo` with its spot already picked. |
| `open_photo_strips` | Effect strips: `count`, `direction`, `looks`, `shape`, `white_lines`. |
| `open_honeycomb_grid` | Honeycomb grid: `cell_size`, `gap`, `gap_colour`, `see_through`, `mix_look`, `mix_share`. |
| `request_feature` | Sends us a short request, in plain words, for something the tools can't do yet. Only sent after you agree; no photos or personal details. |

The editing tools are read-only and return no image, because the work happens on your device. Every tool result is a web link that opens the tool already set up, in any browser or for a browser agent such as Claude in Chrome. The full list of web-address settings is in [SKILL.md](SKILL.md) and on [tools.sysconaustralia.com.au/llms.txt](https://tools.sysconaustralia.com.au/llms.txt).

## Use it as a skill (for AI agents)

Two ways for an AI agent to use these tools:

- **Add the connector** (above): each tool gives a link that opens it already set up.
- **Load [SKILL.md](SKILL.md) as a skill** (Claude Code, Claude in Chrome and other agents that read skills): it tells the agent which web address opens each tool already set up and which buttons to press, so it can drive [tools.sysconaustralia.com.au](https://tools.sysconaustralia.com.au) in a browser.

### Bonus skill: fresh-start (save tokens in long chats)

[skills/fresh-start](skills/fresh-start/SKILL.md) is a free skill from our own working method. Every step of a chat re-reads the whole history, so a long chat gets more expensive with every step. When a chat passes about 150k tokens, the skill writes a short hand-over note and continues the work in a new session titled **Carry on 1**, then **Carry on 2**, **3** and so on.

Each new session then runs an [optimizer](skills/fresh-start/OPTIMIZER.md) built as a perceptual control (PCT) loop. It compares the token count and note size with their targets, nudges any other long chat to carry on the same way, and tunes [weighted lessons](skills/fresh-start/weights.json): helpful lessons gain weight, and unhelpful ones rest but are never deleted. One loop's output feeds the next, so the loops nest down the chain. Any other skill can take on the same loop: [ADOPT.md](skills/fresh-start/ADOPT.md) explains how.

In our tests, carrying a chat forward cut the tokens re-read per step by **44–63%** (from 228k–320k to 117k–128k) with the same work carrying on. The numbers are in [TOKENS.md](skills/fresh-start/TOKENS.md). They come from four carry-forwards, so treat them as our results, not a guarantee.

Machine-readable discovery: the MCP server card is at [tools.sysconaustralia.com.au/.well-known/mcp.json](https://tools.sysconaustralia.com.au/.well-known/mcp.json), and a plain-text guide for language models is at [llms.txt](https://tools.sysconaustralia.com.au/llms.txt).

## Listings

- Official MCP Registry: `au.com.sysconaustralia/click-to-frame`
- Glama: [glama.ai/mcp/connectors/au.com.sysconaustralia/click-to-frame](https://glama.ai/mcp/connectors/au.com.sysconaustralia/click-to-frame)

## Privacy, terms and help

- [Privacy policy](https://tools.sysconaustralia.com.au/privacy): your photos never leave your device. The connector stores only feature requests you agree to send (the words, the app's name and the country). If an AI agent drives the site in your browser, its screenshots go to that AI company under your own agreement with them.
- [Terms of use](https://tools.sysconaustralia.com.au/terms)
- [Help and support](https://tools.sysconaustralia.com.au/support): analytics@sysconaustralia.com.au

## Also by Syscon Australia

[Click-to-Cut](https://www.canva.com/apps/AAHAAKIqhp4/click-to-cut) is our own Canva app: tap a person or object in a photo inside Canva and lift it out as its own layer.

---

Screenshot photos from Pexels: museum photo by beyzaa, portrait by alameen.ng.

The app's source code is not published here; this page describes the hosted tool and connector.
