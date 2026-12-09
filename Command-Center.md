# How to use the `/center` command

## Usage

```
/center <X1> <Z1> <X2> <Z2> [X3 Z3] [X4 Z4]
/center clear
```

Enable it with `/carpet commandCenter true`. Any player can use it.

### Parameters

* `<X1> <Z1> <X2> <Z2>`: the first two points.
* `[X3 Z3]` and `[X4 Z4]`: an optional third and fourth point.
* Coordinates can be relative with `~`.
* `clear`: removes the markers drawn by Carpet Client.

## Description

Calculates the center of the smallest circle that contains 2 to 4 points on the X-Z plane. With two points that is the midpoint. It is useful for finding the best place for a mob farm, a chunk loader or an AFK spot that keeps every point within range.

The command shows:

* **Perimeter Center**: the center of the circle.
* **Perimeter Size**: the width and length of the box that contains the points.
* **Distance** from the center to each point.
* **Max Radius**: the radius of the circle.
* Whether all points are within 128 blocks, and how far your Y can be from them while that stays true. If a point is farther than 128 blocks you get a warning.

### With Carpet Client

If you play with the AQ_CM Carpet Client, the points, the center and the circle are drawn in the world, and a `[Clear render]` button removes them. Without the client you get a `[Click here to summon the beam]` button that draws a vertical particle beam at the center.

## Examples

```
/center 0 0 256 256
```

```
--------------------------------
 ▸ Perimeter Center: 128.0 / 128.0
 ▸ Perimeter Size: 256.0x256.0
 ▸ Distance to 0.0 / 0.0: 181.0
 ▸ Distance to 256.0 / 256.0: 181.0
 ▸ Max Radius: 181.0
 ▸ Warning: some points are farther than 128 blocks from the center
--------------------------------
```

```
/center 0 0 100 0 50 80
```

Finds the center of the circle that fits three points.

## Notes

* The Y coordinate is not used.
* The particle beam executes `/particle endRod <X> ~ <Z> 0 15 0 0.01 1000 force`.
* Pass 4, 6 or 8 numbers; any other count shows the usage.
