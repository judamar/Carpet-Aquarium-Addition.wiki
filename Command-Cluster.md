# How to use the `/cluster` command

Added by Void in VasCM (Vastech Carpet Mod); not part of the Aquarium additions. Enable it with `/carpet commandCluster true`. It needs operator permission level 2.

## Usage

```
/cluster peek
/cluster read <NBT>
/cluster compute
/cluster loadCluster
/cluster loadGrid
/cluster constructLoader [<block> <meta> [y]]
```

## Description

Plans a chunk loading cluster. You describe a search area, a rectangle of chunks (the cluster) and a hash size in an NBT compound. `compute` checks every chunk of the search area as a target: it hashes the 21 chunks around it (the 5x5 area minus 4 excluded chunks), picks the cluster chunks that match, and keeps the target whose loading grid is smallest. The other subcommands load or build that result. This page documents the commands only; the technique itself is Void's.

## Subcommands

* `peek`: prints the current settings as NBT.
* `read <NBT>`: changes settings. Only the keys you give are changed.
* `compute`: searches the area for the target chunk with the smallest loading grid (see above). It runs on a separate thread and reports the time taken, the number of chunks in the grid, the optimal target chunk and the 4 chunks to exclude.
* `loadCluster`: loads the chunks of the best cluster found, in your dimension.
* `loadGrid`: loads the chunks of the loading grid.
* `constructLoader`: without arguments, only simulates the build and reports how many chunks would stay disconnected. With `<block> <meta>` (and an optional `y`, default 64) it builds a bridge of that block between the grid chunks and a hopper on every cluster chunk.

## Settings (NBT keys)

| Key | Meaning | Default |
|---|---|---|
| `startX`, `startZ` | first chunk of the area searched for the target chunk | 0, 0 |
| `endX`, `endZ` | end of that area (exclusive) | 0, 0 |
| `desiredClustering` | wanted clustering, not below 0 | 0 |
| `hashSize` | number of hash values, rounded up to a power of two | 8192 |
| `clusterWidth` | width of the cluster in chunks | 90 |
| `maxClusterHeight` | maximum height of the cluster in chunks | 200 |
| `clusterCornerX`, `clusterCornerZ` | chunk where the cluster starts | 0, 0 |
| `widthDir`, `heightDir` | horizontal directions of the width and the height; they must be on different axes | `east`, `south` |

## Example

```
/cluster read {startX:-10,startZ:-10,endX:10,endZ:10,desiredClustering:21}
/cluster compute
/cluster constructLoader minecraft:stone 0 64
```

## Notes

* `/clusterOld` is an older version with the same rule. It is configured with `/clusterOld set <name> <value>`, then `compute optimalClustering` and `construct`; it is kept for reference.
* `compute` can take a long time for a large search area.
* `constructLoader` writes blocks into the world, so use it in a place you can undo.
