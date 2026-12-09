# How to use `/fill13` and `/setblock13`

Added by Void in VasCM (Vastech Carpet Mod); not part of the Aquarium additions. They are `/fill` and `/setblock` with the block syntax of 1.13, so you can paste commands written for newer versions.

* `/fill13` needs `/carpet commandFill13 true`.
* `/setblock13` needs `/carpet commandSetblock13 true`.
* Both need operator permission level 2, the same as `/fill` and `/setblock`.

## Usage

```
/fill13 <x1> <y1> <z1> <x2> <y2> <z2> <block[states]>
/setblock13 <x> <y> <z> <block[states]>
```

`<block[states]>` is a block id with 1.13 names and properties, for example `minecraft:oak_log[axis=x]`.

## Description

The block is translated to its 1.12 block state and placed. If it cannot be translated the command fails with `Unable to resolve blockstate`.

Block updates follow the `fillUpdates` rule, like Carpet's `/fill` and `/setblock`: with it off, no updates are sent.

## Examples

```
/setblock13 100 64 100 minecraft:oak_log[axis=x]
/fill13 0 60 0 10 70 10 minecraft:stone
```

## Notes

* There is no block limit in `/fill13`, so a huge area can freeze the server.
* There are no `replace`, `keep`, `destroy` or NBT options.
* A command with fewer than seven arguments gives an error.
