# How to use the `/center` command

## Usage

```
/center <X1> <Z1> <X2> <Z2>
```

### Parameters

* `<X1>`: First X coordinate
* `<Z1>`: First Z coordinate  
* `<X2>`: Second X coordinate
* `<Z2>`: Second Z coordinate

## Description

This command calculates the center point between two coordinates and displays the perimeter size. It's useful for finding the exact center of a farm, perimeter, or any rectangular area.

The command will display:
* **Perimeter Center**: The midpoint coordinates (X/Z)
* **Perimeter Size**: The dimensions of the rectangular area (Width x Length)
* **Interactive Beam**: A clickable option to summon a vertical particle beam at the center point

## Examples

### Basic Usage

```
/center 0 0 256 256
```

Calculates the center between coordinates (0, 0) and (256, 256).

**Output:**
```
--------------------------------
 ▸ Perimeter Center: 128 / 128
 ▸ Perimeter Size: 256x256
 [Click here to summon the beam]
--------------------------------
```

### Finding Farm Center

```
/center -100 -100 100 100
```

Finds the center of a 200x200 area centered at world spawn.

**Output:**
```
--------------------------------
 ▸ Perimeter Center: 0 / 0
 ▸ Perimeter Size: 200x200
 [Click here to summon the beam]
--------------------------------
```

## Notes

* Only works with integer coordinates
* The Y coordinate is not considered (calculation is 2D on the X-Z plane)
* Clicking the beam message executes: `/particle endRod <X> ~ <Z> 0 15 0 0.01 1000 force`
* This command requires the `commandCenter` setting to be enabled
* Permission level 2 or higher may be required

## Requirements

* **CarpetSettings**: `commandCenter` must be set to `true`
* **Permission Level**: 2 (default for most commands)

## Related Commands

* `/getfullbox` - Get a shulker box filled with items
* Other perimeter-related commands (if available)
