# How to use the `/delimit` command

## Usage

```
/delimit <X> <Z> <radius>
```

### Parameters

* `<X>`: Center X coordinate
* `<Z>`: Center Z coordinate
* `<radius>`: Distance from center to each corner

## Description

This command calculates the four corner coordinates of a square perimeter based on a center point and radius. It displays the coordinates for all four corners (NE, NW, SE, SW) with clickable options to summon particle beams at each corner.

The command follows this orientation:
* **North** = -Z direction
* **East** = +X direction
* **South** = +Z direction
* **West** = -X direction

### Output Format

The command displays:
* **NE (North-East)**: X+radius, Z-radius
* **NW (North-West)**: X-radius, Z-radius
* **SE (South-East)**: X+radius, Z+radius
* **SW (South-West)**: X-radius, Z+radius

Each corner coordinate is clickable to spawn a vertical particle beam for easy visualization in-game.

## Examples

### Creating a 256-block Perimeter

```
/delimit 0 0 128
```

Creates a 256x256 perimeter centered at world spawn.

**Output:**
```
--------------------------------
PERIMETER LIMITS:
 ▸ NE: 128 / -128
 ▸ NW: -128 / -128
 ▸ SE: 128 / 128
 ▸ SW: -128 / 128
--------------------------------
```

### Perimeter at Custom Location

```
/delimit 1000 2000 64
```

Creates a 128x128 perimeter centered at coordinates (1000, 2000).

**Output:**
```
--------------------------------
PERIMETER LIMITS:
 ▸ NE: 1064 / 1936
 ▸ NW: 936 / 1936
 ▸ SE: 1064 / 2064
 ▸ SW: 936 / 2064
--------------------------------
```

### Small Testing Area

```
/delimit 100 100 25
```

Creates a 50x50 perimeter for testing farms or mechanisms.

## Calculation Details

Given center coordinates `(X, Z)` and `radius`:

* **NE Corner**: `(X + radius, Z - radius)`
* **NW Corner**: `(X - radius, Z - radius)`
* **SE Corner**: `(X + radius, Z + radius)`
* **SW Corner**: `(X - radius, Z + radius)`

The total perimeter size will be `(radius × 2) × (radius × 2)` blocks.

## Notes

* All parameters must be integers
* The Y coordinate is not used (calculation is 2D on the X-Z plane)
* Clicking any corner coordinate executes: `/particle endRod <X> ~ <Z> 0 15 0 0.01 1000 force`
* This command requires the `commandDelimit` setting to be enabled
* Permission level 2 or higher may be required
* The radius represents the distance from center to edge, not the total size

## Requirements

* **CarpetSettings**: `commandDelimit` must be set to `true`
* **Permission Level**: 2 (default for most commands)

## Use Cases

* Planning perimeter digging projects
* Marking farm boundaries
* Setting up chunk loader coverage areas
* Establishing protected zones
* Visualizing mob farm dimensions