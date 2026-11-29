# Core Mechanics & Intro Pointers (Pokémon Monomyth - Region: Athanto)

## Intro Pointers (Verified at New Game start)
1. **Wilderness & Attrition:** Wilderness between settlements is wider than mainline Pokémon games, testing both battle skill and attrition. Always stock up on supplies (Potions, status heals, Poké Balls, etc.) before leaving civilization. Blacking out in the wild is costly, but money already spent is safe.
2. **Staged EXP Scaling (Soft Level Cap):** Experience gain slows down in stages based on progression, steering toward the intended challenge range. Focus on team balance, type coverage, and battle strategy rather than overleveling.
3. **Visual Color Variants:** Individual Pokémon have unique color/pattern variations (enabled in Options).
4. **Difficulty Modes:** Monomyth (intended, slightly harder than official games) vs Heroic (smarter/more switching AI, same opponent stats). We are playing on Monomyth difficulty.

## UI Mechanics
- **Dialogue:** `B` advances dialogue safely without confirming menus (verified turn 20).
- **Naming Screen (verified turns 24-25):**
  - Auto-switches from uppercase to lowercase after the 1st character.
  - Grid has 4 rows (0-3) with NO gap stop between col 2 and col 3, BUT there IS a space stop at col 6 on rows 0-1 before `.`/`,`:
    - Row 0: `a`(0) `b`(1) `c`(2) `d`(3) `e`(4) `f`(5) ` `(6) `.`(7)
    - Row 1: `g`(0) `h`(1) `i`(2) `j`(3) `k`(4) `l`(5) ` `(6) `,`(7)
    - Row 2: `m`(0) `n`(1) `o`(2) `p`(3) `q`(4) `r`(5) `s`(6)
    - Row 3: `t`(0) `u`(1) `v`(2) `w`(3) `x`(4) `y`(5) `z`(6)
  - `Start` jumps cursor to `OK`.

## Battle & Progression Mechanics (Verified)
- **Party EXP Share & Capture EXP:** Party EXP Share is active by default ("Everybody got their fair share!", verified turn 83) and catching wild Pokémon also grants EXP (verified turn 196).
- **Battle Item Limit:** Trainer Tips sign in Webbed Woods `(34, 19)` states it is against the rules to use more than **4 items** during a battle (verified turn 207).
- **Set Battle Style:** Trainer battles use Set mode (no free switch prompt between opponent Pokémon; verified turn 255).
- **Modern Move Mechanics:** String Shot lowers Speed harshly (-2 stages) and hits both foes in double battles (verified turn 80). Overworld poison stops at 1 HP (`"X survived the poisoning. The poison faded away!"`, verified turn 606).
- **Custom Dual-Weakness Multiplier (verified turn 625, Catsear Gym Guide):** Moves super-effective against **both** types of a dual-type Pokémon deal **2.5x** damage (instead of 4x in mainline games!).
- **Bedroom PC:** Contains 1 free Potion (withdrawn turn 39).
- **Wall Clock:** Must be set in bedroom before going downstairs (defaults to No on confirmation prompt; verified turns 40-45).
- **Naming Screen Confirmation (verified turns 99, 482):** Pressing `A` on `OK` ALWAYS opens an "Are you sure you want the name X? Yes / No" prompt inside the naming screen — press `A` (NOT `B`) after `OK` to confirm! If the party is full, `"It was placed in Box 'Box 1.'"` also requires `A` (not `B`) to dismiss back to the overworld. Auto-switch from UPPER to LOWER after the 1st letter preserves `(col, row)` cursor position.
- **Pokémon Center Services (verified turns 94-110):**
  - 1F: Nurse Joy, PC, Name Rater + Move Relearner (bottom-left counter; Move Relearner did not request Heart Scales).
  - Mezzanine (up left stairs): Integrated Poké Mart (Poké Ball ₽200, Potion ₽300, Antidote ₽100, Paralyze Heal ₽250, Awakening ₽300) and Link counter (requires Pokédex).
