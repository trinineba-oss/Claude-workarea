# 18. Open-world systems (pixel-2d branch)

The goal for the `pixel-2d` branch: a pixel-art top-down game that plays like a modern
open-air adventure. Systems interact by rules instead of scripted special cases: fire spreads,
water douses, metal conducts, wind carries, things fall and float. The owner's technical
blueprint is in [18a-systems-blueprint.md](18a-systems-blueprint.md); this file adapts it to
this game (Godot 4, GDScript, the room grid, Trinidad) and tracks progress.

**Legal reminder:** the *mechanics* are fair game; names are not. Abilities, items and places
get our own Trini-flavoured names (see the table below), never Nintendo's.

## Decided

- **Pure pixel 2D.** The 2.5D view is gone on this branch. Characters are animated pixel sheets
  (`PixelSprite`), drawn on a 2x pixel grid (64 px tiles = 32 art pixels); the ground shader
  and `tools/pixelate.py` put the rest of the art on the same grid with one palette.
- **Evey is peaceful.** She never fights; she grumbles sarcastic remarks instead
  (`data/evey_quips.json`), in plain English, never Trinidad dialect. Top dogs are won over,
  not beaten.
- **Rooms are the chunks.** The blueprint's 32x32 chunks map onto our 20x11 rooms: only the
  rooms around Chad are loaded (`Game._loaded`), each with its own simulation, and changes
  are kept as deltas (the world map remembers a burnt-away bush; temple progress is saved).
- **GDScript, not C#.** The grids are small (220 tiles a room, ticking 10 times a second), so
  GDScript is plenty; move a hot loop to C++ (GDExtension) only if a profile says so.

- **Breakable world.** Bushes, crates and fences break under the right kind of hit (blades
  cut, blunt things smash; fences need blunt), shatter into pieces and may drop coins, snacks,
  a branch or a plank. Trees shake loose branches. Rock waits for explosions. Nothing on a
  room's outer edge breaks (it is the edge of the world). Rules live in `data/materials.json`.
- **Open-world combat.** Weapons from `data/weapons.json`, each with its own combo, reach and
  weight: cutlass, branch, old plank, cricket bat, fishing spear, and bare fists (a boxing
  combo: jab, jab, cross, hook, uppercut, on Chad's LPC thrust and halfslash animations,
  with a guard stance when trouble is near). Weapons wear out and break; Chad carries five
  (Q / WPN swaps) and can throw the one in hand (R / TOSS) for big damage, then pick it up.
  Holding attack charges a spin (fists: a haymaker). A last-moment dodge freezes enemies for a
  burst of quick hits ("Perfect dodge!").

## How the blueprint maps onto this game

| Blueprint | Here | Status |
| --- | --- | --- |
| Chemistry matrix (materials, temperature, wetness) | `RoomChemistry` + `data/materials.json`: per-tile material and state | **Phase 1 in** (fire, water, ash) |
| Fire spreading on flammable tiles | grass, bushes, crates, fences, trees; sand and stone are firebreaks | **In** |
| Water extinguishing fire | shores are wet and won't catch; `douse()` puts fires out | **In** (no rain or water-throwing yet) |
| Conductivity / electricity | `conductive` flag on water and metal (bollards) | Data only |
| Updrafts from heat | for the kite (gliding) | Planned |
| Ice melting to water | needs the snow-cone ability (below) | Planned |
| Pseudo-Z height (climbing, falling, gliding) | cliffs and ledges as height levels in the room maps | Planned (phase 2) |
| Stamina | a stamina wheel for sprinting, climbing, gliding, swimming | Planned (phase 2) |
| Magnesis | **Lodestone glove**: pick up and swing metal things | Planned (phase 3) |
| Stasis | **Limin' charm**: makes a thing "lime" (stand still) and store up hits, then fly off | Planned (phase 3) |
| Cryonis | **Snow-cone maker**: raises an ice block out of water | Planned (phase 3) |
| Remote bombs | **Bamboo bursts** (the Christmas bamboo cannon): blast and set fires | Planned (phase 3) |
| Paraglider | **Easter kite** (a mad bull kite): glide off ledges, ride fire updrafts | Planned (phase 2) |
| Cooking | the gyro's whole story: combine ingredients at a pot for meals with effects | Planned |
| Chunk streaming | rooms load around Chad already; add a "dormant" state for far rooms | Partly there |
| Delta saves | the world remembers changed tiles; save them in the save file | Planned |
| Enemy AI (patrol, alert, flee fire) | enemies run from burning tiles | Planned (phase 4) |
| Touch + gamepad input | Godot actions already abstract both; add a rune wheel | Partly there |

