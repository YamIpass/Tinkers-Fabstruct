# 匠魂织布 0.3.1

## 修复：与 Alex's Mobs 同时安装时启动崩溃

- 崩溃报告：`NullPointerException: Cannot assign field "field_17562" because "block" is null`，栈顶是
  `net.minecraft.world.item.BlockItem` 的 `tconstruct$linkBlock`，由 `AlexsMobs` 的 entrypoint 触发
  （`AMBlockItem` → `ItemStinkBottle`）。
- 原因：本模组为了让「模组方块」能正确返回对应的 BlockItem（原版只给 `Items` 里的方块填这个链接），
  在 `BlockItem` 构造器末尾把方块反向指回物品。Alex's Mobs 有几个 `BlockItem` 子类是用 `null` 方块
  构造的，我们的注入直接解引用了它，于是在对方模组初始化阶段抛出 NPE，导致整个游戏启动失败。
- 修法：`BlockItemMixin` 在方块为 `null` 时直接返回，不再解引用。其他模组的方块行为不变。

## 其他

- 版本号 `0.3.1`，无玩法改动、无配方改动、存档兼容。
- 已在服务端自测（60+ 项断言）与客户端启动检查中验证通过。
