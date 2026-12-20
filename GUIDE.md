# KMaps 1.3.0 – guide

## Download

Download KMaps 1.3.0: https://github.com/AQuietSoul/KMaps/releases/download/v1.3.0/KMaps-1.3.0.zip (all versions: https://github.com/AQuietSoul/KMaps/releases)

## Requirements
- **Sklotopolis server**: KMaps is made for Sklotopolis and shows the Sklotopolis web maps (Liberty, Novus, Caza, Infinity, Old Infinity and the login server).
- **Wurm Unlimited client**.
- **Ago's client mod loader**, installed in `...\Wurm Unlimited\WurmLauncher\`.
- **Internet access** to the Sklotopolis map images (`web.game.sklotopolis.com`), to download the map tiles.

Pictures: `promo/kmaps-banner.jpg` (banner), `promo/kmaps-features.jpg` (everything KMaps does), `promo/kmaps-markers.jpg` (how markers work), `promo/kmaps-towers.jpg` (guard towers and the red squares), `promo/kmaps-quickstart.jpg` (install and the D, H, T, R and F buttons).

## 1. Where the map comes from
The Sklotopolis website's **Maps** menu (https://sklotopolis.com/#maps) links to a web map per server, hosted at andistyr.github.io/wu-map/<id>/. The same link is what `/gps` prints in the Event tab:

```
[20:00:03] Your current coordinates are: x: 482   y: 292
[20:00:03]  http://andistyr.github.io/wu-map/14903/#482_292
```

Each web map draws images made by the game server, under `https://web.game.sklotopolis.com/unlimited/<n>/`:

| Map | wu-map id | data /n/ | size (tiles) |
|---|---|---|---|
| Liberty | 14816 | 2 | 4096 |
| Novus | 14821 | 3 | 4096 |
| Caza | 14818 | 4 | 2048 |
| Infinity (round 6) | 14903 | 6 | 2048 |
| Old Infinity (round 5) | – | 5 | 2048 |
| Login server ("Sklotopolis infinity (new) & original") | – | 1 | 1024 |

- `mapdump-flat.png` is the whole map, **1 pixel = 1 game tile**: pixel (x, y) is tile (x, y), north up. The web map's projection uses the same numbers (`coord_multiplier: 1`), and `#482_292` in the /gps link is that pixel.
- `tiles-flat/tile_<L>_<x>_<y>.png` is the same picture cut into 256 × 256 tiles at four levels, L = 1024, 2048, 4096, 8192. Each value of L is the size of the whole map in pixels at that level, so L / 256 tiles per side. KMaps uses these tiles, so it only downloads the part you look at. The level that equals the map size is exactly 1 pixel per game tile; the finer level (8192 on a 2048 map) is only a smoothed copy of it, which is why KMaps 1.0.0 looked blurry at 8x. **KMaps 1.1.0 never uses a level finer than 1 pixel per game tile, and draws magnified tiles without smoothing (nearest-neighbour), so zoomed-in squares stay sharp.** Below 1x the tiles are mip-mapped as before. Example: Infinity at L = 2048 is 1:1, and `tile_2048_3_2` is identical to pixels 768–1023 × 512–767 of the mapdump (checked).
- `deeds.json` holds the deeds (name, x, y, size) shown on the web map. `towers.json` holds the guard towers (x, y and the tower name; KMaps only uses x and y). Both use the same x / y numbers as the map pixels.
- The site refreshes its data regularly: deeds.json and towers.json about every hour, the map images when the world has changed (seen on 15 Dec 2026: images 12:55 UTC, deeds and towers 17:49 UTC). The site's robots.txt only blocks `/wp-admin/` on sklotopolis.com, and web.game.sklotopolis.com has no robots.txt.

**Coordinate mapping in KMaps:** your game position (World.getPlayerPosX / Y, in metres) ÷ 4 = tile x / y = map pixel. A tile (tx, ty) at level L covers game tiles tx·256·S/L … (tx+1)·256·S/L, where S is the map size.

