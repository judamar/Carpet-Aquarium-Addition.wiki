# How to use the `/period` command
 
## Usage
 
```
/period <subcommand> <x> <y> <z>
```
 
## Parameters
* `<subcommand>`: One of `monitor`, `unmonitor`, `clear`, `list`, `help`
* `<x> <y> <z>`: (Optional) Block coordinates. If omitted, uses the block you are looking at
 
## Description
 
This command monitors redstone components and automatically reports their **period**, **on-time**, and **off-time** in game ticks whenever a change in cycle is detected. Monitoring is per-player — each player has their own independent list of monitored blocks.
 
Port of the [Period](https://github.com/CommandLeo/scarpet/wiki/Period) Scarpet app by CommandLeo & Firigion.
 
## Subcommands
* `monitor <x> <y> <z>`: Start monitoring the block you are looking at, or at the given coordinates
* `unmonitor <x> <y> <z>`: Stop monitoring the block you are looking at, or at the given coordinates
* `clear`: Stop monitoring all blocks
* `list`: List all currently monitored blocks
* `help`: Show command usage
 
## Valid Blocks
 
Only redstone-related blocks can be monitored:
 
**Redstone basics**
* Redstone torch, lamp, ore
* Redstone wire
* Repeater, comparator
 
**Power sources**
* Lever, buttons (stone & wooden)
* Pressure plates (stone, wooden, light & heavy weighted)
* Daylight detector (normal & inverted)
* Tripwire hook, tripwire
* Trapped chest
 
**Actuators**
* Piston, sticky piston
* Dropper, dispenser, hopper
* Observer
* Note block
* TNT
 
**Doors & trapdoors**
* Oak, Spruce, Birch, Jungle, Acacia, Dark Oak door
* Iron door
* Trapdoor, iron trapdoor
 
**Fence gates**
* Oak, Spruce, Birch, Jungle, Acacia, Dark Oak fence gate
 
**Rails**
* Powered rail (golden rail)
* Detector rail
* Activator rail
 
**Other**
* Command blocks (normal, chain, repeating)
* Structure block
 
## Active state detection
 
| Block | Considered active when |
|---|---|
| Redstone torch | Lit |
| Redstone lamp | Lit |
| Redstone ore | Lit |
| Piston / sticky piston | Extended |
| Repeater / comparator | Powered variant |
| Redstone wire | Power > 0 |
| Powered rail / activator rail | `POWERED = true` |
| Detector rail | Minecart on top |
| Doors (all types) | Open |
| Trapdoors (all types) | Open |
| Fence gates (all types) | Open |
| Lever, buttons, pressure plates, tripwire, observer | `POWERED = true` |
 
## Examples
 
### Basic Usage
 
```
/period monitor
```
 
Start monitoring the redstone component you are currently looking at.
 
```
/period monitor 10 64 -30
```
 
Start monitoring the block at coordinates (10, 64, -30).
 
Output (when a cycle is detected):
 
```
[Period] Redstone Repeater at 10 64 -30 » 4gt | Freq: 5.00Hz | On: 2gt | Off: 2gt
```
 
### Listing monitored blocks
 
```
/period list
```
 
Output:
 
```
[Period] Monitoring 2 blocks:
 - Redstone Repeater at 10 64 -30
 - Powered Rail at 0 63 5
```
 
### Clearing all monitors
 
```
/period clear
```
 
Output:
 
```
[Period] Unmonitored 2 blocks.
```
 
## Output fields
* `period`: Full on/off cycle length in game ticks
* `Freq`: Frequency in Hz (20 / period)
* `On`: Number of ticks the block was active
* `Off`: Number of ticks the block was inactive
 
The message is only sent when the detected period **changes** — it will not repeat if the cycle stays the same.
 
## Notes
* If no coordinates are provided, `monitor` and `unmonitor` use the block you are looking at (up to 5 blocks away)
* If a monitored block is broken or replaced with a non-redstone block, it is automatically removed from the list
* Blocks in unloaded chunks are skipped each tick and resume monitoring when the chunk loads again
* Tab completion is available for coordinates in `monitor` and `unmonitor`
* This command requires the `commandPeriod` setting to be enabled
 
## Requirements
* CarpetSettings: `commandPeriod` must be set to `true`
* Permission Level: 2 (default for most commands)