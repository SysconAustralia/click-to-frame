<p align="center"><img src="images/click-to-frame-icon.png" alt="Click-to-Frame" width="120"> &nbsp; <a href="https://sysconaustralia.com.au"><img src="images/syscon-logo.png" alt="Syscon Australia" width="120"></a></p>

# Click-to-Frame

**Printable flashcards, visual cards and greeting cards from a plain request, plus photo and logo tools. Free, no sign-in. Works with Claude and other AI assistants.**

[![Click-to-Frame MCP connector](https://glama.ai/mcp/connectors/au.com.sysconaustralia/click-to-frame/badges/score.svg)](https://glama.ai/mcp/connectors/au.com.sysconaustralia/click-to-frame)

Click-to-Frame is our own set of free card and photo tools, made by [Syscon Australia](https://sysconaustralia.com.au). Use it in your browser at **[tools.sysconaustralia.com.au](https://tools.sysconaustralia.com.au)**, or connect it to your AI assistant with the remote MCP server below. Ask in plain words and it gives you a link: to a finished card, or to a tool already set up for your photo.

## Make cards in Claude

Add the connector ([Claude directory listing](https://claude.ai/directory/connectors/click-to-frame), or the address below), then ask:

- "Make 10 printable flashcards of farm animals."
- "Make football flashcards with photos: ball, goal, whistle, referee."
- "Make picture cards for washing hands, with no words."
- "Make matching cards with a cat, a dog and a fish."
- "Make a birthday card for Maya."
- "Make a folded thank you card with a message inside."

You get a link that opens your cards already made, ready to change, print or save.

![Six printable animal flashcards on an A4 page: dog, cat, kangaroo, bird, fish and horse](images/7-flashcards.jpg)

### Flashcards

Up to 20 picture cards at a time, from your own words or a ready topic: animals, food, clothes, transport, feelings or school. Drawings or free photos. Words on the front, on the back or left off. Print on A4 or US Letter, or save as a PDF.

### Visual cards

- **Talk cards** to point to or hand over, such as help, stop and drink.
- **Sequence cards** for the steps of a routine: washing hands, brushing teeth, getting dressed, the morning.
- **Matching cards:** find the same picture.

With or without words. These are learning materials, not a treatment.

### Greeting cards

Birthday, Christmas, New Year, thank you, wedding, save the date, engagement, anniversary, baby shower, get well, sympathy, Mother's Day, Father's Day, Valentine's, Easter, Diwali, Eid and Hanukkah.

- **Looks:** words over a full photo, a photo frame (gold, silver, rose gold, black, wood, wreath or polaroid), 2 to 4 polaroid photos, a window with a photo in each pane, strips or a honeycomb.
- **Print at home:** A5 or A4 at 300 dpi, or folded with a message inside.
- **Your own photo:** swap it in on the page. It stays on your device.

### Also

Invitations, posters, flyers, postcards, gift tags, place cards, menu cards and bookmarks. Ready sizes for YouTube thumbnails, Pinterest pins, Instagram posts, stories, Reels, Shorts and TikTok covers, Facebook posts and blog headers.

Please check the pictures before you print. Free photos are found by search, so now and then one won't fit; you can swap any picture on the page.

## Photo tools

- **Click-to-Brand (your logo on everything):** add a logo or design once, or just type a brand name, and see it on a T-shirt (any colour), mug (wrapped round its curve), tote bag, billboard, phone, laptop, bus stop, notebook, wall clock and posters. Save them one by one or as a ZIP. These are mock-up pictures for previews and posts, not print files.
- **Background remover:** the main subject is found by itself and saved as a PNG with the background gone.
- **Add words:** words on any photo in one of 8 open-licence fonts or your own font file, in any colour; an outline is added by itself when the words would be hard to read.
- **Frame:** tap a painting, a TV screen, a window or a sign, and drop your own picture inside it. People standing in front stay in front.
- **Cut-out:** tap any object and save it as a transparent PNG.
- **Strips and Grid:** a photo cut into strips, each in its own look (black and white, halftone, glitch, heatmap…), or seen through a honeycomb of hexagons.
- **Private:** the photo tools run in your own browser. Your photos are never uploaded.

![Click-to-Frame with a portrait placed inside a museum painting](images/3-filled.png)

| 1. Pick a photo and tap | 2. The frame is found | 3. Drop a picture in |
|---|---|---|
| ![Picking the painting](images/1-pick.png) | ![The painting picked as a frame](images/2-frame.png) | ![A portrait placed in the frame](images/3-filled.png) |

| Your logo on everything | Background gone |
|---|---|
| ![A brand name on a billboard, phone, laptop, bus stop, tote, T-shirt, mug and notebook](images/4-brand.png) | ![The background taken away from a photo of a florist](images/5-bg-gone.png) |

## Connect it to your AI assistant

Connector address (remote MCP server, Streamable HTTP, no sign-in):

```
https://tools.sysconaustralia.com.au/mcp
```

| App | How to add it |
|---|---|
| **Claude** (claude.ai, desktop) | From the [Claude directory listing](https://claude.ai/directory/connectors/click-to-frame), or Settings → Connectors → Add custom connector → paste the address |
| **Claude Code** | `claude mcp add --transport http click-to-frame https://tools.sysconaustralia.com.au/mcp` |
| **ChatGPT** | chatgpt.com/plugins → **+** → Add custom MCP server → paste the address (availability depends on your plan and workspace) |
| **Grok** | grok.com/connectors → New Connector → Custom → paste the address |
| **Cursor, VS Code and other `mcp.json` clients** | `{ "mcpServers": { "click-to-frame": { "url": "https://tools.sysconaustralia.com.au/mcp" } } }` |

More ways to ask:

- "Show my logo on a navy T-shirt and a mug."
- "I don't have a logo yet. Show 'Sunny Bakery' in a friendly red script on a T-shirt and a shop poster."
- "Take the background off my product photo."
- "Write GRAND OPENING in bold yellow across the top of my photo."
- "Cut the sneakers out of this photo." · "Make my photo into 4 glitch and black-and-white strips."

### Tools

<!-- tools:start -->
| Tool | What it does |
|---|---|
| `make_learning_cards` | Printable flashcards (up to 20) and visual cards: `kind` flashcards, talk, sequence or matching; `words` or a ready `topic`; `pictures` drawings or photos; `words_shown` on, off or back; `border`; `paper` a4 or letter. |
| `make_card` | A finished greeting card, invitation, poster, gift tag or other card for any `occasion`, with `headline`, `message`, `look`, `frame_style`, `printable` or `folded`; or a social picture with `format` (youtube-thumbnail, pinterest-pin, instagram-post, story, reels-shorts-tiktok-cover, facebook-post, blog-header). |
| `put_logo_on_mockups` | Click-to-Brand: your logo, design or brand name on T-shirt, mug, tote, billboard, phone, laptop and more mock-ups. `scenes`; or `brand_name` with `font`, `colour`, `style`, `accent` and `shirt_colour`. |
| `add_text_to_photo` | Words on a photo: `text`, `font`, `colour`, `position`, `size`. |
| `remove_background` | Background remover: the main subject is found by itself and saved as a PNG with the background gone. |
| `open_click_to_frame` | `mode` frame (a picture inside a painting, screen, window or sign) or cutout (an object as a transparent PNG). |
| `open_photo_strips` | Effect strips: `count`, `direction`, `looks`, `shape`, `white_lines`. |
| `open_honeycomb_grid` | Honeycomb grid: `cell_size`, `gap`, `gap_colour`, `see_through`, `mix_look`. |
| `request_feature` | Sends us a short request, in plain words, for something the tools can't do yet. No photos or personal details. |
<!-- tools:end -->

Every tool result is a web link. The connector returns no image, because the pictures are drawn in your own browser. The full list of web-address settings is in [SKILL.md](SKILL.md) and on [tools.sysconaustralia.com.au/llms.txt](https://tools.sysconaustralia.com.au/llms.txt).

## Use it as a skill (for AI agents)

Two ways for an AI agent to use these tools:

- **Add the connector** (above): each tool gives a link that opens it already set up.
- **Load [SKILL.md](SKILL.md) as a skill** (Claude Code, Claude in Chrome and other agents that read skills): it tells the agent which web address opens each tool already set up and which buttons to press, so it can drive [tools.sysconaustralia.com.au](https://tools.sysconaustralia.com.au) in a browser.

Machine-readable discovery: the MCP server card is at [tools.sysconaustralia.com.au/.well-known/mcp.json](https://tools.sysconaustralia.com.au/.well-known/mcp.json), and a plain-text guide for language models is at [llms.txt](https://tools.sysconaustralia.com.au/llms.txt).

## Listings

- Claude directory: [claude.ai/directory/connectors/click-to-frame](https://claude.ai/directory/connectors/click-to-frame)
- Official MCP Registry: `au.com.sysconaustralia/click-to-frame`
- Glama: [glama.ai/mcp/connectors/au.com.sysconaustralia/click-to-frame](https://glama.ai/mcp/connectors/au.com.sysconaustralia/click-to-frame)

## Privacy, terms and help

- [Privacy policy](https://tools.sysconaustralia.com.au/privacy): your photos never leave your device. A card's photo search sends only the search words. The connector stores only feature requests you agree to send (the words, the app's name and the country). If an AI agent drives the site in your browser, its screenshots go to that AI company under your own agreement with them.
- [Terms of use](https://tools.sysconaustralia.com.au/terms)
- [Help and support](https://tools.sysconaustralia.com.au/support): analytics@sysconaustralia.com.au

## Also by Syscon Australia

[Click-to-Carry](https://github.com/SysconAustralia/click-to-carry) is our free skill for saving tokens in long AI chats. It carries a long chat forward into a fresh "Carry on 1, 2, 3..." session, then tunes itself in a PCT loop. In our tests it cut tokens per step by 44-63%.

[Click-to-Cut](https://www.canva.com/apps/AAHAAKIqhp4/click-to-cut) is our own Canva app: tap a person or object in a photo inside Canva and lift it out as its own layer.

---

Flashcard drawings: PBSG Picture Symbols, pbsg.com.au/symbols, CC BY 4.0. Screenshot photos from Pexels: museum photo by beyzaa, portrait by alameen.ng.

The app's source code is not published here; this page describes the hosted tool and connector.

## Licence

The files in this repository (this page, the skill, and the plugin and connector settings) are under the [MIT licence](LICENSE). The tools themselves are currently free to use at [tools.sysconaustralia.com.au](https://tools.sysconaustralia.com.au).