## Phase plan

1. **Chemistry grid** *(done: phase 1)*. Fire, water, ash, firebreaks, burning bushes open the
   way, fire hurts, the flambeau lights it. Next in this phase: rain (weather) douses fires
   and wets the ground; burning enemies flee; electricity along metal and water.
2. **Movement and height.** Stamina wheel; sprint; climbable cliff tiles; ledges with real
   drops (fall damage); the Easter kite to glide; heat updrafts lift the kite.
3. **Abilities.** Lodestone glove, limin' charm, snow-cone maker, bamboo bursts, each written
   as rules on the grid and physics bodies (Godot `RigidBody2D` with zero gravity for
   top-down), so they combine (burst a crate on fire; float a metal box across a snow-cone).
4. **World and AI.** Bigger open map built from rooms, delta saves, enemy states (patrol, alert,
   flee from fire, fetch a weapon), weather and temperature zones.
5. **Mobile polish.** Ability wheel on touch, haptics, keeping 60 fps on mid-range phones.

## Ideas queue (owner requests and suggestions)

- **Belly rubs for Evey** (owner request): an interaction when Chad stands next to her and
  presses Talk; she rolls over (new pixel frames), grumbles something not quite grateful, and
  it gives a small bonus (a heart, or her finding things faster for a while).
- **Movement:** stamina wheel; climb any wall or cliff tile (slower and slipping in rain);
  glide with the Easter kite; shield surfing down slopes on a pot cover.
- **World:** a lookout to climb that reveals the map; weather (rain puts out fire and makes
  climbing slip, lightning seeks metal weapons); hot sun and cool nights; rafts and wind;
  boulders that roll; hidden collectibles in every corner.
- **Survival and RPG:** cooking at a pot (the gyro quest), with meals giving effects
  (stamina, heat or cold resistance, attack up); outfits with bonuses; enemies that pick up
  weapons and camp in groups; stealth and sneak strikes; a "jumbie night" that brings beaten
  enemies back.
- **Fluid motion:** see the next section.

## Making movement and combat look fluid

1. **Movement with weight:** acceleration and friction instead of instant speed; a skid and
   dust puff when turning or stopping; footstep dust; the camera leading slightly ahead.
2. **Frame timing per move:** anticipation, active and recovery phases, each with its own
   frame hold (a beat on the wind-up, a hold on the impact frame), instead of spreading
   frames evenly over the swing.
3. **Smears and secondary motion:** a smear frame on fast swings, motion trails, the
   backpack and Evey's ears lagging a frame behind.
4. **Hit reactions for enemies:** flinch, knock-back, knock-down and get-up frames (today
   most enemies only have a walk).
5. **More frames from better art:** 8 to 12 frame cycles drawn in Aseprite (or generated and
   cleaned up), with turn and stop transitions; LPC gives a good base but few in-betweens.



1. Which phase 2 piece matters most to you first: climbing, the kite, or stamina and sprint?
2. Are the ability names right (lodestone glove, limin' charm, snow-cone maker, bamboo
   bursts, Easter kite)? Better Trini ideas welcome.
3. Cooking: should it be central (the gyro quest) or a side system?
4. How harsh should fire be? Right now it spreads fast and burns Chad if he stands in it.

## Asset sources for these plans

Use placeholders until real art exists; swap them in at the same size and anchor. Check each
licence page before importing, and credit CC-BY / CC-BY-SA work in the matching CREDITS.md.

