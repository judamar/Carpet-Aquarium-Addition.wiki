# Vastech additions (by Void)

Subcommands, loggers and behavior changes added by Void in VasCM (Vastech Carpet Mod), the project this fork is based on. The commands that Void added as whole commands have their own pages, linked from Home. The rules are marked `Origin: Void` in [Carpet Rules](Carpet-Rules).

## `/chunk setInvisible` and `/chunk remove`

Both are subcommands of `/chunk`, which needs `/carpet commandChunk true`.

```
/chunk setInvisible <X> <Z>
/chunk remove <X> <Z>
```

`<X> <Z>` are chunk coordinates (not block coordinates). `~` means the chunk you are in.

* `setInvisible`: marks a loaded chunk as not populated, so the game generates its features again when a neighbor needs it. If the chunk is not loaded you get `Chunk is not loaded`. It is the tool to build the "invisible chunk" state that population suppression needs.
* `remove`: marks the chunk for regeneration and answers `Marked chunk for regeneration`.

Both change the world. Any player can use `/chunk` when the rule is on, so enable it only where that is acceptable.

## `/player <name> swapStack`

Needs `/carpet commandPlayer true`.

```
/player <name> swapStack
```

Swaps the item stack in your main hand with the one in the main hand of the player `<name>`, the stack objects themselves rather than copies. It exists to move item shadows to a fake player and back. You must be a real player and be less than 2.5 blocks away from the other player, otherwise it fails with `You can only swap stack with a player at most 2.5 blocks away`. See [Shadow Items](Shadow-Items).

## Loggers

All loggers work with `/log <logger>`, as the other Carpet loggers.

### `/log tnt`

Void changed it to record the whole trajectory of a primed TNT: its position and motion each tick, in lines of up to 20 ticks. Options: `brief`, `full`.

### `/log liquidPocket`

Shows in chat each spring (liquid pocket) that world generation really places, with the liquid and a clickable position. AQ_CM changed it: before, it showed every attempt on the HUD, even the failed ones.

The option filters by liquid and height:

| Option | Logs |
|---|---|
| none or `all` | every spring |
| `water` or `lava` | only that liquid |
| `0-40` | only between those heights |
| `lava:0-40` | both filters |

```
/log liquidPocket lava:0-40
```

With the AQ_CM Carpet Client each spring also gets a box drawn on it, red for lava and cyan for water, within 128 blocks and in your dimension. The height filter idea comes from angarn's `springPlacer` logger.

### `/log entityTask <uuid>`

Takes the UUID of an entity as its option. While you are subscribed, you get a chat line each time that entity starts an AI task, has one interrupted by another task (with the mutex that collided), or finishes one by itself, with the game tick of each. It goes together with [/entityTask](Command-EntityTask), which uses the UUID you subscribed with when you give none.

```
/log entityTask 6e1f3c1a-4d2b-4a9e-9a52-0f6b7a1b2c3d
```

### `/log population <options>`

Follows chunk population, to understand what happens when a chunk is generated, for example with update suppression. The option is an NBT compound. Every key is optional:

| Key | Value | Effect |
|---|---|---|
| `world` | list of strings | dimensions to log: `overworld`, `the_nether`, `the_end` |
| `feature` | list of strings | features to log when they are placed, or `all` |
| `flag` | list of strings | flags to log when they change: `ITT` (instant tile ticks, per dimension), `IF` (instant falling) |
| `suppression` | any value, for example `1b` | log when a population is suppressed, with the current flags and any chunk that becomes invisible |
| `async_population` | any value | log when an asynchronous population starts (its contents are not logged) |

```
/log population {world:[overworld],flag:[ITT,IF],suppression:1b,feature:[spring]}
```

It always reports the start and the end of a population (`Population of chunk (x, z) started!` and `returned!`) in the dimensions you listed. Only the latest 16 different option strings are kept parsed.

The key names are `feature` and `flag`, singular. The first announcement of this logger wrote them as `features` and `flags`, which the code ignores. The flag `RPF` exists but is never logged.

Feature names: `acacia`, `big_mushroom`, `big_oak`, `birch`, `bonus_chest`, `cactus`, `clay`, `dandelion`, `dark_oak`, `dead_bush`, `desert_wells`, `end_fountain`, `end_gateway`, `end_island`, `end_pillar`, `fire`, `fossil`, `glowstone1`, `glowstone2`, `ice_path`, `ice_spike`, `jungle`, `lakes`, `large_jungle`, `large_spruce`, `lilypad`, `melon`, `mushroom`, `nether_spring`, `oak_or_jungle`, `overworld_ore`, `pine`, `pumpkin`, `sand`, `spawner`, `spring`, `spruce`, `sugarcanes`, `swamp_tree`, `taiga_mossy_stone`, `tall_grass`, `tall_plant`, `vines`.

Only features that do not notify blocks are reported.

## Changes to rules that already existed

* `flippinCactus`: survival players can no longer rotate rails with it, and it no longer produces floating levers.
* `creativeNoClip`: creative players in no clip no longer collide with entities.
