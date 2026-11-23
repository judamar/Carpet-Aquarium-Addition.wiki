# How to use the `/stx` command

Port of CommandLeo's [StorageTech X](https://github.com/CommandLeo/scarpet/blob/main/programs/stx.sc) Scarpet app. It fills containers for storage tech, builds comparator encoder chests (including binary sorters) and manages item lists.

## Enabling

The command is disabled by default. Enable it with the rule `commandStx`:

```
/carpet commandStx true
```

Operator permission level 2 is required.

## Usage

```
/stx container <mode> <from> <to> <item[:meta]...|item_list <name>...>
/stx encoder <signal> fill <from> <to> <item[:meta]...|item_list <name>...>
/stx encoder <signal|auto> binary <chests_per_bit> <from> <to> <item[:meta]...|item_list <name>...> [suffix <bits>] [chest <n>]
/stx encoder <signal> fix <from> [to]
/stx item_list <create|list|info|delete|rename|clone|edit> ...
/stx settings [name value]
/stx undo
```

`<from>` and `<to>` are the two corners of a cuboid (block coordinates, `~` allowed). The cuboid is limited by the `fillLimit` rule. Items are written `item[:meta]`, for example `stone`, `wool:14` or `minecraft:stone:1`. Only loaded chunks are touched. A double chest counts as one 54 slot inventory, once.

## Dummy items

Encoder chests and the `prefill` modes need filler items that are not part of the code:

* **Stackable dummy:** a barrier renamed `Blocker`.
* **Unstackable dummy:** a plain wooden axe (no custom name).

The dummies are fixed and are recognised by these exact definitions: other chests that happen to hold barriers or axes are not treated as encoder chests. When a slot needs a full 64 units of weight, the wooden axe is used (setting `prefer_unstackables`), so the axes always sit at the end of the chest.

**Encoder tail layout:** the real items sit only in the head slots. The tail is always dummies: a partial stack of the barrier "Blocker" followed by plain wooden axes in the last slots. For example, a double chest at signal 2 holds 50 items and the rest overflows to the next chest.

**Head weight budget:** the chest is encoded at the minimum units of the signal, so removing any single item drops the signal by one. Items of 16-stack weigh 4 units, so with them fewer items fit in the head, some head slots may stay empty, and the rest overflows to the next chest. Lists made only of 64-stack items are unaffected.

## Container modes

`/stx container <mode> <from> <to> <items...>` rewrites every inventory in the cuboid. With several items, each container gets one item, cycling through the list. With `item_list <name>...` the entries of the lists are used the same way.

| Mode | Result |
|---|---|
| `full` | Every slot is a full stack of the item |
| `full_boxes` | Every slot is a shulker box filled with full stacks of the item |
| `prefill` | First slot a full stack, every other slot the barrier dummy |
| `prefill_unstackables` | First slot a full stack, every other slot a wooden axe |
| `single_item` | First slot holds 1 item, the rest is empty |
| `single_stack` | First slot a full stack, the rest is empty |
| `single_full_box` | First slot a full shulker box, the rest is empty |

The shulker box color is set with the setting `shulker_box_color` (default `purple`).

## Encoder chests

An encoder chest holds real items in its first slots and dummies in the rest, so that a comparator reads an exact signal strength. The chest contents are computed with the vanilla comparator formula and verified with it, so the output signal is exactly `<signal>` (1 to 15). If the items alone would already give a higher signal, a warning is shown. If the items do not fit, the chest keeps what fits and the skipped items are listed in a warning.

### fill

```
/stx encoder <signal> fill <from> <to> <items...|item_list <name>...>
```

Every inventory in the cuboid gets the items followed by dummies, tuned to `<signal>`. One list is applied to every chest. With several `item_list` names, the first chest gets the first list, the second chest the second list, and chests beyond the number of lists are skipped. Unstackable items are skipped with a warning.

### fix

```
/stx encoder <signal> fix <from> [to]
```

Rebuilds chests from the real (non-dummy, stackable) items already inside them, replacing the dummies so the signal is `<signal>`. Chests without such items are left alone. `to` defaults to `from`.

### binary

```
/stx encoder <signal|auto> binary <chests_per_bit> <from> <to> <items...|item_list <name>...> [suffix <bits>] [chest <n>]
```

Builds an item sorter encoder for a row of chests.

* **Row order:** the row runs along the longest axis of the cuboid, starting at `from`. The cuboid can be any shape; double chests count once.
* **Bits:** consecutive groups of `chests_per_bit` chests form one bit. The first group (the leftmost chest, counting from `from`) is bit 0. The number of chests must divide evenly by `chests_per_bit`.
* **Coding:** the i-th item of the list (counting from 1) is placed in every bit group whose bit is set in its number. So item 1 is `1`, item 2 is `01`, item 3 is `11`, item 4 is `001`, and so on (leftmost digit = bit 0). `n` code bits hold `2^n - 1` items; the command refuses lists that need more bits than available.
* **Chain:** inside a bit group the chests are filled as a chain: the items of the bit fill the first chest, only the overflow goes to the second chest, and so on. Chests of the group that are not needed are left untouched. A warning is shown for items that do not fit in the whole group.
* **Signal:** every written chest is encoded to `<signal>`. With `auto`, no signal is given: every chest must already be a pre-encoded chest (contain dummies) and keeps its own signal. Even with a numeric signal, a chest that already contains dummies keeps its current signal and only gets the new items appended after its existing items.
* **Re-runs are safe:** items already present in any chest of the group are skipped, so running the same command again changes nothing. If the existing items plus the new ones do not fit, the chest is left untouched and a warning is shown. The same happens with an already configured chest holding 16-stack items when the new items cannot keep it at the minimum units: it is left untouched (empty head slots are not filled) and the overflow goes to the next chest of the group.
* **Unstackable items** in the list are skipped with a warning.

