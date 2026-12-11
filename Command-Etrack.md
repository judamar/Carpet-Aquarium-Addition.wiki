# How to use the `/etrack` command

## Usage

```
/etrack <uuid|selector> [motion|speed|accel|health|pos]...
/etrack stop [uuid|selector]
```

Enable it with `/carpet commandEtrack true`. It needs the AQ_CM Carpet Client. Selectors such as `@e[type=item,r=5]` need op; a UUID works for anyone.

## Description

Shows live values above the tracked entities, updated every entity tick:

| Field | Shows |
|---|---|
| `motion` | motion X Y Z |
| `speed` | length of the motion |
| `accel` | change of motion since the last tick |
| `health` | health / max health (living entities only) |
| `pos` | position X Y Z |

Without fields you get all of them. Each player can track up to 16 entities. Values hold while the game is frozen with `/tick freeze`, so you can read them tick by tick with `/tick step`.

Tab completion offers the UUID of the entity you are looking at.

`/etrack stop` stops everything; `/etrack stop <uuid|selector>` stops only those entities.

## Example

```
/etrack @e[type=tnt,r=10] motion pos
```
