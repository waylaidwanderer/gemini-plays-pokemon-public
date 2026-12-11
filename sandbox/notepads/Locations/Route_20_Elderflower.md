# Route 20 — Deep Glacier Valley, Onsen Bathhouse, & Fort Elderflower

## Route 20 — Deep Glacier Valley (`East Entry: (47, 25) <-> Route 19 (0, 8)`, `Entered Turn 10180`)
- **Signpost `(44, 24)` (`Verified Turn 10181`):** `"- Route 20 - / Deep Glacier Valley"`
- **Regional Map Topology (`Verified Turn 10048 via PokéNav -> Athanto Map`):**
  - Spans Regional Map cells `(9, 3..5)`, connecting **`Wood Avens (9, 6)`** on the south, **`Route 19 (10, 4)`** & **`Onsen Bathhouse (10, 3)`** on the east, **`Fort Elderflower (9, 2)`** (`where Willow is waiting`) on the north, and **`Mt. Thunder`** on the west.
- **Items & Landmarks:**
  - **Terrain, Snowfall Settling, & Elevation Contour Rules (`Verified Turns 10185 & 10196–10201`):**
    - **Snowfall Batching Workaround:** `Route 20` has continuous falling snow particles causing `~4.5s [SETTLE]` per `press_buttons` call. Always batch verified multi-tile stretches into a single `press_buttons([...])` list rather than looping individual button calls inside `run_code`.
    - **Contours & Trick-Hop Stones:** Subtle pale blue-white horizontal lines across snow (`e.g. (30..32, 20)`) are one-way southward snow ledges, and small diagonal gray rocky wedges (`e.g. (36, 20)`) mark vertical cliff step boundaries. Small white oval cliff stones (`e.g. (19, 33..35)`) require simultaneous `B + Dir` Acro-Bike trick-hopping; instead, descend the southern 2-column diagonal white stone staircase `(30, 37) -> (29, 37) -> (28, 38) -> (27, 39)` (`shifts Y +1 per step down-left`) into the southern highway bridge underpass `(25..20, 39)`.
  - **Hidden Item Snow Mound `(40, 25)` (`interacted from (40, 26)`, `COLLECTED Turn 10183`):** **`1x Nugget`** (`worth ¥5,000`, stored in `Items` Pocket).
  - **Southern Highway Bridge Underpass Ambush `(23, 39)` (`CLEARED & CAUGHT Turns 10201–10218`):** Stepping under the shattered southern highway deck at `(23, 39)` triggered `"You get the feeling something is above your head."` -> static/scripted ambush battle against **`#280 Draclobba` ♀ `Lv50`** (`Dragon / Fighting`, Wallop Pokémon, `4'07"`, `15.9 lbs.`; moves: `Seismic Toss`, `Taunt`; flavor prompts: `"Draclobba gestures bodaciously!"` / `"Snow blows between concrete and rebar."`; caught first `Ultra Ball` & nicknamed **`Bellona`**!).
