# How to use the `/itemrandomizer` command

## Usage

```
/itemrandomizer <create|insert|insert_area|give|shulkerchest|list|info|use|delete|help>
```

---

## Description

The `/itemrandomizer` command allows players in **Creative mode** to manage and apply item tables (collections of `ItemStack`s) into containers, blocks, or inventories using various strategies.

Tables are saved locally and can be used later for bulk filling containers or giving filled storage blocks.

Only works for **players** in **Creative mode** and requires **permission level 2** or higher.

---

## Subcommands

### `create`

Creates a new item table from containers, block areas, or filtered item lists.

#### Usages

```
/itemrandomizer create looking <table>
/itemrandomizer create containers x1 y1 z1 x2 y2 z2 <table>
/itemrandomizer create area x1 y1 z1 x2 y2 z2 <table>
/itemrandomizer create all_items <obtainability> <stackability> <table>
```

#### Description

- `looking`: creates a table from the container the player is looking at.
- `containers`: scans containers in the area and saves all items.
- `area`: stores the items of blocks in the specified area (as `ItemStack`s from blocks).
- `all_items`: uses the same filters as `/getallitems` to store stackable items.

---

### `insert`

Inserts items from a saved table into the container the player is targeting.

#### Usage

```
/itemrandomizer insert <mode> <table>
```

---

### `insert_area`

Inserts items into all containers found in a specified cuboid region.

#### Usage

```
/itemrandomizer insert_area <mode> x1 y1 z1 x2 y2 z2 <table>
```

---

### `give`

Gives a filled container (like a shulker or chest) containing items from a saved table.

#### Usage

```
/itemrandomizer give <container_item> <mode> <table>
```

`<container_item>` is an item id. Valid items:
`minecraft:<color>_shulker_box` (for example `minecraft:purple_shulker_box`), `minecraft:chest`, `minecraft:trapped_chest`, `minecraft:hopper`, `minecraft:dropper`, `minecraft:dispenser`, `minecraft:furnace`

---

### `shulkerchest`

Places a double chest in front of the player and fills all its 54 slots with purple shulker boxes. Each shulker box holds up to 27 random items from the table, picked with the `random` mode.

#### Usage

```
/itemrandomizer shulkerchest <table>
```

The command fails if the table does not exist or is empty. The chest is placed one block ahead of the player, so keep the area free.

---

### `list`

Lists all saved tables.

#### Usage

```
/itemrandomizer list
```

---

### `info`

Displays the content of a saved table.

#### Usage

```
/itemrandomizer info <table>
```

---

### `use`

Shows clickable chat options to auto-insert or give containers using tables.

`[container]` is one of `shulker` (a purple shulker box), `chest`, `trapped_chest`, `hopper`, `dropper`, `dispenser`, `furnace`.

#### Usage

```
/itemrandomizer use <insert|give> [container]
```

---

### `delete`

Deletes a saved table.

#### Usage

```
/itemrandomizer delete <table>
```

---

### `help`

Displays all available usages of the `/itemrandomizer` command.

#### Usage

```
/itemrandomizer help
```

---

## Insertion Modes

Valid in `insert`, `insert_area` and `give`:

- `full`: fill every slot with full stacks of random items from the table.
- `random`: fill every slot with random items and stack sizes.
- `random_single`: fill every slot with a single copy of a random item.
- `single`: insert a single item stack (slot 0).
- `single_random`: insert a single stack of a random size.
- `single_stack`: insert one full stack in slot 0.

`insert_area` does not accept `single` at the moment. Use `single_stack` or `single_random` there.

---

## Table Creation Modes

When using `/itemrandomizer create all_items`, these filters are valid:

### Obtainability

- `everything`
- `main_storage`
- `survival_obtainables`
- `unobtainables`

### Stackability

- `stackables`
- `64_stackables`
- `16_stackables`
- `unstackables`

---

## Notes

- All commands must be executed by a **player**.
- The player must be in **Creative mode**.
- Tables are saved in the `item_randomizer_tables` directory.
- Duplicate entries in a table are automatically filtered out.
- Some blocks or items might not behave properly when inserted into tile entities not matching their intended use.

---

## Tab Completion

Supports full tab completion for all subcommands, including:

- Coordinate suggestions based on player view.
- Table names for `info`, `delete`, `insert`, etc.
- Container suggestions for `/give`.
- Filter options for `/create all_items`.

---