# CSS Landing Pages

Five landing pages rebuilt with plain HTML and CSS, using `display: flex` alongside `position: relative` and `position: absolute`.

The brief was to pick three designs and recreate them. I built five.

**Live:** https://aniketkrdps.github.io/css-landing-pages/

## Projects

| Project | What it practises |
| --- | --- |
| [Digital Hunters](digital-hunters/) | A full studio page in one scroll: header, hero, stats bar, project cards, a five-step process rail and a contact panel. Seven flex sections stacked, an SVG arc positioned behind the hero figure, and a dashed connector drawn as a `::before` behind the step cards |
| [SunMall](sunmall-chips/) | Snack-brand page whose product packet is drawn entirely in CSS — the serrated foil edges are two 45° gradients tiled across a strip. The "Crispy &" and "Tasty" stickers are absolutely positioned and rotated over the packet, with confetti scattered around it |
| [Squid Game](squid-game/) | Series page layered front to back: oversized ghost lettering pinned behind the content, a hero image faded out with `mask-image`, a vertical scroll cue, and a frosted clip reel |
| [Explore Art Work](nft-explore/) | An eight-tile NFT grid. Each card is a flex column with `margin-top: auto` on the button, so every Place Bid lines up no matter how long the title is |
| [Shinsei Village](shinsei-village/) | Full-bleed hero with a split logotype, a slanted mint button cut with `clip-path`, and an SVG curve carving the hero into the section below |

## What I took away

- Flexbox owns the flow; positioning owns the layers. Every page here is a stack of flex rows with a handful of absolutely positioned elements sitting on top of them.
- `margin-top: auto` inside a flex column is the cleanest way to pin a footer to the bottom of a card. It is what keeps eight NFT cards' buttons aligned when the titles wrap differently.
- An absolutely positioned element needs a positioned ancestor, and it is usually the card, not the page. Getting this wrong sends badges to the corner of the viewport.
- A `flex-basis` that is too small forces a heading to wrap in the wrong place. Two of these pages needed the column widened rather than the type shrunk.
- You can build a lot without images. The SunMall packet, the Shinsei section curve and the Digital Hunters hero arc are all CSS and SVG.
- Photos that clash with a palette can be brought in line with `filter` — a `sepia` base plus `hue-rotate` gives a duotone, and a radial gradient overlay vignettes a bright background into a dark card.

## Running locally

No build step. Clone and open any `index.html`, or serve the folder:

```bash
python -m http.server 8000
```

## Notes

Photography is from [Unsplash](https://unsplash.com) and stands in for the character art and product renders in the original designs; most images are colour-graded in CSS to match each palette. Fonts are served by Google Fonts. All brand names are fictional or used only as design practice, and none of these pages are affiliated with any real company or production.
