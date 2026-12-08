# Wood Avens (North Athanto Hub)

## Overview
- Arrived turn 8704 from **Route 15** north stairs (`Route 15 (15, 0)` -> `Wood Avens (15, 42)`). Full scout completed turns 8725–8874 (subagent `8307c9ad-8b2f-4500-b390-a34e59e85351`).
- Bounding box: `x = 0..41, y = 0..39`. Town slogan: *"- Wood Avens - The town where spirits bloom."* (cat-eared sign `(12, 33)`).
- **No separate Pokémon Center or Poké Mart** (NPC notes most North Athanto towns use Inns instead of PCs). No overworld item balls, no Berry/Apricorn trees, no Fire Stone/evo stones, no TMs/HMs found in town shops.
- **Fast East-West Shortcut (verified turn 8874):** Row **`y = 26`** walks cleanly across town from `(2, 26)` -> `(14, 26)` -> `(20, 26)` -> **behind Inn roof `(21..24, 26)`** -> `(27, 26)` -> East exit `(41, 26)`.

## Exits
- **East (UNBLOCKED):** `x = 41, y = 26..30` (border `x = 41 -> 42`, behind Flower Shop) -> East road to swamp / **Wormwood Borough**.
- **South (UNBLOCKED):** `x = 12..16, y = 39` -> **Route 15**.
- **West:** None (solid forest `x = 1..3`).
- **North:** Cliff stairs `(12..13, 18..19)` -> **Rock Climb wall `(8, 13)`** (*"The cliff is steep. A Pokémon may be able to climb it."*).

## Main Story / Gym #5 — Gym Leader Rinri
- **Welcome Cutscene `(14, 37)` (turns 8705–8711):** Greeted by **Gym Leader Rinri** (red-haired witch in green hat; coven maintained peace in Wood Avens; witchcraft/ghost/spirit theme).
  - Monty & Willow arrived earlier and drank her last batch of witch's brew (*"opens up your mind to the Druids of Athanto, and allows me to see deep into your mental plane"*).
  - **Rinri's Swamp Gunk Quest (flag-tracked; NO physical bottle item added to Key Items, verified turns 8731–8737):** Take the **East road** toward **Wormwood Borough**; find *"a real big fella covered in goop and grime"* in the swamp, **knock it out cold**, scoop its **swamp gunk**, and return to Rinri!
