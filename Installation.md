# Installing addons

## 中文

附加包文件通常为 `*.zip`。

1. 找到当前整合包或启动器配置使用的游戏实例目录。
2. 将附加包 ZIP 放入该实例的 `config/myluckyblock/addons/`。
3. 在 `config/myluckyblock/myluckyblock.json` 中保持 `enableAddons=true`，默认已开启。
4. 重新启动游戏并进入世界。

ZIP 最大 64 MiB，最多 65536 个条目。需要制作或修正包内容时，阅读[附加包制作](Addon-authoring#中文)。

---

## English

Addon files are usually `*.zip` files.

1. Find the game instance directory used by the current modpack or launcher profile.
2. Put the addon ZIP in `config/myluckyblock/addons/` in that instance.
3. Keep `enableAddons=true` in `config/myluckyblock/myluckyblock.json`. It is enabled by default.
4. Restart the game and enter a world.

A ZIP can be at most 64 MiB and can contain at most 65536 entries. To create or fix pack contents, read [Addon authoring](Addon-authoring#english).
