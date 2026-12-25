# Rules

## Commands
Command toggles - Rules in this category control respective commands and should start with the "command" prefix.

### commandAutosave
- **Description:** Enables `/autosave` command to query information about the autosave and execute commands relative to the autosave.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandBlockInfo
- **Description:** Enables `/blockinfo` command, also enables gray carpet placement action if 'carpets' rule is turned on as well.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandCameramode
- **Description:** Enables `/c` and `/s` commands to quickly switch between spectator and server modes, `/c` and `/s` commands are available to all players regardless of their permission levels.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandChunk
- **Description:** Enables `/chunk` command, chunk info command.
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandCluster
- **Description:** Enables `/cluster` command. By Void, see [Command Cluster](Command-Cluster).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS, VASTECH
- **Origin:** Void (VasCM)

### commandDistance
- **Description:** Enables `/distance` command to measure in game distance between points, also enables brown carpet placement action if 'carpets' rule is turned on as well.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandEntityInfo
- **Description:** Enables `/entityinfo` command, also enables yellow carpet placement action if 'carpets' rule is turned on as well.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandEntityTask
- **Description:** Enables `/entityTask` command. By Void, see [Command EntityTask](Command-EntityTask).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS, VASTECH
- **Origin:** Void (VasCM)

### commandFill13
- **Description:** Enables `/fill13` command, which is a `/fill` with grammar of 1.13. By Void, see [Fill13 and Setblock13](Command-Fill13-and-Setblock13).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS, VASTECH
- **Origin:** Void (VasCM)

### commandFillBiome
- **Description:** Enables `/fillbiome` command to change the biome of an area.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandGrow
- **Description:** Enables `/grow` command for growing plants.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandLagspike
- **Description:** Enables `/lagspike` for manually induced lag spikes.
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandLazyChunkBehavior
- **Description:** Enables `/lazychunkbehavior` command, makes a chunk act like a lazy chunk for entities and falling sand.
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandLight
- **Description:** Enables `/light` for changing light levels.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandLoadedChunks
- **Description:** Enables `/loadedChunks` command, get information of the loaded chunks hashmap.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandLog
- **Description:** Enables `/log` command to monitor events in the game via chat and overlays.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandPerimeterInfo
- **Description:** Enables `/perimeterinfo` command that scans the area around the block for potential spawnable spots.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandPing
- **Description:** Enables `/ping` for players to get their ping.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandPlayer
- **Description:** Enables `/player` command to control/spawn players.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandProfile
- **Description:** Enables `/profile` command to profile lag.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandPublicScoreboard
- **Description:** Allows the use of scoreboardPublic, a lower permission level score display.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandRepopulate
- **Description:** Enables `/repopulate` command to repopulate given chunk.
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandRNG
- **Description:** Enables `/rng` command to manipulate and query rng.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandSetblock13
- **Description:** Enables `/setblock13` command, which is a `/setblock` with grammar of 1.13. By Void, see [Fill13 and Setblock13](Command-Fill13-and-Setblock13).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS, VASTECH
- **Origin:** Void (VasCM)