## 2. How the server is found
First match wins:
1. **By hand**: `kmaps server <name>`. This stays set until the game reports a different server, or until `kmaps server auto`.
2. **/gps**: the Event line with `wu-map/<id>/#x_y` names the map exactly. KMaps also remembers "game server name = this map" in `mods\kmaps\data\learned.properties`, so the next login needs no /gps. Links that other players paste in chat ("<Name> https://...") are ignored.
3. **The game's server name** (sent by the server at login, World.getServerName()), matched against the keywords in kmaps.properties. The longest keyword wins, so "old infinity" beats "infinity" and "& original" (the login server) beats "infinity".
4. **The login line** "You are on Novus (55 totally in Wurm)."

KMaps checks the server name every second, so a portal trip to another server switches the map. If the game's world size differs from the map's size, the client.log gets a warning. When "Your current coordinates are: x: .. y: .." appears (from /gps), the log shows it next to KMaps' own position, so you can compare them.

**New Infinity round:** edit `server.infinity=` in kmaps.properties. Take the new wu-map id from the /gps link, and the data number from the web map page (its `mapdump-flat.png` link).

## 3. The window
- Top bar: map name, your tile coordinates ("cave" when underground; the map always shows the surface), zoom, and the buttons **D** (deed borders and perimeters), **H** (highway paths), **T** (guard towers), **R** (red no-build squares), **-**, **+** and **F** (follow). A green button is on.
- Map: the tiles of the right level for the zoom. While sharper tiles download, the coarse 1024-level tiles stand in, so there is something to see at once.
- You: a red square with a yellow arrow for the way you face (0° = north, clockwise, as in the game's movement code). If you are outside the shown area, a red square at the edge points the way.
- Deeds: gold squares. Names appear at 1x zoom and closer, and big deeds or spawn towns from 1/4x.
- Guard towers (**T**): a blue dot with a dark rim on each tower (smaller when zoomed out below 1/2x). Only the towers on screen are drawn.
- Red squares (**R**): the area where no new guard tower can be built. Drawn under the deed and tower markers, as one merged area, so overlapping squares do not get darker. Switch it on, find a place that is not red, and a new tower can start there.
- Markers: a pink X with a black outline on each marked tile, and its name in a small dark label to the right. The X under the mouse is drawn a bit bigger and lighter.
- Bottom left: the tile coordinates under the mouse (or the marker under the mouse, or a short message such as "Marker added").

| Mouse | Does |
|---|---|
| Wheel | Zoom in / out. When not following, the spot under the cursor stays in place |
| Drag | Pan the map (follow turns off) |
| Right click | Small menu: **Add marker**, **Add marker with a name...**; on an X: **Name / Rename marker...**, **Remove marker**; plus **Undo remove** and **Follow me** when they apply. Right click on the top bar does nothing |
| Click on an X | Remove that marker (a drag that starts on an X still pans the map) |
| Double click | Centre on that spot (follow off) |
| **-** / **+** / **F** | Zoom out / in, follow on/off |
| **T** / **R** | Guard tower dots on/off, red no-build squares on/off |
| **D** / **H** | Deed borders and perimeters on/off, highway paths on/off |
| Key **D** / **H** | The same, while the mouse is over the KMaps window and you are not typing in chat, the console or a text box. Anywhere else D and H keep their normal use |

The window is a normal Wurm window: resize it with the corner handle. Its position and size are saved per character by the game. Zoom, follow, map centre, the deeds, towers and red-squares settings, and your markers are saved per character in `mods\kmaps\data\<name>.properties`.

**1.2.0 change:** right click used to mean "follow me again". It now opens the marker menu, and follow is on the **F** button or in that menu (**Follow me**).

## 3b. Markers
- **Add**: right click a spot on the map > **Add marker**. The X goes on the game tile under the cursor (the same tile the bottom-left "cursor x, y" shows), centred on it, and stays on that tile when you pan or zoom.
- **Name**: right click > **Add marker with a name...**, or right click an existing X > **Name marker...** / **Rename marker...**. A small "Name marker" window opens with the keyboard already in its text box: type up to 32 characters, then Enter (or Save). Esc (or Cancel) closes it without changing the name; an empty name removes the name. The keyboard goes back to the game when the box closes.
- **Remove**: click the X (a press and release without dragging), or right click it > **Remove marker**. Right click > **Undo remove** puts the last removed marker back (until you remove another one or log in with another character).
- **Size**: the X is 14 px across at 1x and grows or shrinks gently with the zoom: 10 px at 1/8x, 11 at 1/4x, 12 at 1/2x, 16 at 2x, 18 at 4x, 21 at 8x. That keeps it visible when zoomed out without covering half the screen when zoomed in.
- **Saved**: per character and per map, in `mods\kmaps\data\<character>.properties` as `marker.<map>.<n>=x,y,name`. Up to 300 markers per map. A marker on Liberty never shows on Novus.
- **Console**: `kmaps markers` lists them, `kmaps marker [name]` marks the tile you stand on, `kmaps markers clear` removes all markers on the shown map (no undo).
- Markers are private: they are only stored on your PC and never sent anywhere.

## 4. Settings (mods\kmaps.properties)
| Setting | Default | Meaning |
|---|---|---|
| `servers`, `server.<key>` | see file | `title\|data number\|map size\|wu-map id\|keywords` for each map |
| `baseUrl` | https://web.game.sklotopolis.com/unlimited/ | where the images are |
| `maxAgeHours` | 6 | re-check a cached tile with the site after this long (If-Modified-Since: "304 not modified" costs almost nothing) |
| `deedsMaxAgeHours` | 6 | the same for deeds.json |
| `towersMaxAgeHours` | 1 | the same for towers.json; also re-checked while the window stays open |
| `highwaysMaxAgeHours` | 6 | the same for highways.json; also re-checked while the window stays open |
| `showDeedBorders` | true | deed borders and perimeters for a character that has not chosen yet (button **D**, `kmaps borders`) |
| `showHighways` | true | highway paths for a character that has not chosen yet (button **H**, `kmaps highways`) |
| `downloadThreads` / `minRequestGapMs` | 2 / 150 | at most 2 downloads at once, one request every 150 ms |
| `maxTextures` | 160 | tiles kept in video memory (about 256 KB each); the least recently shown are freed |
| `uploadsPerFrame` | 3 | new tiles turned into textures per frame |
| `showOnLogin` | true | show the window when you log in |
| `showDeeds` | true | deed markers (also `kmaps deeds`) |
| `showTowers` | false | blue guard tower dots for a character that has not chosen yet (button **T**, `kmaps towers`) |
| `showTowerZones` | false | red no-build squares for a character that has not chosen yet (button **R**, `kmaps zones`) |
| `defaultZoom` | 1 | zoom for a character's first use |
| `headingOffset` | 0 | degrees added to the facing arrow, in case it points the wrong way |
| `flipV` | false | only if the map is drawn upside down |

## 5. Files
- `mods\kmaps\kmaps.jar`: the mod. `mods\kmaps.properties`: the settings (`classpath=kmaps.jar`).
- `mods\kmaps\cache\<map>\<L>\<x>_<y>.png`: downloaded tiles. `...\deeds.json`: deeds. `...\towers.json`: guard towers. `...\highways.json`: highway paths. You can delete the cache at any time.
- `mods\kmaps\data\`: per-character view settings and markers (`<character>.properties`), and learned.properties.
- client.log: lines starting with "KMaps:" (hooks, the detected map and why, /gps, download problems).

## 6. Technical notes
- Hooks (registered by name in init()): HeadsUpDisplay.init / setSize / toggleComponent (the window and the Options menu entry) and HeadsUpDisplay.textMessage (the Event lines). The console uses ModConsole plus a WurmConsole.handleDevInput backup, the same as KCare.
- The position is read each frame from World.getPlayerPosX / getPlayerPosY / getPlayerRotX. getPlayerRotX is the heading; getPlayerRotY is the up/down look angle.
- Drawing uses the game's own GUI renderer, the same calls as the stock map window. Tiles become textures with ImageTextureLoader.loadNowrapMipmapTexture (zoomed out) or loadNowrapNearestTexture (1x and closer; a tile can exist in both forms), are drawn with Renderer.texturedQuadAlphaBlend (a sub-rectangle per tile, clipped to the window), and are freed with ImageTextureLoader.deleteTexture. Downloads and PNG decoding run on two background threads. The render thread only turns at most 3 decoded tiles per frame into textures, and draws about 10–30 quads.
- Markers are drawn with the same fillRect calls as the deed and tower dots (an X of small squares along both diagonals, black outline first). The right-click menu is drawn by KMaps inside the map. The "Name marker" window is a normal Wurm window whose text box is a WurmInputField; it tells the HUD it has an input field, so the game moves the keyboard to it when it opens and back when it closes.
- Java 8 of the game reaches the site over HTTPS (tested with the game's own runtime 1.8.0_172: 200, and 304 on a repeat).

## 7. The red squares (where a guard tower can not be built)
The server (Kingdoms.isTowerTooNear) refuses a new guard tower when another tower on the same surface is closer than 50 tiles in both x and y, i.e. when |dx| < 50 **and** |dy| < 50. So around every tower the tiles x-49 ... x+49 and y-49 ... y+49 are blocked: a square 99 tiles wide, and a new tower needs a gap of at least 50 tiles in x **or** in y. KMaps draws exactly that square for every tower in towers.json and merges them into one area.

What the squares do **not** know: the server also refuses a tower in water, in a cave entrance or below the surface, and (depending on the server) too close to other kingdoms' towers, war targets or altars. A tower that was just built is on the site's list after its next refresh (about an hour). A handful of real towers stand a little closer than 50 tiles from each other (older rules), so the red area is a close guide rather than a guarantee. If there are no towers on a map (Caza and the login server have none), nothing is drawn.

Towers are fetched like deeds: one small request for towers.json per map, cached in `mods\kmaps\cache\<map>\towers.json`, re-checked after `towersMaxAgeHours`, and parsed and merged on a background thread.

## 8. Deed borders, perimeters and highway paths (1.3.0)
- **Where the data comes from**: the same public files the Sklotopolis web map uses. `deeds.json` gives every deed's token position (x, y), its size in tiles from the token (`tilesNorth`, `tilesSouth`, `tilesEast`, `tilesWest`) and its perimeter (`tilesPerimeter`). `highways.json` gives the highway network as straight pieces (`startX`, `startY`, `endX`, `endY`) with a type: 2 = road, 0 = bridge, 1 = cave tunnel, 3 = canal.
- **Deed border**: KMaps draws the rectangle from (x - tilesWest, y - tilesNorth) to (x + tilesEast, y + tilesSouth), the same rectangle the web map draws, as a solid gold line with a thin dark rim. Spawn towns get a green border.
- **Perimeter**: the same rectangle grown by `tilesPerimeter` tiles on every side, as a dashed orange line. At 1/8x the perimeters are not drawn, so the map stays readable.
- **Highways**: each piece is a line through its tile coordinates. The road surface on the map image lies on the line and one tile north / west of it, so the line runs down the middle of the road. Lines have a dark edge so they stay visible on light ground.
- **Order**: map tiles, red no-build squares, highway paths, deed perimeters and borders, deed markers and names, guard tower dots, your markers, you.
- **Switching on and off**: button **D** or **H** in the top bar, the keys **D** or **H** while the mouse is over the KMaps window (not while typing), or `kmaps borders` / `kmaps highways`. The change shows at once, and a short message at the bottom confirms it. Each character's choice is saved in `mods\kmaps\data\<character>.properties`. The deed markers (`kmaps deeds`) are separate from the borders.
- **Hover**: point at a deed or its perimeter to see "deed <name>: <width> x <height> tiles, perimeter <n>" at the bottom left.
- **Updates**: deeds.json and highways.json are cached in `mods\kmaps\cache\<map>\` and re-checked with the site after `deedsMaxAgeHours` / `highwaysMaxAgeHours` (6 hours). `kmaps refresh` re-checks them now. A map without highways (the login server) simply shows none, and if the site cannot be reached KMaps keeps the cached copy.
