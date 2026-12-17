---
name: syscon-photo-tools
description: Make brand mock-ups, words-on-photo pictures, picture-in-a-frame photos, cut-outs, effect strips and honeycomb grids with Syscon Australia's free tools at tools.sysconaustralia.com.au, set up by web address so the user only adds their own photo or logo. Use when someone wants their logo or brand name on products, text on a photo, a picture placed inside a painting, screen or sign, an object cut out, or a strips or hexagon look.
---

# Free photo tools, driven by web address

[tools.sysconaustralia.com.au](https://tools.sysconaustralia.com.au) is a free site by Syscon Australia. Every tool runs in the user's own browser: photos and logos are never uploaded. Every tool opens **already set up from its web address**, so you choose the settings and the user's only steps are adding their own file and saving.

With the connector (`https://tools.sysconaustralia.com.au/mcp`), call its tools instead: they take the same settings and open the tool inside the chat. Without it, give the user the link, or open it yourself if you drive a browser.

## Steps

1. **Match the request to a tool** in the table. Done when every part of the request maps to a tool and its settings, or you have found the part none of them does.
2. **Build the link** with the settings you choose (fonts, colours, looks): pick for the user rather than asking them to adjust things. Done when the link opens the tool exactly as described.
3. **Hand over the user's own file.** The user adds it with the button named in the table, or a browser agent attaches it to that file input. Done when their photo or logo shows in the result.
4. **Save.** Each page has its own Save buttons; name the one to press.

## Tools and links

Base: `https://tools.sysconaustralia.com.au`

| Want | Link | User adds |
|---|---|---|
| Logo on mock-ups | `/brand.html?scenes=billboard,phone,laptop,bus-shelter,tote,tshirt,poster-wall,frame-wall` (any subset, in order) | "Add your logo or design" (a see-through PNG sits centred; a full picture fills the surface). "Save all (ZIP)" saves every mock-up. |
| Brand name, no logo | `/brand.html?name=GOOD%20VIBES%20ONLY&font=anton&colour=ffde28&style=stack&shirt=141414` | Nothing; the name is already on every mock-up as a designed print. |
| Words on a photo | `/text.html?text=Grand%20Opening&font=anton&colour=ffde28&pos=top&size=1.2` (`%0A` = new line) | "Choose a photo". The words can be dragged; "Save picture", or "Words only (PNG)" for the lettering alone. |
| A picture inside a painting, screen, window or sign | `/?tool=frame`, then one click in the middle of the surface, then "Use this frame" | "Choose a photo", then the picture to put inside. |
| Cut an object out | `/?tool=cutout`, then one click on the object | "Choose a photo"; "Save cut-out (PNG)". |
| Effect strips | `/?tool=strips&count=4&dir=slant&looks=bw,real,glitch,halftone&shape=square&lines=8` | "New photo". |
| Honeycomb grid | `/?tool=grid&cell=60&gap=6&gap_colour=ffc928&clear=1&mix=halftone&mix_share=40` | "New photo". |

Settings:
- **Fonts:** anton and bebas (bold poster capitals), montserrat (clean), playfair (elegant serif), marker (hand-drawn), pacifico and lobster (friendly script), caveat (handwriting). The user can also add their own font file on the words page.
- **Name styles:** plain (one line), stack (1-3 chunky lines, each the same width, like a bold T-shirt print), sticker (the stack with a thick outline, offset shadow and sparkles in `accent`). `shirt=<hex>` recolours the T-shirt and keeps its folds. Pick strong contrast: yellow or white on black, pink with a dark outline on white, yellow with a red accent on teal.
- **Colours:** any 6-digit hex without `#`. On the words page an outline is added by itself when the colour would be hard to read on the photo.
- **Looks** (strips, and `mix` on the grid): real, bw, sepia, halftone, pixelate, glitch, heatmap, blur, frosted, invert. Keep faces on real; heatmap is a brightness colour map, never a thermal camera.
- **Shapes:** photo, square (posts), wide (16:9), tall (9:16 stories), portrait (4:5).
- **Starter photos**, to show a result before the user adds their own (`&photo=<id>`):
  - frame scenes, opened with the surface already picked: billboard, phone, laptop, bus-shelter, tote, tshirt, poster-wall, frame-wall, museum, window;
  - cut-out examples: sneakers, orange-cup, barista, serum, florist, skincare, puppy;
  - effect photos: fashion, neon, orange-outfit, dog-dark.

## Privacy, said accurately

"The site never uploads your photos" is true. When a browser agent drives the page, the agent's own screenshots go to its AI company under the user's agreement with that company, so say "the site never uploads", not "your photos go nowhere".

## Missing a feature?

With the connector, offer `request_feature`: tell the user the exact words you will send (plain words, no photos or personal details) and send only after they agree.