- **Rinri Overworld `(15, 20)`:** Standing at foot of cliff stairs reminding us our mark is in the swamp past the East road.
- **Whimsical Stone-Tower House `(18, 14)` (Rinri's Gym / Home):** **LOCKED** until swamp gunk quest is completed (stepping onto `(18, 15)` nudges you down to `y=16`).

## Buildings & Interiors (6 Total)
1. **`Wood Avens INN` `(21, 33)`** *(sign `(16..17, 33)`, interior `(9, 18)` seamless 1F + 2F loft via stairs `(4, 7)` & `(15, 7)`)*:
   - **2F Free Healing Beds `(5..6, 4)` (4 double beds, verified turns 8722, 8739, 8934):** Interact from the **SIDE `(4, 4)` facing `Right`** (bottom `(5, 5)` does nothing!). **`4 A` presses** if un-paused (`1: start`, `2: fast-forward line 2`, `3: Take a rest? ▶Yes/No`, `4: confirm ▶Yes` -> fade to black free full HP/PP/status heal & faint revive!).
   - **2F Awakened Old Man `(15, 3)` [UNLOCKED turn 8892!]:** Gave **`Chesto Berry`** -> wakes up and acts as **`Sleep Talk` / `Snore` Move Tutor** (`Exit` declined for now).
   - **2F:** `Aromatisse (10, 5)` + Maid `(12, 4)` (beds treated with Aromatherapy).
   - **1F Shopkeeper `(9, 10)`** *(PC terminal at `(11, 10)`)*: `Coffee ₽600` (`+20 HP` & +1 Spe!), `Old Gateau ₽700`, `Honey ₽100`, `PokéBall ₽200`, `Great Ball ₽600`, `Quick Ball ₽1,000`, `Super Potion ₽700`, `Hyper Potion ₽1,500`, `Revive ₽2,000`, `Super Repel ₽500`.
   - **1F:** Pacing Maid `(10..13, 14)` + Gentleman `(7, 13..15)`.
2. **`Magical Leaf Flower Shop` `(34, 31)`** *(sign `(32, 36)`, fence gate `(33..35, 35)`)*:
   - **Blonde Clerk `(2, 3)` (Secret Base Plants):** `Wisteria Pot ₽3,000`, `Potted Palm ₽3,000`, `Hibiscus Bush ₽5,000`, `Big Plant ₽5,000`, `Sunflower Plant ₽5,000`.
   - **Gray-hat Lady `(8, 5)`:** **COLLECTED `Rawst Berry x1`** (turn ~8792). Hints Mrs. Valentine grows prized `Haban Berries`.
   - **Suspicious Potted Plant `(2, 7)` [CAUGHT turn 8921!]:** Watered w/ `Phanpy Pail` + fed Mrs. Valentine's `Haban Berry` -> triggered secret static **`Snaptrap ♂ Lv. 35`** (`#217`, Grass/Dragon, **`Arena Trap`**, `Dual Chop` + Grass move)! Caught in Great Ball & nicknamed **`Nidhogg`** (`Box 2`)!
   - **Brunette Clerk `(4, 3)`:** Watering Berries extra times speeds growth. `Aromatisse (7, 8)`.
3. **`Post Office` `(9, 32)`** *(sign `(11..12, 32)`)*: Usable **PC `(8, 4..5)`**, Clerk `(2, 3)` (`Outgoing Code / Register Friends / Information`), flavor NPCs.
4. **`East Mid House` `(20, 24)`** *(Witch / Lumberjack family)*:
   - **Purple-haired Brother `(8, 4)` [COMPLETED turn 8883]:** Gave him a sweet (`Old Gateau`/`Casteliacone`) -> received **`Star Piece`** (sell for cash at `CASH4GOLD` / shop!).
   - **Kitchen Man `(13, 3)` [IN-GAME TRADE]:** Offers his Poison-type **`Chikemy`** for a **`Fluffingo`** (*we have `Eros` in Box 1!*). Declined turn 8887.
   - **Lumberjack Dad `(1, 5)`:** **Dive hint** — found a **"blue hole"** in Route 15 lumberwoods (*"Who knows what's at the bottom. Might be a rare Pokémon down in there"* -> enclosed pond `(29..33, 21..24)`!).
   - Mom `(10, 3)`, Blonde Sister `(5, 4)`, `Tangela (11, 4)`.
5. **`West Mid House` `(8, 24)`** *(The Valentines — Berry Master)*:
   - **Mr. Valentine `(5, 4)`:** **COLLECTED `Magost Berry x2`** (mentions blending Berries at **Watercress Port**!).
   - **Mrs. Valentine `(8, 4)`:** **COLLECTED `Haban Berry x1`**!
6. **`Whimsical Stone-Tower House` `(18, 14)`:** Locked Gym/home of **Rinri** (see above).

## Overworld Interactables & Exterior Lore
- **`Old Town Well` `(27..28, 34..35)` (interact at rim `(27, 35)`):** Throw in **`₽100`** daily (`Yes/No`; ponytail girl hints lucky things happen). **Tossed Day 1 (`₽100`, turn 8897 -> immediately triggered lucky trip at `(44, 26)` finding a crisp `₽1,000` bill on turn 8937! Wallet `₽16,615`!).**
- **Hex Maniac `(5..10, 35)`:** East of town is a **bog haunted by malevolent spirits** with an *"incredible secret"*.
- **Rock Climb wall `(8, 13)` [PENDING]:** Needs Rock Climb to ascend north tier.
- Overworld mons: `Teddiursa (26, 29)`, `Tangela (31, 25)`, `Tangela (12, 31)`.
