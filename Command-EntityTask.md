# How to use the `/entityTask` command

Added by Void in VasCM (Vastech Carpet Mod); not part of the Aquarium additions. Enable it with `/carpet commandEntityTask true`. It needs operator permission level 2.

## Usage

```
/entityTask [<uuid>]
/entityTask <uuid> <seed>
/entityTask <uuid> setLevelUpTime <ticks>
```

## Description

Shows what an entity is doing and lets you change its random number generator.

For a mob it prints the AI tasks it is executing right now. For any entity it prints the current seed of its random number generator. For a villager it also prints `levelUpTime`.

* `<uuid>`: the entity to inspect. Tab completion offers the UUID of the entity you are looking at. If you leave it out, the command uses the UUID you subscribed to with `/log entityTasks`.
* `<seed>`: sets the seed of the entity's random number generator, useful to repeat the same random decisions.
* `setLevelUpTime <ticks>`: sets the time a villager has left before it levels up. A value above 0 also marks the villager as needing initialization.

## Example

```
/entityTask 6e1f3c1a-4d2b-4a9e-9a52-0f6b7a1b2c3d
/entityTask 6e1f3c1a-4d2b-4a9e-9a52-0f6b7a1b2c3d 12345
/entityTask 6e1f3c1a-4d2b-4a9e-9a52-0f6b7a1b2c3d setLevelUpTime 40
```

## Notes

* Only entities in the dimension you are in are found.
* An invalid UUID or an entity that does not exist gives an error.
* Changing the seed or the level up time changes the game state: use it on test entities.
