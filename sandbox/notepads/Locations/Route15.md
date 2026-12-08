# Route 15 (North Athanto)

## Overview
- Connected south to **Route 14** north cliff stairs (`Route 14 (18, 7)` -> `Route 15 (18, 47)`, arrived turn 8543).
- Leads north toward **Wood Avens** (major 4-way North Athanto hub town, rumored Gym #5).

## Verified Mechanics
- **Stepping-Stump Hopping Puzzle (`y=33..43+`):**
  - Verified turn 8546 (from `(20, 39)`: `Left -> (18, 39)`, `Right -> (20, 39)`, `Down -> (20, 41)`, `Up -> (20, 39)`) and turn 8549 (`(16, 37)` -> `Left -> (14, 37)`).
  - Each directional press **hops 2 tiles** onto a stump at `(x±2, y±2)` (player coord `(x, y)` sits on the upper rim of the stump cap; bark base draws into `(x, y+1)`).
  - Adjacent `(odd x, even y)` stumps (e.g. `(15, 36)`, `(17, 38)`) do **NOT** block 2-tile hops across `(even x, odd y)` stumps (`(16, 37) -> (14, 37)` hopped cleanly past `(15, 36)` on turn 8549!).
  - **Input timing note:** Rapid un-paused directional sequences can drop trailing hops during the 2-tile hop animation (turn 8547 `["Left","Left","Up","Left","Up"]` completed 3 hops `(20,39)->(16,37)` and stopped, likely due to hop duration or an incoming Match Call). Interleave `sleep 250` or use short batches of 3–4 hops.
  - Spotted mushrooms (e.g. `(20, 37)`, `(13, 38)`) and flowers are NOT stumps and block hops.
  - **NW corner `(8..14, 33..37)`:** Confirmed empty dead-end corner (pine tree at `(8, 34)`, no item balls, turn 8549).
  - **Trees do NOT block 2-tile stump hops (verified turn 8577):** Hops jump straight over pine trees (`(13, 19) -> Left -> (11, 19)` jumped right over the pine tree at `(12, 19)`!). Only destination tile `(x±2, y±2)` must be a stump or grassy plateau!
  - **Plateau-to-Stump Bridges (verified turn 8553):** Stump caps sit at elevated plateau height — you can hop directly between a stump and an adjacent grassy cliff terrace (`(22, 43) -> Right -> (24, 43)`).
  - **South Stump Field — 3-Parity Route (SOLVED turns 8573 & 8633!):**
    - *West branch -> North-center dead-end `(18, 33)` (leads to Ninja Boy Charlie `(5, 14)`):* `(20, 41) -> (20, 43) -> (22, 43) -> (24, 43) [Big Jack] -> (24, 41) -> (24, 39) -> (24, 37) -> (22, 37) -> (22, 35) -> (20, 35) -> (18, 35) -> (18, 33) -> (18, 31) -> (17, 27) -> (17, 25) -> (17, 23) -> (17, 21) -> (17, 19) -> (15, 19) -> (13, 19) -> (11, 19) -> (11, 17) -> (11, 15) -> (9, 15) -> (7, 15) -> (5, 15) [Charlie]`. *(Also `(15, 25) -> Left -> (13, 25)` is an empty 3x3 dead-end west plateau; `(19, 23)` is blocked north/east by cliff.)*
    - *MAIN EAST BRANCH (Parity Switch #1 at `(25, 46)` -> Parity Switch #2 at `(30, 40)`):* On Big Jack's plateau walk to **`(25, 46)`** -> `Left -> (23, 46) -> (21, 46) -> (21, 44) -> (21, 42) -> (21, 40) -> (21, 38) -> (23, 38) -> (25, 38) -> (27, 38) -> Down -> (27, 40)` [upper east plateau behind tree!] -> walk to **`(30, 40)`** -> `Up -> (30, 38) -> (30, 36) -> (28, 36) -> (26, 36) -> (26, 34)` -> NE exit!
  - *Note on Bike:* Holding `B` on the Bicycle bunny-hops in place (`Select`), NOT used for crossing stumps (stumps auto-hop 2 tiles on foot; `sleep 300` between hops prevents dropped inputs).
  - *Spotted uncollected item:* PokéBall at **`(4, 9)`** NW plateau (reached from `(8, 10) -> Left -> (6, 10)` on the `(even x, even y)` north stump grid!).

## Landmarks / Trainers / Items
- **`Pro Wrestler Big Jack` `(26, 43)` -> stepped to `(25, 43)` (DEFEATED turn 8571, `+₽1,368` w/ Amulet Coin, PokéNav Match Call):**
  - `Sudowoodo ♂ Lv. 35` (Rock, no Sturdy, OHKO'd by `Shellie` `Surf`, `720 EXP`).
  - `Ursaring ♂ Lv. 38` (Normal, `>50 Spe`, `Slash`, `950 EXP` — flinched & finished by `Caspian` `Iron Head`).
- **`Ninja Boy Charlie` `(5, 14)` — disguised as pine tree `(5, 12..13)`! (DEFEATED turn 8620, `+₽864` w/ Amulet Coin):**
  - `Whirlipede ♀ Lv. 36` (Bug/Poison, `<50 Spe`, no Speed Boost, `Bug Bite`).
  - **`Kabukin ♂ Lv. 36`** (custom Ghost + Bug/Grass — **weak to Fire & Flying!**, `<61 Spe`, `Shadow Punch`, `Dig`).
  - `Swalot ♂ Lv. 35` (pink color variant, Poison, `<50 Spe`, `Stockpile`, `Swallow`, `Encore` — use 1-turn `Mud Bomb` instead of 2-turn `Dig`!).
  - *Level-ups:* `Orpheus -> Lv. 36` (learned **`Hyper Voice`** over `Double Kick`!), `Vulcan -> Lv. 36`, `Caspian -> Lv. 38` (skipped `Rain Dance`; did NOT evolve at Lv. 38 -> watch Lv. 39–40!).
- *Note:* **Match Call** rematch request received from **Sabrina (Route 6)** on turn 8551.
