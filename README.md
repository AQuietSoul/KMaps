# KMaps 1.3.0 – the Sklotopolis map inside Wurm Unlimited

## Download

Download KMaps 1.3.0: https://github.com/AQuietSoul/KMaps/releases/download/v1.3.0/KMaps-1.3.0.zip (all versions: https://github.com/AQuietSoul/KMaps/releases)

KMaps is a client mod for Sklotopolis players (requires Ago's client mod loader). It shows the official Sklotopolis web map (the one `/gps` links to, https://sklotopolis.com/#maps) for the server you are on, in a resizable Wurm window, with your position and facing drawn live as you move.

![KMaps](promo/kmaps-banner.jpg)

## Requirements
- **Sklotopolis server**: KMaps is made for Sklotopolis and shows the Sklotopolis web maps (Liberty, Novus, Caza, Infinity, Old Infinity and the login server).
- **Wurm Unlimited client**.
- **Ago's client mod loader**, installed in `...\Wurm Unlimited\WurmLauncher\`.
- **Internet access** to the Sklotopolis map images (`web.game.sklotopolis.com`), to download the map tiles.

**New in 1.3.0: deed borders, perimeters and highway paths.** Every deed is drawn with its **border** (a solid gold line, the same rectangle as on the Sklotopolis web map; spawn towns in green) and its **perimeter** (a dashed orange line around it). The **highway** network is drawn on top of the map: roads in light lines, bridges in brown, cave tunnels as dashed violet lines and canals in blue. Two new buttons in the top bar switch them on and off: **D** (deed borders and perimeters) and **H** (highway paths). You can also press **D** or **H** while the mouse is over the map window, or type `kmaps borders` / `kmaps highways` in the console. Both are on at the start. Point at a deed to see its name, size and perimeter in the bottom-left corner.

**New in 1.2.0: map markers.** Right click the map and choose **Add marker** to put a pink **X** on that tile. Give it a name if you like (**Add marker with a name...**, or right click the X > **Name marker...**). Click the X to remove it (right click > **Undo remove** brings it back). The X grows a little when you zoom in and shrinks a little when you zoom out, so it stays easy to see. Markers stay on their game tile, belong to each character and each map, and are kept when you restart.

**New in 1.1.0:** a sharp map when you zoom in (every game tile is a crisp square, no more blur at 4x and 8x), blue **guard tower** dots (button **T**), and red squares that show where a new guard tower can **not** be built (button **R**). Both are off until you switch them on.

Pictures: `promo/kmaps-banner.jpg` (banner), `promo/kmaps-features.jpg` (everything KMaps does), `promo/kmaps-markers.jpg` (how markers work), `promo/kmaps-towers.jpg` (guard towers and the red squares), `promo/kmaps-quickstart.jpg` (install and the D, H, T, R and F buttons).

## What it does
- **Picks the right map by itself**: Liberty, Novus, Caza, Infinity (round 6), Old Infinity or the login server. It uses the server name the game receives at login, the "You are on ..." line, and the link that `/gps` prints. Portal travel switches the map.
- **You on the map**: a red dot plus a yellow arrow pointing where you face, updated every frame. The top bar shows the server and your tile coordinates (with "cave" when you are underground; the map is always the surface).
- **Zoom and pan**: use the mouse wheel or the **-** / **+** buttons to zoom from 1/8x to 8x (screen pixels per game tile). From 1x and closer the map is shown **sharp**: each game tile is one crisp square, however far you zoom in. Drag to look around. **F** (or right click > **Follow me**) follows you again, and a double click centres the map on that spot. The bottom-left corner shows the tile coordinates under the cursor.
- **Markers (new in 1.2.0)**: right click > **Add marker** puts an X on that tile; **Add marker with a name...** opens a small box for its name (Enter saves, Esc cancels). Right click an X to **Name / Rename** or **Remove** it, or just click the X to remove it. **Undo remove** puts the last removed marker back. Names are drawn next to the X. Markers are saved per character and per map (up to 300 per map) and survive restarts. `kmaps marker [name]` marks the tile you stand on.
- **Deeds**: deed markers and names from the web map (big deeds even when zoomed out). `kmaps deeds` hides them.
- **Deed borders and perimeters (D, new in 1.3.0)**: a solid gold rectangle around each deed and a dashed orange rectangle around its perimeter, exactly where the web map draws them. Spawn towns have a green border. At 1/8x the perimeters are left out so the map stays readable.
- **Highway paths (H, new in 1.3.0)**: the highway network from the web map, at every zoom from 1/8x to 8x. Light lines are roads, brown lines are bridges, dashed violet lines are cave tunnels, blue lines are canals.
- **Guard towers (T)**: a blue dot on every guard tower of the map. `kmaps towers` does the same.
- **Where can I build a tower? (R)**: red squares cover every tile where the server refuses a new guard tower, which is within 49 tiles of an existing one (so towers must be at least 50 tiles apart). Tiles that are not red are where a new tower can start. `kmaps zones` does the same. The squares are drawn from the site's tower list, so it is a close guide, not a promise: the server also refuses towers on water, in caves, or close to a deity-protected area. A tower built in the last hour may not be on the map yet.
- **Light on the site**: KMaps only downloads the 256 px tiles on screen, keeps them in `mods\kmaps\cache`, and re-checks them with a tiny "has it changed?" request every few hours (the site redraws its maps regularly). Deeds are re-checked every 6 hours and towers every hour.
- Shown and hidden from **Options menu → KMaps**, and `kmaps` in the console toggles it too. Its size and place are saved per character.

## Install
Copy the `mods` folder of the zip into `...\Wurm Unlimited\WurmLauncher\` (Ago's client mod loader needed). The jar goes in `mods\kmaps\kmaps.jar` and the settings in `mods\kmaps.properties`. Keep `classpath=kmaps.jar`.

**Updating from 1.2.0:** close the game, then copy the same `mods` folder over the old one. If you changed `mods\kmaps.properties` yourself, keep your copy and add the new lines from the zip's file (`highwaysMaxAgeHours`, `showDeedBorders`, `showHighways`). Your saved window place, zoom and markers are kept.

**Updating from 1.1.0:** close the game, then copy the same `mods` folder over the old one. `mods\kmaps.properties` has no new settings in 1.2.0, so your own copy can stay. Markers are saved next to your other KMaps settings in `mods\kmaps\data\<character>.properties`.

**Updating from 1.0.0:** close the game, then copy the same `mods` folder over the old one. If you changed `mods\kmaps.properties` yourself, keep your copy and add the new lines from the zip's file (`towersMaxAgeHours`, `showTowers`, `showTowerZones`; `maxAgeHours` is 6 now). Your saved window place and zoom are kept.

## Console (F1)
| Command | Does |
|---|---|
| `kmaps` | show / hide the window |
| `kmaps show` / `hide` / `reset` | show, hide, back to the default place and size |
| `kmaps server` | which map and why; lists the map names |
| `kmaps server <name>` | set the map by hand (liberty, novus, caza, infinity, oldinfinity, login) |
| `kmaps server auto` | back to automatic detection |
| `kmaps zoom <n\|in\|out>` | 0.125 0.25 0.5 1 2 4 8 |
| `kmaps follow` | follow your position on/off |
| `kmaps deeds` | deed markers on/off |
| `kmaps borders` | deed borders and perimeters on/off (button **D**, hotkey **D** over the map window) |
| `kmaps highways` | highway paths on/off (button **H**, hotkey **H** over the map window) |
| `kmaps towers` | blue guard tower dots on/off (button **T**) |
| `kmaps zones` | red "no new tower here" squares on/off (button **R**) |
| `kmaps markers` | list the markers on this map |
| `kmaps marker [name]` | put a marker on the tile you stand on, with an optional name |
| `kmaps markers clear` | remove every marker on this map |
| `kmaps refresh` | re-check this map's tiles, deeds, towers and highways with the site now |
| `kmaps status` | server name, detection, position, cache numbers |

If the window says "Map not recognised yet", type `/gps` once in any chat tab. KMaps reads the link, shows that map, and remembers the server for next time.

More detail (where the map comes from, coordinates, settings, files): **GUIDE.md**.
