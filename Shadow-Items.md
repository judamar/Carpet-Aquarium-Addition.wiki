# Shadow Items

A **shadow item** is one item stack object that sits in several slots at the same time: a slot and the cursor, two inventories, a hopper and a chest, and so on. There is only one stack behind all of those slots, so changing it in one place changes it everywhere.

In Minecraft 1.12 they come from inventory glitches. This is a port of [carpet-shadow](https://github.com/mattymatty97/carpet-shadow) by mattymatty97, and every option is a carpet rule in the `SHADOW` category:

```
/carpet list shadow
```

---

## Rules

| Rule | Type | Default | What it does |
|---|---|---|---|
| `shadowItemMode` | `UNLINK` / `PERSIST` / `VANISH` | `UNLINK` | What happens to shadow items when they are saved and loaded again |
| `shadowItemInventoryFragilityFix` | `boolean` | `false` | Keeps shadow items linked when you move them with clicks, shift-click and pickups |
| `shadowItemPreventCombine` | `boolean` | `false` | Shadow items never combine with other stacks (needs `shadowItemInventoryFragilityFix`) |
| `shadowItemTransferFragilityFix` | `boolean` | `false` | Hoppers and droppers move shadow stacks as the same stack, not as copies |
| `shadowItemUpdateFix` | `boolean` | `false` | Changing a shadow item updates every inventory that holds it in the same tick |
| `shadowItemIdSize` | `int` | `5` | Length of the ids that identify shadow items. Leave it alone unless you know why you change it |

Rule values are not case sensitive. Use `/carpet setDefault <rule> <value>` to keep a value after a restart.

Full entries are in [Carpet Rules](Carpet-Rules).

---

## How a shadow item is created

The server handles an inventory click (pick up, swap or quick craft) and an exception is thrown after the stack was already placed. The stack stays in two places, for example in a slot and on the cursor.

When that happens the server writes this line in the log and registers the stack:

```
[Server thread/WARN]: New Shadow Item Created
```

- With `shadowItemMode UNLINK` the exception is thrown again like in vanilla (the log also shows `Error executing task`).
- With `PERSIST` or `VANISH` the exception is swallowed and the server sends your whole inventory to the client again.

---

## What each rule changes

### `shadowItemMode`

- `UNLINK`: shadow items are saved as independent copies, like vanilla.
- `PERSIST`: the item is saved with a `shadow:"<id>"` tag. When items with the same id are loaded again, they all become the same stack again. This works for player inventories and for containers loaded from NBT.
- `VANISH`: items saved with a shadow tag are loaded with count 0, so they disappear.

The tag is only written while the stack is the registered one for its id.

### `shadowItemInventoryFragilityFix`

Without it, picking up or placing a whole shadow stack uses `splitStack`, which makes an unlinked copy and empties the original. That breaks the link and can empty every other slot that shared it. With the rule on:

- Left click picks up the whole stack as the same stack.
- Placing the whole stack in an empty slot keeps the link.
- Shift-click moves the whole stack.
- Clicking a slot with the same shadow stack that is on the cursor only empties the cursor.
- Picking up a shadow item from the ground puts the whole stack in an empty slot.

### `shadowItemPreventCombine`

A shadow stack is not merged with other stacks while you click, shift-click or pick up items. It only works with `shadowItemInventoryFragilityFix` on.

### `shadowItemTransferFragilityFix`

Hoppers and droppers move a shadow stack as the same stack, so it stays linked. A dropper that fails to drop keeps the stack.

### `shadowItemUpdateFix`

The server keeps track of which slots hold each shadow stack. After the world tick it marks all those inventories as changed, so comparators, hoppers and similar update right away. The tracking is also refreshed when a container is loaded from NBT: `/setblock`, `/fill`, `/clone`, `/blockdata`, placing a container item and falling blocks.

---

## Limits

- Right click (half stack) and any other split makes an unlinked copy. There is no way around this, the stack really is split.
- Dragging a stack over several slots, double click to gather items and dropping with `Q` are not covered.
- Pick up, placing and `PERSIST` after relogging were tested in game. The hopper, dropper and update rules follow the original carpet-shadow behaviour and had less testing.

---

## Quick test

1. Turn the rules on:
   ```
   /carpet shadowItemMode PERSIST
   /carpet shadowItemInventoryFragilityFix true
   ```
2. Create a shadow item with your usual method and check the server log for `New Shadow Item Created`.
3. Pick the stack up and put it in an empty slot. Both slots must show the same stack and change together.
4. Leave and join again with `PERSIST`. The slots that shared the stack must still be linked.