### commandSpawn
- **Description:** Enables `/spawn` command for spawn tracking.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandStructure
- **Description:** Enables `/structure` to manage NBT structures used by structure blocks.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandTick
- **Description:** Enables `/tick` command to control game speed.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandUnload
- **Description:** Enables `/unload` command to inspect chunk unloading order.
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandWaypoint
- **Description:** Enables `/waypoint` for saving coordinates. In AQ_CM a waypoint can also have a zone, used by `/location`: see [Command Location](Command-Location#waypoint-zones).
- **Type:** `boolean`
- **Default value:** `true`
- **Allowed options:** `true`, `false`
- **Categories:** COMMANDS

### commandInventory
- **Description:** Enables `/view (inv|echest) <playername>` to see and change the inventory or ender chest of another player, online or offline. Needs op.
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** EXPERIMENTAL, COMMANDS, BULLET, AQUARIUM
- **Slots:** the first row of `inv` is boots, leggings, chestplate, helmet, offhand and four grey "Unused slot" panes that hold nothing. The next three rows are the main inventory and the last one is the hotbar.
- **Note:** Since v0.2.0 the window shows the real inventory, so both players see changes right away. It closes if the player joins, leaves, dies or respawns. For an offline player every change is saved at once, and only their inventory and ender chest are written. In older versions it worked on a copy, which could delete or duplicate items and roll back offline players.

### commandCenter
- **Description:** Enables `/center` command to calculate the center of the smallest circle enclosing 2 to 4 points (X1 Z1 X2 Z2 [X3 Z3] [X4 Z4]), rendered in carpet client. See [Command Center](Command-Center).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, COMMANDS

### commandEtrack
- **Description:** Enables `/etrack` to show live entity values (motion, speed, accel, health, pos) above entities. Needs Carpet Client. Selectors need op, UUIDs do not. See [Command Etrack](Command-Etrack).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, COMMANDS

### commandGateway
- **Description:** Enables `/gateway <X> <Z>` to calculate where to build so an end gateway generates in that direction (ring 768 to 1280 blocks from the origin) and which chunks it covers. See [Command Gateway](Command-Gateway).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, COMMANDS

### commandLocation
- **Description:** Enables `/location [player]` to show where a player is and which waypoint zones they are in. The player glows for 5 seconds and is told who located them. See [Command Location](Command-Location).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, COMMANDS

### commandSavestate
- **Description:** Enables `/savestate <b1|b2>` to fill and sign the held book and quill with a savestate book. Works in survival without op. See [Command Savestate](Command-Savestate).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, SURVIVAL, COMMANDS

### commandShadowItem
- **Description:** Enables `/shadowitem unlink` to turn the shadow item in your main hand into a normal, separate stack. Needs op, because it duplicates the items. See [Shadow Items](Shadow-Items#breaking-a-link).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** SHADOW, COMMANDS

### commandSpawnlog
- **Description:** Enables `/spawnlog` to record where mobs spawn and why, in a volume or the whole server, to a txt file in the world folder. See [Command Spawnlog](Command-Spawnlog).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, COMMANDS

### commandDelimit
- **Description:** Enables `/delimit` command to calculate the limits of a perimeter by taking the center coordinate and radius (X, Z, radius).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, COMMANDS

### commandBitPattern
- **Description:** Enables `/bitpattern` to create a matrix of binary combinations.
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, STORAGE, CREATIVE, COMMANDS

### commandGetFullBox
- **Description:** Enables `/getfullbox` to create a shulker box fully with specified item.
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, STORAGE, CREATIVE, COMMANDS

### commandGetAllItems
- **Description:** Enables `/getallitems` to create a chest with all items of the game, can be filtered.
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, STORAGE, CREATIVE, COMMANDS

### commandItemRandomizer
- **Description:** Enables `/itemrandomizer` to manage and apply item tables (collections of ItemStacks) into containers, blocks, or inventories using various strategies.
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, STORAGE, CREATIVE, COMMANDS

### commandPeriod
- **Description:** Enables `/period`, a tool to measure how often a redstone component is activated. See [Command Period](Command-Period).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, CREATIVE, COMMANDS

### commandStx
- **Description:** Enables `/stx`, a port of CommandLeo's StorageTech X: fills containers in storage tech modes (full, prefill, single stack...), builds comparator encoder chests (including binary sorters) and manages item lists. See [Command Stx](Command-Stx).
- **Type:** `boolean`
- **Default value:** `false`
- **Allowed options:** `true`, `false`
- **Categories:** AQUARIUM, STORAGE, CREATIVE, COMMANDS

## Integers

### blockEventRange
- **Description:** Players within this many blocks of a block event (a piston moving, a note block, a chest opening) receive its packet; vanilla uses 64. Changing it may be useful when testing flying machines or tree farms. It must be positive.
- **Type:** `int`
- **Default value:** `64`
- **Suggested options:** `64`
- **Categories:** OPTIMIZATIONS
- **Origin:** Void (VasCM)

### combinePotionDuration
- **Description:** Combines the duration of potions when drinking out of a bottle. The combined duration capped by this carpet rule in gameticks.
- **Type:** `int`
- **Default value:** `0`
- **Suggested options:** `0`, `18000`, `36000`, `72000`
- **Categories:** FEATURE

### fillLimit
- **Description:** Customizable fill/clone volume limit.
- **Type:** `int`
- **Default value:** `32768`
- **Creative default value:** `500000`
- **Suggested options:** `32768`, `250000`, `1000000`
- **Categories:** CREATIVE

### limitITTupdates
- **Description:** A limiter for updates happening on the main thread to prevent crashes on instant tile tick.
- **Type:** `int`
- **Default value:** `0`
- **Suggested options:** `0`, `1000000`, `10000000`
- **Categories:** FIX

### maxEntityCollisions
- **Description:** Customizable maximal entity collision limits, `0` for no limits.
- **Type:** `int`
- **Default value:** `0`
- **Suggested options:** `0`, `1`, `20`
- **Categories:** OPTIMIZATIONS

### pushLimit
- **Description:** Customizable piston push limit.
- **Type:** `int`
- **Default value:** `12`
- **Suggested options:** `10`, `12`, `14`, `100`
- **Categories:** CREATIVE

### railPowerLimit
- **Description:** Customizable powered rail power range.
- **Type:** `int`
- **Default value:** `9`
- **Suggested options:** `9`, `15`, `30`
- **Categories:** CREATIVE

### scoreboardDelta
- **Description:** Scoreboard displays changes over time, specified in seconds. Set to `0` to disable Scoreboard delta display.
- **Type:** `int`
- **Default value:** `0`
- **Suggested options:** `0`, `60`, `600`, `3600`
- **Categories:** EXPERIMENTAL

### sleepingPercentage
- **Description:** The percentage of required sleeping players to skip the night, use values from 0 to 100, 100 for default (all players needed).
- **Type:** `int`
- **Default value:** `100`
- **Suggested options:** `0`, `10`, `50`, `100`
- **Categories:** EXPERIMENTAL

### structureBlockLimit
- **Description:** Changes the structure block dimension limit.
- **Type:** `int`
- **Default value:** `32`
- **Suggested options:** `32`, `50`, `200`, `1000`
- **Categories:** CREATIVE

### tileTickLimit
- **Description:** Customizable tile tick limit, `-1` for no limit.
- **Type:** `int`
- **Default value:** `65536`
- **Suggested options:** `1000`, `65536`, `1000000`
- **Categories:** SURVIVAL

### tntFuseLength
- **Description:** Changes default tnt fuse.
- **Type:** `int`
- **Default value:** `80`
- **Suggested options:** `70`, `80`, `100`
- **Categories:** CREATIVE

### viewDistance
- **Description:** Changes the view distance of the server. Set to `0` to not override the value in server settings.
- **Type:** `int`
- **Default value:** `0`
- **Suggested options:** `0`, `12`, `16`, `32`, `64`
- **Categories:** CREATIVE

### shadowItemIdSize
- **Description:** Length of the ids that identify shadow items. Do not change unless you know what you are doing. See [Shadow Items](Shadow-Items).
- **Type:** `int`
- **Default value:** `5`
- **Suggested options:** `5`
- **Categories:** SHADOW

## Decimals

### hardcodeTNTangle
- **Description:** Sets the horizontal random angle on TNT for debugging of TNT contraptions, set to `-1` for default behaviour.
- **Type:** `double`
- **Default value:** `-1`
- **Suggested options:** `-1`
- **Categories:** TNT

### tntRandomRange
- **Description:** Sets the tnt random explosion range to a fixed value, set to `-1` for default behaviour.
- **Type:** `double`
- **Default value:** `-1`
- **Suggested options:** `-1`
- **Categories:** TNT

## Strings & Enums

### customMOTD
- **Description:** Sets a different motd message on client trying to connect to the server, use '_' to use the startup setting from server.properties.
- **Type:** `String`
- **Default value:** `_`
- **Suggested options:** `_`
- **Categories:** CREATIVE

### carefulBreak
- **Description:** Places the mined block in the player inventory with this options.
- **Type:** `String`
- **Default value:** `never`
- **Allowed options:** `never`, `always`, `sneaking`, `no-sneaking`
- **Extra info:**
  - `never`: Mined blocks drops normally (vanilla)
  - `always`: Places the mined block in the player inventory always
  - `sneaking`: Places the mined block in the player inventory when sneaking
  - `no-sneaking`: Places the mined block in the player inventory when no-sneaking, if sneaking drops normally
- **Categories:** FEATURE

### dispenserNoItemCost
- **Description:** Dispensers do not consume the items they dispense, depending on the mode. `off`: vanilla behavior. `wool`: only a dispenser with a wool block directly below it. `all`: every dispenser.
- **Type:** `HopperCounters` enum
- **Default value:** `off`
- **Allowed options:** `off`, `wool`, `all`
- **Extra info:**
  - `off`: vanilla behavior
  - `wool`: dispensers above wool blocks no longer consume items
  - `all`: all dispensers no longer consume items
- **Categories:** CREATIVE
- **Origin:** Void (VasCM)

### dropperNoItemCost
- **Description:** Droppers do not consume the items they drop, depending on the mode. `off`: vanilla behavior. `wool`: only a dropper with a wool block directly below it. `all`: every dropper.
- **Type:** `HopperCounters` enum
- **Default value:** `off`
- **Allowed options:** `off`, `wool`, `all`
- **Extra info:**
  - `off`: vanilla behavior
  - `wool`: droppers above wool blocks no longer consume items
  - `all`: all droppers no longer consume items
- **Categories:** CREATIVE
- **Origin:** Void (VasCM)

### hopperCounters
- **Description:** Count items passing through hoppers.
- **Type:** `HopperCounters` enum
- **Default value:** `off`
- **Creative default:** `true`
- **Survival default:** `true`
- **Allowed options:** `off`, `wool`, `all`
- **Extra info:**
  - `wool`: Hoppers pointing to wool will count items passing through them
  - In AQ_CM `/counter` lists the items sorted by rate, each in its own color, with full numbers (one decimal), potion names and a `[reset]` button
  - `all`: All items in hoppers will be counted
  - Enables /counter command, and actions while placing red and green carpets on wool blocks
  - Use /counter <color?> reset to reset the counter, and /counter <color?> to query
  - In survival, place green carpet on same color wool to query, red to reset the counters
  - Counters are global and shared between players, 16 channels available
  - Items counted are destroyed, count up to one stack per tick per hopper
- **Categories:** COMMANDS, CREATIVE, SURVIVAL

### hopperNoItemCost
- **Description:** Hoppers do not consume the items they move, depending on the mode. `off`: vanilla behavior. `wool`: only a hopper with a wool block directly above it. `all`: every hopper.
- **Type:** `HopperCounters` enum
- **Default value:** `off`
- **Allowed options:** `off`, `wool`, `all`
- **Extra info:**
  - `off`: vanilla behavior
  - `wool`: hoppers below wool blocks no longer consume items
  - `all`: all hoppers no longer consume items
- **Categories:** CREATIVE
- **Origin:** Void (VasCM)

### leashFix
- **Description:** Fixes to leashes.
- **Type:** `LeashFix` enum
- **Default value:** `off`
- **Bug fix default:** `true`
- **Allowed options:** `off`, `casual`, `cool`
- **Categories:** FIX

### pistonGhostBlocksFix
- **Description:** Fix for piston ghost blocks. 'clientAndServer' option requires carpet-client. Does not work properly on vanilla clients with non-vanilla push limits.
- **Type:** `PistonGhostBlocksFix` enum
- **Default value:** `off`
- **Bug fix default:** `true`
- **Allowed options:** `off`, `serverOnly`, `clientAndServer`
- **Categories:** FIX

### redstoneDustAlgorithm
- **Description:** Redstone dust algorithm. Fast redstone dust by Theosib. Random redstone dust to test if your contraption is locational.
- **Type:** `RedstoneDustAlgorithm` enum
- **Default value:** `vanilla`
- **Allowed options:** `vanilla`, `fast`, `random`
- **Categories:** EXPERIMENTAL, OPTIMIZATIONS

### waterFlow
- **Description:** Fixes water flowing issues.
- **Type:** `WaterFlow` enum
- **Default value:** `vanilla`
- **Allowed options:** `vanilla`, `optimized`, `correct`
- **Categories:** OPTIMIZATIONS

### whereToChunkSavestate
- **Description:** Where chunk savestating is allowed to happen.
- **Type:** `WhereToChunkSavestate` enum
- **Default value:** `unload`
- **Allowed options:** `unload`, `everywhere_except_players`, `everywhere`
- **Categories:** CREATIVE

### shadowItemMode
- **Description:** What happens to shadow items (one item stack shared by several slots) when saved and loaded again. See [Shadow Items](Shadow-Items).
- **Type:** `ShadowItemMode` enum
- **Default value:** `UNLINK`
- **Allowed options:** `UNLINK`, `PERSIST`, `VANISH`
- **Extra info:**
  - `UNLINK`: shadow items are saved as independent copies (vanilla)
  - `PERSIST`: shadow items re-link when loaded again
  - `VANISH`: shadow items disappear when loaded again
- **Categories:** SHADOW

## Boolean Rules

### Creative & Debugging Features

#### asyncBeaconUpdates
- **Description:** Beacons send out async block updates when powered.
- **Default:** `false`
- **Categories:** CREATIVE

#### cactusCounter
- **Description:** Items thrown into a cactus will count items that are destroyed in them.
- **Default:** `false`
- **Creative default:** `true`
- **Survival default:** `true`
- **Categories:** COMMANDS, CREATIVE, SURVIVAL

#### chunkDebugTool
- **Description:** Enables chunk debug on carpet client.
- **Default:** `false`
- **Categories:** CREATIVE
- **Note:** The chunk logger behind it is thread safe, so chunks loaded or generated off the main thread are logged correctly. By Glaeos, from Carpet Vastech Addition.

#### creativeNoClip
- **Description:** Enable creative player no-clip.
- **Default:** `false`
- **Categories:** CREATIVE

#### disableSpawnChunks
- **Description:** Removes the spawn chunks.
- **Default:** `false`
- **Categories:** CREATIVE

#### displayMobAI
- **Description:** Uses nametags to display current mobs AI tasks.
- **Default:** `false`
- **Categories:** CREATIVE

#### enableStableLCGNetherEnd
- **Description:** Disables snow, ice and lightning in nether and end for stable LCG.
- **Default:** `false`
- **Categories:** CREATIVE

#### fillUpdates
- **Description:** fill/clone/setblock and structure blocks cause block updates.
- **Default:** `true`
- **Creative default:** `false`
- **Categories:** CREATIVE

#### ignoreEntityWhenPlacing
- **Description:** Allows players to place blocks inside entity's.
- **Default:** `false`
- **Categories:** CREATIVE

#### instantFallingFlag
- **Description:** Sets the instant falling flag. The boolean used in world population that can be exploited turning true making falling blocks fall instantly.
- **Default:** `false`
- **Categories:** CREATIVE

#### instantScheduling
- **Description:** Sets the instant scheduling flag. The boolean used in world population that can be exploited turning true making all tile ticks update instantly.
- **Default:** `false`
- **Categories:** CREATIVE
- **Note:** The value is applied when the worlds load, so setting it permanently in `carpet.conf` works after a restart. Fix by Glaeos, from Carpet Vastech Addition.

#### observersDoNonUpdate
- **Description:** Observers don't pulse when placed.
- **Default:** `false`
- **Categories:** CREATIVE

#### observerPoweredTerracotta
- **Description:** Observer delays depends on stained hardened clay aka terracotta on which they are placed. 1 to 15 gt per delay added (1-15 block data), 0 (white) adds 100gt per tick.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, CREATIVE

#### oreUpdateSuppressor
- **Description:** Emerald ore receiving a block update will throw a StackOverflowError, simulating an update suppressor.
- **Default:** `false`
- **Categories:** CREATIVE

#### portalCreativeDelay
- **Description:** Portals won't let a creative player go through instantly. Holding obsidian in either hand won't let you through at all.
- **Default:** `false`
- **Creative default:** `true`
- **Categories:** CREATIVE

#### randomTickingChunkUpdates
- **Description:** Sends the random tick indexing data of each dimension to Carpet Client. It has no effect without the client.
- **Default:** `false`
- **Categories:** CREATIVE
- **Origin:** Void (VasCM)

#### repeaterPoweredTerracotta
- **Description:** Repeater delays depends on stained hardened clay aka terracotta on which they are placed. 1 to 15 gt per delay added (1-15 block data), 0 (white) adds 100gt per tick.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, CREATIVE

#### simulatePermaloader
- **Description:** When true, the game acts as if a permaloader is running.
- **Default:** `false`
- **Categories:** CREATIVE

#### summonNaturalLightning
- **Description:** Summoning a lightning bolt has all the side effects of natural lightning.
- **Default:** `false`
- **Categories:** CREATIVE

#### tpAcrossDimensions
- **Description:** /tp will teleport the players across dimensions.
- **Default:** `true`
- **Categories:** CREATIVE

#### updateCarpetAll
- **Description:** Makes update carpet public for all users.
- **Default:** `false`
- **Categories:** CREATIVE

### TNT Features

#### explosionNoBlockDamage
- **Description:** Explosions won't destroy blocks.
- **Default:** `false`
- **Categories:** TNT

#### mergeTNT
- **Description:** Merges stationary primed TNT entities.
- **Default:** `false`
- **Categories:** TNT

#### TNTAdjustableRandomAngle
- **Description:** Enables controlable TNT jump angle RNG for debuging.
- **Default:** `false`
- **Categories:** TNT

#### TNTDoNotUpdate
- **Description:** TNT doesn't update when placed against a power source.
- **Default:** `false`
- **Categories:** TNT

#### tntPrimerMomentumRemoved
- **Description:** Removes random TNT momentum when primed.
- **Default:** `false`
- **Categories:** TNT

#### removeTNTVelocity
- **Description:** Removes tnt applying velocity to other entities.
- **Default:** `false`
- **Categories:** CREATIVE

### Permissions & Command Control

#### cameraModeDisableSpectatePlayers
- **Description:** Disables players in /c from spectating other players.
- **Default:** `false`
- **Categories:** COMMANDS

#### cameraModeRestoreLocation
- **Description:** Places players back to the original location when using camera mode by using /c then /s.
- **Default:** `true`
- **Categories:** COMMANDS

#### cameraModeSurvivalRestrictions
- **Description:** Restricts the use of /c in survival mode.
- **Default:** `false`
- **Categories:** COMMANDS

#### publicKick
- **Description:** Reduces the permission level to kick players for everyone.
- **Default:** `false`
- **Categories:** COMMANDS

### Integration & Mod Support

#### redstoneMultimeterLegacy
- **Description:** Enables integration with NarcolepticFrog's Redstone Multimeter mod. Required clients with RSMM Mod by Narcoleptic Frog. Enables multiplayer experience with RSMM Mod.
- **Default:** `false`
- **Categories:** CREATIVE, SURVIVAL

#### redstoneMultimeter
- **Description:** Enables integration with the new Redstone Multimeter mod. To use, the new Redstone Multimeter mod must be installed client-side as well.
- **Default:** `false`
- **Categories:** CREATIVE, SURVIVAL, COMMANDS

#### worldEdit
- **Description:** Enables/disables WorldEdit. Only works in WorldEdit is in the classpath.
- **Default:** `false`
- **Creative default:** `true`
- **Categories:** CREATIVE, EXPERIMENTAL

### Fixes

#### asyncPacketUpdatesFix
- **Description:** Fixes the async packet bugs related to asynch observer updates.
- **Default:** `false`
- **Categories:** FIX

#### antiCheatSpeed
- **Description:** Prevents players from rubberbanding when moving too fast.
- **Default:** `false`
- **Creative default:** `true`
- **Categories:** CREATIVE, SURVIVAL

#### blockEventSerializer
- **Description:** Saves the block event on server shutdown and loads at server startup.
- **Default:** `false`
- **Categories:** FIX

#### boundingBoxFix
- **Description:** Structure bounding boxes (i.e. witch huts) will generate correctly. Fixes spawning issues due to incorrect bounding boxes.
- **Default:** `false`
- **Categories:** FIX

#### breedingMountingDisabled
- **Description:** Prevents players from mounting animals when holding breeding food.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### calmNetherFires
- **Description:** Permanent fires don't schedule random updates.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** EXPERIMENTAL

#### disableBookBan
- **Description:** Disables the packet limit that causes the book banning.
- **Default:** `false`
- **Categories:** FIX

#### disableVanillaTickWarp
- **Description:** Disables the catching-up behavior after lag spikes.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### dismountFix
- **Description:** Fix dismount behavior that leads to ghost chicken jockeys.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### doubleTileTickSchedulingFix
- **Description:** Fixes double tile tick scheduling.
- **Default:** `false`
- **Categories:** FIX

#### duplicationFixGravityBlocks
- **Description:** Fixes duplication of items when using gravity blocks through portals.
- **Default:** `false`
- **Categories:** FIX

#### duplicationFixItemFrame
- **Description:** Fixes duplication of items when using item frames.
- **Default:** `false`
- **Categories:** FIX

#### duplicationFixLogout
- **Description:** Fixes duplication of items when players drop items on the ground and log out the same time.
- **Default:** `false`
- **Categories:** FIX

#### duplicationFixMovingCarpets
- **Description:** Fixes duplication of carpets when pushed by pistons.
- **Default:** `false`
- **Categories:** FIX

#### duplicationFixMovingRail
- **Description:** Fixes duplication of rails when pushed by pistons.
- **Default:** `false`
- **Categories:** FIX

#### duplicationFixMovingTNT
- **Description:** Fixes duplication of TNT when pushed by pistons.
- **Default:** `false`
- **Categories:** FIX

#### duplicationFixPortalEntity
- **Description:** Fixes duplication of items when entitys enter end portals and die the same time.
- **Default:** `false`
- **Categories:** FIX

#### duplicationFixRidingEntitys
- **Description:** Fixes duplication of entitys when players log out riding entitys in unloaded chunks.
- **Default:** `false`
- **Categories:** FIX

#### duplicationFixUpdateSuppression
- **Description:** Fixes duplication of blocks when using update suppression.
- **Default:** `false`
- **Categories:** FIX

#### effectsFix
- **Description:** Recovers potion effects when they were replaced and the replacement ended.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### elytraCheckFix
- **Description:** Fixes the elytra check similar to 1.15 where the player do not have to fall to deploy elytra anymore.
- **Default:** `false`
- **Categories:** FIX

#### entityDuplicationFix
- **Description:** Chunk saving issues that causes entites and blocks to duplicate or disappear. By Theosib.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### entityTrackerFix
- **Description:** Fixes entity tracker not rendering entitys such as players in minecarts or boats.
- **Default:** `false`
- **Categories:** FIX

#### fixedPearlBugs
- **Description:** Fixes the pearl bugs removing them when players relog, similar fix to mc1.15.
- **Default:** `false`
- **Categories:** FIX

#### growingUpWallJumpFix
- **Description:** Mobs growing up won't glitch into walls or go through fences.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### inconsistentRedstoneTorchesFix
- **Description:** Redstone torches respond correctly to 2 tick pulses. Fixed in 1.13.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### invisibilityFix
- **Description:** Guardians, ghasts, blazes... honor players' invisibility effect.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### itemDesynchFix
- **Description:** Fixes item desynchs when transfering items.
- **Default:** `false`
- **Categories:** FIX

#### llamaOverfeedingFix
- **Description:** Prevents llamas from taking player food while breeding.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### miningGhostBlocksFix
- **Description:** Remove ghost blocks when mining too fast. Fixed in 1.13.
- **Default:** `false`
- **Survival default:** `true`
- **Categories:** FIX

#### pistonSerializationFix
- **Description:** Fixes bug with piston serialization.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### playerChunkLoadingFix
- **Description:** Fixes player position truncation causing chunks to load with one block offset to chunk boarders in negative coordinates.
- **Default:** `false`
- **Categories:** FIX

#### playersTurningInvisibleFix
- **Description:** Players go invisible when dying or using portals.
- **Default:** `false`
- **Categories:** FIX

#### potionsDespawnFix
- **Description:** Allows mobs with potion effects to despawn outside of player range. Specifically effective to let witches drinking their own stuffs despawn.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### portalSuffocationFix
- **Description:** Nether portals correctly place entities going through. Entities shouldn't suffocate in obsidian.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### portalTeleportationFix
- **Description:** Nether portals won't teleport you on occasion to 8x coordinates. It also prevents from taking random fire damage when going through portals.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### reloadEntitySpeedlossFix
- **Description:** Fixes the speed los on entitys after reload.
- **Default:** `false`
- **Categories:** FIX

#### reloadSuffocationFix
- **Description:** Won't let mobs glitch into blocks when reloaded.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### reloadUpdateOrderFix
- **Description:** Fixes reload update order for tile entities. Fixes instant wires randomly breaking. Effective after chunk reload.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### removeConnectionTimeout
- **Description:** Removes the timeout caused by delays attempting to login.
- **Default:** `false`
- **Categories:** FIX

#### ridingPlayerUpdateFix
- **Description:** Fixes chunk updates for players riding minecarts or llamas.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### sendDuplicateEntitiesToClients
- **Description:** Sends invisible duplicate UUID entities to clients.
- **Default:** `false`
- **Categories:** FIX

#### saveSavestates
- **Description:** Enables best-effort saving of savestated chunks.
- **Default:** `false`
- **Categories:** FIX

#### unloadedEntityFix
- **Description:** Entities pushed or moved into unloaded chunks no longer disappear.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** EXPERIMENTAL, CREATIVE

#### updateSuppressionCrashFix
- **Description:** Fixes updates suppression causing server crashes.
- **Default:** `false`
- **Categories:** FIX

#### villagerInventoryDropFix
- **Description:** Villagers drop there inventory contents when they die.
- **Default:** `false`
- **Categories:** FIX

#### watchdogFix
- **Description:** Fixes server crashing under heavy load and low tps. Won't prevent crashes if the server doesn't respond in max-tick-time ticks.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

### Features & Game Enhancements

#### 1.8Spawning
- **Description:** Using old 1.8 spawning rules: always 4 mobs per pack and honoring entity collisions while spawning.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### accurateBlockPlacement
- **Description:** Allows to place blocks in different orientations. Requires Carpet Client. Also prevents rotations upon placement of dispensers and furnaces when placed into a world by commands.
- **Default:** `false`
- **Categories:** CREATIVE

#### autoCraftingDropper
- **Description:** Auto-crafting dropper. Is a dropper points to the crafting table and has a valid recipe in its 3x3 it crafts it. Overrides comparators so they indicate number of filled slots instead. Also makes hoppers, droppers and dispensers input max 1 item per slot.
- **Default:** `false`
- **Categories:** FEATURE

#### autocrafter
- **Description:** Turns crafting tables into automated crafting tables with inventorys. WARNING! If the rule is turned off after use, any inventory content in crafting tables will permanently become lost after chunks are reloaded.
- **Default:** `false`
- **Categories:** FEATURE
- **Note:** With the rule off, crafting tables do not create or save a tile entity, so they cost nothing in the chunk data. Fix by xiej2520, from Carpet Vastech Addition.

#### bedrockDropsAsItem
- **Description:** Allows bedrock to drop as bedrock item if broken, similar to 1.8 and lower versions.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### cakeAlwaysEat
- **Description:** Allows to always be able to eat cakes.
- **Default:** `false`
- **Categories:** CREATIVE

#### carpets
- **Description:** Placing carpets may issue carpet commands for non-op players.
- **Default:** `false`
- **Survival default:** `true`
- **Categories:** SURVIVAL

#### chorusFruitShootable
- **Description:** Chorus fruit can be shot with an arrow to have it pop as an item as in the future minecraft versions.
- **Default:** `false`
- **Categories:** FEATURE

#### combineXPOrbs
- **Description:** XP orbs combine with other into bigger orbs.
- **Default:** `false`
- **Categories:** CREATIVE

#### craftingWindowDuplication
- **Description:** Adds back the crafting window duplication bug.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### ctrlQCraftingFix
- **Description:** Dropping entire stacks works also from on the crafting UI result slot.
- **Default:** `false`
- **Survival default:** `true`
- **Categories:** FIX, SURVIVAL

#### desertShrubs
- **Description:** Saplings turn into dead shrubs in hot climates and no water access when it attempts to grow into a tree.
- **Default:** `false`
- **Categories:** FEATURE

#### dimensionLoading
- **Description:** Removes the dimension loading where after 300 gameticks all entitys freeze without players.
- **Default:** `false`
- **Categories:** FEATURE

#### disableBedrockPlacement
- **Description:** Disables placement of the bedrock item.
- **Default:** `false`
- **Categories:** FEATURE

#### disablePlayerCollision
- **Description:** Disables player entity collision.
- **Default:** `false`
- **Categories:** CREATIVE, EXPERIMENTAL

#### disableSpiderSpawning
- **Description:** Spiders and cave spiders no longer spawn naturally, so string duplicators are not available early game. Spawners and spawn eggs are not changed.
- **Default:** `false`
- **Categories:** FEATURE
- **Origin:** Void (VasCM)

#### dispenserMinecartFiller
- **Description:** Minecarts can be filled with hoppers, chests, tnt and furnace.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### dispenserWaterBottle
- **Description:** Water bottles in dispensers fill with water when dispensed with water in front.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### doubleRetraction
- **Description:** 1.8 double retraction from pistons. Gives pistons the ability to double retract without side effects.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### elytraTradable
- **Description:** Elytras can be traded by Leatherworker villagers.
- **Default:** `false`
- **Categories:** FEATURE

#### endRNG
- **Description:** Turning end RNG manipulation on or off.
- **Default:** `false`
- **Categories:** CREATIVE

#### extendedConnectivity
- **Description:** Quasi Connectivity doesn't require block updates. All redstone components will send extra block updates downwards. Affects hoppers, droppers and dispensers.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### fakePlayerStats
- **Description:** Allows fake players to gain stats.
- **Default:** `false`
- **Categories:** FEATURE

#### farmlandBug
- **Description:** Adds back farmland bug where entities teleport on top of farmland that turns back to dirt.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### flippinCactus
- **Description:** Players can flip and rotate blocks when holding cactus. Doesn't cause block updates when rotated/flipped. Applies to pistons, observers, droppers, repeaters, stairs, glazed terracotta etc...
- **Default:** `false`
- **Creative default:** `true`
- **Survival default:** `true`
- **Categories:** CREATIVE, SURVIVAL

#### huskSpawningInTemples
- **Description:** Only husks spawn in desert temples.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, FEATURE

#### instantDrinkPotion
- **Description:** Make potions instant drinkable.
- **Default:** `false`
- **Categories:** FEATURE

#### liquidsNotRandom
- **Description:** Liquids don't ignore random tick updates. Removed in 1.13.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FEATURE

#### missingTools
- **Description:** Pistons, Glass and Sponge can be broken faster with their appropriate tools. Players must also run `/subscribe missingTools` to get the faster mining.
- **Default:** `false`
- **Survival default:** `true`
- **Categories:** SURVIVAL

#### mobsDontControlMinecarts
- **Description:** Mobs no longer can control minecarts. Removed in 1.13.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FEATURE

#### movableTileEntities
- **Description:** Pistons can push tile entities, like hoppers, chests etc.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### netherRNG
- **Description:** Turning nether RNG manipulation on or off.
- **Default:** `false`
- **Categories:** CREATIVE

#### nitwitCrafter
- **Description:** Nitwit villagers will have 3 hidden crafting recipes they can craft. They require food for crafting and prefer a specific food type to craft faster. They have one crafting recipe to start out and unlock there higher recipes as they craft. The nitwits will craft faster as they progress. When a crafting table is nearby they will throw the product towards it. They need a crafting table to craft tier 2 and higher recipes.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### noteBlockImitationOf1.13
- **Description:** Note blocks have update capabilities behaviour from 1.13.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### persistentParrots
- **Description:** Parrots don't get of your shoulders until you receive damage.
- **Default:** `false`
- **Survival default:** `true`
- **Categories:** SURVIVAL, FEATURE

#### playerSkullsByChargedCreeper
- **Description:** Players drop there skulls when blown up by charged creepers.
- **Default:** `false`
- **Categories:** FEATURE

#### pocketPushing
- **Description:** Reintroduces piston warping/translocation bug.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### portalCaching
- **Description:** Alternative caching strategy for nether portals.
- **Default:** `false`
- **Creative default:** `true`
- **Survival default:** `true`
- **Categories:** SURVIVAL, EXPERIMENTAL

#### quasiConnectivity
- **Description:** Pistons, droppers and dispensers react if block above them is powered.
- **Default:** `true`
- **Categories:** CREATIVE

#### redstoneOreRedirectsDust
- **Description:** Redstone ore blocks can redirect redstone dust.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, FEATURE

#### reloadFakePlayers
- **Description:** Reloads fake players on server startup that were loaded before server shutdown.
- **Default:** `false`
- **Categories:** FEATURE

#### relaxedBlockPlacement
- **Description:** Pumpkins and fence gates can be placed in mid air. Needs carpet client. Fixed in 1.13.
- **Default:** `false`
- **Categories:** CREATIVE

#### removeFakePlayerSkins
- **Description:** Removes the skin from fake players to reduce player data requests to mojang servers.
- **Default:** `false`
- **Categories:** FEATURE

#### renewableDragonEggs
- **Description:** Dragon eggs when fed meet items spawn more eggs.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### renewableElderGuardians
- **Description:** Guardians turn into Elder Guardian when struck by lightning.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, FEATURE

#### renewablePackedIce
- **Description:** Multiple ice crushed by falling anvils make packed ice.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### rideableGhasts
- **Description:** Named ghasts won't attack players and allow to be ridden and controlled. Hold a ghast tear to bring a tamed ghast close to you. Use fire charges when riding to shoot fireballs. Requires flying to be enabled on the server.
- **Default:** `false`
- **Categories:** SURVIVAL, FEATURE

#### rotatorBlock
- **Description:** Cactus in dispensers rotates blocks. Cactus in a dispenser gives the dispenser the ability to rotate the blocks that are in front of it anti-clockwise if possible.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### shulkerSpawningInEndCities
- **Description:** Shulkers will respawn in end cities.
- **Default:** `false`
- **Categories:** FEATURE, EXPERIMENTAL

#### silverFishDropGravel
- **Description:** Silverfish drop a gravel item when breaking out of a block.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### skyblock
- **Description:** Enables skyblock on 1.12, all blocks but end portal frames will be removed in newly generated chunks. WARNING! Don't turn on if not planning to play skyblock.
- **Default:** `false`
- **Categories:** FEATURE

#### spectatorsDontLoadChunks
- **Description:** Spectators can no longer load chunks. WARNING! this is a highly experimental feature, use with care and with chunk debug to understand the chunkloading side effects.
- **Default:** `false`
- **Categories:** CREATIVE, EXPERIMENTAL

#### spongeRandom
- **Description:** Sponge responds to random ticks.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, FEATURE

#### stackableEmptyShulkerBoxes
- **Description:** Empty shulker boxes can stack to 64 when dropped on the ground. To move them around between inventories, use shift click to move entire stacks.
- **Default:** `false`
- **Survival default:** `true`
- **Categories:** SURVIVAL

#### stackableShulkersPlayerInventory
- **Description:** Allows empty shulkerboxes to stack in the player inventory.
- **Default:** `false`
- **Categories:** FEATURE

#### structuresReplaceEntities
- **Description:** Structure blocks remove entities in the bounding box when load entity option is enabled.
- **Default:** `false`
- **Categories:** CREATIVE

#### tickingAreas
- **Description:** Enable use of ticking areas. As set by the /tickingarea command. Ticking areas work as if they are the spawn chunks.
- **Default:** `false`
- **Categories:** CREATIVE, EXPERIMENTAL

#### villagerAutoTrader
- **Description:** Villagers automaticaly trade from items on the ground.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### wirelessRedstone
- **Description:** Repeater pointing from and to wool blocks transfer signals wirelessly. Temporary feature - repeaters need an update when reloaded. By Narcoleptic Frog.
- **Default:** `false`
- **Categories:** CREATIVE

#### xpNoCooldown
- **Description:** Players absorb XP instantly, without delay.
- **Default:** `false`
- **Categories:** CREATIVE

### Optimizations

#### blockCollisionsOptimization
- **Description:** Optimized entity-block collision calculations. By masa.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### fallingMovementOptimization
- **Description:** Optimizes falling entity movement when using cannons.
- **Default:** `false`
- **Categories:** OPTIMIZATIONS

#### fastMovingEntityOptimization
- **Description:** Optimized movement calculation or very fast moving entities.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### flyingMachineTransparent
- **Description:** Transparent observers, TNT and redstone blocks. May cause lighting artifacts.
- **Default:** `false`
- **Categories:** CREATIVE

#### newLight
- **Description:** Uses alternative lighting engine by PhiPros. AKA NewLight mod.
- **Default:** `false`
- **Categories:** OPTIMIZATIONS

#### optimizedCollisionCancellations
- **Description:** Fixes the collision cancelation lag when mobs are inside ladders and vines.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### optimizedDespawnRange
- **Description:** Spawned mobs that would otherwise despawn immediately, won't be placed in world.
- **Default:** `false`
- **Categories:** OPTIMIZATIONS

#### optimizedTileEntities
- **Description:** Reduces the lag caused by tile entities. By PallaPalla.
- **Default:** `false`
- **Categories:** EXPERIMENTAL

#### optimizedTileEntityRemoval
- **Description:** Optimizes tile entity removal from the world.
- **Default:** `false`
- **Categories:** OPTIMIZATIONS

#### optimizedTNT
- **Description:** TNT causes less lag when exploding in the same spot and in liquids.
- **Default:** `false`
- **Categories:** TNT

#### randomTickOptimization
- **Description:** Stops blocks which don't need to be random ticked from being random ticked. Fixed in 1.13.
- **Default:** `false`
- **Bug fix default:** `true`
- **Categories:** FIX

#### TNTmovementOptimization
- **Description:** Optimizes TNT movement when using cannons.
- **Default:** `false`
- **Categories:** OPTIMIZATIONS

### VasCM (Vastech Carpet Mod) Features

#### blockStateSyncing
- **Description:** Shamelessly copied from carpet-extra to VasCM by me. Properly notifies the client of some changes like dispensers, droppers and hoppers being powered, which are not notified to client by default, causing redstone display packs to fail at displaying those. Huge thanks to Enxulansis for making a blue redstone display resource pack for 1.12! And for reminding me to add this rule.
- **Default:** `false`
- **Categories:** FIX, FEATURE, VASTECH
- **Origin:** Void (VasCM)

#### bungeeCordForwarding
- **Description:** BungeeCord IP forwarding protocol as a carpet rule.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, VASTECH
- **Origin:** Void (VasCM)

#### calmITTCrashers
- **Description:** Let pressure plates, detector rails, frosted ice, string and repeating command blocks scheduled normally timed tile ticks on ITT.
- **Default:** `false`
- **Categories:** CREATIVE, VASTECH
- **Origin:** Void (VasCM)

#### castSuppressorCrashFix
- **Description:** When a CCE suppression happens for a non-player update, we catch the exception instead of crashing the server.
- **Default:** `false`
- **Categories:** FEATURE, VASTECH
- **Origin:** Void (VasCM)

#### creativeInconsistentCactus
- **Description:** Allow creative players to use the old behavior for flippinCactus that send no updates.
- **Default:** `true`
- **Categories:** EXPERIMENTAL, VASTECH
- **Origin:** Void (VasCM)

#### disableAntiSpam
- **Description:** Disables serverside antispam.
- **Default:** `false`
- **Categories:** FIX, VASTECH
- **Origin:** Void (VasCM)

#### disableBlockSelfChecks
- **Description:** When on, disables all onBlockAdded() and breakBlock() calls.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, VASTECH
- **Origin:** Void (VasCM)

#### disableLightUpdates
- **Description:** Does what its name suggests. May help with lag reduction when testing flying machines.
- **Default:** `false`
- **Categories:** FEATURE, VASTECH
- **Origin:** Void (VasCM)

#### disableSnooper
- **Description:** Disables snooper that collects data from your server to Mojang.
- **Default:** `true`
- **Categories:** FIX, VASTECH
- **Origin:** Void (VasCM)

#### disableUpdateSuppressionLogging
- **Description:** Disable the large stacktrace output of update suppression and convert to a single line of output, to lower the pressure of MCDR and lower log file size.
- **Default:** `false`
- **Categories:** FIX, VASTECH
- **Origin:** Void (VasCM)

#### dragonFreezingCrashFix
- **Description:** Fixes the crash loops related to ArrayIndexOutOfBounds when trying to freezing dragons.
- **Default:** `false`
- **Categories:** FIX, VASTECH
- **Origin:** Void (VasCM)

#### fairFakePlayers
- **Description:** Make fake players drop their items on leaving, effectively removing the unfair fake player delivery.
- **Default:** `true`
- **Survival default:** `true`
- **Categories:** SURVIVAL, VASTECH
- **Origin:** Void (VasCM)

#### fakePlayerInNUPhase
- **Description:** Move the action of fake players from EU phase to NU phase.
- **Default:** `false`
- **Categories:** FEATURE, VASTECH
- **Origin:** Void (VasCM)

#### freezeBlockEventsOnTickFreeze
- **Description:** It is inconsistent that all modern carpet versions freezes block events on /tick freeze but 1.12 carpet doesn't. Here is a fix for that.
- **Default:** `true`
- **Categories:** EXPERIMENTAL, VASTECH
- **Origin:** Void (VasCM)

#### goddamnCarpetRule
- **Description:** DON'T PUT A GOD-DAMN CARPET RULE FOR THIS OR I WILL GET MAD! Mojang even added this in 16. CARPET-XCOM.
- **Note:** the description is a warning not to add a rule for this behavior. While it is on, the server builds a dummy crash report object once at startup, which has no visible effect. Leave it at the default.
- **Default:** `true`
- **Categories:** CREATIVE, VASTECH
- **Origin:** Void (VasCM)

#### modLitematicaServerPaster
- **Description:** Enable bundled Litematica Server Paster (LMS) implementation, so Litematica can paste with long commands that keep the block entity NBT (chest contents). The handshake happens when a player joins, so turn it on before connecting. See [Litematica Server Support](Litematica-Server-Support).
- **Default:** `false`
- **Categories:** FEATURE, VASTECH
- **Origin:** Void (VasCM); extended in Aquarium

#### modLitematicaServerSave
- **Description:** Server side of Litematica's "save schematic on server" (`litematica:save`). Sends block entity NBT (chest contents) and entities (mobs, minecarts with contents) to clients; any player can request it. See [Litematica Server Support](Litematica-Server-Support).
- **Default:** `false`
- **Categories:** FEATURE, VASTECH

#### modItemTracker
- **Description:** Server side of the ItemTracker client mod (LiteLoader, plugin channel `itemtracker:main`). Ops using the client mod pick an item and, every tick, the server sends the positions of the loaded matches of that item: dropped items, item frames, entities holding it (mobs, minecarts with chests or hoppers, armor and hands), players and block containers. The client draws a line and boxes to them. Tools and armor match by item type only, other items by item, damage value and NBT. A player's own inventory is not reported, and at most 200 targets are sent per tick. Players that are not ops, or any request while the rule is off, get a refusal packet (count `-1`) and nothing is tracked. Turning the rule off stops all tracking.
- **Default:** `false`
- **Categories:** FEATURE, VASTECH

#### mostTickCommandsRequireAdmin
- **Description:** /tick commands other than /tick health and /tick entities require admin permission to run.
- **Default:** `true`
- **Categories:** FIX, VASTECH
- **Origin:** Void (VasCM)

#### optimizeLargeAreaEntityFetch
- **Description:** Optimize calls for getting entities that intersects with a large AABB.
- **Default:** `false`
- **Categories:** OPTIMIZATIONS, VASTECH
- **Origin:** Void (VasCM)

#### semiFlatWorldGeneration
- **Description:** In a world with superflat generation, normal terrain generates instead in the overworld for x<0.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, VASTECH
- **Origin:** Void (VasCM)

#### semiVoidWorldGeneration
- **Description:** In a world with superflat generation, all blocks are voided in the overworld after all generation and population completes for z<0.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, VASTECH
- **Origin:** Void (VasCM)

#### setBlockCanPlaceLitObservers
- **Description:** Allows /setblock and /fill commands to place lit observers.
- **Default:** `false`
- **Categories:** FIX, VASTECH
- **Origin:** Void (VasCM)

#### signComparatorDisplay
- **Description:** Signs on emerald blocks displays the signal strength received via its text.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, VASTECH
- **Origin:** Void (VasCM)

#### signComparatorOutput
- **Description:** Signs on diamond blocks have a comparator output equal to the number written on it.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, VASTECH
- **Origin:** Void (VasCM)

#### tickVillages
- **Description:** Enables/disables village ticking.
- **Default:** `true`
- **Categories:** CREATIVE, VASTECH
- **Origin:** Void (VasCM)

#### TNTdoesNotPrime
- **Description:** Make redstone signals no longer prime TNTs.
- **Default:** `false`
- **Categories:** CREATIVE, VASTECH
- **Origin:** Void (VasCM)

#### totallyNoBlockUpdates
- **Description:** When on, disables all block/observer/comparator updates from propagating.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, VASTECH
- **Origin:** Void (VasCM)

#### unluckyExplosions
- **Description:** Make the penetration of every blast ray as weak as possible to detect problems with blast chambers.
- **Default:** `false`
- **Categories:** CREATIVE, VASTECH
- **Origin:** Void (VasCM)

#### useOfflineUUIDForPlayerData
- **Description:** Online player use offline UUID for player data.
- **Default:** `false`
- **Categories:** FEATURE, VASTECH
- **Origin:** Void (VasCM)

### Bullet Additions

#### alwaysSetPlayerIntoSurvival
- **Description:** Always sets player gamemode into survival when using /s command.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, BULLET, AQUARIUM

#### scoreboardStats
- **Description:** Enables /sb to display player's stats as scoreboard with a total entry.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, SURVIVAL, BULLET, AQUARIUM

#### updateTabEveryGametick
- **Description:** Tab info updates every gametick.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, BULLET, AQUARIUM

### Aquarium Additions

#### bedSetsRespawn
- **Description:** Right clicking a bed sets your respawn point right away, even during the day. You get the message "Respawn point set".
- **Default:** `false`
- **Categories:** AQUARIUM, SURVIVAL

#### creativeOpenContainerForcibly
- **Description:** Allow creative players to open a container even if the container is blocked. e.g. for shulker box.
- **Default:** `false`
- **Categories:** AQUARIUM, CREATIVE, STORAGE

#### enderPearlChunkLoading
- **Description:** Horizontally moving ender pearls load the 5x5 chunks around them, so they keep flying outside player range.
- **Default:** `false`
- **Categories:** AQUARIUM, EXPERIMENTAL

#### elytraInWater
- **Description:** Elytras can be deployed while in water, like they already can in lava: fall in the water and press jump. You still move at swimming speed until you leave the water, then you glide.
- **Default:** `false`
- **Categories:** AQUARIUM, SURVIVAL

#### endstoneInstaminable
- **Description:** Endstone is instaminable with efficiency 5 and haste 2.
- **Default:** `false`
- **Categories:** AQUARIUM, FEATURE, EXPERIMENTAL

#### entityBrainMemoryUnfreedFix
- **Description:** Clears AI task references when an entity is removed, preventing memory leaks.
- **Default:** `false`
- **Categories:** FIX, AQUARIUM, OPTIMIZATIONS

#### entityInstantDeathRemoval
- **Description:** Entities are removed immediately upon death instead of waiting 20 ticks.
- **Default:** `false`
- **Categories:** AQUARIUM, OPTIMIZATIONS

#### minecartFullDropBackport
- **Description:** Backport the feature from Minecraft 1.19+ that minecart entity drops the full cart item on destroy.
- **Default:** `false`
- **Categories:** AQUARIUM, FEATURE, STORAGE

#### mobOnFireConvertsSandToSoulsand
- **Description:** If a living entity dies on sand with fire on top the sand will convert into soul sand.
- **Default:** `false`
- **Categories:** AQUARIUM, FEATURE, EXPERIMENTAL

#### obsidianInstaminable
- **Description:** Obsidian is instaminable with efficiency 5 and haste 2.
- **Default:** `false`
- **Categories:** AQUARIUM, FEATURE, EXPERIMENTAL

#### playerCanPlaceCommandBlocks
- **Description:** Player with OP can place CommandBlocks or StructureBlocks in survival.
- **Default:** `false`
- **Categories:** EXPERIMENTAL, SURVIVAL, AQUARIUM

#### shulkerBoxContentDropBackport
- **Description:** Backport the feature that item entity of skulker box drops all of its contents when the item entity is damaged to die, This feature is introduced to vanilla Minecraft in mc1.17.
- **Default:** `false`
- **Categories:** AQUARIUM, FEATURE, STORAGE

#### voidDamageIgnorePlayer
- **Description:** Prevents void damage for players.
- **Default:** `false`
- **Categories:** AQUARIUM, EXPERIMENTAL, SURVIVAL

#### wetSpongeAbsorbLava
- **Description:** Wet sponge absorb lava.
- **Default:** `false`
- **Categories:** AQUARIUM, FEATURE, EXPERIMENTAL

### Shadow Items

See the [Shadow Items](Shadow-Items) page for how they work. The other shadow rules are `shadowItemMode` (Strings & Enums) and `shadowItemIdSize` (Integers).

#### shadowItemInventoryFragilityFix
- **Description:** Fixes shadow items being duplicated or lost when moved through inventories, cursor, shift-click, pickup and drops.
- **Default:** `false`
- **Categories:** SHADOW

#### shadowItemPreventCombine
- **Description:** Shadow items never combine with each other (requires shadowItemInventoryFragilityFix).
- **Default:** `false`
- **Categories:** SHADOW

#### shadowItemTransferFragilityFix
- **Description:** Hoppers and droppers move shadow stacks by instance, keeping them linked and consistent.
- **Default:** `false`
- **Categories:** SHADOW

#### shadowItemUpdateFix
- **Description:** Changing a shadow item updates every inventory that holds it in the same tick. Containers in unloaded chunks are updated when their chunk loads.
- **Default:** `false`
- **Categories:** SHADOW
- **Warning:** Do not use it in v0.1.3 to v0.1.7. There it deletes unopened loot chests (dungeons, mineshafts, temples...) when their chunk loads. Fixed in v0.2.0, but chests that were already lost do not come back.

---

## Categories Reference

- **COMMANDS**: Command-related rules
- **CREATIVE**: Creative mode tools and debugging features
- **SURVIVAL**: Survival-friendly features
- **EXPERIMENTAL**: Experimental or unstable features
- **TNT**: TNT-related mechanics
- **FIX**: Bug fixes
- **FEATURE**: New features
- **OPTIMIZATIONS**: Performance optimizations
- **VASTECH**: VasCM (Vastech Carpet Mod) additions. Six rules by Void do not have this category and two Aquarium rules (`modItemTracker`, `modLitematicaServerSave`) do; the `Origin` line of a rule says who wrote it. See [Vastech additions](Vastech-Additions)
- **BULLET**: Bullet mod additions
- **AQUARIUM**: Aquarium mod additions
- **STORAGE**: Storage-related features
- **SHADOW**: Shadow item (one stack shared by several slots) rules

---

## Default Presets

### Vanilla
All rules set to their default values.

### Bug Fixes
All rules with `@BugFixDefault` annotation enabled.

### Creative
Bug fixes + all rules with `@CreativeDefault` annotation enabled.

### Survival
Bug fixes + all rules with `@SurvivalDefault` annotation enabled.