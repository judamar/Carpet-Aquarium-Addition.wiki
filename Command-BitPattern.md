# How to use the `/bitpattern` command

## Usage

```
/bitpattern <up|down|undo> <bits> [size]
```

- `<up|down|undo>`  
  - `up`: generates a pattern using observers facing up.  
  - `down`: generates a pattern using observers facing down.
  - `undo`: removes the last generated pattern for the player.

- `<bits>`: number of bits per row (1 to 20). Each row represents a binary combination.

- `[size]`: optional spacing between blocks (default is `1`)

---

## Description

This command creates a matrix of binary combinations using:

- Quartz blocks to represent bit `0`
- Observer blocks to represent bit `1`

The matrix is generated in front of the player, depending on their facing direction.

---

## Examples

```
/bitpattern up 3
```

Generates a vertical list of 8 (2³) rows with 3 bits each, using upward-facing observers and quartz blocks.

```
/bitpattern down 4 2
```

Generates a 16-row pattern (2⁴ combinations), spaced every 2 blocks, using downward-facing observers.

---

## Undo

```
/bitpattern undo
```

Removes the last pattern placed by the player.

---

## Notes

- Only creative players can use this command.
- Requires ``/carpet commandBitPattern true``.
- Requires operator permission level 2.
- Patterns are placed at the block the player is looking at, or at their feet if no block is targeted.

---

## Tab Completion

The first argument supports auto-completion:

```
up
down
undo
```