| Need | Source | Licence |
| --- | --- | --- |
| Top-down pixel kit: characters, monsters, tiles, weapons, effects, UI, fonts, sound effects, music (ships a Godot 4 project) | [Ninja Adventure, pixel-boy](https://pixel-boy.itch.io/ninja-adventure-asset-pack); **in the game** (`assets/ninja/`, see its CREDITS.md) | CC0 |
| Chad's extra animations: climb, jump, run, sit, emote | [Universal LPC generator](https://liberatedpixelcup.github.io/Universal-LPC-Spritesheet-Character-Generator/) (via `tools/lpc_build.py`) | CC-BY-SA 3.0 / GPL 3 |
| Cliffs, water, waterfalls, climbable faces, seasons | [LPC revised 4 season terrain](https://opengameart.org/content/lpc-revised-4-season-terrain), [LPC mountains](https://opengameart.org/content/lpc-mountains), [LPC animated water](https://lpc.opengameart.org/node/25071) | Mostly CC-BY-SA; check each |
| Weapon icons | [16x16 weapon RPG icons](https://opengameart.org/content/16x16-weapon-rpg-icons), [Swords and staffs](https://opengameart.org/content/swords-and-staffs) | CC0 |
| Importing hand-drawn animations with per-frame timing | [Aseprite Wizard](https://github.com/viniciusgerevini/godot-aseprite-wizard) (Godot addon) | MIT |
| Particles, UI, input prompts, sound effects | Kenney packs (kenney.nl) | CC0 |
| Camera look-ahead, shake, zones | Phantom Camera (Godot addon) | MIT |
| Enemy AI (patrol, alert, flee fire, fetch weapon) | LimboAI (Godot addon) | MIT |
| Pixel effects toolkit (owner's pick, for later) | [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) | Not reviewed yet: check the licence and what it does before using |

## To do

Built so far:

- [x] Pixel 2D look on the branch (characters, ground, sprites)
- [x] Peaceful Evey with grumbles
- [x] Chemistry grid: fire, water, ash, firebreaks, burning away bushes
- [x] Breakable bushes, crates and fences; trees shake; drops
- [x] Weapons with durability, swapping, throwing; boxing; charged spin; perfect-dodge burst

Evey:

- [ ] Belly rubs: Talk next to her, she rolls over (new frames), grumbles, gives a small bonus
- [ ] Wet Evey shakes off water and douses fires near her

Movement and height:

- [ ] Stamina wheel (sprint, climb, glide, swim drain it)
- [ ] Sprint with the run animation
- [ ] Climb any wall or cliff tile (LPC climb animation); slip in rain
- [ ] Ledges and height levels; falls hurt
- [ ] Easter kite: glide off ledges, ride fire updrafts
- [ ] Shield (a pot cover) with a parry and shield surfing

Combat:

- [ ] Ranged weapon (a slingshot or bow)
- [ ] Bamboo bursts (bombs): blast rock, set fires
- [ ] Lodestone glove, limin' charm, snow-cone maker
- [ ] Elemental weapons (a pepper-sauce blade that sets things alight)
- [ ] Stealth and sneak strikes
- [ ] Enemies pick up weapons, camp in groups, flee fire
- [ ] Jumbie night: beaten enemies come back

World:

- [ ] Rain and wet ground; enemies flee fire
- [ ] Lightning seeks metal weapons (the `conductive` rule)
- [ ] Temperature: hot sun, cool nights
- [ ] Lookouts that reveal the map
- [ ] Physics objects: rolling boulders, rafts and wind
- [ ] Hidden collectibles in every corner
- [ ] Bigger open map; delta saves of changed tiles

Survival and RPG:

- [ ] Cooking at a pot, with meal effects (the gyro quest)
- [ ] Outfits with bonuses

Fluid motion:

- [ ] Movement with acceleration and friction; skid and dust when turning or stopping
- [ ] Footstep dust; camera leading ahead of Chad
- [ ] Per-move frame timing: wind-up, hit and recovery, with a held impact frame
- [ ] Smear frames on fast swings; backpack and Evey's ears lagging behind
- [ ] Enemy flinch, knock-back, knock-down and get-up frames
- [ ] Hand-drawn 8 to 12 frame cycles with turn and stop frames (placeholders until then)

Art and polish:

- [ ] Real pixel art to replace the pixelated placeholders
- [x] Pixel font for the HUD and dialogue (Ninja Adventure)
- [x] Sound effects and music (Ninja Adventure: swings, hits, breaking, coins, fire, Evey's
      grunts, menus; village, wharf and fight themes)
- [x] Pixel effects: slash arcs, spin whirl, smoke puffs, leaf and wood debris, flames
- [ ] More sounds: footsteps, ambient waves and wind, rain (all in the pack, not yet used)
- [ ] LPC cliffs and water for climbing (download when climbing starts)
- [ ] Aseprite Wizard, Phantom Camera, LimboAI (GitHub is blocked from the cloud session:
      install them from Godot's AssetLib tab on your PC)
