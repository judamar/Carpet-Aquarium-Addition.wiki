# Litematica Server Support

Litematica for LiteLoader 1.12.2 loses the contents of chests, shulker boxes and other block entities on a dedicated server: it saves from the client world, and it pastes with `/setblock` without the NBT. This server has two rules that fix both:

| Rule | Default | Used for |
|---|---|---|
| `modLitematicaServerSave` | `false` | **Save** a schematic from the server (block entity NBT) and the container previews |
| `modLitematicaServerPaster` | `false` | **Paste** with long commands that keep the block entity NBT |

Both are in the `FEATURE` and `VASTECH` categories. See [Carpet Rules](Carpet-Rules).

---

## Requirements

**Server:** turn both rules on **before** players join:

```
/carpet modLitematicaServerSave true
/carpet modLitematicaServerPaster true
```

The paster handshake happens only once, when a player joins. If you turn the rule on later, players must reconnect.

**Client:** the patched Litematica from [judamar/litematica](https://github.com/judamar/litematica/releases/tag/v0.31.4-server-nbt.1) (release `v0.31.4-server-nbt.1`), plus the official malilib 0.54.0:

- `litematica-liteloader-1.12.2-0.31.4.litemod` from the release above. It replaces the official 0.31.4 jar.
- [malilib 0.54.0 for LiteLoader 1.12.2](https://masa.dy.fi/maven/fi/dy/masa/malilib/malilib-liteloader-1.12.2/0.54.0/malilib-liteloader-1.12.2-0.54.0.litemod), unmodified.

Do not mix it with the newer `litematica.*` line (malilib 0.55.0). It crashes with the older tweakeroo, minihud, itemscroller and tellme. Without the rules on, the patched jar behaves like the official one.

---

## Saving a schematic

In Litematica, set **Save Side** to **Server**. In this version `Auto` never uses the server.

What the server does with a save request (channel `litematica:save`):

- Any player can ask for it. It needs no operator permission.
- It reads block states and block entity NBT (chest and shulker contents) for each selected region.
- Only the `AllAtOnce` save method works.
- The whole request is handled in one tick, with a limit of **4,000,000 blocks**. A bigger selection is refused with a `[litematica:save]` message in chat.
- Chunks that are not loaded are saved as air. The server never loads or generates chunks for a save.
- Entities and scheduled ticks are not saved.
- `ExposedBlocksOnly` is not supported.

## Pasting a schematic

Litematica's command paste sends its commands through the Litematica Server Paster channel (`network_v2`). The server runs each command **as the player**, so the usual rules apply: the player needs to be an operator and in creative mode, like with the normal paste.

- Very long commands, such as `/setblock ... replace {NBT}` with a full chest, are sent in pieces and put together on the server.
- When the handshake did not complete, Litematica falls back to plain chat and the NBT is not sent.
- When a player connects, the server logs:
  ```
  Player <name> connected with Litematica Server Paster @ <client version>
  ```
  If you do not see that line, the paste will not keep the NBT.

The server side is a port of Litematica Server Paster 1.2.0 by Fallen_Breath, licensed LGPL-3.0.

---

## Container preview

Litematica's container preview and Tweakeroo's inventory preview read the client world, which is empty on a vanilla server. The patched client asks the server for the container you are looking at (a 3x1x3 save request with block entities only) and fills the client block entities, so the previews show the real contents.

- Config option `serverContainerPreview`, on by default.
- After 3 requests with no answer it stops asking until you change world, so it does nothing on a server without `modLitematicaServerSave`.
- MiniHUD only previews the shulker box you hold, not the one you look at.

---

## Troubleshooting

| Problem | Cause |
|---|---|
| Pasted chests are empty | The rules were turned on after you joined, or the server never logged the `Litematica Server Paster` line. Turn both rules on and reconnect |
| Saved schematics have empty chests | **Save Side** is not set to **Server**, or `modLitematicaServerSave` is off |
| `[litematica:save] invalid selection or more than 4000000 blocks` | The selection is too big. Save it in smaller parts |
| `[litematica:save] only AllAtOnce saving is supported` | The client asked for another save method |
| Crash when starting with `ClassNotFoundException: fi.dy.masa.malilib...` | Litematica and malilib are from different lines. Use the release above with malilib 0.54.0 |
| Chunks left as air in the schematic | Those chunks were not loaded on the server when you saved. Stand close to them first |