#### suffix

`suffix <bits>` (a string of `0` and `1`) turns the last chest groups into fixed bits instead of code bits. A `1` puts the whole list in that group, a `0` puts nothing in it. At least one code bit must remain.

Example, a chest hall with 9 bits: 6 code bits + 1 side bit + 2 water path bits.

```
/stx encoder auto binary 1 <from> <to> item_list hall suffix 100
```

Here the last 3 bits are the suffix: bit 6 (counting from 0) is the side (`1` = left, `0` = right), and the last two bits are the optional water path: `00` up-up, `10` up-mid, `01` down-mid, `11` down-down. The suffix is read in row order, so `100` means side left and water path `00`.

#### chest

`chest <n>` (1-based, default 1) makes the chain of every bit group that receives items (code groups and suffix groups whose bit is `1`) start at chest `n` of the group instead of the first one. Overflow goes to `n+1`, `n+2`... up to the last chest of the group. Chests before `n` are never read, written or saved for `/stx undo`. `n` must be between 1 and `chests_per_bit`. `chest` and `suffix` can be given in either order. An item already present in any chest of the group (including the skipped ones before `n`) counts as placed, and `auto` ignores the chests before `n`. The summary shows `start chest n` when `n` is above 1. If chest 1 of a group is completely empty, the chain starts at chest 1 instead; if it has dummies or any items, it starts at `n`. A bare `chest` word without a number is read as the item `minecraft:chest`.

Example, the same 9 bit hall with 6 chests per bit, side right (`0`), water path up-mid (`10`), storing the items in chest 2 of each bit group:

```
/stx encoder auto binary 6 <from> <to> item_list hall suffix 010 chest 2
```

## Item lists

Item lists are named files with one stack per line, kept at `<world>/stx/item_lists/<name>.txt`. Names may only use `a-z`, `0-9`, `_` and `-`. They are stored per world, so they follow the world folder.

| Subcommand | Effect |
|---|---|
| `create <name> <source>` | Create a new list (fails if it exists or the result is empty) |
| `list` | Show all list names |
| `info <name>` | Show the entries with their index (`*` marks stacks with NBT) |
| `delete <name> [confirm]` | Without `confirm` it only prints the command to run |
| `rename <name> <new_name>` | Rename |
| `clone <name> <new_name>` | Copy |
| `edit <name> add <source>` | Append entries |
| `edit <name> remove index <n>` | Remove the entry at index `n` (starting at 0) |
| `edit <name> remove items <items...>` | Remove every entry matching the items |

### Sources

Used by `create` and `edit add`:

| Source | Meaning |
|---|---|
| `items <items...>` | The given items, duplicates removed |
| `containers <from> [to]` | The items inside the inventories of the area, in scan and slot order, not deduplicated (list index = item number) |
| `item_frames <from> [to]` | The items shown in item frames whose block is in the area |
| `area <from> [to]` | The blocks of the area and the item frames, in one sequence |
| `all_items <obtainability> [stackability]` | Every registry item matching the same filters as `/getallitems` (stackability defaults to `any`) |
| `item_list <names...>` | The entries of other lists, duplicates removed |

Ordering for `item_frames` and `area`: along the longest axis of the cuboid from `from` towards `to` (ties: x, y, z), then by the other axes. Item frames ignore rotation and custom names, and empty frames are skipped.

`area` reads each non-air block as its pick-block item and puts blocks and item frames in a single sequence in that order; at the same position the block comes before its frames. Only blocks are deduplicated (by item and damage value, keeping the first); frame items never are. Blocks without an item and blocks skipped as duplicates are reported after the list is read (`Skipped while reading the area (no item or duplicate)`). Huge mushroom blocks use their own item, not the small mushroom. A flower pot with a plant counts as the plant (an empty pot as `flower_pot`). A block cannot keep an invalid damage value: `wooden_slab:6` placed as a block becomes an oak slab (`wooden_slab:0`); put the item in an item frame or add it with `items`. In `edit add`, `containers`, `item_frames` and `area` are appended without deduplication, so the list index stays equal to the item number.

## Settings

`/stx settings` shows the current values, `/stx settings <name> <value>` changes one. They are global for the server and are **not persisted**: they reset on restart.

| Name | Default | Meaning |
|---|---|---|
| `encoder_max_filling` | `false` | Use the real items to fill the tail of the chest (the tail is always dummies unless this is on) |
| `encoder_fill_all_slots` | `true` | Fill the unused slots with dummies (otherwise they stay empty) |
| `encoder_item_amount` | `1` | Count of each item in an encoder chest (1 to 64); items already in a chest keep their count |
| `prefer_unstackables` | `true` | Use wooden axes for full 64 unit dummy slots |
| `shulker_box_color` | `purple` | Color of the shulker boxes of the `full_boxes` and `single_full_box` modes |

## Undo

`/stx undo` restores the inventories changed by your last `container` or `encoder` operation, newest first. The last 10 writing operations per sender are kept, in memory only (lost on restart). Chests that are no longer there, or whose size changed, are skipped and counted in the message. Item list changes are not undoable.

## Typical workflow

Build a list from a row of blocks and item frames, then encode a row of 9 chests (6 code bits + 3 suffix bits, so up to 63 items) with it:

```
/stx item_list create hall area 100 64 100 120 64 100
/stx item_list info hall
/stx container prefill 100 70 100 108 70 100 stone
/stx encoder auto binary 1 100 70 100 108 70 100 item_list hall suffix 100
```

If the result is wrong, run `/stx undo` and repeat with other settings. Running the binary command again on the same chests does not duplicate items.
