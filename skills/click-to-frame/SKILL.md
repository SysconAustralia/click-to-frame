---
name: click-to-frame
description: Make printable flashcards, visual communication cards (talk, sequence and matching), greeting cards, invitations and social graphics, plus brand mock-ups, words on photos, picture-in-a-frame photos, cut-outs, background-free pictures, effect strips and honeycomb grids with Click-to-Frame, Syscon Australia's free tools at tools.sysconaustralia.com.au, set up by web address. Use when someone wants flashcards or picture cards to print, a birthday or other greeting card, their logo or brand name on products, text on a photo, a picture inside a painting or screen, an object cut out or a background removed.
---

# Click-to-Frame: free card and photo tools, driven by web address

[tools.sysconaustralia.com.au](https://tools.sysconaustralia.com.au) is a free site by Syscon Australia. It makes flashcards, visual cards and greeting cards, and has photo tools (Frame, Cut-out, Strips, Grid, BG remover, Text). Every tool runs in the user's own browser: photos and logos are never uploaded. Every tool opens **already set up from its web address**, so you choose the settings and the user's only steps are adding their own file and saving.

With the connector (`https://tools.sysconaustralia.com.au/mcp`), call its tools instead: they take the same settings and return a link that opens the tool already set up. Without it, give the user the link, or open it yourself if you drive a browser.

## Steps

1. **Match the request to a tool** in the table. Done when every part of the request maps to a tool and its settings, or you have found the part none of them does.
2. **Build the link** with the settings you choose (fonts, colours, looks): pick for the user rather than asking them to adjust things. Done when the link opens the tool exactly as described.
3. **Hand over the user's own file.** The user adds it with the button named in the table, or a browser agent attaches it to that file input. Done when their photo or logo shows in the result.
4. **Save.** Each page has its own Save buttons; name the one to press.

## Tools and links

Base: `https://tools.sysconaustralia.com.au`

| Want | Link | User adds |
|---|---|---|
| Flashcards | `/?make=flashcards&words=apple%7Ccat%7Cdog`, or `&topic=animals&n=10` (animals, food, clothes, transport, feelings, school); `&pics=photos&about=football` for photos on a subject | Nothing; tap a card to change it. Print, or save as a PDF. |
| Visual cards | `/?make=visual&set=talk&words=help%7Cstop%7Cdrink`; `&set=steps&topic=washing-hands`; `&set=match&words=cup%7Cshoes%7Cball`; `label=on` or `off` | Nothing; tap a card to change it. |
| Greeting card | `/card?o=christmas&lk=frame&fr=gold&h=Merry%20Christmas`; every setting is in the skill map at `/skills.md` | Nothing, or "Swap in your own photo"; then "Save picture". |
| Click-to-Brand (logo on mock-ups) | `/brand.html?scenes=billboard,phone,laptop,bus-shelter,tote,tshirt,mug,notebook,clock,poster-wall,frame-wall` (any subset, in order; the mug wraps the design round its curve) | "Add your logo or design" (a see-through PNG sits centred; a full picture fills the surface). "Save all (ZIP)" saves every mock-up. |
| Brand name, no logo | `/brand.html?name=GOOD%20VIBES%20ONLY&font=anton&colour=ffde28&style=stack&shirt=141414` | Nothing; the name is already on every mock-up as a designed print. |
| Words on a photo | `/?tool=text&text=Grand%20Opening&font=anton&colour=ffde28&pos=top&size=1.2` (`%0A` = new line) | "Choose a photo". Tapping the photo puts the words there (drag to fine-tune); the left panel has the words box, font buttons, colour dots and Smaller/Bigger. "Save picture", or "Words only (PNG)" for the lettering alone. (`/text.html` takes the same settings.) |
| A picture inside a painting, screen, window or sign | `/?tool=frame`, then one click in the middle of the surface, then "Use this frame" | "Choose a photo", then the picture to put inside. |
| Cut an object out | `/?tool=cutout`, then one click on the object | "Choose a photo"; "Save cut-out (PNG)". |
| Remove the background | `/?tool=bg` (no click: the main subject is found by itself; a click on another object picks that instead) | "Choose a photo"; "Save cut-out (PNG)". |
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
  - cut-out and background-removal examples: sneakers, orange-cup, barista, serum, florist, skincare, puppy;
  - effect photos: fashion, neon, orange-outfit, dog-dark.
- **Fix-ups** when an AI pick is off (Frame, Cut-out, BG): "Pick less" / "Pick more", "＋ Add a bit" / "－ Take a bit out" then a tap on the photo, or "Erase" with a brush and "Undo".

## Privacy, said accurately

"The site never uploads your photos" is true. When a browser agent drives the page, the agent's own screenshots go to its AI company under the user's agreement with that company, so say "the site never uploads", not "your photos go nowhere".

## Missing a feature?

With the connector, offer `request_feature`: tell the user the exact words you will send (plain words, no photos or personal details) and send only after they agree.
