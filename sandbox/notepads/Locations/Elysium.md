# Elysium (Black Sands PMC Fortress — Post-Game Climax)

## Mission Briefing & Entry (T30173–T30193)
- **Pre-Launch Save:** Saved in-game at `Old Bay Coast (45, 3)` beside Ludovic with all 6 party members at 100% HP (`Caspian Lv. 85`, `Vulcan Lv. 84`, `Shellie Lv. 86`, `Orpheus Lv. 85`, `Electra Lv. 84` [Focus Sash intact], `Ares Lv. 85`).
- **Insertion:** Boarded Wendy & Ludovic's repaired Warbird VTOL gunship and parachuted into Elysium's unguarded sewer repair grate, landing in **Elysium Sewers `(9, 17)`**.
- **Point of No Return:** Cannot leave Elysium until the mission is complete.
- **Objective:** Defeat **4 `LEXICON Unit` members** for **4 lockdown override keys** -> breach central command center -> stop/expose **Chief `Keith Valente`**, shut down **`Monster Brain v1.0`** / Elysium, and resolve escaped **`KCLN-285`**.

## Override Keys Progress (`1 / 4`)
- [x] Key 1 (`ElysiumKey-W`): **`LEXICON Unit Weyland` (Weyland Pequod)** in Western Compound Barrack 3 — DEFEATED T30450 alongside Ludovic (`0` items used)!
- [ ] Key 2: TBD
- [ ] Key 3: TBD
- [ ] Key 4: TBD

## Map & Landmarks
- **Elysium Sewers Entry (`(9, 17)`):** Vertical green sewer canal (`x=6..8`, unsurfable) flanked by stone walkways (`HM05 Rock Smash` boulders break with 1 `A` press without prompt!); east ladder `(10, 10 -> 10, 5)` leads to upper stone bridge (`y=4..5`) connecting west ladder `(4, 5 -> 4, 10)` (leads to SW walkway **`Max Revive`** at `(4, 18)` — collected T30214!) and central north ladder `(7, 3)` up into Elysium surface! *(Note: ladders take ~1.7–2 directional presses per tile.)*
- **Elysium Surface — NE Manhole Yard (`(44, 11)`):** Emerge onto a raised concrete manhole bunker `(42..46, 10..12)`. The sloped concrete ramps enter from **`y=12`** (either `(41, 12) -> Right` or `(47, 12) -> Left` climbs diagonally onto `y=11`!); stepping onto `(44, 11)` auto-warps down into Elysium Sewers `(7, 1)` (climb down central ladder `(7, 1..4)` -> east ladder `(10, 5..10)` -> Ludovic healer `(11, 17)` & PC `(11, 9)`!). Sign `(42, 14)` reads `"SEWER ACCESS"`. Barbed-wire enclosure (`x=36..48, y=7..16`) with south exit gap `x=40..41`.
- **SE Perimeter Lane (`x=36..45, y=18..39`):** Two patrolling Black Sands Mercenaries pace vertically along `x=37` and `x=41` (`x=39..40` lane is safe between them); **`Max Potion`** at `(41, 39)` in the SE canyon dead-end alcove (collected T30226!). Closed corrugated metal barracks on west side (`x=28..35, y=21..28`).
- **Central Tower South Gate (`(24..25, 33)`):** Guarded by two stationary Black Sands soldiers; stepping onto `x=27, y=34` triggers `"Looks like this part of the base is on alert. Better start elsewhere for now."` and pushes Astra back to `(28, 34)` (locked until clearing other sectors/keys!). Red item ball spotted on west side of tower (~`(22, 29)`).
- **North Main Gate (`(16, 7..8)`):** DO NOT STEP ONTO `(16, 7)`! Stepping north through the cleared North Gate triggers a "desert mission / reset to before accepting mission" prompt (declined cleanly with `B`, T30288). Keep exploring **WEST** of `x=16`!
- **Western Compound (`x=0..20, y=17..39`, entered via barbed-wire gate `(7..10, 16..17)`):** Houses numbered Black Sands bunkers:
  - **Bunker `1` (`(17, 23)` — CLEARED T30323!):** 2-mon Double Battle soldiers (`Kodowhirl ♂ Lv. 85` + `Magnezone Lv. 84`, `Vulcan -> Lv. 85`; `Metang Lv. 85` + `Boombanite Lv. 84`, `+₽5,440`, `+136 P`). Talking to the 3rd operative at `(10, 2)` made him flee to **Barrack 2**!
  - **Bunker `2` (`(2, 23)` — CLEARED T30348!):** 2 soldiers cleared (`Explobra ♂ Lv. 83`, `Khobisst ♂ Lv. 83` [Bug-type, weak to Fire!], `Hadjinn ♂ Lv. 84` [Ground/Fighting, `+₽5,376`, `+214 P`]; and `Growlithe x2 Lv. 85`, `Sharpion ♀ Lv. 82`, `Chupalibre ♂ Lv. 83`, `+₽5,312`, `+234 P`). Corner operative `(19, 2)` was the same guy from Bunker 1 — panicked (`"I don't even know what they're hiding in barrack three!"`) and fled!
  - **Bunker `3` (`(17, 35)` — DOOR UNLOCKED T30378!):** Defeated the panicked Barrack 1/2 operative guarding the door (`Slizón ♂/♀ Lv. 84`, `Flygon ♀ x2 Lv. 80`, `+₽5,120`, `+231 P`; `Caspian -> Lv. 86` [300 Spe!], `Orpheus -> Lv. 86`!). He vanished saying `"You'll just have to see for yourself..."` — healing at Ludovic first before entering!
