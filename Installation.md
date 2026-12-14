# Installing addons

## 中文

附加包文件通常为 `*.zip`。

1. 找到当前整合包或启动器配置使用的游戏实例目录。
2. 将附加包 ZIP 放入该实例的 `config/myluckyblock/addons/`。
3. 在 `config/myluckyblock/myluckyblock.json` 中保持 `enableAddons=true`，默认已开启。
4. 重新启动游戏并进入世界。

ZIP 最大 64 MiB，最多 65536 个条目。需要制作或修正包内容时，阅读[附加包制作](Addon-authoring#中文)。
