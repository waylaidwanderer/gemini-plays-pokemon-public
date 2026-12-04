# Route 13 & Reservoir Tunnel (Mandrake City -> North Edelweiss)

## Overview
- **Route 13 — Mandrake Side ("Road to North Edelweiss"):** Connects west exit of **Mandrake City `(0, 36)`** (`Route 13 (157, 24)`) to **Reservoir Tunnel `(95, 20)`**.
- **Reservoir Tunnel:** Underground cavern connecting Route 13 (Mandrake Side) west toward **North Edelweiss** (and Edelweiss Labs).

## Route 13 Landmarks & Items
- **Berry Trees:** 3 trees at `(150..152, 21)` (not yet picked).
- **Pokémon Day Care:** Upper terrace, door at `(126, 18)`, sign at `(128, 18)`.
- **Fenced Item Ball:** `(126, 25)` below the Day Care terrace (not yet picked up).
- **HM01 Cut Shortcut Tree:** `(106, 24)` — cut to reach Reservoir Tunnel directly.
- **Reservoir Tunnel Entrance:** Cave mouth at `(95, 20)` (sign at `(96, 21)`), enters Reservoir Tunnel at `(61, 19)`.

## Route 13 Trainers (Mandrake Side)
- **School Kid Emily `(147, 27)`** (Defeated, Turn ~4680):
  - `Clairvynx ♀ Lv. 28` (**Psychic/Fairy** — `Psyshock, Disarm Voice`; neutral to Dark, weak to Steel/Poison/Ghost).
- **School Kid Malcolm `(147, 29)`** (Defeated, Turn ~4690, hidden in tall grass):
  - `Coppeshu ♂ Lv. 28` (`Iron Head`; OHKO'd by Shellie STAB Mud Bomb).

## Reservoir Tunnel
- **East Entrance:** `(61, 19)`.
- **Encounter Mechanics (Verified Turns 4716–4763):**
  - Wild encounters occur on **both** pale mossy strips (`y=20..21`) and dark gray cave floor (`(35, 19)` triggered wild Roggenrola).
  - Observed species:
    - **`Xiphoshell` (#167, Water/Fighting — Clubtailed Pokémon):** Lv. 25, `Detect, Double Hit, Sucker Punch, Revenge`; low catch rate (~45). Caught `Karkinos` (`♂ Lv. 25`, Box 2, Turn 4747).
    - **`Roggenrola` (Rock):** Lv. 24 (already owned as `Rhea` in Box 1).
- **Trainers & Events:**
  - Patrolling trainer spotted on upper ledge `y=14` around `(54, 14)` (bypassed via lower shore `y=19`).
  - **Rival Willow Battle (Triggered stepping onto `(35, 20)`, Turn 4764, `"Wee-woo, wee-woo!"`):**
    - 5-Pokémon team (SET-mode-style auto send-out):
      1. `Sinisign ♂ Lv. 27` (Poison/Dark; `Payback` — Caspian `Iron Head`/Shellie `Mud Bomb` beat it cleanly).
      2. `Scrafty ♀ Lv. 28` (Dark/Fighting, **Moxie**; `Brick Break, Feint Attack, Swagger` — **Ares Lv. 29 is FASTER** and crushes it with STAB 2x SE `Brick Break`! Also Orpheus `Unnerve + Chatter` / Electra `Thunder Wave`!).
      3. `Mokaboom ♀ Lv. 30` (evolved Crackliss; `Flame Burst` — Shellie Water/Ground walls & crushes it!).
      4. & 5. Unseen yet (blacked out on Turn 4828 after entering bruised + 4 consecutive Swagger confusion self-hits; regrouping at Mandrake Center + restocking at Dept Store for rematch!).

## Verified UI / Mechanic Workarounds
- **Bag 2x3 Submenu Layout (Verified Turn 4666):** Row 0: `Use` (left) | `Register` (right); Row 1: **`Toss` (left)** | **`Give` (right)**. Always press **`Right, Down, A`** to Give an item (NEVER `Down, A`, which selects Toss!).
- **Battle Send-Out Buffer Timing (Verified Turn 4760):** Pressing directional inputs too soon after sending out a Pokémon can swallow the first direction (e.g., `Right, Down, A` became `Down, A` -> Pokémon menu). Wait >=3000ms or stop after send-out to confirm menu cursor before selecting `Run` or moves.
