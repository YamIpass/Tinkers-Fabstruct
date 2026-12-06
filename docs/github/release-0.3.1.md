## Tinkers' Fabstruct 0.3.1

Hotfix for a mod-loading crash when **Alex's Mobs** is installed.

### What happened

Some mods create `BlockItem` subclasses with a `null` block. Alex's Mobs does this for a few items
(`AMBlockItem` → `ItemStinkBottle`, `ItemStinkBottle`). The port installs a constructor hook on
`BlockItem` that back-links the block to its item (vanilla only does that for `Items`), and that hook
dereferenced the block without checking for `null`:

```
java.lang.NullPointerException: Cannot assign field "field_17562" because "block" is null
    at net.minecraft.world.item.BlockItem.handler$zhi000$tconstruct$linkBlock(BlockItem.java)
    at com.github.alexthe666.alexsmobs.item.AMBlockItem.<init>(AMBlockItem.java:28)
    at com.github.alexthe666.alexsmobs.item.ItemStinkBottle.<init>(ItemStinkBottle.java:16)
```

Because it happens inside the `main` entrypoint, the game died before the title screen.

### Fix

`BlockItemMixin` now returns early when the block is `null`. Nothing else changes: blocks from other
mods still get their `asItem()` link, and there are no gameplay, recipe, or save changes.

### Files

| File | Size | SHA-1 |
| --- | --- | --- |
| `Tinkers-Fabstruct-1.20.1-0.3.1.jar` | 31,745,593 B | `9bb2a1254ed1de42398887902765cbcf2b6d2af4` |

Requires Minecraft 1.20.1, Fabric Loader 0.20.1+, Fabric API 0.92.12+1.20.1 and Java 17+. All other
libraries are bundled (see `META-INF/NOTICE` for their licenses); JEI is optional and never bundled.
