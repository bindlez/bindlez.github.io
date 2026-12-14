# bindlez.github.io

**Static demos for my projects.** Each page is one self-contained HTML file: no
build step, no dependencies, no server.

**Live site:** <https://bindlez.github.io/>

## What is here

| File | What it shows |
|---|---|
| `bdo-vision-demo.html` | BDO Vision: the companion overlay, first look |
| `bdo-vision-cp-demo.html` | CP Intelligence: EXP curves, deployments, break-even |
| `bdo-vision-crafting-demo.html` | Crafting planner with a dated market snapshot |
| `bdo-vision-crafting-rc33.html` | Crafting planner, release candidate 33 |
| `bdo-vision-live-market-rc34.html` | Live market view, release candidate 34 |
| `bdo-vision-project-paper.html` | The BDO Vision project paper, including the December 2026 “Why the Command Center stays light” performance story |
| `fairycodex_v18_graph_studio.html` | An early FairyCodex build with the graph studio |
| `codefield/` | The Codefield preview build |

The pages use sample data. They do not connect to the game and do not read your
screen. The real tools and their source live in
[BDO Vision](https://github.com/Bindles/bdo-vision) and
[FairyCodex](https://github.com/bindlez/fairycodex).

The [BDO Vision 2.0 Rust specification](https://github.com/Bindles/bdo-vision/blob/main/docs/V2-SPEC.md) is the build contract for the native rewrite.

## Add a demo

1. Put the HTML file in this repository.
2. Add a row to the table above.
3. Push to `main`. GitHub Pages serves it at
   `https://bindlez.github.io/<file>.html`.

## License

MIT for the pages in this repository.
