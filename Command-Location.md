# How to use the `/location` command

## Usage

```
/location [player]
```

Enable it with `/carpet commandLocation true`. Without a player it shows your own position.

## Description

Shows the dimension, the block coordinates and the waypoint zones a player is in, for example:

```
[Overworld] Steve is at 120 64 -340 [base, farm]
```

The player glows for 5 seconds so you can find them, and is told who located them. An unknown player name is an error.

## Waypoint zones

A waypoint can have a zone around it. Add the size as the last argument of `/waypoint add`:

```
/waypoint add <name> [x y z] [dimension] [yaw pitch] [size]
```

| Size | Zone |
|---|---|
| `100` | square of 100 x 100 blocks centered on the waypoint |
| `100/50` | rectangle 100 blocks wide on X and 50 on Z |
| `100/-1` | circle of radius 100 |

Height is not checked, and a zone only counts in the waypoint's own dimension. Waypoints added without a size have no zone, and waypoints saved before this change load as before.

```
/waypoint add base 0 64 0 overworld 200
/waypoint add farm 500 70 -300 overworld 0 0 64/-1
```

## Credits

Original `/location` and waypoint zones by Kahzerx, from [CarpetLastHope](https://github.com/Kahzerx/CarpetLastHope) (LGPL-3.0). AQ_CM keeps yaw and pitch in `/waypoint add`, checks the dimension, tells the located player and leaves the rule off by default.
