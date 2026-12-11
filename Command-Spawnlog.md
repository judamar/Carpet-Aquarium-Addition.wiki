# How to use the `/spawnlog` command

## Usage

```
/spawnlog start [mob] [x1 y1 z1 x2 y2 z2]
/spawnlog
/spawnlog stop
```

Enable it with `/carpet commandSpawnlog true`.

## Description

Records every mob that spawns, where and why, to a text file in the world folder (`spawnlog-<date>-<time>.txt`).

* `start` records every mob in every dimension.
* `start <mob>` records only that mob, for example `minecraft:witch`.
* The optional box limits it to the volume between the two corners, in your current dimension.
* `/spawnlog` shows a summary while it keeps recording.
* `/spawnlog stop` stops and shows the summary.

The summary shows the total and the 20 most used positions, with the count and the reason. Click a position to teleport there. The file has every spawn.

### Reasons

`natural`, `spawner`, `zombie(reinforcement/conversion)`, `chicken-jockey`, `siege`, `portal` (zombie pigmen from nether portals), `slime-split`, `spawn-egg`, `summon`, `dimension-change`, `other`.

### File format

```
# mob=minecraft:witch box=dim 0 100 0 100 to 200 80 200
# time gametick dim mob x y z source
14:20:05 123456 0 witch 152 66 140 natural
...
# total 87
```

Only one recording at a time runs on the server.

## Example

```
/spawnlog start minecraft:witch 100 0 100 200 80 200
```