- **Cleared SE Patrol:** Defeated patrolling `Mercenary Soldier` at `(37, 19)` (`Fumonster ♂ Lv. 85`, `Needeless ♂ x2 Lv. 83`, `+₽5,312`, `+198 P`, T30358) — heal route to Sewer Manhole is now completely clear!

## Healing / PC Stations Inside Elysium
- **Ludovic `(11, 17)` (Elysium Sewers Entry):** Free full-party heal (`"Here, let me patch you up." -> "Good luck out there, boss."`, verified T30202–T30203!).
  - **One-shot Sewer Heal + Surface Return from `(7, 1)` (verified T30380):** `["Down"]*8 + ["Right"]*3 + ["Down"]*17 + ["Right", "A", "sleep 1000", "A", "sleep 7500", "B", "sleep 400"] + ["Up"]*20 + ["Left"]*3 + ["Up"]*8 + ["sleep 600", "Left", "Left", "Left", "Left"]` (uses `sleep 7500` so the heal jingle + text finishes completely before `B`; exits cleanly to surface `(41, 12)` in ~36s!).
  - **Unobstructed Surface Highway `(41, 12)` <-> Western Compound `(13, 20)`:** From `(41, 12)`: `Down x7 -> (41, 19)`, `Left x9 -> (32, 19)`, `Up x6 -> (32, 13)`, `Left x4 -> (28, 13)`, `Up x2 -> (28, 11)`, `Left x2 -> (26, 11)`, `Up -> (26, 10)`, `Left x18 -> (8, 10)`, `Down, Left -> (7, 11)`, `Down x9 -> (7, 20)`, `Right x6 -> (13, 20)`.
- **Working PC `(11, 9)` (Elysium Sewers Entry, interact from `(11, 10)`):** Full `PC Box Server` & `Astra's PC` right beside the entry ladder `(10, 10)` (verified T30208!).
- **Elysium Commissary `(32, 12)` (North perimeter, interact from `(32, 13)`):** Full late-game Poké Mart (`PokéBall`, `Great Ball`, `Ultra Ball`, `Hyper Potion`, `Max Potion`, `Revive`, `Full Heal`, `Full Restore`, `Escape Rope`, `Max Repel`; verified T30240–T30241! Always exit Mart with `B` + `1000ms` sleeps so `Buy` doesn't re-open.).

## Bosses & Trainers
- **North Gate `Mercenary Guard & Mercenary Guard` (`(15, 8)` & `(17, 8)`, 6v6 Double Battle — DEFEATED T30271, `0` items used!):** `Forretress ♂ Lv. 83`, `Skarmory ♀ Lv. 81`, `Vinccino ♂ Lv. 81` (weak to Water -> Ground/Rock-type!), `Boruketel ♀ Lv. 82` (weak to Water), `Cubizorm ♂ Lv. 82` (resists Fire, weak to Water, knows `Head Smash` -> Rock/Dragon or Rock), `Magnevox Lv. 82` (Electric/Steel, Sturdy?, knows `Lock-On`). Payout: **`+₽5,248`**, **`+431 Promethium`**. Both guards fled, opening the **North Gate `(16, 8)`**! (`Electra` grew to **Lv. 85**, 268 Spe!)