- **Outdoor Stairs (verified turns 131, 150-151, 981, 999, 1073, 1174-1175):** Vertical (north/south) outdoor staircases move at half speed (2 directional presses to cross 1 stair tile). Horizontal diagonal (east/west) staircases take 1 press per tile in X and shift Y by ±1 following the visual slope (e.g., walking East down a down-right sloped stair shifts Y by +1; walking West up an up-left stair shifts Y by -1; walking West down a down-left stair shifts Y by +1).
- **Poké Mart Menu Timing (verified turns 154-155):** Each Mart prompt ("How many?", "That will be ₽X", "Here you go!") takes ~700-800ms to type out; wait `sleep 1000` after each `A` confirmation before pressing `Up`/`Down`/`A`.
- **Nurse Joy Healing (verified turns 173-174, 270, 397):** Nurse Joy has 3 text boxes before her Yes/No prompt (pressing `B` on the 3rd box declines healing). Use 4x `A` with `sleep 1000` between presses, followed by `sleep 5500` (4–5 Pokémon) or `sleep 6500` (full 6 Pokémon) for the healing jingle, then `B` x 4 (`sleep 1000` between) to close cleanly.
- **PokéBall Catch Timing (verified turn 236):** Throwing a PokéBall from `Use` through 3 shakes + click + jingle takes ~`sleep 8500` to land directly on `"Yeehaw! X was caught!"`.
- **Overworld Doors:** After stepping onto a door horizontally, entering may need an extra `Up` press; wait `sleep 800` after a door warp before moving inside.
- **Pause & Summary Menu (verified turns 202-204, 225, 280, 292):** Pause menu is a 1D list (0: PokéDex, 1: Pokémon, 2: Bag, 3: Trainer Card, 4: Save, 5: Options, 6: Exit) split into two columns that does **NOT** wrap past Exit (press `Up` to move back up from Exit). Closing a Pokémon's Summary (`B`) returns to the `Summary/Switch/Item/Cancel` submenu inside Party, so exiting from Summary back to the overworld takes 3 `B` presses (`Summary -> Submenu -> Party -> Pause`) plus 1 `B` to close Pause. Party `Switch` slide animation takes ~700ms, so wait `sleep 1000` after confirming a swap before pressing `B`.
- **Bag Battle Memory & Overworld Chain-Healing:** Bag remembers the last-used pocket across battle and overworld (Dot 1 = Items, Dot 2 = Medicine, Dot 3 = PokéBalls; verified turns 189-190, 229). Apricorns are stored in the PokéBalls pocket (turn 209). Using Medicine from Bag in the overworld stays on `"Use on which Pokémon?"` (2-column grid: Left col = slots 0, 2, 4; Right col = slots 1, 3, 5; each Potion heal animation + message takes ~`sleep 2500` before `A` returns to the party grid; verified turns 230, 872). In Berries pocket, `A` opens a 2x3 grid (`Check Tag | Register`, `▶Use | Give`, `Toss | Cancel`), so `Right, A` selects `Give` (verified turn 620).
- **Battle Move-Learn & Switch Cursor (verified turns 685, 690, 965, 1098-1102):** Switching a Pokémon into battle resets its move cursor to top-left (Slot 0). Inside single-battle `Pokémon` screen, the currently active Pokémon always moves to top-left `(0, 0)` (swapping with the original lead) and the cursor starts at `(0, 0)`. In **Double Battles**, the `Pokémon` screen stacks the 2 active Pokémon on the Left column (top = active left, bottom = active right) and the 4 benched Pokémon on the Right column (rows 0–3); left slot's single-target moves default target to the right foe (`Left` switches to left foe), and spread moves (like `Incinerate`) flash both foes and require a 2nd `A` to confirm. When a 4-move Pokémon tries to learn a new move, Monomyth skips `"can't learn more than four moves"` — pressing `A` once goes directly to `"Delete a move to make room?"` (`▶Yes/No`), and a 2nd `A` immediately opens the move-delete screen (so stop after 2 `A`s!).
- **PC Box Cursor & Exit (verified turns 614-617):** Pressing `BACK` from the `PARTY PKMN` panel while holding a Pokémon returns the cursor directly to Box slot `(0, 0)`. Exiting the PC Box with `B` prompts `"Continue Box operations?"` (`▶Yes / No`) — press `Down, A` for `No`.
- **Infinite-Use TMs & Move Relearner UI (verified turns 717-734):** TMs are infinite-use (no quantity number; teaching a TM in the field does NOT restore spent PP per Bastion). The Free Move Relearner inside Pokémon Centers opens a direct window with `◀ Species ▶` (use `Left`/`Right` to cycle party members) and relearnable moves on the right; 2 `A` presses on a move open the move-delete screen.
- **Berry & Apricorn Tree Harvesting (verified turns 848, 908, 923, 942, 1026, 1048-1049):** Ripe Berry trees need `A` x 3 (`You found X` -> `Pick? ▶Yes` -> pick + `sleep 2500`) then `B` x 3 (`put away` -> `soft soil` -> close). Empty loamy berry soil tiles AND tall sunflower stem tiles are solid (unwalkable). Apricorn trees have 4 boxes (`It's an Apricorn Tree...` -> `Hey! There's an Apricorn growing!` -> `Astra found one X!` + `sleep 3200` jingle -> `Astra put away...`), so use `A, sleep 800, B, sleep 800, B, sleep 3200, B, sleep 600, B`.
