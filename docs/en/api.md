# Scripting reference

The members most scripts need, in the namespace `FlyCat.BeatEmUp`. The source has comments for the rest.

Places are in units of 16 pixels. `x` runs along the street from the left end, `z` is the depth from 2.1 at the front to 8.8 at the back, `h` is the height above the ground.

## World

| Member | What it does |
|---|---|
| `kit` | The `KitLibrary` of the game: its stages, heroes, fighters, weapons and settings |
| `stage` | The `StageData` that is played |
| `mode` | `World.Mode`: `Title`, `Play`, `Fallen`, `Result` or `Ending` |
| `paused` | Whether the pause menu is open |
| `heroes`, `foes` | Lists of `Fighter`. Unused places in `foes` have the state `St.Gone` |
| `Items` | What lies on the ground to pick up |
| `pads` | One `PadState` for each player |
| `playTime`, `beaten`, `falls` | Seconds played, opponents beaten and falls in this stage |
| `Fight`, `NextFight` | Number of the last fight that began, and of the next one, from 0 |
| `Send(data, side, lane)` | Sends in an opponent from the left (-1) or right (1). Returns the `Foe`, or null when 14 are on the street |
| `DropMoney(money, x, z)` | Money falls as a few coins |
| `DropWeapon(weapon, x, z, left)` | A weapon falls with this many uses left |
| `Drop(loot, weapon, x, z)` | Drops food, coins or a weapon |
| `Shake(strength)` | Shakes the screen. Players can turn shaking off |
| `Stop(seconds)` | Everything stands still for a moment |
| `StartGame(stage, players)` | Starts a stage for one or two players |
| `RestartStage()`, `ToTitle()`, `Pause()`, `Resume()` | The same as in the menus |

## Fighter

| Member | What it does |
|---|---|
| `data` | Its `FighterData` |
| `x`, `z`, `h`, `face` | Where it is, and whether it looks to the right (1) or left (-1) |
| `hp`, `maxHp`, `Dead` | Health |
| `st` | What it does now, such as `St.Stand`, `St.Strike` or `St.Gone` |
| `cur` | The `Strike` it is making, or null |
| `IsHero` | True for a hero |

A hero in `world.heroes` is a `Hero`: `var hero = (Hero)world.heroes[0];`

| Member of Hero | What it does |
|---|---|
| `player`, `score`, `energy` | Number of the player from 0, score, and the blue bar |
| `Take(weapon, left)` | Takes a weapon in hand at once |
| `Heal(health)` | Gives health back |

## PadState

`x` and `z` run from -1 to 1. Set `attack`, `jump`, `grab`, `roll`, `special` or `start` to true for one press. The game sets them back when a step has used them. Set `auto` to true, and the keyboard and the gamepad no longer
fill this pad.

## Watcher

| Member | What it does |
|---|---|
| `Watcher.Make` | Your function that makes the watcher. Set it before the scene starts |
| `live` | Real keys and gamepads work as usual |
| `skipTitle` | The game begins without its title screen |
| `fast`, `speed` | One step for every picture, times `speed` |
| `SaveFolder` | Where the save file goes. Null: the player's own folder |
| `Think()` | Once a picture, before the steps: the place to fill the pads |
| `AfterStep()`, `BeforeFrame()`, `AfterFrame()` | Around the steps and pictures |
| `Contact(by, other, blow, apart, hit)` | A blow reached somebody. `hit` is whether they stood in the same row |
| `Grabbed(somebody)` | A hero reached out, and whether somebody was seized |
| `Dealt(to, by, damage)` | Somebody lost health. `by` is null for a danger of the stage |
| `Bowled()` | A thrown body knocked somebody over |
| `Heard(sound, volume)` | A sound was played |
| `Close()` | The world is gone |

## The data

| ScriptableObject | Holds |
|---|---|
| `KitLibrary` | The game: `stages`, `heroes`, `fighters`, `weapons`, `backdrops`, `shop`, `levels`, `gameTitle`, `font` |
| `StageData` | `encounters` with their `waves` and `spawns`, `breakables`, `weapons`, `scenery`, `hazards`, `ground`, `backdrops` |
| `FighterData` | `hp`, `walk`, `run`, `poise`, `rest`, `guard`, `strikes`, `chain` and your own `motions` |
| `WeaponData` | `uses`, `blows`, `toss`, `picture`, `look` |
| `BackdropData` | `layers`, `wall`, `music`, `ambience` and what falls from the sky |
| `ShopData` | `goods` with their prices, levels and what they give |

A blow is a `Strike`: `windup`, `active`, `recover`, `reach`, `behind`, `depth`, `damage`, `push`, `launch`, `knockDown`, `hitStop`, `big` and more.

## Save file

Progress is kept as `save.json` in `Application.persistentDataPath`: opened stages, records, money, gear, difficulty, keys and volume.
