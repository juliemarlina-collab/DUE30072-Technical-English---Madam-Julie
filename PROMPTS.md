# DUE30072 Technical English 2 — asset prompts
Design reference: supplied 14-second editorial website video. Use warm off-white, black outlines, mint #d3e9e1, butter #f9e79b, peach #f5d7ce, lilac #e3d9ef; oversized black typography in the HTML, not baked into images. Malaysian polytechnic context, inclusive adult students, professional workshop practice, no brand logos, no visible private data. Keep photos natural, not glossy stock-photo poses. Export WebP at 1200px wide, ideally below 200 KB; SVG for diagrams. The current site uses working original SVG illustrations; these optional assets are not generated yet.

| Filename | Aspect | Prompt |
|---|---|---|
| hero-workplace.webp | 4:5 | Editorial documentary portrait of two Malaysian adult technical students, one hijab-wearing woman and one man, discussing a technical diagram at a clean polytechnic workstation, soft daylight, candid confident expressions, mint accents, subtle film grain, uncluttered composition, no text. |
| week1-process.webp | 3:2 | Close-up of adult student examining an approved technical document on a computer and explaining a sequence to a peer, warm neutral light, no readable private data. |
| week2-flow.webp | 3:2 | Overhead desk with hand-drawn flowchart of a generic digital file workflow, coloured sticky notes, clean editorial composition, no generated labels required. |
| week3-language.webp | 3:2 | Malaysian technical students annotating procedure notes with pastel highlighters, candid classroom setting, clear open space. |
| week4-instructions.webp | 3:2 | Pair of adult technical students demonstrating a safe computer-based task while one listens and asks questions, pastel classroom accents. |
| week5-presentation.webp | 3:2 | Confident adult Malaysian polytechnic student presenting a simple technical diagram to peers, smart casual attire, natural gesture, wide classroom view. |
| assessment-visual.webp | 4:3 | Clean editorial close-up of a laptop with a generic abstract workflow diagram, small cue card with abstract marks, stopwatch and neutral desk, no legible text. |
| lecturer.webp | 4:5 | Use lecturer-approved reference portrait only; preserve identity and hijab, natural professional expression, plain mint studio background. Do not invent the lecturer's face. |

## Motion prompts (optional Google Flow)
- Hero 6 seconds, static camera: a technical student gestures naturally toward a diagram while peer nods; calm seamless loop; no text, no camera shake.
- Topic 1 5 seconds: abstract pastel workflow nodes connect one at a time, static composition, no text. Keep authoritative labels in HTML/SVG.
- Assessment 6 seconds: student confidently gestures toward a visual, audience attentive; subtle movement, no audio required.

Use video only as optional enhancement, with poster image and reduced-motion alternative; never autoplay audio. Add the actual files to assets/ and update image references when ready.

## Hero art direction — ready-to-copy image prompts

**Option A — playful editorial illustration (recommended for the video-inspired style)**

Create a premium editorial website hero illustration for DUE30072 Technical English 2, a Malaysian polytechnic course. Portrait 4:5 composition. Two adult Malaysian technical students, a woman wearing a hijab and a male peer, collaboratively explaining a simple workflow using a tablet and floating abstract flowchart nodes, speech bubbles and cue cards. Contemporary flat vector illustration with bold confident charcoal outlines, rounded geometric shapes, subtle paper grain, warm cream #fffdf8, mint #d3e9e1, butter yellow #f9e79b, peach #f5d7ce, lilac #e3d9ef and charcoal #242321. Playful yet professional editorial design; restrained composition, visually balanced in a rounded arch crop. No words, lettering, logos, watermarks, or fake UI text. Keep subjects fully visible. Export as assets/hero-workplace.webp, 1200 × 1500 px, compressed for web.

**Option B — photographic editorial**: use the hero-workplace.webp prompt above in the first table instead. Choose only one hero style for consistency.

## Icon master prompt
Create ONE standalone 1:1 vector-style educational icon on a transparent background, centred rounded-square pastel tile, simple 3.5px-equivalent charcoal monoline outline, consistent rounded caps and corners, generous inner padding, no gradients, no shadows, no text, no numerals, no watermark. Match an editorial learning website, not glossy 3D or corporate stock icons. Use the subject and colour below. Export each separately as SVG when authored as vector, or transparent PNG at 256 × 256 px if image-generated. Do not rename a PNG to SVG. The included original SVG icons are already usable; optional generated PNG replacements require updating the HTML source paths.

| Asset name | Subject prompt | Tile colour |
|---|---|---|
| process | Connected flowchart nodes and decision diamond | #d3e9e1 |
| meeting | Two people around a meeting table | #f9e79b |
| complaint | Speech bubble with exclamation mark | #e3d9ef |
| calendar | Weekly calendar grid | #f5d7ce |
| contact | Envelope for lecturer contact | #d3e9e1 |
| presentation | Presentation screen with diagram | #e3d9ef |
| book | Open book | #f9e79b |
| practice | Checklist with tick marks | #d3e9e1 |
| speak | Microphone for speaking practice | #f5d7ce |
| progress | Ascending progress bars | #e3d9ef |

## Installing generated hero
Upload hero-workplace.webp to assets/. In index.html replace src="assets/hero.svg" with src="assets/hero-workplace.webp" and update the alt text to describe the actual image. Keep hero.svg as a fallback file. All current icons are usable without generation.

## Week 1 visual assets
Create three consistent flat-vector editorial illustrations, 4:3, cream/mint/butter/charcoal palette, no text or brands: (1) desktop printer with paper, (2) laptop with file upload arrow, (3) handheld ambient temperature/humidity meter with generic display. Use simple shapes and ample padding. Existing original SVG assets work without generation.
