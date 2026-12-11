# How to use the `/gateway` command

## Usage

```
/gateway <X> <Z>
```

Enable it with `/carpet commandGateway true`.

## Description

End gateways generate in a ring between 768 and 1280 blocks from the center of the End. Give any point that sets the direction you want (only the direction matters, not the distance) and the command tells you:

* **Where to build**: the start and end of that ring in your direction.
* **Chunk Array**: every chunk the ring crosses in that direction, from the inside out.

`/gateway 0 0` is refused because it has no direction.

## Example

```
/gateway 1000 1000
```

```
You have to build between 543/543 and 905/905
Chunk Array: [33, 33], [34, 34], [35, 35], ...
```

## Credits

Original command by Kahzerx, from [CarpetLastHope](https://github.com/Kahzerx/CarpetLastHope) (LGPL-3.0). Rewritten in AQ_CM so `X = 0` works and negative chunk coordinates are right.
