# Forest Wander: art layers and replaceable files

Swap a file with the same name and size ratio to upgrade a layer. No code change is needed for the rows marked FILE.

| Layer | Source | Replace by |
|---|---|---|
| Ground base (painted forest floor, tiled with random soft stamps) | FILE assets/tex/floor_a.jpg (1024 square, seamless-ish) | same name |
| Trail soil | FILE assets/tex/trail_a.jpg | same name |
| Trail rubble / flagstone | FILE assets/tex/trail_b.jpg | same name |
| Characters (hero, companion) | FILE assets/chars/*.png | same names |
| HUD buttons (bag, map, settings) | FILE assets/ui/btn_pack.png, btn_map.png, btn_gear.png | same names |
| UI font | FILE assets/fonts/wenkai-hud.woff (LXGW WenKai, OFL) | same name |
| Trail shape, edges, leaves, gravel, roots, bank, dapple light | CODE src/art.js paintGround (draws over the files above) | edit or drop that block when a painted layer replaces it |
| Trees, rocks, plants, ruins, bridge, lamps | CODE src/art.js texture builders (makeTextures) | each is one texture key; replace with a loaded image of the same key |
| Title plate, hint pill, map popup frame | CODE src/art.js | planned: painted frame file |

If a texture file is missing or fails to load, the game falls back to code drawing and still runs.
Collision, nodes, river and bridge positions are in src/game.js and src/art.js (FW.path*, FW.riverCtrl); art layers do not affect them.

## tex6 additions
| Layer | Source | Replace by |
|---|---|---|
| Painted rocks (4, keyed from a generated sheet, 320x260 transparent PNG) | FILE assets/sprites/rock0..3.png | same names (anchor: 160 wide at scale 1, base about 74% down) |
| Lighting pass (canopy dapple, soft shadows, key light and cool shade, ground tufts) | CODE src/game.js lightingPass and src/art.js regrade | tune or remove without touching layout |

## tex7 additions (painted sprites, all transparent PNG, each falls back to code art if missing)
| Layer | File | Size / anchor |
|---|---|---|
| Trees (4 types) | assets/sprites/tree0..3.png | 720x880, trunk base at 402/440 of height, drawn at scale x0.5 |
| Bushes (3) | assets/sprites/bush0..2.png | 300x220, base at 85% of height |
| Mushrooms, flowers, ferns | assets/sprites/mush.png, flower.png, fern.png | 180x160, base at 85% of height |
| Bridge | assets/sprites/bridge.png | 900x307, centred on the bridge, scaled to span + 56 px; own soft shadow is code |

## Map tile blocks (not used by the demo yet; for extending the map)
assets-wip/tiles/tile_river_straight, tile_river_bend, tile_grass_trees, tile_trail_crossing, tile_grass_plain (1024x1024 PNG). Only river_straight (vertical), grass_trees and grass_plain are seamless; river_bend and trail_crossing are not self-tiling and do not match neighbours exactly.
