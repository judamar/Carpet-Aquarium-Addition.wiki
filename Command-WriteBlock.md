# How to use the `/writeblock` command

Added by Void in VasCM (Vastech Carpet Mod); not part of the Aquarium additions. It is always registered, with no rule to turn it on or off. It needs operator permission level 2.

## Usage

```
/writeblock <x> <y> <z> <block> [dataValue] [destroy|keep] [dataTag]
```

It takes the same arguments as `/setblock`.

## Description

Places a block by writing it straight into the chunk storage. Unlike `/setblock`, it does not call the block's placement or removal code (no `onBlockAdded`, no `breakBlock`), so nothing reacts to the change. The block and its neighbours are not updated, except that `fillUpdates` still sends a neighbour update. Clients are told about the change.

It is useful for placing a block in a state that normal placement would reject or change, or for placing blocks without triggering block updates.

## Example

```
/writeblock 100 64 100 minecraft:stone
```

## Notes

* In a test it failed with a generic error when the target was at a height with no blocks at all (an empty chunk section). Place the block next to existing terrain, or put a normal block there first.
* Lighting is not recalculated.
* Existing inventories at the position are cleared first, as `/setblock` does.
