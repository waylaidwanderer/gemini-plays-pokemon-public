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
  - **North cliff opening:** **`(18, 33)`** -> links via `(18, 35) -> (20, 35) -> (22, 35) -> (22, 37) ->` east side `x=24+` (mapping in progress).

## Landmarks / Trainers / Items
- Cliff trainer spotted east at `(26, 43)` (unbattled).
