# assets-wip manifest

Art files from the Forest Wander stage 2 demo, grouped by layer. All files are attribution-free: either generated for this project or drawn in code, plus Jimmy's own stage 1 button art. No font files or third-party files.

Raw links below were verified anonymously. Browser upload adds a numeric prefix to repository filenames; original layer names and specifications remain in the first column.

Layer order, bottom to top: ground, trails, ruins/props, rocks, plants, trees, fx, UI frame, HUD.
World size 4096x3072. Camera zoom 0.64. Sprites are anchored at the base, depth-sorted by y.

| File | Size (px) | Bytes | Layer role | Tile / placement spec | Raw link |
|---|---|---|---|---|---|
| ground/ground_00.png | 1024x768 | 1594690 | ground | Painted forest floor, top-left quarter of the world. World 4096x3072 = 2x2 quarters, each drawn at 2x scale (2048x1536 world px). Not tileable: swap all 4 as a set. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ground/1-ground_00.png |
| ground/ground_10.png | 1024x768 | 1581250 | ground | Top-right quarter (same spec). | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ground/2-ground_10.png |
| ground/ground_01.png | 1024x768 | 1671669 | ground | Bottom-left quarter (same spec). | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ground/3-ground_01.png |
| ground/ground_11.png | 1024x768 | 1640590 | ground | Bottom-right quarter (same spec). | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ground/4-ground_11.png |
| ground/floor_base_tile.jpg | 1024x1024 | 469460 | ground base texture | Seamless-ish forest floor tile (generated). Drawn as random soft round stamps at 0.95 scale, so edges need not be perfectly tileable. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ground/5-floor_base_tile.jpg |
| trails/trail_soil_tile.jpg | 1024x1024 | 446996 | trail soil | Trail soil, leaves, gravel, moss (generated). Repeat-tiled at 0.7 scale, clipped inside the trail shape. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/trails/25-trail_soil_tile.jpg |
| trails/trail_rubble_tile.jpg | 1024x1024 | 465173 | trail rubble | Trail gravel and flagstone (generated). Repeat-tiled at 0.55 scale at 0.45 alpha over the soil. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/trails/26-trail_rubble_tile.jpg |
| trees/tree0.png | 360x440 | 69812 | tree | Tree sprite, transparent PNG. Anchor: trunk base at x=50%, y=400/440 from the top. Drawn at scale 0.5 to 0.92. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/trees/6-tree0.png |
| trees/tree1.png | 360x440 | 70538 | tree | Tree sprite, transparent PNG. Anchor: trunk base at x=50%, y=400/440 from the top. Drawn at scale 0.5 to 0.92. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/trees/7-tree1.png |
| trees/tree2.png | 360x440 | 60004 | tree | Tree sprite, transparent PNG. Anchor: trunk base at x=50%, y=400/440 from the top. Drawn at scale 0.5 to 0.92. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/trees/8-tree2.png |
| trees/tree3.png | 360x440 | 70464 | tree | Tree sprite, transparent PNG. Anchor: trunk base at x=50%, y=400/440 from the top. Drawn at scale 0.5 to 0.92. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/trees/9-tree3.png |
| trees/bigtree.png | 1100x1000 | 294446 | tree (landmark) | Big tree landmark, transparent PNG. Anchor bottom centre. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/trees/10-bigtree.png |
| rocks/rock0.png | 160x130 | 11526 | rock | Rock sprite, transparent PNG. Anchor x=50%, y=96/130 from the top. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/rocks/11-rock0.png |
| rocks/rock1.png | 160x130 | 11795 | rock | Rock sprite, transparent PNG. Anchor x=50%, y=96/130 from the top. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/rocks/12-rock1.png |
| rocks/rock2.png | 160x130 | 11574 | rock | Rock sprite, transparent PNG. Anchor x=50%, y=96/130 from the top. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/rocks/13-rock2.png |
| rocks/rock3.png | 160x130 | 11243 | rock | Rock sprite, transparent PNG. Anchor x=50%, y=96/130 from the top. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/rocks/14-rock3.png |
| plants/bush0.png | 150x110 | 14585 | bush | Bush sprite, transparent PNG, walk-through. Anchor bottom centre. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/plants/15-bush0.png |
| plants/bush1.png | 150x110 | 14947 | bush | Bush sprite, transparent PNG, walk-through. Anchor bottom centre. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/plants/16-bush1.png |
| plants/bush2.png | 150x110 | 16286 | bush | Bush sprite, transparent PNG, walk-through. Anchor bottom centre. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/plants/17-bush2.png |
| plants/mushroom.png | 90x80 | 1274 | mushroom | Mushroom cluster, transparent PNG. Anchor bottom centre. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/plants/18-mushroom.png |
| ruins/pillar.png | 130x330 | 19014 | ruins / props | Ruins or prop sprite, transparent PNG. Anchor bottom centre. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ruins/19-pillar.png |
| ruins/pillar2.png | 130x250 | 15832 | ruins / props | Ruins or prop sprite, transparent PNG. Anchor bottom centre. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ruins/20-pillar2.png |
| ruins/wall.png | 300x170 | 20266 | ruins / props | Ruins or prop sprite, transparent PNG. Anchor bottom centre. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ruins/21-wall.png |
| ruins/arch.png | 560x520 | 173975 | ruins / props | Ruins or prop sprite, transparent PNG. Anchor bottom centre. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ruins/22-arch.png |
| ruins/statue.png | 190x230 | 14637 | ruins / props | Ruins or prop sprite, transparent PNG. Anchor bottom centre. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ruins/23-statue.png |
| ruins/lantern.png | 80x200 | 2761 | ruins / props | Ruins or prop sprite, transparent PNG. Anchor bottom centre. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ruins/24-lantern.png |
| ui/frame_vignette.png | 1688x780 | 638936 | UI frame | Screen-edge leaf frame / vignette overlay (code-drawn), transparent PNG, 1688x780 drawn over the full view. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ui/30-frame_vignette.png |
| ui/joy_base.png | 280x280 | 27603 | UI joystick | Virtual joystick base, transparent PNG. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ui/31-joy_base.png |
| ui/joy_knob.png | 150x150 | 7931 | UI joystick | Joystick knob, transparent PNG. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ui/32-joy_knob.png |
| ui/btn_pack.png | 244x243 | 95854 | UI button | HUD bag button (stage 1 art by Jimmy). | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ui/33-btn_pack.png |
| ui/btn_map.png | 238x237 | 100725 | UI button | HUD map button (stage 1 art by Jimmy). | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ui/34-btn_map.png |
| ui/btn_gear.png | 182x237 | 74664 | UI button | HUD settings button (stage 1 art by Jimmy). | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/ui/35-btn_gear.png |
| fx/light_shaft.png | 220x1100 | 153177 | light shaft | Soft light shaft overlay. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/fx/27-light_shaft.png |
| fx/glow.png | 64x64 | 3588 | glow | Soft glow sprite. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/fx/28-glow.png |
| fx/shadow.png | 128x48 | 6721 | shadow | Soft ground shadow under characters. | https://raw.githubusercontent.com/BulukuDreamStudio/forest-wander-assets/main/assets-wip/fx/29-shadow.png |
