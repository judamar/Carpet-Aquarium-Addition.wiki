# Litematica Server Support

Litematica for LiteLoader 1.12.2 loses the contents of chests, shulker boxes and other block entities, and the entities (minecarts with chests or hoppers, item frames, mobs), on a dedicated server: it saves from the client world, and it pastes with `/setblock` and `/summon` without the NBT. This server has two rules that fix both:

| Rule | Default | Used for |
|---|---|---|
| `modLitematicaServerSave` | `false` | **Save** a schematic from the server (block entity and entity NBT) and the container previews |
| `modLitematicaServerPaster` | `false` | **Paste** with long commands that keep the block entity and entity NBT |

Both are in the `FEATURE` and `VASTECH` categories. See [Carpet Rules](Carpet-Rules).

---

## Requirements

**Server:** turn both rules on **before** players join:

```
/carpet modLitematicaServerSave true
/carpet modLitematicaServerPaster true
```

The paster handshake happens only once, when a player joins. If you turn the rule on later, players must reconnect.

**Client:** the patched Litematica from [judamar/litematica_1.12](https://github.com/judamar/litematica_1.12/releases/tag/v0.31.4-server-nbt.3) (release `v0.31.4-server-nbt.3`, or newer), plus the official malilib 0.54.0:

- `litematica-liteloader-1.12.2-0.31.4.litemod` from the release above. It replaces the official 0.31.4 jar.
- [malilib 0.54.0 for LiteLoader 1.12.2](https://masa.dy.fi/maven/fi/dy/masa/malilib/malilib-liteloader-1.12.2/0.54.0/malilib-liteloader-1.12.2-0.54.0.litemod), unmodified.

Do not mix it with the newer `litematica.*` line (malilib 0.55.0). It crashes with the older tweakeroo, minihud, itemscroller and tellme. Without the rules on, the patched jar behaves like the official one.

---

## Saving a schematic

In Litematica, set **Save Side** to **Server**. In this version `Auto` never uses the server.

What the server does with a save request (channel `litematica:save`):

- Any player can ask for it. It needs no operator permission.
- It reads block states and block entity NBT (chest and shulker contents) for each selected region.
- It saves every entity that is not a player with its full NBT, so minecarts with chests or hoppers keep their contents, and item frames, armor stands and mobs are kept too. Riders are saved inside their vehicle. The client asks for this only when **Save Entities** is on in Litematica.
- Only the `AllAtOnce` save method works.
- The whole request is handled in one tick, with a limit of **4,000,000 blocks**. A bigger selection is refused with a `[litematica:save]` message in chat.
- Chunks that are not loaded are saved as air. The server never loads or generates chunks for a save.
- Scheduled ticks are not saved.
- `ExposedBlocksOnly` is not supported.

## Pasting a schematic

Litematica's command paste sends its commands through the Litematica Server Paster channel (`network_v2`). The server runs each command **as the player**, so the usual rules apply: the player needs to be an operator and in creative mode, like with the normal paste.

- Very long commands, such as `/setblock ... replace {NBT}` with a full chest, are sent in pieces and put together on the server.
- Entities are pasted with `/summon <id> <x> <y> <z> {NBT}`, so a pasted minecart keeps its contents and rotation. Riders are summoned together with their vehicle.
- When the handshake did not complete, Litematica falls back to plain chat and the NBT is not sent.
- When a player connects, the server logs:
  ```
  Player <name> connected with Litematica Server Paster @ <client version>
  ```
  If you do not see that line, the paste will not keep the NBT.

The server side is a port of Litematica Server Paster 1.2.0 by Fallen_Breath, licensed LGPL-3.0.

---

## Container preview

Litematica's container preview and Tweakeroo's inventory preview read the client world, which is empty on a vanilla server. The patched client asks the server for the container you are looking at (a 3x1x3 save request with block entities only) and fills the client block entities, so the previews show the real contents. When you look at a minecart with a chest or a hopper, it does the same with the entities around it (a 3x3x3 request with entities only) and fills the client entity by UUID.

- Config option `serverContainerPreview`, on by default.
- After 3 requests with no answer it stops asking until you change world, so it does nothing on a server without `modLitematicaServerSave`.
- MiniHUD only previews the shulker box you hold, not the one you look at.
- Minecarts with a chest or a hopper show their contents in Tweakeroo's inventory preview. Litematica's own preview only handles blocks.
- The first look at a minecart can show it empty for up to 1 second, until the server answers.

---

## Troubleshooting

| Problem | Cause |
|---|---|
| Pasted chests or minecarts are empty | The rules were turned on after you joined, or the server never logged the `Litematica Server Paster` line. Turn both rules on and reconnect |
| Saved schematics have no entities, or their position is lost | The client is older than `v0.31.4-server-nbt.2`, or **Save Entities** is off, or **Save Side** is not **Server** |
| Saved schematics have empty chests | **Save Side** is not set to **Server**, or `modLitematicaServerSave` is off |
| `[litematica:save] invalid selection or more than 4000000 blocks` | The selection is too big. Save it in smaller parts |
| `[litematica:save] only AllAtOnce saving is supported` | The client asked for another save method |
| Crash when starting with `ClassNotFoundException: fi.dy.masa.malilib...` | Litematica and malilib are from different lines. Use the release above with malilib 0.54.0 |
| Chunks left as air in the schematic | Those chunks were not loaded on the server when you saved. Stand close to them first |
