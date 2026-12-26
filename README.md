# geoxelgraphicsengine
High FPS 1x1x1 shapes in formulations known as hives. 0 point is view point where hives move.

# Geoxel Graphics Engine v0.5 — Vibe Coding Starter Kit

Author: Maximillian Smith (as identified in the project documentation)
Copyright © 2026 Maximillian Smith

## Files
- `template.html`: blank 20 × 20 world, unit Geoxel grid, software renderer, movement, GATC, PCF/PULSE exports, virtual power meter, optional vehicle, independent benchmarks.
- `example.html`: Motor Gardens reference game with car, three inhabitable hives, crystals, trees and elevated platform.
- `README.md`: this guide.

## Quick start
Open template.html in a modern browser. No build system, external library or server required. Keep example.html unchanged as a reference. Work on a copy of template.html. WASD moves; arrows look; R/F rise/descend; U returns to the previous zero; E interacts. Optional car: set ENABLE_CAR=true, then E near the car; WASD drives and Space brakes.

## Vibe code your own game
Vibe coding means describing the desired game in natural language to a coding assistant, testing its generated changes, and iterating. Paste or attach template.html and example.html to your coding assistant. Ask for a complete updated HTML file, not disconnected snippets. Try one change at a time, save versions, and test movement, collision and benchmarks after each change.

### Copyable starter prompt
```text
Use template.html as the base and example.html as the reference.
Create a [game genre] set in [environment]. Include [objects],
[game rules], [interactions] and [win condition].
Keep unit Geoxel cells 1 x 1 x 1, vector geometry partitioned into
cells, six-neighbor GATC, relative-zero viewfinder and zero history.
Keep CPU software rendering, depth buffer, PCF/PULSE exports,
virtual power meter, cache and independent culling benchmarks.
Add collision for new objects and rebuild neighbor lists after
changing occupied cells. Keep real and simulated metrics separate.
Return a complete self-contained HTML file. Do not use WebGL or
external dependencies. Check JavaScript syntax and test runtime.
```

### Example prompts
- Make a coastal village with walkable houses, a road and a drivable car.
- Build a puzzle dungeon with keys, doors, stairs and a victory condition.
- Make a botanical garden with collectable seeds and changing crystal colors.

## Engine editing map
| Function / variable | Purpose |
|---|---|
| MAP | Ground plan: 1 wall, . open space |
| build() | Create terrain and all static geometry |
| box(), gem(), tri(), quad() | Add vector shapes; static triangles are partitioned into unit cells |
| solid() | Collision rules; update for new structures |
| interact() | Game actions and win conditions |
| update(dt) | Movement and game logic |
| gatc() | Six-neighbor state propagation |
| cam(), render(), raster() | Relative-zero projection and CPU rendering |
| pack(), unpack() | GPC1 prototype binary codec |
| metrics(), benchmark() | Virtual electrical measurements and real CPU timings |

## Engine constraints
The viewfinder is always relative (0,0,0); world placement is transformed by inverse view orientation and offset. GATC means Geometry, Alignment, Transformation and Correlation; complementary pairs G–C and A–T are DNA-inspired computational labels, not biology. GATC state propagation runs at a nominal 10 Hz. Cache reuses frames; culling skips nonvisible unit cells. The two benchmark buttons isolate caching and rear culling. Browser frame rate is separate from CPU timing.

PCF/PULSE exports store quantized GATC states using the custom GPC1 codec and timing metadata, not full game saves. Picosecond frequency, current, wattage and joules are simulated; they do not increase physical memory or CPU clock. Procedural reconstruction, caching and culling provide practical acceleration. New game geometry needs matching collision rules. Dynamic objects may require rebuilding spatial indices and invalidating frame caches.

## License
Copyright © 2026 Maximillian Smith.
Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0).
https://creativecommons.org/licenses/by-nc-nd/4.0/

You may share unmodified copies noncommercially with attribution and the license link. You may create private noncommercial adaptations, including vibe-coded games, but the license does not authorize sharing adapted material. Commercial use or distribution of modified engine-based games requires separate permission from the rights holder. Vibe coding instructions do not themselves grant that permission. If the author wishes to allow public noncommercial game distribution, an explicit additional permission or a different license is needed. The official legal terms govern: https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode

Experimental software, provided without warranties to the extent permitted by law. Creative Commons licenses are generally not recommended for software; this notice follows the project's requested licensing choice.
